# Data contract for the status dashboard

This is my runbook for Phase 2 of my status dashboard project.

In Phase 1 I got Prometheus to actually watch my apps. In Phase 2 I wanted to put real numbers on the page. But I did not start with code. I started with a table. Every live number on my status page got a row, and every row had to say where its number comes from and how to get it. Then I tested every Prometheus query by hand, in the Prometheus Query box, before I wrote a single line of the backend.

That is the data contract.

It took five sessions between December 3 and December 5, and about half of that time went to detours. Almost every time I went to test a row, the row showed me something in my cluster that was not ready. Apps with no uptime monitor. Grafana that only worked inside my house. Prometheus with no storage of its own. cloudflared with no way for Prometheus to read it. I fixed each one when I found it, so all of that is in here too.

December 3 was also my first day ever writing PromQL. So this runbook has a lot of "here is how I got it wrong first." That is on purpose. Those are the parts I need to remember.

I wrote this so I can redo any piece of it, and so I can explain every query out loud without looking it up.

## Why I did this before writing code

The backend I build in Phase 3 gets built straight from this table. One row on the page turns into one query or one API call in the code. If a number is not in the table, it does not get built. If a query is not tested, I do not actually know if it works.

The other reason is me. I did not want to sit down to write the FastAPI app and be learning PromQL and Python at the same time. If something broke, I would not know which one broke it. So the PromQL got done first, by itself, where I could see exactly what came back.

## The whole thing in one picture

![The data contract: 21 numbers, 4 sources, 4 things I had to plug in](screenshots/02-data-contract/data-contract-diagram.png)

On the left is everything my page shows. In the middle is where each number comes from. On the right is what feeds Prometheus. The green boxes were already collecting when I started. The pink boxes are the things I had to plug in before the queries would work.

| Source | Rows | What it is for |
|---|---|---|
| Prometheus | 8 | anything over a stretch of time |
| Kubernetes API | 9 | what is true right now. These calls get written in Phase 3 |
| By hand | 3 | facts I write down myself |
| The app | 1 | when the page last fetched its numbers |

## How to set up your own data contract

This is the process I followed, cleaned up so I can do it again for the next project.

**1. Make the file.** I keep mine at `docs/data-contract.md` in the app's repo, so it lives next to the code it describes. Start with this:

```markdown
# Data contract

| Name on the page | What it means | Source | Query or API call | Tested? |
|---|---|---|---|---|
```

**2. Go through your mockup top to bottom and add a row for every number or status that changes.** Only fill in box 1 for now. Write the name the way the page writes it. Do not put the mockup's sample numbers in. Those are made up.

**3. Pick a source for every row.** One rule does most of the work: if the number covers a stretch of time, it comes from Prometheus. If it is true right now, it comes from the Kubernetes API. If you type it yourself, it is by hand.

**4. For every Prometheus row, build the query in the Query box one piece at a time.** Press Enter after every piece and count the rows. When the last piece gives you the number you expect, paste it in box 4 and write `Yes` in box 5.

**5. When you cannot write a query, that is a gap, not a dead end.** Something is not being collected yet. Plug it in (a monitor, a named port, a PodMonitor, storage), then come back to the row.

**6. Leave the Kubernetes API rows for the backend.** They do not get tested in the Query box. Their calls get written when the ServiceAccount exists.

**7. Push after every couple of rows.** Not just at the end.

The markdown table has a few traps. Every row needs all five boxes. There can be no empty lines inside the table, or GitHub ends it right there. And any `|` inside a query has to be written `\|`, or GitHub splits your query across boxes.

## Before I start a session

There are three places I type things in this phase, and mixing them up cost me more than once:

| Where | What goes there |
|---|---|
| Terminal (Ghostty) | commands: `kubectl`, `git`, `flux`, `nvim`, `dig` |
| Prometheus Query box | PromQL |
| nvim | YAML and Markdown |

When I pasted a PromQL query into the terminal, I got `command not found`. When I typed a file path with no command in front, I got `Permission denied`, because bash tried to run my YAML file like a program. The command always comes first, then the path.

To open Prometheus:

```bash
kubectl -n monitoring port-forward svc/prometheus-operated 9090
```

I leave that tab open and go to localhost:9090, Query tab. The port-forward is tied to one Prometheus pod. When that pod gets replaced, or the connection just drops, the page stops loading and I run the command again. That happened to me three times this phase.

Once it said `bind: address already in use`. That means an old port-forward is still running in another tab. localhost:9090 usually still works. If it does not, this shows me what is holding the port:

```bash
lsof -i :9090
```

The full how-to for finding metrics and building queries is the next section.

## How I find and build queries in Prometheus

This is the part I will come back to the most, so it gets its own section.

### Finding the right metric

**1. Type the start of a name and do not press Enter.** Prometheus lists every metric that starts with what I typed. The start of the name tells me where it comes from:

| Start | Where it comes from |
|---|---|
| `node_` | node-exporter, each laptop's hardware (CPU, memory, disk) |
| `kube_` | kube-state-metrics, what Kubernetes knows (pods, restarts, CronJobs) |
| `gotk_` | Flux, through kube-state-metrics (Phase 1) |
| `monitor_` | Uptime Kuma |
| `cloudflared_` | cloudflared, once its PodMonitor works |
| `prometheus_` | Prometheus reporting on itself |

So for memory, I typed `node_memory_Mem` and let it show me `node_memory_MemTotal_bytes` and `node_memory_MemAvailable_bytes`. For uptime, I typed `monitor_` and got four names to pick from.

**2. Read the name like a sentence.** `node_memory_MemAvailable_bytes` is memory, available, in bytes. Names ending in `_total` are usually running totals that only go up. `prometheus_tsdb_storage_blocks_bytes` is Prometheus, its database (tsdb), the saved blocks, in bytes.

**3. Run just the name and look at the labels.** Every row has labels like `mode`, `namespace`, `monitor_name` or `job`. The labels are what I can filter on. The number of rows tells me what I am looking at: 24 rows for CPU was one per core, 3 rows for memory was one per laptop, 21 rows for `monitor_uptime_ratio` was 7 monitors times 3 windows.

**4. If typing the start of a name shows nothing, ask for every name a target sends.**

```
count by (__name__)({job="monitoring/cloudflared"})
```

`__name__` is the hidden label that holds a metric's name, so `count by (__name__)` gives one row per name. The `job` label is the monitor's namespace and name, so this lists only what that one monitor collects. Filtering by `namespace` instead catches rows other tools write about that namespace, like kube-state-metrics and the kubelet. I got 139 rows of noise that way before I switched to `job` and got 88 real ones.

**5. Check the docs for the one I picked.** Before I trust a metric, I want its description and its type. For cloudflared that was the Cloudflare Tunnel metrics page, under Available metrics. For Uptime Kuma it was the API docs, which is how I found out `monitor_status` is a code.

**6. Ask whether it is an odometer or a fuel gauge.** Running totals only go up, like a car's odometer, and need `rate` or `increase` to mean anything. Readings of right now, like free memory, are a fuel gauge, and get used as they are. The docs call these a counter and a gauge.

### Putting a query together

**Functions are envelopes.** Everything a function works on goes inside its parentheses. Envelopes go inside envelopes, and the inside one runs first. Each function gets its own pair of parentheses.

| Piece | Job | Example |
|---|---|---|
| metric name | what I am measuring | `node_cpu_seconds_total` |
| `{ }` | filter: which rows to keep | `{mode="idle"}` |
| `=~` | match any of these. `\|` inside the quotes means "or" | `{namespace=~"applications\|scorecard"}` |
| `!~` | leave out any of these | `{monitor_name!~"Authentik\|pgAdmin"}` |
| `,` inside `{ }` | two conditions. A row has to match both | `{monitor_type="http", monitor_name!~"..."}` |
| `< 2` | keep a row only while its value is under 2 | `monitor_status < 2` |
| `[5m]`, `[24h]` | time window, right after a plain metric name | the last 5 minutes |
| `[7d:1m]` | time window with a step, for anything that is not a plain metric name | go back 7 days, work it out once a minute |
| `rate( )` | how fast a running total grew | |
| `increase( )` | how much a running total grew in the window | |
| `avg( )` | many rows into one average | |
| `sum( )` | many rows into one total | |
| `avg_over_time( )` | average one row's readings across a window | |
| `count by (__name__)( )` | one row per metric name | |
| `1 - ...` | flip a share. Idle 0.9 means busy 0.1. Only for shares, not counts | |

**Every filter condition has three parts, always in this order:**

1. the label name, like `monitor_type`
2. the operator: `=` exactly, `!=` not, `=~` matches any of these, `!~` does not match any of these
3. the value, always in double quotes

Two conditions go inside the same braces with a comma between them.

**Build it one piece at a time, and count the rows after every piece.** This is how every query in this runbook got built:

1. Start with just the metric name. Press Enter. Count the rows.
2. Add the filter. Press Enter. Count again.
3. Wrap it in the first function. Press Enter. Count again.
4. Wrap that in the next one. Keep going until it is one row with the number I expect.

If the count jumps or drops in a way I did not expect, the last piece I added did it. That is how I caught Mealie showing up twice, and a node at more than 100%.

**Sum or average?** If the rows are shares of different-sized things, like memory on laptops with different amounts of RAM, add up the parts first and divide once. Averaging the shares counts a small laptop the same as a big one.

**`1` means 100%.** Prometheus gives shares as decimals, like 0.103. The page turns them into a percent later.

**Table or Graph.** The Table tab gives one number for right now. The Graph tab draws the same query as a line, and the range box at its top left (`1h`, `1d`) decides how much time I see. That box is not part of the query.

**Putting it in the markdown table.** Every `|` inside a query becomes `\|`, a backslash and the bar, both characters.

### Where I looked things up

My rule: go to the docs with one question, not to read the whole page. Here is every question from this phase, where the answer was, and how sure I am about the page.

| Question | Where I found the answer | Checked? |
|---|---|---|
| What names does a metric start with, and what labels does it have? | Prometheus itself: type the start of a name in the Query box, then run it and read the labels | yes |
| What time windows does `monitor_uptime_ratio` have? | Prometheus itself, the `window` label: `1d`, `30d`, `365d` | yes |
| What do the numbers in `monitor_status` mean? | Uptime Kuma's API documentation, plus the help text Uptime Kuma sends with the metric | yes, but I did not save the exact page |
| How do I name a port on a pod, and what is required? | Kubernetes API reference, Pod v1, the **ContainerPort** section: https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/ | yes |
| What does `cloudflared_tunnel_ha_connections` count, and is it a gauge? | Cloudflare docs, **Tunnel metrics** page, **Available metrics** table: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/monitor-tunnels/metrics/ | yes |
| How many connections does each cloudflared pod open? | Cloudflare's tunnel docs: four per replica | yes, but I did not save the exact page |
| How is `retentionSize` written, and what happens with both limits set? | setup guides from a web search: written like `100GB`, and whichever limit hits first wins | not the official chart page |
| Where does `nodeSelector` go in kube-prometheus-stack? | Big Bang's monitoring docs: `prometheus.prometheusSpec.nodeSelector` | not the official chart page |
| What does `storageSpec` look like? | a setup guide: `storageSpec`, `volumeClaimTemplate`, `spec`, `resources`, `requests`, `storage` | not the official chart page |
| Where do Cloudflare tunnel routes live? | the Cloudflare dashboard, **Networking**, **Tunnels**, my tunnel, **Routes** tab. The banner says locally managed, so the routes are in my configmap | yes |
| Which file has my tunnel routes? | my own repo: `grep -rn "mealie.projectpattie.com" ~/Developer/homelab-kubecraft` | yes |
| Which label does the cloudflared pod have? | my own cluster: `kubectl -n cloudflared get pods --show-labels` | yes |
| Which label names just one laptop? | my own cluster: `kubectl get node biggie-smalls --show-labels` | yes |
| What storage does my cluster have? | my own cluster: `kubectl get storageclass` | yes |

Things I still want to check on the real pages: the official kube-prometheus-stack `values.yaml` for the four Prometheus settings, and whether local-path really ignores the 80Gi size.

Most of the answers came from my own cluster and my own repo, not from the docs. That is the shopping list again: the "me" pile is usually most of it.

## Step 2.1: every number on the page

I opened P2 next to my data contract and went top to bottom.

```bash
cd ~/Developer/status-dashboard
git pull
nvim docs/data-contract.md
```

The nvim on my Mac is plain, not LazyVim, so there are no line numbers until I ask for them. I need them for this, because I kept jumping to specific lines:

```
:set number
```

The bars in the table confused me at first. They are just walls between boxes:

```
| Name on the page | What it means | Source | Query or API call | Tested? |
|  box 1           |  box 2        | box 3  |  box 4            |  box 5  |
```

In this step only box 1 gets filled in.

My first try had the mockup's numbers in it. I wrote things like `3/3` next to Nodes Ready and `18%` next to Cluster CPU. Those numbers are not real. They are placeholders in a design. The real numbers come from the queries later. To clear a line and type it again, I went to it with `:5`, pressed `cc`, typed the row, then `Esc`.

Then a screenshot's file path somehow ended up stuck on the end of line 5. It got pasted into the file when I took a screenshot. `:5`, Enter, `dd` to delete the whole line, then `O` (capital O opens a line above) and typed it again.

While renaming rows, I deleted two by accident. My old AVAIL row came back as `Uptime`, because that is the "99.6% up" pill in the header. Inbound Ports came back as a row I fill in by hand.

Line 13 had no bars at all, just the name. Every row needs all five boxes, or GitHub does not show it as part of the table. `:13`, Enter, `A` (jumps to the end of the line), typed ` | | | | |`, `Esc`.

Then the empty lines. I had empty lines between rows at 15, 17, 21, 23, 25 and 29. GitHub ends a table at the first empty line, so everything under line 14 would have shown up as loose text. I deleted them from the bottom up, so the line numbers above did not move while I worked: `:29`, `dd`, then 25, 23, 21, 17, 15.

I also ended up with "Cluster CPU" twice. The second one was supposed to be the 24-hour chart on the Grafana card. I added a row for the chart without giving it its own name, so I used the only name I had. I renamed it `Grafana CPU chart`. Lesson: every new row needs a name before it goes in.

Last, Inbound Ports had one bar too many. Six boxes. I deleted the extra bar.

Two of my rows did not have a home on P2 yet: Pod Restarts and Cloudflare Tunnel. I kept them, and P2 got two new stat tiles. It has 7 now.

Some things did not get rows. The "3-Node Cluster" and "13 Live Apps" pills in the header show the same numbers as the Nodes Ready and Live Apps tiles, so one row covers both. Platform Engineering and the footer are text that never changes.

My first four rows are still in capitals (`NODES READY`, `CLUSTER CPU`). That does not break anything.

```bash
git add docs/data-contract.md
git commit -m "Data contract: list every live value on P2"
git push
```

Commit: `ba20fc9`

## Step 2.2: where every number comes from

Each source turns into a different kind of code later. A Prometheus row is a query. A Kubernetes API row is a call through a ServiceAccount. A by-hand row is a line in a file. So knowing the source tells me what I am going to build.

There are four sources: Prometheus, Kubernetes API, by hand, and "The app". The last one is only for the Updated row, because the time the page last fetched its numbers is something only the app knows.

Box 3 is between the third and fourth bars. I did the first five rows, then the rest.

The rule that made it click: **if a number covers a stretch of time, it comes from Prometheus.** The Kubernetes API only knows what is true right now. It has no history.

Pod Restarts is the one that taught me that. I picked Kubernetes API, because restarts are a Kubernetes thing. But the tile says 24h. The API only knows a pod's total restarts since it started. Prometheus keeps history, so Prometheus is the one that can say "in the last 24 hours."

### How I decide: Kubernetes API or Prometheus?

This is the question I have to answer for every row, so here is how I work it out now. I ask these in order. The first yes is the source.

![Kubernetes API or Prometheus](screenshots/02-data-contract/kubernetes-or-prometheus.png)

1. **Do I write it down myself?** Then it is by hand. Inbound Ports, the security checklist, and Live Apps, which is a count of the apps in `apps.yaml`.
2. **Is it the time the page last fetched its numbers?** Then it is the app. Only the Updated row.
3. **Does it cover a stretch of time?** The last 24 hours, 7 days, 90 days, a chart over a day, or anything that needs `rate`. Then it is Prometheus, because the Kubernetes API keeps no history. Cluster CPU, Pod Restarts, Uptime, Service 7-day availability, and the Grafana CPU chart.
4. **Is it a measurement Kubernetes does not keep?** Memory in use, tunnel connections. Kubernetes knows a pod is running. It does not know how busy it is or whether it is connected to Cloudflare. Then it is Prometheus, and something has to be collecting it. Cluster Memory and Cloudflare Tunnel.
5. **Is it a fact about a Kubernetes object right now?** Nodes, pods, jobs, app health. Then it is the Kubernetes API. Nodes Ready, Pods Running, App pod count, App health, Node status, Job status, Job last run, and the two Brasil rows.

**The tie-breaker.** If the Kubernetes API could answer it, but a monitor already collects it, I use Prometheus. My Postgres row could have come from either. Prometheus already has it from my Phase 1 CNPG PodMonitors, and that way the backend's read-only ServiceAccount never needs access to database resources.

A quick way to check myself: if I can find the number in the Prometheus Query box, Prometheus is an option. If the only way I can see it is `kubectl get`, it is the Kubernetes API.

Most of mine were right the first time. These changed:

| Row | Changed to | Why |
|---|---|---|
| Pod Restarts | Prometheus | the 24 hours |
| Cloudflare Tunnel | Prometheus | Kubernetes can only see the pod is running. cloudflared itself reports whether it is connected |
| Updated | The app | nothing else knows that time |
| Inbound Ports | By hand | nothing in the cluster can see my router's port forwards |
| Uptime | Prometheus | a percentage over time |
| Job last run | Kubernetes API | the CronJob keeps it as a fact about right now |
| Postgres clusters up | Prometheus | my Phase 1 CNPG PodMonitors already collect it, and the read-only ServiceAccount does not need access to database resources |
| Brasil app pod count | Kubernetes API | same kind of number as App pod count |

One thing for later: App health comes from the Kubernetes API, but P2's Live Applications heading says "Health from Prometheus". That wording has to change in Phase 4 so the page does not say something that is not true.

```bash
git add docs/data-contract.md
git commit -m "Data contract: add a source for every row"
git push
```

Commit: `221345f`

## Step 2.3: testing every query

This is where I learned PromQL.

What worked for me was building each query **one piece at a time**. I pressed Enter after every piece and counted the rows that came back. If the count jumped or dropped in a way I did not expect, I knew exactly which piece did it.

### The idea I was missing: envelopes

Functions in PromQL are envelopes. Everything a function works on goes inside its parentheses. Envelopes go inside envelopes, and the inside one runs first. Each function gets its own pair of parentheses.

I did not understand that at first, and my first three queries all made the same mistake because of it.

Running totals are like a car's odometer. They only go up, so they need `rate` or `increase` to be useful. Readings of right now, like free memory, are like a fuel gauge, and they do not.

`1` means 100%. Prometheus gives shares as decimals, like 0.103, and the page turns them into a percent later.

### Cluster CPU

```
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))
```

This is how busy all the CPUs in my cluster were over the last 5 minutes.

I started with just the metric, `node_cpu_seconds_total`. It is a running count of the seconds each CPU core spent in each mode: idle, user, system, iowait, steal. Then I kept only idle with `{mode="idle"}`, and got **24 rows**. One per core, across my three laptops.

Then I tried to add `rate`, and I wrote this:

```
node_cpu_seconds_total{mode="idle"}rate()[5m]
```

I stuck `rate` on the end like a sticker. It has to go around the metric, with the `[5m]` inside the parentheses:

```
rate(node_cpu_seconds_total{mode="idle"}[5m])
```

Still 24 rows, each about 0.90. That is the share of the last 5 minutes each core sat idle.

Then I tried `avg`, and wrote `rate(...)(avg)`. Same mistake, the other direction. `avg` goes around everything, at the front. Two closing brackets at the end, one for `rate` and one for `avg`:

```
avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))
```

One row: **0.897**.

Last, `1 -` in front, and I got **0.103**. About 10% busy.

The way I think about it: a CPU is always either working or sitting idle, and the two add up to 100%. Prometheus counts the idle time, so busy is 100% minus idle. Like a workday. If you sat around for 90% of it, you were busy for 10%.

### Cluster Memory

```
1 - sum(node_memory_MemAvailable_bytes) / sum(node_memory_MemTotal_bytes)
```

This is how much of the cluster's memory is in use right now.

I typed `node_memory_Mem` and let Prometheus show me the names. `node_memory_MemTotal_bytes` is all the memory each laptop has. `node_memory_MemAvailable_bytes` is what is still free. Both gave **3 rows**, one per laptop.

Dividing free by total gave about 0.57, 0.81 and 0.78. Then `sum` on each side of the slash gave one number for the whole cluster: 0.74 free. `1 -` flipped it to **0.25**. About 25% in use.

I asked why this one is `sum` and not `avg`. My laptops have different amounts of memory. If I average three percentages, a small laptop counts the same as a big one. Adding up all the free memory and all the total memory first gives the real share. Each metric gets its own `sum( )`.

No `rate` here. Memory is a fuel gauge.

### Pod Restarts

```
sum(increase(kube_pod_container_status_restarts_total[24h]))
```

How many container restarts happened in the whole cluster in the last 24 hours.

`kube_pod_container_status_restarts_total` gave **74 rows**, one per container. Adding `increase(...[24h])` gave **196 rows**. More, not fewer, which surprised me. It also counts containers that ran sometime in the last 24 hours and are gone now. Most of them are 0.

Then I made two mistakes. First, I wanted to put `1 -` in front, because CPU had it. But `1 -` only flips a share. Restarts is a plain count. Second, I wrote this:

```
increase sum ((kube_pod_container_status_restarts_total [24h]))
```

Both functions sharing one set of parentheses, in the wrong order. Each function is its own envelope, and `sum` is the outside one: `sum(increase(...))`. That gave me one row: **6**.

```bash
git add docs/data-contract.md
git commit -m "Data contract: tested queries for CPU, memory and restarts"
git push
```

Commit: `5c407de`

### Grafana CPU chart

```
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))
```

In box 4 the query is followed by `(Graph, 24hr)`, so the backend knows to ask for a whole day of points and not just one number.

It is the same query as Cluster CPU, and that confused me. My last query had been the restarts one, so I started from that. But every row has its own query, and this row asks the same question as the CPU tile: how busy is the cluster? The tile shows the answer for right now. The chart shows it across the day. So it reuses the CPU query.

I also asked, before I ran anything, what this query actually captures. I should know that before I run it, every time.

How I tested it:

1. Pasted the query in the Query box and pressed Enter.
2. Clicked the **Graph** tab, next to Table. It opened on the last hour: about 0.094, with a spike to about 0.11 around 19:07.
3. Changed the range box at the top left of the graph from `1h` to `1d`.
4. Across the whole day the line stayed between about **0.05 and 0.105**. 5% to 10.5% busy. Plenty of room.

My next question was why the query says 5 minutes if the chart is 24 hours. There are two time windows, and they do two different jobs. The `[5m]` is inside the query. It decides how each point on the line is worked out, by averaging the 5 minutes before it. That smooths out tiny blips. The `1d` is the range box on the Graph tab. It is not part of the query. It just decides how much of the day I see.

The port-forward dropped in the middle of this one, and I had to start it again.

I also thought the `(Graph, 24hr)` note needed its own sixth box. It does not. It shares box 4 with the query, right after the last bracket.

### Postgres clusters up

```
sum(up{namespace=~"applications|scorecard|wallabag|brasil"})
```

How many of my Postgres databases Prometheus can reach right now. The page shows it as "4 of 4 up".

`up` is a number Prometheus makes about every target it tries to collect from. If it reached the target, `up` is 1. If it could not, 0. I think of it as a doorbell: did someone answer or not?

My databases live in four namespaces: applications, scorecard, wallabag, and brasil (corpus-db, from my other repo). `=~` means match any of these, and the `|` inside the quotes means "or". A plain `=` only allows one name.

That gave **4 rows**, all 1. `sum` around it gave **4**.

This only works because of my Phase 1 CNPG PodMonitors. Without them, the databases would not be targets, and there would be no `up` row for them.

```bash
git add docs/data-contract.md
git commit -m "Data contract: tested queries for Grafana CPU chart and Postgres clusters up"
git push
```

Commit: `0a0e452`

### The backslash that got me three times

A `|` in a markdown table is a wall between boxes. So a `|` inside a query has to be written `\|` in the table, or GitHub splits the query across boxes.

On the Service row I wrote the bars with no backslash. Then with forward slashes. Then with backslashes and no bars. It is both characters together: `\|`. It also slipped through on my Postgres row the first time I pushed it. I fixed that row later, in the Service commit.

If there is a `|` in the query, the `\|` gets its own step, right when I type it.

### Service 7-day availability

This one row turned into most of December 3. It has three detours inside it.

```
avg_over_time((monitor_status{monitor_type="http", monitor_name!~"Authentik|pgAdmin"} < 2)[7d:1m])
```

In the table: `Authentik\|pgAdmin`.

For each app on the page, this is the share of the last 7 days it was up, counting only checks that came back up or down.

#### Why Uptime Kuma

I had two options for uptime: Prometheus's own `up`, or Uptime Kuma. I picked Uptime Kuma. It is like a shopper who tries every store's front door every minute, the way a real visitor would. `up` is like a delivery driver who only visits the stores with a back door for metrics. Most of my apps do not have that back door.

#### Only 2 of my apps had a monitor

I typed `monitor_` in the Query box and got four names: `monitor_cert_days_remaining`, `monitor_status`, `monitor_uptime_ratio` and `monitor_response_time`.

`monitor_uptime_ratio` gave **21 rows**. Its `window` label only has `1d`, `30d` and `365d`. **No 7d.** Each monitor shows up once per window, so 21 rows is 7 monitors:

| Monitor | Type | Checks | 1d | 30d |
|---|---|---|---|---|
| craventhegreat | ping | 10.0.0.106 | 1 | 1 |
| dell-node | ping | 10.0.0.195 | 1 | 0.99988 |
| biggie-smalls | ping | 10.0.0.20 | 1 | 1 |
| k3s API | port | 10.0.0.106:6443 | 1 | 1 |
| Authentik | http | auth.projectpattie.com/-/health/ready/ | 0.99931 | 0.99909 |
| pgAdmin | http | pgadmin.projectpattie.com | 1 | 0.99960 |
| jellyfin | http | jellyfin.projectpattie.com | 0.99931 | 0.99936 |

Uptime Kuma checks about once a minute, so a day is about 1,440 checks. `0.99931` is one missed check out of 1,440. About one minute down.

Three laptops, the k3s API, Authentik, pgAdmin and Jellyfin. Only two of my apps.

Before adding anything, I wanted to look at Uptime Kuma myself. So I opened it next to my Homepage. Same 7 monitors. My Homepage lists 17 apps, and 14 of them had no monitor at all.

![Homepage with 17 apps](screenshots/02-data-contract/01-homepage-apps.png)
![Uptime Kuma with 7 monitors](screenshots/02-data-contract/02-uptime-kuma-seven-monitors.png)

The list of apps the page shows was not written down anywhere. It should have been. I pulled it from P2, and P2 had two lists of 13 that did not match. The app cards had This page and Wallabag. The Services list had ntfy and littlelink instead.

I decided the Services list should match the cards, and P2 was changed so it does. I also decided to monitor only the apps on the status page for now, not every app on Homepage. "This page" is status.projectpattie.com, and it cannot have a monitor until the deploy phase, because it does not exist yet.

#### Adding 11 monitors

I opened my pgAdmin monitor with Edit to see what the form wants. Only three fields need anything from me:

- **Monitor Type:** HTTP(s)
- **Friendly Name**
- **URL:** the address its Homepage card opens

Everything else comes already filled in: a check every 60 seconds, a certificate expiry notification, max 10 redirects, and accepted status codes 200-299, which means any normal "page loaded" answer counts as up.

Audiobookshelf got `https://abs.projectpattie.com/audiobookshelf/`, because the plain address redirects there anyway. Linkding got `https://links.projectpattie.com/` (I named it LINKDING). Then n8n, Homepage, Paperless, CommaFeed, Uptime Kuma, Vault and Wallabag. All green.

Two were not.

Mealie came back **404**. I had an extra character in the URL. A 404 means the server answered, but there is nothing at that exact address. So the app is fine and the path is wrong. I fixed it and it went green.

Grafana came back `self-signed certificate`. That turned into its own detour, below.

Uptime Kuma has 18 monitors now.

I also added a monitor for Uptime Kuma itself. That way every card comes from the same place and the same query. The catch is that it can only ever show itself as up. If Uptime Kuma goes down, its number just stops updating instead of dropping. Prometheus's `up` for the uptime-kuma namespace could be a backup check for that later.

#### Detour: Grafana only worked inside my house

Uptime Kuma said `[Grafana] [DOWN] self-signed certificate` at 17:31:29, and my browser said "Not Secure".

![Grafana down with a self-signed certificate](screenshots/02-data-contract/03-grafana-self-signed-certificate.png)

My first guess was Authentik. Wrong. If Authentik were in the way, I would land on a login page. A certificate error happens before any page loads at all. A certificate is the site's ID card, and self-signed means the site made its own ID instead of getting one from someone trusted.

I fixed it now and not later because Grafana has to be reachable from outside for Phase 7, when the public Grafana dashboard goes live. And the Services list needs Grafana's monitor to be green.

First, where does the name point?

```bash
dig +short grafana.projectpattie.com
dig +short mealie.projectpattie.com
```

`dig` asks DNS which address a name points to. `+short` gives just the answer.

```
10.0.0.106
172.67.193.2
104.21.90.10
```

Grafana pointed at `10.0.0.106`, the private address of craventhegreat. Mealie pointed at Cloudflare. So Grafana was skipping Cloudflare and going straight to the laptop, and whatever answered there was handing out its own certificate.

Was that coming from my home network or from Cloudflare?

```bash
dig +short grafana.projectpattie.com @1.1.1.1
```

`@1.1.1.1` asks Cloudflare's public DNS directly, instead of whatever my Mac normally asks. Same answer: `10.0.0.106`. So the record was in Cloudflare itself. Anyone outside my house was being sent to an address that only works inside it.

In the Cloudflare dashboard, under projectpattie.com, DNS, Records:

| Name | Type | Content | Proxy |
|---|---|---|---|
| grafana | A | 10.0.0.106 | DNS only (grey cloud) |
| mealie | Tunnel | homelab-kubecraft | Proxied (orange cloud) |
| lds | A | 10.0.0.106 | DNS only, an old local-only address for Linkding |

I did not set Grafana up as local-only on purpose. It was a leftover.

Did Traefik already know about Grafana?

```bash
kubectl get ingress,ingressroute -A | grep -i grafana
```

```
monitoring  ingress.networking.k8s.io/kube-prometheus-stack-grafana  traefik  grafana.projectpattie.com  10.0.0.106,10.0.0.195,10.0.0.20  80, 443  52d
```

It did. It is a plain Kubernetes Ingress the kube-prometheus-stack chart made, handled by Traefik, 52 days old. So Grafana only needed a tunnel route that sends it to Traefik, like n8n and my other apps.

Then I went looking for where to add the route, and the Cloudflare dashboard took a minute. Zero Trust is under "Protect & connect", but **Tunnels is under Networking**, its own item further down the sidebar. On the tunnel's overview page, the hostnames are links that open the live site. Clicking Mealie just opened Mealie. They are not edit buttons. The **Routes** tab had a grayed-out Add route button and a banner saying this tunnel is locally managed, and its routes come from a local config file. The dashboard can only show them.

![Locally managed tunnel banner](screenshots/02-data-contract/08-tunnel-locally-managed.png)

To find the file, I searched my repo for an address I knew was in it:

```bash
grep -rn "mealie.projectpattie.com" ~/Developer/homelab-kubecraft
```

`-r` searches every folder, `-n` shows line numbers. Four matches: two in `.git/logs`, which is just commit history, the Homepage card link, and `apps/base/cloudflared/configmap.yaml` line 17. That last one is the route list. This trick of searching for something you know is in the file works for finding almost anything.

```bash
cat ~/Developer/homelab-kubecraft/apps/base/cloudflared/configmap.yaml
tail -n 15 ~/Developer/homelab-kubecraft/apps/base/cloudflared/configmap.yaml
```

The bottom of the file did not fit on my screen, so `tail -n 15` printed just the last 15 lines.

Each route is two lines, a hostname and a service. There are two kinds of service line. Some go straight to the app, like `http://mealie.mealie.svc.cluster.local:9000`. Others go to Traefik, `http://traefik.kube-system.svc.cluster.local:80`, and Traefik reads the hostname and passes it on. The last entry is a catch-all, `- service: http_status:404`, and new routes go above it.

```yaml
    - hostname: grafana.projectpattie.com
      service: http://traefik.kube-system.svc.cluster.local:80
```

Here is what went wrong. The line I pasted only had the URL, with no `service: ` in front. By the time I noticed, Wallabag, Jellyfin and Grafana were all missing it. Without `service: `, cloudflared reads the URL as part of the hostname, so all three routes were broken. Now I make sure I have the whole exact line before I paste it. I fixed all three by hand and checked:

```bash
git -C ~/Developer/homelab-kubecraft diff apps/base/cloudflared/configmap.yaml
```

`-C` runs git as if I were inside that folder, so I do not have to `cd` first. The Jellyfin hostname line showed up as one red line and one green line. That is how git shows a line that changed, most likely a trailing space.

```bash
cd ~/Developer/homelab-kubecraft
git add apps/base/cloudflared/configmap.yaml
git commit -m "Route grafana through the tunnel"
git push
```

**The push was rejected** with `fetch first`. GitHub had commits my Mac did not have yet.

```bash
git pull --rebase
git push
```

`--rebase` sets my commit aside, brings GitHub's commits down, and puts mine back on top. One straight line, no extra merge commit. It said "Successfully rebased", and then the push worked.

Commit: `7b68e56`

Then the DNS record. A locally managed tunnel does not make DNS records for you. I deleted the grafana A record (only that one, I left `lds` alone) and added a new one:

- Type: **CNAME**, Name: **grafana**
- Target: the **Tunnel ID** from the Tunnel details box on the tunnel page, then `.cfargotunnel.com`, no space
- Proxy on (orange cloud), TTL Auto

A CNAME just says "this name is really that other name".

Then my browser gave a **404**. DNS was working, and it reached the tunnel, but cloudflared fell through to the catch-all. Flux had applied my new configmap. cloudflared had just not read it. It does not reload its config on its own.

```bash
kubectl -n cloudflared get configmap -o yaml | grep grafana
kubectl -n cloudflared rollout restart deployment cloudflared
kubectl -n cloudflared rollout status deployment cloudflared
```

The first line proves the cluster has my change. The restart starts new pods, and new pods read the new file. `rollout status` waits until they are up.

```bash
dig +short grafana.projectpattie.com @1.1.1.1
```

```
172.67.193.2
104.21.90.10
```

The same Cloudflare addresses as Mealie. My Mac's own `dig` still returned nothing. That is most likely an old cached "no record" answer from the minute between deleting the A record and adding the CNAME. My browser's "Not Secure" is probably that same cache.

Uptime Kuma: **Up, 200 - OK at 18:26:29**. Then one Down with an empty message at 18:27:29, then green from there.

![Grafana monitor 200 OK](screenshots/02-data-contract/13-grafana-monitor-200-ok.png)

#### The number that was bigger than 100%

Since there is no 7d ratio, I went to `monitor_status`, the result of each monitor's latest check. **18 rows**, all 1. Then I averaged it over 7 days myself:

```
avg_over_time(monitor_status[7d])
```

**19 rows**, and two of them looked wrong.

dell-node was **1.00036**. An up percentage cannot be more than 100%.

Grafana was **0.437**. That one made sense once I thought about it. Its monitor was only about two hours old, and most of its readings were from the certificate problem. `avg_over_time` only averages the readings that exist.

The 19th row was Mealie, showing up twice. Fixing its URL changed the `monitor_url` label, so Prometheus kept the old broken row and started a new one.

dell-node is what showed me `monitor_status` is not a plain 0 or 1. It is a code. I checked Uptime Kuma's API docs and the help text it exports with the metric:

| Value | Means |
|---|---|
| 0 | down |
| 1 | up |
| 2 | pending (not sure yet, checking again) |
| 3 | maintenance |

dell-node had one pending check, the orange bar I had noticed in Uptime Kuma. A 2 pulls the average above 1.

![dell-node above 1](screenshots/02-data-contract/14-monitor-status-7d-dell-over-1.png)

I decided pending and maintenance do not count either way. Pending is not an outage, but it is not a confirmed up either. Maintenance is planned. So the 7-day number averages only the 0s and the 1s.

#### Building it

`monitor_status < 2` keeps a reading only while it is under 2, so downs and ups stay, and pending and maintenance drop out. 18 rows. All were 1, so nothing dropped.

Then the 7 days. My first try had two closing brackets and no square brackets. One function is one closing bracket, and the 7 days goes in square brackets.

My second try put `[7d:1m]` right after `< 2`, with nothing grouping the filter. Prometheus attached the time window to the number 2 and gave me an error about a **scalar**, which is a single number. A time window needs rows of data. The filter needed its own parentheses:

```
avg_over_time((monitor_status < 2)[7d:1m])
```

19 rows. dell-node was now **0.9985**, under 1.

`[7d:1m]` means go back 7 days and work it out once a minute. The `:1m` step is needed because the window comes after a filter, not right after a plain metric name.

Then I needed to keep only the apps on the page. I typed `Authentik|pgAdmin` on its own, with no label name, no operator and no quotes, and Prometheus did not know what to check. That is when I learned that every condition inside the curly braces has three parts, always in this order:

1. the label name, like `monitor_type`
2. the operator: `=` exactly, `!=` not, `=~` matches any of these, `!~` does not match any of these
3. the value, in double quotes

Two conditions go in the same braces with a comma between them.

```
monitor_status{monitor_type="http", monitor_name!~"Authentik|pgAdmin"}
```

**12 rows.** Exactly the apps on the page. `http` keeps the web checks, and `!~` drops Authentik and pgAdmin, the two web checks that are not apps on the page.

The full query gave **13 rows**: the 12 apps, plus Mealie's old row at 0.

I went with this filtered query instead of all 18 monitors, because it asks for exactly what the Services list shows. The catch is that Authentik and pgAdmin are named in it. Any new `http` monitor that is not an app on the page has to be added to that list, or it counts.

Mealie's old row was going to drop out of the 7-day window around December 10. It ended up gone sooner, with the storage change.

```bash
git add docs/data-contract.md
git commit -m "Data contract: tested query for Service 7-day availability, fix table pipes"
git push
```

That commit also fixed the Postgres row's bars and the Grafana chart note.

Commit: `f6d7451`

### Detour: Prometheus had no memory

#### How I found out

The Uptime pill in the header is the Service query wrapped in `avg( )`. I wanted it to cover 90 days, not 7. So I checked how long Prometheus keeps its data:

```bash
kubectl -n monitoring get prometheus -o jsonpath='{.items[0].spec.retention}'
```

`10d`. A 90-day query would really only cover 10 days. Then I checked whether it had its own storage:

```bash
kubectl -n monitoring get pvc
```

`No resources found in monitoring namespace.`

**Prometheus had no persistent volume.** Its whole history lived in a folder that only lasts as long as the pod. Every time the pod restarted, from a node reboot, an upgrade, or Renovate bumping the chart, its history was wiped. Raising retention alone would have done nothing. Even my 7-day numbers only went back to the last restart.

A persistent volume is like an external drive the pod gets to keep.

```bash
grep -rn "prometheusSpec" ~/Developer/homelab-kubecraft --include=*.yaml
```

The setting lives in `infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml`, line 45.

#### What kind of storage I have

```bash
kubectl get storageclass
```

```
local-path (default)   rancher.io/local-path   Delete   WaitForFirstConsumer   false   139d
```

| Column | Value | What it means for me |
|---|---|---|
| Name | `local-path (default)` | the only storage option I have |
| Provisioner | `rancher.io/local-path` | the volume is a folder on one laptop's own disk |
| Reclaim policy | `Delete` | if the claim gets deleted, the data goes with it |
| Binding mode | `WaitForFirstConsumer` | the volume gets made on whichever laptop the pod lands on first, and Prometheus is tied to that laptop after that |
| Allow expansion | `false` | I have to pick the size up front. I cannot just grow it later |

So two decisions came first: which laptop, and how big.

#### How big

All three of these go in the **Query box**. The first time, I pasted one into my terminal and got `command not found`.

![Query run in the terminal](screenshots/02-data-contract/query-in-terminal-command-not-found.png)

```
node_filesystem_avail_bytes{mountpoint="/"}
```

Free space on each laptop's main disk. `/` is the top folder of the whole system. **3 rows:** craventhegreat about 388 GB, dell-node about 455 GB, biggie-smalls about 385 GB.

```
prometheus_tsdb_storage_blocks_bytes
```

How big Prometheus's saved history is right now. `prometheus_` means Prometheus reporting on itself, and `tsdb` is its database. **1 row: 5121260826.** About 5.1 GB.

![Blocks bytes](screenshots/02-data-contract/prometheus-tsdb-blocks-bytes.png)

```
(time() - prometheus_tsdb_lowest_timestamp_seconds) / 86400
```

How old the oldest data is, in days. `time()` is right now, in seconds. Now minus the oldest timestamp is how long ago that was. The parentheses make the subtraction happen before the divide, and a day has 86,400 seconds. **10.789628240742065 days.**

![Oldest data in days](screenshots/02-data-contract/prometheus-oldest-data-days.png)

So: 5.1 GB over 10.8 days is about 0.47 GB a day. Times 90 is about **43 GB**. The real number will be higher, because the blocks number leaves out the newest few hours, and the 11 new monitors add more data.

#### What I picked

- **biggie-smalls.** I asked whether it mattered that Dell holds the Brasil music files. It does. Dell has the most room today, but it is going to hold my Brasil music library and grow, and that is the same disk Prometheus would use. The control plane, craventhegreat, stays free for now.
- **80 GB**, about double the estimate. Room for the new monitors and Phase 7.
- **A 70 GB cap.** As far as I know, local-path does not enforce the 80 GB, so Prometheus's own cap is what keeps the disk from filling. When it gets close, the oldest data goes first.
- **90 days.**

I also wanted to know whether my Brasil apps could be their own cluster on Dell. They could, but a laptop can only be in one cluster at a time, so Dell would leave this one. The smaller option is pinning: one cluster, and Kubernetes is told which laptop each app runs on. That is exactly what I did for Prometheus. No decision on clusters.

This is where I stopped for the night. I wanted to start fresh the next morning.

#### Opening the file

The first time, I ran the path with nothing in front and got `Permission denied`.

![Path run as a command](screenshots/02-data-contract/release-yaml-path-run-as-command.png)

The command comes first:

```bash
nvim +45 ~/Developer/homelab-kubecraft/infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml
```

`+45` opens right at line 45, which is `prometheusSpec:`.

![prometheusSpec before](screenshots/02-data-contract/release-yaml-prometheusspec-before.png)

Before I typed anything, I needed to know what these lines go under and why. I did not know, and I said so. In YAML, indentation shows what belongs to what, and each level is two spaces further in. `prometheus:` is the Prometheus part of the chart. `prometheusSpec:` under it holds the settings for the Prometheus server itself. My two selector lines from Phase 1 were already in there. All four new settings are about the Prometheus server, so they go in that same group, lined up with those two lines.

After saving each line, I checked it:

```bash
git -C ~/Developer/homelab-kubecraft diff
```

Green `+` lines are new. **A red block at the end of a line is a leftover space.** `@@ -45,6 +45,7 @@` means that block went from 6 lines to 7.

#### 1. retention

```yaml
retention: 90d
```

On the line under `serviceMonitorSelectorNilUsesHelmValues: false`, lined up with it. I knew the name from the check command I ran earlier, which read `spec.retention`. `90d` is written the same way Prometheus showed me `10d`.

When I opened the file I was not on line 47. I was on line 51, the `- apiGroups` line under `kube-state-metrics:`, and in insert mode. Anything I typed there would have landed in the wrong section. `Esc`, then `:set number` to see line numbers, then `:47` to jump to the right line.

![Cursor on the wrong line](screenshots/02-data-contract/release-yaml-cursor-on-wrong-line.png)
![Retention diff](screenshots/02-data-contract/diff-retention.png)

#### 2. retentionSize

```yaml
retentionSize: 70GB
```

I wrote this one myself from three hints: capital S, lined up with `retention`, and the number then `GB` with no space. Right the first time. Whichever limit hits first wins, 90 days or 70 GB.

![retentionSize added](screenshots/02-data-contract/release-yaml-retentionsize-added.png)

#### 3. nodeSelector

```bash
kubectl get node biggie-smalls --show-labels
```

```
biggie-smalls   Ready    worker   103d   v1.36.3+k3s1   beta.kubernetes.io/arch=arm64,...,kubernetes.io/hostname=biggie-smalls,kubernetes.io/os=linux,node-role.kubernetes.io/worker=worker,node.kubernetes.io/instance-type=k3s,workload=compute
```

Labels are `name=value` tags, separated by commas. I used `kubernetes.io/hostname=biggie-smalls`, because it is the only one that names just this laptop. `arch=arm64` would also match any arm64 laptop I add later. `workload=compute` was added by hand, and might be on my other laptops too.

```yaml
nodeSelector:
  kubernetes.io/hostname: biggie-smalls
```

`nodeSelector` means only put Prometheus on a laptop with this label. It holds labels, so the label goes on its own line, two spaces further in. And in YAML, the `=` from the terminal becomes a colon and a space.

This one took me three tries.

First I wrote it all on one line: `nodeSelector: kubernetes.io/hostname:biggie-smalls`, with no space after the second colon. On one line, YAML reads that as plain text, not a label.

![nodeSelector on one line](screenshots/02-data-contract/diff-nodeselector-one-line.png)

After I split it, git showed a red block after `nodeSelector:` and the label was about 14 spaces in instead of 8. Two things stacked up. nvim indented the new line for me, and then my typed spaces went on top of that. And I read "press `i` and type 8 spaces" as typing an `i` and an `8`. What I needed was: press `i`, then press the space bar eight times.

The fix: `$` to jump to the end of the line, `x` to delete the space. `j` down a line, `0` to the very start, `d^` to delete all the spaces in front. Then `i` and the space bar eight times.

What finally made it easy was lining it up by a letter. The `k` in `kubernetes.io` sits right under the `d` in `nodeSelector`.

![nodeSelector indent and trailing space](screenshots/02-data-contract/diff-nodeselector-indent-and-trailing-space.png)
![nodeSelector fixed](screenshots/02-data-contract/diff-nodeselector-fixed.png)

#### 4. storageSpec

This is the drive itself, and it is the biggest piece. I asked to do it one line at a time so I would not get confused, and every line got placed by which letter it sits under.

```yaml
storageSpec:
  volumeClaimTemplate:
    spec:
      storageClassName: local-path
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 80Gi
```

- `storageSpec:` is Prometheus's storage settings. It lines up with `nodeSelector`.
- `volumeClaimTemplate:` is a request form Prometheus fills out to ask Kubernetes for a volume.
- `spec:` is what is written on the form.
- `storageClassName: local-path` is which kind of storage. The only one I have.
- `accessModes:` and `- ReadWriteOnce` means one laptop at a time. It is a list, so the item gets a dash.
- `resources:` and `requests:` is how much space I am asking for.
- `storage: 80Gi`. `Gi` is Kubernetes' unit, a little bigger than a GB. Still above my 70 GB cap.

I ended up with a leftover space after `storageSpec:`, and the dash under `accessModes` one space in instead of two. "Under the c" does not work, because `accessModes` has two c's. Now I pick a letter that only shows up once in the word. I cleaned both up myself. Final diff: `@@ -45,6 +45,19 @@`, 13 green lines.

![storageSpec trailing space](screenshots/02-data-contract/diff-storagespec-trailing-space.png)
![All four settings clean](screenshots/02-data-contract/diff-all-four-settings-clean.png)

The shape of these settings was checked against setup guides and other docs from a web search. Not against the official kube-prometheus-stack `values.yaml` page.

#### Pushing all four together

I pushed all four at once, on purpose. Flux applies whatever I push. Retention and the node pin without the storage would have moved Prometheus to biggie-smalls and restarted it for nothing.

I knew before pushing that moving to a new volume would most likely start Prometheus's history over. It did.

```bash
cd ~/Developer/homelab-kubecraft
git add infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml
git commit -m "Give Prometheus its own storage on biggie-smalls, keep 90 days"
git push
```

Commit: `d7fba59`

#### Did it work?

I checked the volume right after pushing. `No resources found`. Too soon. Flux had not gotten to it yet.

Then I checked the HelmRelease:

```bash
flux get helmreleases -n monitoring
```

```
kube-prometheus-stack   92.0.0   False   True   Helm upgrade succeeded for re...
```

This could not tell me anything. `92.0.0` is the chart's version, not my commit, so it looks exactly the same before and after my push. What did tell me:

```bash
kubectl -n monitoring get prometheus -o jsonpath='{.items[0].spec.retention}'
```

`90d`. Flux had applied it. Then the volume and the pod again:

```bash
kubectl -n monitoring get pvc
kubectl -n monitoring get pod -o wide | grep prometheus-kube
```

The claim: **Bound, 80Gi, RWO, local-path**, 2 minutes old. The pod: `prometheus-kube-prometheus-stack-prometheus-0`, **2/2 Running**, 0 restarts, on **biggie-smalls**. `-o wide` adds the NODE column, and 2/2 means both containers are up, Prometheus plus a helper that reloads its config.

The port-forward had died, because it was tied to the old pod. I started it again and ran the age query one more time:

```
(time() - prometheus_tsdb_lowest_timestamp_seconds) / 86400
```

**0.002 days.** About three minutes. The history started over on the new drive. My 90 days and my 7-day numbers count from December 5, about 10:10 am. Mealie's old broken row went with it.

### Uptime (90 days)

With storage done, the Uptime pill was the easy part. It is the Service query with two changes: the window goes to `90d`, and the whole thing gets wrapped in `avg( )` to turn 12 apps into one number.

```
avg(avg_over_time((monitor_status{monitor_type="http", monitor_name!~"Authentik|pgAdmin"} < 2)[90d:1m]))
```

The 90-day version without `avg` gave **12 rows**, all 1. Thirteen before, but Mealie's old row was gone now.

![12 app rows over 90 days](screenshots/02-data-contract/uptime-90d-twelve-app-rows.png)

I had trouble placing the `avg( )`. `avg(` goes at the very front, and one more `)` goes at the very end. The end has two closing parentheses: one closes `avg_over_time`, one closes `avg`.

**1 row: 1.** 100% since the new Prometheus started.

The pill is apps only, the same 12 monitors as Services, not all 18. Someone reading it next to "13 Live Apps" will read it as "the apps are up." The laptops and the k3s API have their own Nodes section. And if a laptop goes down, the apps on it fail their checks, so the pill still drops.

In the table it is written with `Authentik\|pgAdmin`, and `Yes` in box 5. My screenshot shows box 5 empty, because I took it before typing `Yes`. The pushed file has it.

![Uptime row](screenshots/02-data-contract/data-contract-uptime-row.png)

```bash
cd ~/Developer/status-dashboard
git add docs/data-contract.md
git commit -m "Data contract: tested query for Uptime, 90 days"
git push
```

Commit: `88d0447`

### Cloudflare Tunnel

This was the last Prometheus row, and I thought it would be a quick one. It was not. Prometheus was not collecting anything from cloudflared, so before I could write a single query, I had to give Prometheus a way in.

#### The door had no sign on it

I already knew cloudflared opens its metrics on port 2000. It says so right in its configmap: `metrics: 0.0.0.0:2000`. So why could Prometheus not read it? Because a PodMonitor does not look for a port number. It looks for a port name. And my cloudflared pod did not name any ports.

I checked that first:

```bash
kubectl -n cloudflared get deployment cloudflared -o yaml | grep -A5 ports
```

That prints cloudflared's live settings and keeps the word `ports` plus the 5 lines after it. Nothing came back. No error, just nothing. The pod had no `ports:` section at all.

```bash
ls ~/Developer/homelab-kubecraft/apps/base/cloudflared/
cat ~/Developer/homelab-kubecraft/apps/base/cloudflared/deployment.yaml
```

Five files: `configmap.yaml`, `deployment.yaml`, `kustomization.yaml`, `namespace.yaml`, `secret.yaml`. The deployment is where the pod's settings live. Its container had `name`, `image`, `args`, `livenessProbe` and `volumeMounts`. No `ports:`. And the liveness probe was already checking `/ready` on port 2000, by number. The door was open. It just did not have a sign on it.

I looked this up in the Kubernetes API reference, Pod v1, the **ContainerPort** section. `containerPort` is the only required field. `name`, if you give one, has to be unique in the pod, and it is what Services and PodMonitors point to. `protocol` defaults to TCP. Not listing a port does not stop it from working. Listing it gives it a name other things can use.

#### Naming the port

```bash
nvim +18 ~/Developer/homelab-kubecraft/apps/base/cloudflared/deployment.yaml
```

Line 18 is `image:`. Three lines go under it:

```yaml
        ports:
        - name: metrics
          containerPort: 2000
```

- `ports:` goes with its `p` under the `i` of `image`. It is a container setting, in the same group as `image` and `args`, and it holds a list.
- `- name: metrics` goes with its dash under the `p` of `ports`. This file puts list dashes in the same column as their heading, the same way `args:` has `- tunnel` right under it.
- `containerPort: 2000` goes with its `c` under the `n` of `name`. Same entry as the name, so no dash.

I did these as a group, not one at a time. Saving and diffing after every single line was taking too long. All three were clean the first time. The diffs went `@@ -16,6 +16,7 @@`, then `+16,8`, then `+16,9`.

![Ports block clean](screenshots/02-data-contract/cloudflared-diff-ports-block-clean.png)

```bash
cd ~/Developer/homelab-kubecraft
git add apps/base/cloudflared/deployment.yaml
git commit -m "Name cloudflared's metrics port"
git push
```

Commit: `18050e9`

#### I got ahead of Flux

I pushed, ran `rollout status` right away, saw "successfully rolled out" and thought I was done:

```bash
kubectl -n cloudflared rollout status deployment cloudflared
kubectl -n cloudflared get deployment cloudflared -o yaml | grep -A5 ports
```

The grep still came back empty. "Successfully rolled out" was talking about the old pods. Flux had not even pulled my commit yet. It is the same thing that happened with the Prometheus volume that morning.

This is how I check now:

```bash
git log -1 --oneline
flux get kustomizations
```

The first one prints my last commit's short ID. Mine was `18050e9`. The second shows every Flux Kustomization and the commit it last applied, in the REVISION column. `apps`, the one that holds cloudflared, showed `main@sha1:18050e9f`. They match, so Flux had it. The rows with `a987f3a6` are from homelab-brasil, a different repo with different commits, so those do not count.

![Commit match](screenshots/02-data-contract/flux-kustomizations-commit-match.png)

I ran both checks again, and this time the grep showed `- containerPort: 2000`, `name: metrics`, `protocol: TCP`. Kubernetes filled in `protocol: TCP` itself, because it is the default, and it lists the fields in alphabetical order. That is why `containerPort` shows up first.

![Port live](screenshots/02-data-contract/cloudflared-ports-live.png)

#### The PodMonitor

The PodMonitor is the note that tells Prometheus to go collect from cloudflared's `metrics` port. I started from my Traefik PodMonitor from Phase 1, so first I had to find it:

```bash
grep -rln "kind: PodMonitor" ~/Developer/homelab-kubecraft --include=*.yaml
```

`-l` shows only file names, and `--include=*.yaml` only searches YAML files. That found four: `infrastructure/monitoring/configs/base/traefik-monitor/podmonitor.yaml`, and three for my databases in `base/cnpg-monitor/`.

```bash
cat ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/base/traefik-monitor/podmonitor.yaml
ls ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/base/traefik-monitor/
ls ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/base/
kubectl -n cloudflared get pods --show-labels
```

The pods: 2 of them, `1/1 Running`, 12 minutes old, so they were the new ones with the named port. Labels: `app=cloudflared,pod-template-hash=65d6896fd8`. `pod-template-hash` changes every time the pods roll out, so it is no good for finding them.

![Pod labels](screenshots/02-data-contract/cloudflared-pod-labels.png)

My shopping list, sorting every line of the Traefik file:

| Traefik line | For cloudflared | Where I got it |
|---|---|---|
| `name: traefik` | `cloudflared` | me |
| `namespace: monitoring` | stays. The note lives with Prometheus | me |
| `- kube-system` | `- cloudflared`, where the pods run | me |
| `app.kubernetes.io/name: traefik` | the whole line becomes `app: cloudflared` | the pod labels |
| `- port: metrics` | stays. That is the name I just gave port 2000 | me |

I checked `base/` with `ls` first. If a `cloudflared-monitor` folder had already existed, `cp -r` would have put the Traefik folder inside it instead of making a copy next to it.

```bash
cp -r ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/base/traefik-monitor ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/base/cloudflared-monitor
nvim ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/base/cloudflared-monitor/podmonitor.yaml
```

`cp -r` copies a folder and everything in it. The copied `kustomization.yaml` lists `podmonitor.yaml`, which is the only file in there, so it did not need any change.

**The label line is where I really got stuck.** The pods are labeled `app=cloudflared`. So I changed the value and left the name: `app.kubernetes.io/name: cloudflared`. Wrong. Then I swapped one word: `app.cloudflared.io/name: cloudflared`. Also wrong. A label has a name and a value, and both have to match the pod. The table said "the whole line becomes `app: cloudflared`", and I read "change only the words" as swapping a word.

The fix was deleting everything between `app` and the colon. In nvim, on that line: `Esc`, then `^` jumps to the first letter, `3l` moves three to the right onto the dot, and `dt:` deletes up to the colon. I am writing that down because I will need it again.

![Wrong label](screenshots/02-data-contract/cloudflared-podmonitor-wrong-label.png)
![Swapped word](screenshots/02-data-contract/cloudflared-podmonitor-label-swapped-word.png)
![Label fixed](screenshots/02-data-contract/cloudflared-podmonitor-fixed.png)

`infrastructure/monitoring/configs/base/cloudflared-monitor/podmonitor.yaml`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: cloudflared
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames:
      - cloudflared
  selector:
    matchLabels:
      app: cloudflared
  podMetricsEndpoints:
    - port: metrics
```

#### Telling Flux about it

`base/` has no packing list of its own, so something else tells Flux which monitor folders to apply. I searched for where the Traefik folder is listed:

```bash
grep -rn "traefik-monitor" ~/Developer/homelab-kubecraft --include=*.yaml
```

Two layers, both under `infrastructure/monitoring/configs/staging/`:

1. `staging/kustomization.yaml` is the main packing list. It names the staging folders: `traefik-monitor`, `cnpg-monitor`, `uptime-kuma-monitor`.
2. Each staging folder has its own `kustomization.yaml` with `namespace: monitoring` and one line pointing back to base: `- ../../base/traefik-monitor/`. `../../` means up two folders, which lands in `configs/`, then down into `base/`.

![Staging packing lists](screenshots/02-data-contract/staging-kustomizations.png)

So cloudflared needed the same two pieces:

```bash
cp -r ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/staging/traefik-monitor ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/staging/cloudflared-monitor
nvim +5 ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/staging/cloudflared-monitor/kustomization.yaml
```

Line 5 becomes `  - ../../base/cloudflared-monitor/`.

```bash
nvim +6 ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/staging/kustomization.yaml
```

Line 6 is `- uptime-kuma-monitor`. `o` opens a new line under it, already in insert mode. I typed `  - cloudflared-monitor` with the dash right under the dash above.

Two things went wrong here.

The path I used for the main list had `infrastructure/monitoring` in it twice. That file does not exist, so nvim just opened a blank new file. Nothing was saved, so nothing broke. `Esc`, `:q!` (quit and throw it away), then the right path. Now if nvim opens a blank file when I expected something in it, I know the path is wrong. I check every path before I use it.

![Blank file from the wrong path](screenshots/02-data-contract/nvim-wrong-path-blank-file.png)

And the staging copy ended up with two resource lines, the Traefik one and the cloudflared one under it. I added the new line instead of changing the old one. Traefik's own staging folder already includes Traefik, so Flux would have gotten it twice. `nvim +5` on that file, `dd` to delete the Traefik line.

![Two resource lines](screenshots/02-data-contract/staging-list-two-resources.png)
![One resource line](screenshots/02-data-contract/staging-list-fixed.png)

Checking before the commit:

```bash
cat ~/Developer/homelab-kubecraft/infrastructure/monitoring/configs/staging/cloudflared-monitor/kustomization.yaml
git -C ~/Developer/homelab-kubecraft diff
git -C ~/Developer/homelab-kubecraft status
```

`git diff` showed one green line in the main list, `@@ -4,3 +4,4 @@`. `git status` showed one changed file and two untracked folders. `git diff` does not show brand-new files at all, so I use `cat` for those.

```bash
cd ~/Developer/homelab-kubecraft
git add infrastructure/monitoring/configs/base/cloudflared-monitor infrastructure/monitoring/configs/staging/cloudflared-monitor infrastructure/monitoring/configs/staging/kustomization.yaml
git commit -m "Add a PodMonitor so Prometheus collects cloudflared's metrics"
git push
```

Commit: `875f65e`

`flux get kustomizations` showed `monitoring-configs` still at `18050e9f`, the port commit, and `kubectl -n monitoring get podmonitor` had no cloudflared. Flux checks GitHub on a timer. I did not want to wait:

```bash
flux reconcile kustomization monitoring-configs --with-source
kubectl -n monitoring get podmonitor
```

`flux reconcile` means do it now. `--with-source` pulls the newest commit from GitHub first. Then **cloudflared, 27s** showed up in the list. The `corpus-db` in that list is the Brasil database's monitor, from homelab-brasil.

![PodMonitor live](screenshots/02-data-contract/podmonitor-cloudflared-live.png)

#### Finding the tunnel metric

First, is Prometheus reaching the pods?

```
up{namespace="cloudflared"}
```

**2 rows, both 1.** Labels: `job="monitoring/cloudflared"`, `endpoint="metrics"`, instances `10.42.0.251:2000` and `10.42.2.92:2000`.

![up for both pods](screenshots/02-data-contract/up-cloudflared-two-pods.png)

Typing `cloudflared_` in the Query box listed nothing. Most likely the name list had not caught up yet. So I asked Prometheus for every metric name instead, and that took four tries:

| Query | Rows | What happened |
|---|---|---|
| `count by (__name__)({namespace="cloudflared"})` | many `kube_` rows | too wide. kube-state-metrics labels its rows about cloudflared's deployment and configmaps with the same namespace |
| `count by (__name__)({namespace="cloudflared", __name__!~"kube_.*"})` | 139 | still too wide. These were `container_` rows from the kubelet |
| `count by (__name__)({job="JOB"})` | 0 | `JOB` was a placeholder for the real value. I ran it as written |
| `count by (__name__)({job="monitoring/cloudflared"})` | **88** | only cloudflared's own metrics, all starting with `cloudflared_` |

`__name__` is the hidden label that holds a metric's name, so `count by (__name__)` gives one row per name. `job="monitoring/cloudflared"` is the PodMonitor's namespace and name. Only rows collected through my PodMonitor carry it.

**Filtering by `job` is how to see only what one monitor collects.** Filtering by namespace also catches everything other tools say about that namespace.

![88 cloudflared metric names](screenshots/02-data-contract/cloudflared-metric-names.png)

My first pick was `cloudflared_tunnel_server_locations`. That one is about which Cloudflare data centers the tunnel connects to, not how many connections it has. The right one has "connections" in its name: `cloudflared_tunnel_ha_connections`.

Cloudflare's docs, on the Tunnel metrics page under Available metrics, call it the number of active HA connections, type GAUGE. So it is a fuel gauge, and needs no `rate`. HA means high availability. cloudflared keeps several connections open, so if one drops, the others keep the tunnel up. Cloudflare's tunnel docs also say each replica, meaning each cloudflared pod, opens four connections.

```
cloudflared_tunnel_ha_connections
```

**2 rows, 4 each.** One per pod.

![4 connections per pod](screenshots/02-data-contract/ha-connections-per-pod.png)

#### 8/8, not 4/4

P2's tile said "4/4". But I run 2 pods, so the cluster has 8 connections. There were three ways to turn two rows into one number:

| Option | Query | Tile | What it tells a visitor |
|---|---|---|---|
| Add them up | `sum( )` | 8, "8/8 Connected" | every connection across both pods |
| Weakest pod | `min( )` | 4, "4/4 Connected" | the pod with the fewest still has all 4 |
| Pods with all 4 | a filter and a count | 2, "2/2" | how many pods are fully connected |

I picked sum. If a whole pod dies, its row disappears completely. `min` would still say 4/4, because the pod that is left is fine. The sum drops to 4/8, and that is the truth.

```
sum(cloudflared_tunnel_ha_connections)
```

**1 row: 8.** No bars in this query, so no `\|` in the table. P2's tile text changes from 4/4 to 8/8 in Phase 4.

```bash
cd ~/Developer/status-dashboard
git add docs/data-contract.md
git commit -m "Data contract: tested query for Cloudflare Tunnel"
git push
```

Commit: `ab7bf40`

That was the last Prometheus row.

## The finished data contract

| Name on the page | Source | Query or API call | Tested? |
|---|---|---|---|
| Nodes Ready | Kubernetes API | Phase 3 | |
| Pods Running | Kubernetes API | Phase 3 | |
| Cluster CPU | Prometheus | `1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))` | Yes |
| Cluster Memory | Prometheus | `1 - sum(node_memory_MemAvailable_bytes) / sum(node_memory_MemTotal_bytes)` | Yes |
| Pod Restarts | Prometheus | `sum(increase(kube_pod_container_status_restarts_total[24h]))` | Yes |
| Live Apps | By hand | count of apps in `apps.yaml` | |
| Cloudflare Tunnel | Prometheus | `sum(cloudflared_tunnel_ha_connections)` | Yes |
| Updated | The app | | |
| Inbound Ports | By hand | "Zero open ports" | |
| Uptime | Prometheus | `avg(avg_over_time((monitor_status{monitor_type="http", monitor_name!~"Authentik\|pgAdmin"} < 2)[90d:1m]))` | Yes |
| Security checklist | By hand | | |
| App pod count | Kubernetes API | Phase 3 | |
| App health | Kubernetes API | Phase 3 | |
| Grafana CPU chart | Prometheus | the Cluster CPU query, `(Graph, 24hr)` | Yes |
| Node status | Kubernetes API | Phase 3 | |
| Service 7-day availability | Prometheus | `avg_over_time((monitor_status{monitor_type="http", monitor_name!~"Authentik\|pgAdmin"} < 2)[7d:1m])` | Yes |
| Job status | Kubernetes API | Phase 3 | |
| Job last run | Kubernetes API | Phase 3 | |
| Postgres clusters up | Prometheus | `sum(up{namespace=~"applications\|scorecard\|wallabag\|brasil"})` | Yes |
| Brasil app health | Kubernetes API | Phase 3 | |
| Brasil app pod count | Kubernetes API | Phase 3 | |

All 8 Prometheus rows are tested. The Kubernetes API rows get their calls in Phase 3, through a read-only ServiceAccount.

## Decisions I made, and why

| Decision | Why |
|---|---|
| Write the contract before any code | the backend gets built straight from it, and every query is proven first |
| Names only in box 1 | the mockup's numbers are made up |
| Header pills reuse the tile rows | same number, one row |
| A stretch of time is Prometheus, right now is the API | the API has no history |
| Postgres from Prometheus, not the API | the Phase 1 PodMonitors already collect it, and the ServiceAccount stays smaller |
| Uptime Kuma for uptime, not `up` | it checks apps from outside like a visitor. Most of my apps have no metrics port |
| Monitor only the apps on the page, for now | that is what the page shows |
| Services list matches the app cards | the two lists on P2 did not match |
| Leave out pending and maintenance (`< 2`) | neither one is a confirmed up or down |
| Filtered query, 12 apps, not all 18 monitors | it asks for exactly what the page shows |
| Uptime pill is apps only | next to "13 Live Apps", it means the apps are up |
| Grafana through the tunnel | it has to work from outside, for Phase 7 |
| Prometheus storage on biggie-smalls, 80 GB, 70 GB cap, 90 days | Dell will grow with Brasil, and the cap keeps the disk from filling |
| Push all four Prometheus settings together | Flux applies whatever I push, and half the settings would restart Prometheus for nothing |
| Name cloudflared's port `metrics` | a PodMonitor finds its door by name |
| Tunnel tile shows the sum, 8/8 | if a whole pod dies, the sum drops. `min` would not |

## Time savers and troubleshooting

The little things I want to remember next time.

- **Count rows after every piece of a query.** If the number jumps or drops in a way I did not expect, I know which piece did it.
- **An "up share" above 1 means the metric is not a plain 0 or 1.** That is how I found out `monitor_status` is a code.
- **Two rows for one thing usually means a label changed.** Fixing Mealie's URL changed its `monitor_url` label, so Prometheus kept the old row and started a new one.
- **Filter by `job` to see only what one monitor collects.** Filtering by `namespace` also catches kube-state-metrics and the kubelet.
- **`count by (__name__)({job="..."})` lists every metric a target sends**, for when typing the start of a name shows nothing.
- **To know if Flux has my push, compare `git log -1 --oneline` with `flux get kustomizations`.** `flux get helmreleases` shows the chart version, not my commit, so it cannot tell me.
- **Do not wait for Flux's timer.** `flux reconcile kustomization <name> --with-source` pulls and applies now.
- **"Successfully rolled out" right after a push is probably the old pods.**
- **cloudflared does not reload its configmap on its own.** After a route change: `kubectl -n cloudflared rollout restart deployment cloudflared`.
- **A locally managed tunnel does not make DNS records.** A new hostname also needs a CNAME to `<tunnel ID>.cfargotunnel.com`, proxied.
- **`dig +short <name> @1.1.1.1` skips my Mac's DNS cache.** If my Mac says nothing and 1.1.1.1 gives an answer, it is the cache.
- **A certificate error happens before any page loads.** An auth problem lands on a login page. That is how to tell them apart.
- **Search the repo for something I know is in the file**, like a hostname, to find which file it is.
- **The port-forward dies when the Prometheus pod is replaced.** Run it again.
- **`bind: address already in use` on 9090 means an old port-forward is still running.** Try the page first. `lsof -i :9090` shows what has it.
- **In `git diff`, a red block at the end of a line is a leftover space.**
- **`git diff` does not show brand-new files.** Use `cat` or `git status`.
- **`ls` before `cp -r`.** If the target folder already exists, `cp -r` puts the copy inside it.
- **A blank file in nvim when I expected something means the path is wrong.** `:q!` and check the path.
- **Line up YAML by a letter that only shows up once in the word above.** "Under the c" in `accessModes` did not work.
- **`nvim +N <file>` opens right at line N.** No scrolling.
- **Push related changes together when Flux would act on half of them.**
- **Check the whole line before pasting a route.** A missing `service: ` broke three routes.

## Health check

```bash
kubectl -n monitoring get pvc
kubectl -n monitoring get pod -o wide | grep prometheus-kube
kubectl -n monitoring get prometheus -o jsonpath='{.items[0].spec.retention}'; echo
kubectl -n monitoring get podmonitor
kubectl -n monitoring port-forward svc/prometheus-operated 9090
```

- The PVC should be Bound, 80Gi.
- The Prometheus pod should be 2/2 Running on biggie-smalls.
- Retention should say `90d`.
- The PodMonitor list should include `cloudflared`.

Then in the Query box, every Prometheus row from the table should give one row (12 for Services), and:

```
up{namespace="cloudflared"}
(time() - prometheus_tsdb_lowest_timestamp_seconds) / 86400
```

- `up` should be 2 rows, both 1.
- The age should keep growing. If it ever drops back near 0, Prometheus lost its history and the volume is not working.

## Commits

| Repo | Commit | What |
|---|---|---|
| status-dashboard | `ba20fc9` | every live value on P2 (Step 2.1) |
| status-dashboard | `221345f` | a source for every row (Step 2.2) |
| status-dashboard | `5c407de` | CPU, memory and restarts |
| status-dashboard | `0a0e452` | Grafana CPU chart and Postgres clusters up |
| homelab-kubecraft | `7b68e56` | Grafana through the tunnel |
| status-dashboard | `f6d7451` | Service 7-day availability, fix table pipes |
| homelab-kubecraft | `d7fba59` | Prometheus storage on biggie-smalls, keep 90 days |
| status-dashboard | `88d0447` | Uptime, 90 days |
| homelab-kubecraft | `18050e9` | name cloudflared's metrics port |
| homelab-kubecraft | `875f65e` | cloudflared PodMonitor |
| status-dashboard | `ab7bf40` | Cloudflare Tunnel |

## Command cheat sheet

| Where | Command | What it does |
|---|---|---|
| Terminal | `kubectl -n monitoring port-forward svc/prometheus-operated 9090` | opens Prometheus at localhost:9090 |
| Terminal | `lsof -i :9090` | what is using port 9090 |
| Terminal | `nvim +N <file>` | open a file at line N |
| Terminal | `cat <file>` / `tail -n 15 <file>` | print a file / its last 15 lines |
| Terminal | `git -C <repo> diff` / `status` | what changed / what is new or untracked |
| Terminal | `git log -1 --oneline` | my last commit, short |
| Terminal | `git pull --rebase` | bring GitHub's commits down and put mine on top |
| Terminal | `dig +short <name>` / `dig +short <name> @1.1.1.1` | where a name points / same, from Cloudflare's DNS |
| Terminal | `kubectl get ingress,ingressroute -A \| grep -i <word>` | every Ingress and IngressRoute, filtered |
| Terminal | `grep -rn "<text>" <repo>` | search inside files, with line numbers |
| Terminal | `grep -rln "<text>" <repo> --include=*.yaml` | which YAML files contain it |
| Terminal | `kubectl -n cloudflared rollout restart deployment cloudflared` | new pods, which read the new configmap |
| Terminal | `kubectl -n cloudflared rollout status deployment cloudflared` | wait until the pods are up |
| Terminal | `kubectl -n cloudflared get deployment cloudflared -o yaml \| grep -A5 ports` | the live ports section |
| Terminal | `kubectl -n <ns> get pods --show-labels` | pods and their labels |
| Terminal | `kubectl get node <name> --show-labels` | a node's labels |
| Terminal | `kubectl get storageclass` | the cluster's storage options |
| Terminal | `kubectl -n monitoring get pvc` | volume claims |
| Terminal | `kubectl -n monitoring get prometheus -o jsonpath='{.items[0].spec.retention}'` | Prometheus's live retention |
| Terminal | `kubectl -n monitoring get pod -o wide \| grep prometheus-kube` | the Prometheus pod and its node |
| Terminal | `kubectl -n monitoring get podmonitor` | PodMonitors in the cluster |
| Terminal | `flux get kustomizations` | the commit each Kustomization applied |
| Terminal | `flux get helmreleases -n monitoring` | Helm charts and whether the upgrade finished |
| Terminal | `flux reconcile kustomization <name> --with-source` | pull and apply now |
| Terminal | `cp -r <from> <to>` | copy a folder |
| Query box | `node_filesystem_avail_bytes{mountpoint="/"}` | free disk per laptop |
| Query box | `prometheus_tsdb_storage_blocks_bytes` | size of Prometheus's history |
| Query box | `(time() - prometheus_tsdb_lowest_timestamp_seconds) / 86400` | age of the oldest data, in days |
| Query box | `monitor_uptime_ratio` | Uptime Kuma's own ratios (1d, 30d, 365d) |
| Query box | `monitor_status` | each monitor's latest check (0, 1, 2, 3) |
| Query box | `up{namespace="<ns>"}` | can Prometheus reach it |
| Query box | `count by (__name__)({job="<job>"})` | every metric name a target sends |

nvim: `:set number` (line numbers), `:47` (go to line 47), `/text` (find), `o` / `O` (new line below / above), `A` (end of line, insert), `cc` (clear the line), `dd` (delete the line), `$` (end of line), `0` (start of line), `^` (first letter), `x` (delete one character), `d^` (delete the spaces in front), `3l` (three to the right), `dt:` (delete up to the colon), `:wq` (save and quit), `:q!` (quit without saving).

## How I explain this out loud

**What is a data contract?**
"Before I wrote any backend code, I listed every live number on my status page, picked where each one comes from, and tested the exact query for every Prometheus one by hand. The backend gets built straight from that table. If a query works in the contract, it works in the code."

**How did you decide between Prometheus and the Kubernetes API?**
"If a number covers a stretch of time, like restarts in the last 24 hours, it comes from Prometheus, because the API has no history. If it is true right now, like how many nodes are ready, it comes from the API. Postgres was the one exception. The API could tell me, but my PodMonitors already collect it, so using Prometheus keeps the ServiceAccount smaller."

**Why Uptime Kuma for uptime instead of `up`?**
"`up` only exists for targets with a metrics endpoint, and most of my apps do not have one. Uptime Kuma checks every app from the outside every minute, like a visitor would. It did not have a 7-day ratio, so I averaged `monitor_status` over 7 days myself. I found out that it is a status code, not a 0 or 1, because a pending check pushed one of my nodes above 100%. So I filter with `< 2` to keep only up and down."

**Tell me about something that broke.**
"I wanted a 90-day uptime number and found out Prometheus had no persistent volume. Its history was wiped every time the pod restarted, and nothing told me. I sized it with three PromQL queries: free disk per node, current data size, and how many days that covered. That came out to about 43 GB for 90 days. I gave it an 80 GB local-path volume pinned to one node, with a 70 GB retention cap, because local-path does not enforce the size."

**How do you know Flux applied your change?**
"I compare `git log -1` with the revision in `flux get kustomizations`. A rollout status right after a push usually just reports the old pods. And `flux get helmreleases` shows the chart version, not my commit, so it cannot tell me."

**How did you get cloudflared into Prometheus?**
"Its metrics port was open but had no name, and a PodMonitor points at ports by name. I named it in the deployment, copied my Traefik PodMonitor, and changed the name, namespace and label. Then I filtered by the PodMonitor's job label to list only cloudflared's own metrics, and found the connections gauge."

## Things to know about this setup

- Prometheus is pinned to biggie-smalls. If biggie-smalls is down, Prometheus cannot start anywhere else, because its volume lives on that laptop's disk.
- If the PVC ever gets deleted, the data goes with it (`Delete`).
- I have not checked whether local-path ignores the 80Gi size. The 70 GB `retentionSize` is the real limit.
- I have not checked the four settings against the official kube-prometheus-stack `values.yaml` page.
- The 90-day Uptime and the 7-day numbers count from December 5, 2026, about 10:10 am. Until 90 days pass, the pill covers less than that.
- Any new `http` monitor in Uptime Kuma that is not an app on the page has to be added to `monitor_name!~"Authentik|pgAdmin"`, or it counts.
- Uptime Kuma can only ever show itself as up.
- P2 still says "4/4" on the tunnel tile and "Health from Prometheus" on Live Applications. Both change in Phase 4.

## Screenshots

All in `docs/runbooks/screenshots/02-data-contract/`.

| File | Shows |
|---|---|
| `data-contract-diagram.png` | the whole data contract in one picture |
| `kubernetes-or-prometheus.png` | the five questions for picking a source |
| `01-homepage-apps.png` | Homepage with 17 apps |
| `02-uptime-kuma-seven-monitors.png` | Uptime Kuma before, 7 monitors |
| `03-grafana-self-signed-certificate.png` | Grafana down, self-signed certificate |
| `04-cloudflare-sidebar-networking.png` | Networking in the Cloudflare sidebar |
| `05-tunnel-routes-overview.png` | the routes map on the tunnel overview |
| `06-tunnels-list.png` | the Tunnels list |
| `07-tunnel-overview-page.png` | the homelab-kubecraft tunnel page |
| `08-tunnel-locally-managed.png` | the "locally managed" banner |
| `09-cloudflared-configmap-routes.png` | the route list in the configmap |
| `10-configmap-missing-service.png` | the Grafana entry missing `service: ` |
| `11-git-push-rejected.png` | push rejected with `fetch first` |
| `12-cloudflared-rollout-restart.png` | the cloudflared restart |
| `13-grafana-monitor-200-ok.png` | Grafana monitor 200 OK |
| `14-monitor-status-7d-dell-over-1.png` | dell-node above 1 |
| `query-in-terminal-command-not-found.png` | a query run in bash |
| `prometheus-tsdb-blocks-bytes.png` | 5121260826 |
| `prometheus-oldest-data-days.png` | 10.79 days |
| `release-yaml-path-run-as-command.png` | `Permission denied` |
| `release-yaml-prometheusspec-before.png` | `prometheusSpec:` before |
| `release-yaml-cursor-on-wrong-line.png` | insert mode on line 51 |
| `release-yaml-retention-added.png` | `retention: 90d` |
| `diff-retention.png` | one added line |
| `release-yaml-retentionsize-added.png` | `retentionSize: 70GB` |
| `diff-nodeselector-one-line.png` | label on the same line |
| `diff-nodeselector-indent-and-trailing-space.png` | red block and deep indent |
| `diff-nodeselector-fixed.png` | clean node pin |
| `diff-storagespec-trailing-space.png` | red block after `storageSpec:` |
| `diff-all-four-settings-clean.png` | final clean diff |
| `uptime-90d-twelve-app-rows.png` | 12 app rows |
| `data-contract-uptime-row.png` | the Uptime row |
| `cloudflared-diff-ports-line.png` | `ports:` under `image:` |
| `cloudflared-diff-port-name.png` | `- name: metrics` |
| `cloudflared-diff-ports-block-clean.png` | all three port lines |
| `flux-kustomizations-commit-match.png` | `git log` and Flux both at `18050e9` |
| `cloudflared-ports-live.png` | port 2000 named `metrics`, live |
| `podmonitor-files-found.png` | grep finds four PodMonitors |
| `traefik-podmonitor-and-folders.png` | Traefik PodMonitor and folders |
| `traefik-podmonitor.png` | Traefik PodMonitor alone |
| `cloudflared-pod-labels.png` | pods with `app=cloudflared` |
| `base-folder-before-copy.png` | `base/` with three monitors |
| `cloudflared-monitor-copy.png` | the `cp -r` |
| `cloudflared-podmonitor-wrong-label.png` | `app.kubernetes.io/name: cloudflared` |
| `cloudflared-podmonitor-label-swapped-word.png` | `app.cloudflared.io/name` |
| `cloudflared-podmonitor-fixed.png` | `app: cloudflared` |
| `traefik-monitor-staging-grep.png` | where `traefik-monitor` is listed |
| `staging-kustomizations.png` | main list and Traefik's staging list |
| `nvim-wrong-path-blank-file.png` | blank file from the doubled path |
| `staging-list-two-resources.png` | staging copy with both lines |
| `staging-list-fixed.png` | one resource line |
| `podmonitor-not-applied-yet.png` | Flux still at `18050e9f` |
| `podmonitor-cloudflared-live.png` | cloudflared PodMonitor, 27s |
| `namespace-filter-kube-rows.png` | `kube_` rows from the namespace filter |
| `namespace-filter-container-rows.png` | 139 `container_` rows |
| `up-cloudflared-two-pods.png` | `up` = 1 for both pods |
| `job-placeholder-empty.png` | `job="JOB"`, no data |
| `cloudflared-metric-names.png` | 88 metric names |
| `ha-connections-per-pod.png` | 2 rows, 4 each |

## Links

- Kubernetes API reference, Pod v1, ContainerPort: https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/
- Cloudflare Tunnel metrics, Available metrics: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/monitor-tunnels/metrics/
- Uptime Kuma API keys and metrics: https://github.com/louislam/uptime-kuma/wiki/Internal-API
- kube-prometheus-stack on ArtifactHub: https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack
- Phase 1 runbook: `docs/runbooks/status-dashboard-monitoring.md`
