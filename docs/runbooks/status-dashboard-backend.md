# Status Dashboard Phase 3: Backend (FastAPI) Runbook

Phase 3 of the Homelab Status Dashboard. Built Dec 5 to Dec 12, 2026. Revision 5.

This was my first FastAPI app and my first real Python project. This runbook is what I actually did, in order. The commands are the real ones, the output is what I really got, and every mistake is in here too. It is not a general FastAPI guide.

## What this phase builds

A small FastAPI app in the `status-dashboard` repo. It has one endpoint that matters, `/status`. That endpoint returns every one of the 21 rows from the Phase 2 data contract as JSON. The page in Phase 4 will fetch that JSON and fill in the cards.

At the end of this phase:

- `/status` returns all 21 rows.
- If Prometheus or the cluster does not answer, only those rows come back empty. The rest still go out.
- The answer is kept for 30 seconds, so many visitors do not mean many rounds of questions to Prometheus.
- Everything runs on my Mac against the real cluster. Nothing is deployed yet.

Two things are left for the deploy phase on purpose: the read-only ServiceAccount, and the "This page" card.

## The words I use in this runbook

FastAPI did not click for me until I pictured a restaurant. I kept the picture the whole phase, and two of the names ended up in my code (`guest_list`, `heat_lamp`).

| Word | What it is in the code |
|---|---|
| Counter | The FastAPI app (`app = FastAPI()`) |
| Customer | A request, like `curl localhost:8000/status` |
| Menu item | An endpoint, a function with `@app.get(...)` above it |
| Cook | An `async def` function with no `@app.get` above it. Only the tray calls it |
| Tray | The `/status` function. It returns everything in one package |
| Plate | One line on the tray: a label on the left, a value on the right |
| Supplier | Where a cook gets its data: Prometheus, the Kubernetes API, or `apps.yaml` |
| Guest list | `apps.yaml` loaded into Python. Only apps on the list get a card |
| Heat lamp | The cache. The last finished tray, kept for 30 seconds |

## Decisions made before any code

| Decision | Choice | Why |
|---|---|---|
| Who fills in the page | The browser pulls JSON from the backend | The design refreshes on its own, so cards update in place with no page reload. Cost: I write JavaScript in Phase 4, and a broken script means empty cards |
| Package tool | uv | Fast, and it writes `uv.lock`, so the container build later gets the exact same versions |
| Python | 3.15.2 through mise, pinned in the repo's `mise.toml` (asks for `3.15`) | Both machines get the same Python |
| Shape of the API | One `/status` endpoint for the whole page, not one endpoint per card | One snapshot per refresh. One order instead of about 20. A failed row can be marked empty and the tray still goes out |
| Formatting | The backend sends raw numbers. The page formats them | The queries stay the ones I tested in Phase 2 |
| Kubernetes library | kr8s | Its calls read like kubectl. It finds `~/.kube/config` on the Mac now and the ServiceAccount inside the cluster later, with no code change |

## Before you start

Three terminal tabs on the Mac:

| Tab | What runs there |
|---|---|
| 1 | The server: `uv run fastapi dev main.py` |
| 2 | curl, git and nvim |
| 3 | The Prometheus port-forward: `kubectl -n monitoring port-forward svc/prometheus-operated 9090` |

On my Mac, a new tab does not load mise on its own. Each new tab needs this first:

```bash
source ~/.bash_profile
```

Without it, `uv` gives `command not found`.

---

## Step 3.1: Skeleton

The goal is one test endpoint. It proves Python, uv and FastAPI work before any data goes in.

### Set up the Python project (done on Tupac, my Linux machine)

```bash
cd ~/Developer/status-dashboard
mise ls python
```

Result: `python  3.15.2  ~/Developer/status-dashboard/mise.toml  3.15`. The Source column is the important part. It shows the pin is in the repo, not only global.

**Heads up:** `mise current python` prints a version even when Python is only set globally. It does not prove the repo pins it. `mise ls python` does.

uv was not installed. Ubuntu offered to install its own `uv` package. I said no and used mise, so both machines get uv the same way:

```bash
mise use -g uv
uv --version
```

Result: `uv 0.13.13 (aarch64-unknown-linux-gnu)`. `-g` writes it to `~/.config/mise/config.toml`, so uv works in every folder.

```bash
uv init --bare
cat pyproject.toml
```

`--bare` makes only `pyproject.toml`. Without it, uv also adds a `.python-version` file (a second Python pin next to mise's), a README, a sample `main.py` and a `git init`. I did not want any of those.

Result: name `status-dashboard`, version `0.1.0`, `requires-python = ">=3.15"`, `dependencies = []`.

```bash
uv add "fastapi[standard]"
```

- `[standard]` is FastAPI's recommended bundle. It includes uvicorn (the server) and the `fastapi` command.
- The quotes stop the shell from reading `[ ]` as a file pattern.
- The first `uv add` also creates `.venv/` (packages for this project only) and `uv.lock` (the exact versions).

Result: `Using CPython 3.15.2 interpreter at: /home/bigcraven/.local/share/mise/installs/python/3.15/bin/python3`. That path is inside mise's folder, so uv used my mise Python and did not download its own. Resolved 62 packages, installed 59. `fastapi==0.165.2`, `uvicorn==0.55.0`.

### Detour: an old merge conflict on Tupac

`git status` after the install showed something that had nothing to do with FastAPI:

```
Unmerged paths:
        both modified:   docs/data-contract.md
```

I looked before changing anything. Both commands only read:

```bash
git stash list
git diff docs/data-contract.md
```

- `git stash list` showed `stash@{0}: autostash`. An earlier `git pull` on Tupac had set my uncommitted edits aside, pulled, then tried to put them back and hit a conflict.
- In the diff, `<<<<<<< Updated upstream` was the GitHub version: the finished 21 rows. `>>>>>>> Stashed changes` was my very first draft: 10 rows in capitals, every box empty.

The draft had nothing worth keeping, so I kept the GitHub version:

```bash
git checkout HEAD -- docs/data-contract.md
git stash drop
git status
```

Result: `Dropped refs/stash@{0} (750e0657...)`, and only `pyproject.toml` and `uv.lock` left as untracked.

**Tip:** the diff opens in a pager. A `:` at the bottom means there is more. Space goes to the next page. `q` quits. `(END)` means the end.

Then I committed and pushed `pyproject.toml` and `uv.lock`. `uv.lock` belongs in git. `.venv/` does not, and git was already ignoring it.

### Where main.py goes

My README already had a plan for the repo, written before any code existed:

```bash
grep -n -A 20 "Repo layout" README.md
```

`-n` shows line numbers. `-A 20` shows the 20 lines after each match, so I get the whole section and not only the heading. The section was at line 154. Its Target list puts `main.py` at the top of the repo and the page at `static/index.html`.

### Working from two machines

I started on Tupac and finished on the Mac. That works because everything the project needs lives in git: `mise.toml` pins Python, `pyproject.toml` lists the packages, and `uv.lock` pins their exact versions. Any machine with mise and uv can rebuild the same setup from those three files. `.venv/` is never committed. Each machine builds its own with `uv sync`.

### Catch the Mac up

The rest of the phase was on the Mac, so it had to match Tupac.

| Command | What I got |
|---|---|
| `mise --version` | `command not found`. mise was never installed on the Mac |
| `brew install mise` | `2026.12.5 macos-arm64` |
| `echo $SHELL` | `bash`. I had first added the zsh activation line to `~/.zshrc`. Wrong shell, so it did nothing |
| `echo 'eval "$(mise activate bash)"' >> ~/.bash_profile` | No output. That is normal |
| `git status`, then `git pull`, then `ls` | Clean. Then `mise.toml`, `pyproject.toml`, `uv.lock` |
| `mise install` | Python 3.15 |
| `mise use -g uv` | uv 0.13.13, same as Tupac |
| `uv sync` | `command not found` until I ran `source ~/.bash_profile` in that tab |
| `uv sync` (again) | Built the Mac's own `.venv/` from `uv.lock` |
| `uv run python --version` | `3.15.2` |

### The test endpoint

`main.py` goes at the top of the repo, next to `pyproject.toml`.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/healthz")
async def healthz():
    return {"status": "ok"}
```

Tab 1:

```bash
uv run fastapi dev main.py
```

`fastapi dev` restarts the server on every save. If a save is broken, the error shows up in this tab in red.

Tab 2:

```bash
curl localhost:8000/healthz
```

Result: `{"status":"ok"}`. Tab 1 logged `"GET /healthz HTTP/1.1" 200`. 200 means OK.

---

## Step 3.2: Prometheus reads

Every Prometheus row in the data contract becomes one plate on the tray. That is why the data contract came first.

### Look at the answer before writing Python

Tab 3:

```bash
kubectl -n monitoring port-forward svc/prometheus-operated 9090
```

Tab 2:

```bash
curl -G localhost:9090/api/v1/query --data-urlencode 'query=1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))'
```

- `/api/v1/query` means one number, right now.
- `-G` with `--data-urlencode` packs the query into the address safely. Braces and quotes cannot go in a web address as they are.

Result:

```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": [
      {
        "metric": {},
        "value": [1796673679.619, "0.110327160493636"]
      }
    ]
  }
}
```

The path to the number: `data`, then `result`, then the first row, then `value`, then the second item. In Python:

```python
answer["data"]["result"][0]["value"][1]
```

Three things I got wrong on the first try:

- I started the path at `status`. That is a label on the outside of the package, not a layer on the path.
- I picked `metric`. It sits beside `value`, not around it.
- I did not know the first item is `[0]`. Python counts from 0.

`result` is always a list, even with one row. `avg` folds all the cores into one row, but the row is still inside the list.

### First cook, then one helper for all of them

I first wrote a `/cpu` endpoint. It returned `{"cpu":"0.12991049382778141"}`. The number was in quotes, so it was still text. The page has to do math with it, so the whole path gets wrapped in `float()`. After that: `{"cpu":0.11346141975276014}`.

Then I turned it into a cook that takes any query, and put the plates on one tray:

```python
async def ask_prometheus(query):
    async with httpx.AsyncClient() as client:
        reply = await client.get(
            "http://localhost:9090/api/v1/query",
            params={"query": query},
        )
    answer = reply.json()
    return float(answer["data"]["result"][0]["value"][1])
```

- `async with httpx.AsyncClient() as client` picks up the phone and hangs up when the block ends.
- `await client.get(...)` makes the call. `params` does what curl's `--data-urlencode` did.
- `reply.json()` opens the package.
- The cook returns only the number. No label. The tray does the labeling.

httpx was already installed by `fastapi[standard]`. I checked before writing any code:

```bash
uv pip list | grep httpx
```

Result: `httpx 0.29.0`. It needs `import httpx` at the top of the file.

Once the helper existed, `/cpu` no longer did. `curl localhost:8000/cpu` returned `{"detail":"Not Found"}` from then on. That is expected. The helper has no `@app.get` above it, so it is not on the menu.

The first `curl localhost:8000/status` also returned `{"detail":"Not Found"}`. The server was up, but the `/status` block was not saved yet. After `:w` it returned `{"cpu":0.11472685185191367,"memory":0.3136506866020927}`.

A plate on the tray looks like this:

```python
        "tunnel": await ask_prometheus("sum(cloudflared_tunnel_ha_connections)"),
```

A new row is one more line. It does not need its own `@app.get`, and the curl stays `/status`.

### Copying a query from the data contract into Python

Two rules. Breaking either one gives a syntax error.

1. **Drop the `\` before each `|`.** The contract is a markdown table, and the `\` is only there so the table does not split. Python needs a plain `|`.
2. **Put a `\` before every quote inside the query**, like `\"idle\"`. The whole query already sits inside quotes.

### Two rows that needed their own cook

**Service 7-day availability** returns one row per monitor, so `[0]` is not enough:

```python
async def ask_prometheus_per_app(query):
    async with httpx.AsyncClient() as client:
        reply = await client.get(
            "http://localhost:9090/api/v1/query",
            params={"query": query},
        )
    answer = reply.json()
    apps = {}
    for row in answer["data"]["result"]:
        name = row["metric"]["monitor_name"]
        apps[name] = float(row["value"][1])
    return apps
```

**The CPU chart** needs 24 hours of points, not one number. That is a different API call, `/api/v1/query_range`, with `start`, `end` and `step`. I looked at it with curl first:

```bash
curl -G localhost:9090/api/v1/query_range \
  --data-urlencode 'query=1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))' \
  --data-urlencode "start=$(date -v-24H +%s)" \
  --data-urlencode "end=$(date +%s)" \
  --data-urlencode 'step=600'
```

`date -v-24H` is the Mac way to say 24 hours ago. Linux writes it differently. The answer has `resultType: matrix` and `values` (a list of `[time, "number"]` pairs) where the other call had `value`.

```python
async def ask_prometheus_range(query):
    now = time.time()
    async with httpx.AsyncClient() as client:
        reply = await client.get(
            "http://localhost:9090/api/v1/query_range",
            params={"query": query, "start": now - 86400, "end": now, "step": 600},
        )
    answer = reply.json()
    points = []
    for pair in answer["data"]["result"][0]["values"]:
        points.append([pair[0], float(pair[1])])
    return points
```

86400 seconds is 24 hours. A step of 600 seconds is one point every 10 minutes, about 144 points. It needs `import time`.

### What came back (Dec 8)

| Plate | Value | Note |
|---|---|---|
| `cpu` | 0.113 to 0.115 | About 11% |
| `memory` | 0.31 to 0.32 | About 31% |
| `restarts` | 20.1, later 16.1 | Not a whole number, see below. It was 6 on Dec 3. Not looked into yet |
| `tunnel` | 8.0 | Matches the contract's 8. `float()` shows whole numbers with `.0` |
| `postgres` | 4.0 | Matches |
| `uptime` | 0.99977 | About 99.98% over 90 days |
| `services` | 12 apps | Audio bookshelf, Grafana, n8n, Vault and jellyfin at 1.0. Homepage, CommaFeed, Uptime Kuma, LINKDING, paperless, mealie and wallabag between 0.9993 and 0.9998 |
| `cpu_chart` | About 144 pairs | Mostly 0.10 to 0.15, spikes to about 0.28 |

Things to know about these numbers:

- **Restarts is not a whole number.** A pod cannot restart a tenth of a time. `increase` does not count restarts one by one. It estimates them from samples taken across the 24 hours, so it can land between whole numbers. I left the query as I tested it and round on the page in Phase 4.
- **Tunnel and postgres show as `8.0` and `4.0`.** `float()` turns every number into a decimal. The page shows them as whole numbers.
- **Every number matched Phase 2.** Restarts matched the query in the contract, tunnel matched the 8, and postgres matched the 4 from Dec 3. I checked the queries against `docs/data-contract.md`, not from memory.
- **The uptime query is the slowest.** It looks back 90 days at 1-minute steps.
- **The `services` names come straight from Uptime Kuma**, capitals and all: "LINKDING" in caps, "paperless" and "mealie" in lowercase, "Audio bookshelf" as two words. The page shows them as they are unless I rename the monitors in Uptime Kuma. The app cards in Step 3.4 get their names from `apps.yaml`, but the `services` plate does not.

### What went wrong in 3.2

| What I saw | Cause | Fix |
|---|---|---|
| curl to `/status` hung | `IndentationError: unexpected indent` on line 25. The server could not load the file at all | Line the plate up with the ones above it. Ctrl+C stops the hung curl |
| `SyntaxError: invalid syntax. Perhaps you forgot a comma?` on line 27 | The postgres plate. No colon after the label, the `s` of `sum` deleted, the table's `\|` left in, no `\"` on the inner quotes, wrong ending. Python's guess about a comma was wrong | Retype the whole line. Then Esc and `:w`. I got the same error once more because I was still in typing mode and had not saved |
| `/status` gave Not Found | The file was not saved | `:w` |
| `[Errno 48] Address already in use` | I started a second server. The first one was still running in another tab. Only one program can use port 8000 | Close the new one. `lsof -i :8000` shows what holds the port |
| Range cook did not work | I put the whole cook above `app = FastAPI()` and left out `import time` | Only `import time` goes at the top. The cook goes with the other cooks |

**A hang and an error are two different problems.** When curl hangs or says it cannot connect, the server could not load the file. Look at the last lines of tab 1 for the line number. When curl says `Internal Server Error`, the server loaded but a cook crashed while filling the tray. The traceback is in tab 1.

---

## Step 3.3: Kubernetes API reads

Some rows are facts about Kubernetes objects right now: nodes, pods, jobs. Prometheus is not the source for those.

### What the Kubernetes API is

1. The cluster keeps a live list of everything in it: the laptops, the running apps, the jobs. That list is the Kubernetes API.
2. `kubectl get pods` is asking that list a question.
3. The backend has to ask the same kind of question.
4. When I run kubectl, the cluster knows it is me, and I can do anything. The backend is a separate program, so it needs its own name tag: a ServiceAccount.
5. The name tag gets a rule that says it can only look (`get` and `list`). If someone broke into the status page, all they could do is read.

The ServiceAccount is not made yet. On the Mac, the backend uses my own kubeconfig. The ServiceAccount is built in the deploy phase.

### Picking a library

The tray already uses `async` and `await`, so the library needs an async way to ask.

| Option | What I found |
|---|---|
| Official `kubernetes` client | Official asyncio support was still being added. Too new to build on |
| `kubernetes_asyncio` | Community async version of the official client. Established, but longer code and less like kubectl. My backup |
| `kr8s` (picked) | Reads like kubectl. Has `kr8s.asyncio`. Looks for `~/.kube/config` or `KUBECONFIG` first, then the in-cluster ServiceAccount folder |

The risk: kr8s 0.20.15 lists Python 3.9 to 3.14 and Kubernetes 1.28 to 1.35. I am on Python 3.15 and Kubernetes 1.36. So I installed it and tried one call before building on it.

```bash
uv add kr8s
uv run python -c "import kr8s; print([node.name for node in kr8s.get('nodes')])"
```

Result: `['biggie-smalls', 'craventhegreat', 'dell-node']`, plus a warning that Kubernetes `v1.36.2+k3s1` is not supported. It is a warning, not an error. Everything in this phase worked with it. If something odd shows up later, that is the first place to look.

Docs: [kr8s home](https://docs.kr8s.org/en/stable/), [Authentication](https://docs.kr8s.org/en/stable/authentication.html), [Asyncio](https://docs.kr8s.org/en/stable/asyncio.html).

### The pattern for every Kubernetes row

1. Look at the answer with kubectl.
2. Run a one-line kr8s test with `uv run python -c "..."`.
3. Write the cook.
4. Add the plate.
5. Test with curl and `grep -o`.

### Nodes Ready and Node status

```bash
kubectl get nodes
kubectl get node biggie-smalls -o json | grep -B6 '"type": "Ready"'
```

Each node has a list of checks (conditions). The one whose `type` is `Ready` has a `status` of `"True"` when the node is ready.

```python
async def ask_kubernetes_nodes():
    nodes = [node async for node in kr8s.asyncio.get("nodes")]
    ready = 0
    statuses = []
    for node in nodes:
        node_ready = False
        for check in node.status.conditions:
            if check.type == "Ready" and check.status == "True":
                ready = ready + 1
                node_ready = True
        statuses.append({"name": node.name, "ready": node_ready})
    return {"ready": ready, "total": len(nodes), "statuses": statuses}
```

The tray asks this cook once, above the plates, and uses the answer three times:

```python
    nodes = await ask_kubernetes_nodes()
    ...
        "nodes_ready": nodes["ready"],
        "nodes_total": nodes["total"],
        "node_status": nodes["statuses"],
```

It sends ready and total as two numbers so the page can show "3 of 3", or "2 of 3" if a laptop drops out.

**The bug here:** the first version of the cook's first line was `nodes = await kr8s.asyncio.get("nodes")`. curl gave `Internal Server Error`. The kr8s Asyncio page shows `get` used with `async for` inside a list, not with `await`. `await` waits for one answer. kr8s hands nodes back one at a time, so they have to be collected with `async for`. Changing that one line fixed it. I did not read the traceback before fixing it, so I cannot quote the exact error.

Also: line 4 of the file read `mport kr8s.asyncio` for a while. Pressing `i` to start typing in nvim ate the first letter.

Test:

```bash
curl -s localhost:8000/status | grep -o '"nodes_[a-z]*":[0-9]*'
```

Result: `nodes_ready` 3, `nodes_total` 3. `-s` is quiet. `grep -o` prints only the matching part. This matters because the CPU chart is a wall of numbers at the front of the tray.

### Pods Running

```bash
kubectl get pods -A -o json | grep '"phase"' | sort | uniq -c
```

Result: 3 Pending, 69 Running, 12 Succeeded. Succeeded is the raw word for what the table calls Completed. Pods Running counts only Running.

```bash
uv run python -c "import kr8s; print(len([pod for pod in kr8s.get('pods', namespace=kr8s.ALL) if pod.status.phase == 'Running']))"
```

Result: 69. `namespace=kr8s.ALL` is the `-A`.

```python
async def ask_kubernetes_pods():
    pods = [pod async for pod in kr8s.asyncio.get("pods", namespace=kr8s.ALL)]
    running = 0
    for pod in pods:
        if pod.status.phase == "Running":
            running = running + 1
    return running
```

Plate: `"pods_running": await ask_kubernetes_pods(),`. Test printed `"pods_running":69`.

**Side find:** the 3 Pending pods are `svclb-dashboard-2e4ab3cd-*` in `kube-system`.

```bash
kubectl -n kube-system describe pod svclb-dashboard-2e4ab3cd-p44xw | tail -5
```

Event: `FailedScheduling`, "0/3 nodes are available: 1 node(s) didn't have free ports for the requested pod ports, 2 node(s) didn't satisfy plugin(s) [NodeAffinity]", 733 times over 2d13h. Some LoadBalancer service named dashboard wants a port that is taken. Nothing is crashing. Logged for after the backend.

### App pod count and App health

The cook has to know which pods belong to which app. I looked before deciding.

```bash
kubectl get pods -A --no-headers | awk '{print $1}' | sort | uniq -c
kubectl get pods -n brasil --show-labels
kubectl get pods -A -L app
kubectl -n monitoring get pods --show-labels | grep grafana
```

What that showed:

- Most apps have their own namespace. But `brasil` holds three apps (`navidrome`, `ollama`, `open-webui`) plus a database. So the namespace alone cannot name the app.
- Nearly every app pod has an `app` label that matches its name.
- Grafana has no `app` label. It has `app.kubernetes.io/name=grafana`.
- Databases and Redis have their own labels (`paperless-postgres`, `paperless-redis`), or no `app` label at all.

Decisions:

- A pod's app name is its `app` label. If there is none, `app.kubernetes.io/name`.
- The count is the app's own pods only, not its database or Redis. Paperless shows 1, not 3. The page already has a Databases section.
- One plate carries both rows: `pods` and `running` per app. Healthy means running equals pods.

```python
async def ask_kubernetes_apps():
    pods = [pod async for pod in kr8s.asyncio.get("pods", namespace=kr8s.ALL)]
    apps = {}
    for pod in pods:
        name = pod.labels.get("app") or pod.labels.get("app.kubernetes.io/name")
        if name is None:
            continue
        if name not in apps:
            apps[name] = {"name": name, "pods": 0, "running": 0}
        apps[name]["pods"] = apps[name]["pods"] + 1
        if pod.status.phase == "Running":
            apps[name]["running"] = apps[name]["running"] + 1
    return list(apps.values())
```

The first test printed about forty names: my apps, but also Flux controllers, traefik and the svclb helpers. `svclb-dashboard-2e4ab3cd` showed pods 3, running 0, so the health check works on a real case. Step 3.4 narrows the list to the page's apps.

**Two things the cook gets wrong, on purpose for now.** It groups by label only, not namespace. `cloudflared` shows 4, because two namespaces both use `app=cloudflared`. `postgresql` shows 5, because the second label rule groups every database pod. Neither is a card, so the page is not affected.

My first two tries at the plate were wrong: `"node_apps": node["running"],` and then `"node_apps": await ask_kubernetes_apps(),`. I had copied the `node_status` plate. This cook is not the nodes cook, and the label is `apps`.

### Job status and Job last run

```bash
kubectl get cronjobs -A
kubectl -n applications get cronjob applications-sync -o jsonpath='{.status}'
```

Three scheduled jobs: `applications-sync`, `fsi-scraper-conversa`, `renovate`. The status has `lastScheduleTime` and `lastSuccessfulTime`. For `applications-sync`: 2026-12-12T18:00:00Z and 2026-12-12T18:00:14Z. Z means UTC.

The rule I went with is the simple one: a job is ok when its last success is at or after its last start.

```python
async def ask_kubernetes_jobs():
    cronjobs = [job async for job in kr8s.asyncio.get("cronjobs", namespace=kr8s.ALL)]
    jobs = []
    for job in cronjobs:
        last_run = job.status.get("lastScheduleTime")
        last_success = job.status.get("lastSuccessfulTime")
        ok = last_run is not None and last_success is not None and last_success >= last_run
        jobs.append({"name": job.name, "last_run": last_run, "ok": ok})
    return jobs
```

The times are text. Comparing them as text works because they are written biggest unit first.

**Known catch:** a job reads not ok for the few seconds it is running, because it has started but not succeeded yet.

Plate: `"jobs": await ask_kubernetes_jobs(),`. Test: three jobs, all `"ok":true`.

### The crash that set up Step 3.5

Two days after the last session, the Node status test printed nothing. `curl localhost:8000/status` said `Internal Server Error`. Tab 1 ended with:

```
httpx.ConnectError: All connection attempts failed
```

Higher up, the traceback pointed at `main.py` line 71, the `cpu` plate, and line 13, `reply = await client.get(`. So the Prometheus cook failed on the very first plate. The port-forward was no longer running. My Node status code was right. It never got a chance to run.

Starting the port-forward again fixed it. But this is a status page. One supplier did not answer, and every number went down with it, even the ones from the cluster that were fine. That is what Step 3.5 is for.

---

## Step 3.4: apps.yaml

Some rows are facts about how I built the lab. Nothing in Prometheus or Kubernetes reports them, so I write them down. They all live in one file, `apps.yaml`, at the top of the repo next to `main.py`.

### The file

```yaml
apps:
  - app: paperless
    title: Paperless-ngx
    description: Scans and files my documents
  - app: audiobookshelf
    title: Audiobookshelf
    description: Audiobook and podcast server
  # ... 12 entries in all
brasil:
  - app: navidrome
    title: Navidrome
    description: Music server
  # ... 3 entries in all

inbound_ports: Zero open ports

security:
  - item: no inbound ports
    done: true
  - item: secrets encrypted in git (SOPS)
    done: true
  - item: "this page: read-only RBAC"
    done: true
  - item: SSO via Authentik
    done: true
  - item: containers run as non-root (in progress)
    done: false
```

- `app` is the cluster label. `title` is the card name. `description` is the card text.
- `apps` is the Live Applications cards. `brasil` is the Brasil Language Lab section and does not count toward Live Apps.
- 12 entries for now. The 13th card, "This page", is added at deploy when its label is known.
- `inbound_ports` is one piece of text, so it has no dashes.
- `done: true` is a check mark. `done: false` is the open circle. Lowercase, no quotes, so Python reads them as yes and no.
- "this page: read-only RBAC" is checked ahead of time. It becomes true when the ServiceAccount is built at deploy. Nobody sees the page before then.

**YAML gotchas I hit:**

- Three of my dashes were at the left edge while the first was two spaces in. Every item in a list has to start at the same depth, or the file does not load. Fix in nvim: capital `I`, two spaces, Esc.
- The third security item has a colon followed by a space in the middle of its text. YAML reads that as "a name ends here." It needs quotes around the whole thing. It is the only item with quotes.

### Loading it

```bash
uv add pyyaml
uv run python -c "import yaml; print(yaml.safe_load(open('apps.yaml')))"
```

The package is `pyyaml`. Its name in code is `yaml`. `safe_load` only reads data.

In `main.py`:

```python
import yaml

with open("apps.yaml") as file:
    guest_list = yaml.safe_load(file)
```

This runs once, when the server starts or reloads.

**Gotcha:** the server reads `apps.yaml` only at start or reload, and saving `apps.yaml` does not trigger a reload. Saving `main.py` does. So save `apps.yaml` first, then `main.py`.

### Only listed apps get a card

```python
def pick_cards(entries, found):
    by_name = {}
    for item in found:
        by_name[item["name"]] = item
    cards = []
    for entry in entries:
        match = by_name.get(entry["app"], {"pods": 0, "running": 0})
        cards.append({"title": entry["title"], "description": entry["description"], "pods": match["pods"], "running": match["running"]})
    return cards
```

It is plain `def`, not `async def`, because it does not call a supplier. The cards carry my `title`, not the cluster label, so no internal name reaches the page.

Plates:

```python
    found = await ask_kubernetes_apps()
    ...
        "apps": pick_cards(guest_list["apps"], found),
        "brasil": pick_cards(guest_list["brasil"], found),
        "live_apps": len(guest_list["apps"]),
        "inbound_ports": guest_list["inbound_ports"],
        "security": guest_list["security"],
```

The by-hand plates have no `await`, because the file was already read at startup. They never have the words typed into `main.py` either. I started to type "zero ports" on the tray. The text lives in `apps.yaml`, and `main.py` only points at it with `guest_list["inbound_ports"]`. If the wording changes, one file changes.

Tests:

```bash
curl -s localhost:8000/status | grep -oE '"(apps|brasil)":\[[^]]*\]|"live_apps":[0-9]+'
curl -s localhost:8000/status | grep -o '"inbound_ports":"[^"]*"'
curl -s localhost:8000/status | grep -o '"security":\[[^]]*\]'
```

- `-E` lets the pattern use `|`, which means "or".
- `\[[^]]*\]` is an opening square bracket, everything up to the closing one, then the closing one. It catches a whole list.
- `"[^"]*"` is a quote, then everything up to the next quote.

Results: 12 app cards and 3 Brasil cards, each pods 1 and running 1. `"live_apps":12`. `"inbound_ports":"Zero open ports"`. Five security entries, four `"done":true` and the non-root one `"done":false`.

---

## Step 3.5: Safe failure

Two parts. First, a supplier that does not answer only empties its own plates. Second, a short cache.

### Decision: what a failed plate holds

| Option | Good | Catch |
|---|---|---|
| Empty: `None` in Python, `null` on the tray (picked) | A plate is either a number or nothing. The wording "unknown" lives on the page with the rest of the wording | curl shows `null`, not the word |
| The text "unknown" | Easy to read in curl | The `cpu` plate would be a number sometimes and a word other times. The page has to check before any math |

### try and except

- `try:` means attempt the lines under me.
- `except Exception:` means if anything under `try` went wrong, do these lines and do not crash.

The cook tries to call the supplier. If the supplier does not pick up, the cook sends out an empty plate and keeps working.

```python
async def ask_prometheus(query):
    try:
        async with httpx.AsyncClient() as client:
            reply = await client.get(
                "http://localhost:9090/api/v1/query",
                params={"query": query},
            )
        answer = reply.json()
        return float(answer["data"]["result"][0]["value"][1])
    except Exception:
        return None
```

Only three lines are new: `try:`, `except Exception:` and `return None`. Everything in between is the old cook, pushed four spaces to the right.

### How to wrap a cook in nvim

Turn on line numbers first: `:set number`. Then, for a cook whose `async def` is on line 14 and whose inside is lines 15 to 21:

1. `:15,21>` pushes the inside one step to the right. The range does the work, so the cursor can be anywhere.
2. `:14`, then `o`, then type `try:` four spaces in.
3. `:22` (the old last line moved down one), then `o`, then `except Exception:` lined up under `try:`. Enter, then `return None` lined up under the `return` above.
4. Do not save in between. `try` without `except` is an error.

Work from the bottom of the file up when wrapping more than one cook. That way the line numbers above do not shift.

I wrapped every cook this way: `ask_prometheus`, `ask_prometheus_per_app`, `ask_prometheus_range`, `ask_kubernetes_pods`, `ask_kubernetes_jobs`, `ask_kubernetes_apps`, plus `ask_kubernetes_nodes` with one difference below.

### What went wrong while wrapping

| What I saw | What happened | Fix |
|---|---|---|
| `:15,21s/^/    /` ran but nothing moved | The command swaps the start of each line for four spaces. The four spaces are invisible and easy to lose. I ran it twice and the lines stayed put. The exact cause was never pinned down | Use `:15,21>`. No spaces to count |
| A second copy of the cook's inside sat below `return None` | It happened on all three Prometheus cooks. Lines after a `return` never run, but the copy has to go. The cause was never pinned down | Delete by line number, like `:25,31d`. Lower lines first if there is more than one delete |
| The jobs cook had the pods cook's lines inside it | I was comparing against an example of the pods cook while editing the jobs cook, and its lines ended up in the file | `:95,100d` |
| Four lines of the nodes cook in the wrong column | `try:` and the new `return` one step too far right. The old `return` and `except` one step too far left | `:59<`, `:70,71>`, `:72<`. `>` pushes one step right, `<` pulls one step left |
| Last three lines of the apps cook one step left | The shift range stopped one line short | `:98,100>` |

### Two cooks whose answer gets opened

The tray does not put the nodes cook's answer straight on a plate. It opens it, with `nodes["ready"]`, `nodes["total"]` and `nodes["statuses"]`. If the cook returned `None`, there would be nothing to open and the tray would crash anyway. So on failure it returns a drawer with the same three labels, each empty:

```python
    except Exception:
        return {"ready": None, "total": None, "statuses": None}
```

The apps cook returns plain `None`, and `pick_cards` handles it:

```python
def pick_cards(entries, found):
    missing = {"pods": 0, "running": 0}
    if found is None:
        found = []
        missing = {"pods": None, "running": None}
    by_name = {}
    for item in found:
        by_name[item["name"]] = item
    cards = []
    for entry in entries:
        match = by_name.get(entry["app"], missing)
        cards.append({"title": entry["title"], "description": entry["description"], "pods": match["pods"], "running": match["running"]})
    return cards
```

This fixes a second problem too. Before, an app that was not found got pods 0 and running 0, which reads as down. If the cluster did not answer, the truth is that I do not know. So those are empty, not zero. The card still keeps its title and description.

### Test 1: turn Prometheus off

With everything up:

```bash
curl -s localhost:8000/status | grep -o '"cpu":[^,]*'
```

Result: `"cpu":0.11083796296323856`. `[^,]*` means everything up to the next comma.

Then Ctrl+C in tab 3 to stop the port-forward, and:

```bash
curl -s localhost:8000/status | grep -oE '"(cpu|services|cpu_chart|pods_running)":[^,]*'
```

Result:

```
"cpu":null
"services":null
"cpu_chart":null
"pods_running":70
```

The three Prometheus plates are empty. The cluster plate still answered. This is the same failure that gave `Internal Server Error` for the whole tray before.

### Test 2: cut off the cluster

Stop the server in tab 1, then start it pointed at a kubeconfig that does not exist:

```bash
KUBECONFIG=/tmp/nope uv run fastapi dev main.py
```

Putting `KUBECONFIG=` in front of a command changes it for that one run only. Nothing on the Mac changes.

```bash
curl -s localhost:8000/status | grep -oE '"(cpu|nodes_ready|pods_running|live_apps)":[^,]*'
curl -s localhost:8000/status | grep -o '"apps":\[{[^}]*}'
```

Result: `nodes_ready` and `pods_running` were `null`. `cpu` and `live_apps` were still numbers. The first card was Paperless-ngx with its title and description, `"pods":null` and `"running":null`.

Then Ctrl+C and start the server the normal way again.

### The cache and the Updated row

Without a cache, every visit makes the cooks ask Prometheus and the cluster all over again, including the 90-day uptime query. The page will be public and refreshes on its own.

Decisions: keep a tray for 30 seconds. The time stamp plate is called `updated`.

```python
heat_lamp = {"tray": None, "made": 0}

@app.get("/status")
async def status():
    if time.time() - heat_lamp["made"] < 30:
        return heat_lamp["tray"]
    nodes = await ask_kubernetes_nodes()
    found = await ask_kubernetes_apps()
    tray = {
        # every plate, unchanged
        "updated": time.time(),
    }
    heat_lamp["tray"] = tray
    heat_lamp["made"] = time.time()
    return tray
```

- `heat_lamp` holds the last tray and when it was made. `made` starts at 0, which is long ago, so the first visit always cooks.
- The `if` line: now minus `made` is the tray's age. Under 30 seconds, hand out the kept tray and stop.
- `return {` became `tray = {`, so the tray has a name and can be kept before it goes out.
- `"updated": time.time()` is the last row of the data contract.

**What went wrong:** I put the `"updated"` plate, a closing brace, the two `heat_lamp` lines and `return tray` directly under `tray = {`, above all the plates. I was following a short version of the block that had every plate squeezed into one comment line. In the real file, 18 plates sit in that spot. The new lines go after the last plate and after the one closing brace.

Test. Run it twice a few seconds apart, then once more after 30 seconds:

```bash
curl -s localhost:8000/status | grep -o '"updated":[^,}]*'
```

Result:

```
"updated":1797108744.754362
"updated":1797108744.754362
"updated":1797108786.601675
```

The first two are the same stamp, so the second run got the kept tray and the cooks asked nobody. The third is about 42 seconds later and is a new stamp.

---

## The finished main.py

```python
from fastapi import FastAPI
import httpx
import time
import kr8s.asyncio
import yaml

app = FastAPI()
@app.get("/healthz")
async def healthz():
    return {"status": "ok"}

with open("apps.yaml") as file:
    guest_list = yaml.safe_load(file)

async def ask_prometheus(query):
    try:
        async with httpx.AsyncClient() as client:
            reply = await client.get(
                "http://localhost:9090/api/v1/query",
                params={"query": query},
            )
        answer = reply.json()
        return float(answer["data"]["result"][0]["value"][1])
    except Exception:
        return None

async def ask_prometheus_per_app(query):
    try:
        async with httpx.AsyncClient() as client:
            reply = await client.get(
                "http://localhost:9090/api/v1/query",
                params={"query": query},
            )
        answer = reply.json()
        apps = {}
        for row in answer["data"]["result"]:
            name = row["metric"]["monitor_name"]
            apps[name] = float(row["value"][1])
        return apps
    except Exception:
        return None

async def ask_prometheus_range(query):
    try:
        now = time.time()
        async with httpx.AsyncClient() as client:
            reply = await client.get(
                "http://localhost:9090/api/v1/query_range",
                params={"query": query, "start": now - 86400, "end": now, "step": 600},
            )
        answer = reply.json()
        points = []
        for pair in answer["data"]["result"][0]["values"]:
            points.append([pair[0], float(pair[1])])
        return points
    except Exception:
        return None

async def ask_kubernetes_nodes():
    try:
        nodes = [node async for node in kr8s.asyncio.get("nodes")]
        ready = 0
        statuses = []
        for node in nodes:
            node_ready = False
            for check in node.status.conditions:
                if check.type == "Ready" and check.status == "True":
                    ready = ready + 1
                    node_ready = True
            statuses.append({"name": node.name, "ready": node_ready})
        return {"ready": ready, "total": len(nodes), "statuses": statuses}
    except Exception:
        return {"ready": None, "total": None, "statuses": None}

async def ask_kubernetes_pods():
    try:
        pods = [pod async for pod in kr8s.asyncio.get("pods", namespace=kr8s.ALL)]
        running = 0
        for pod in pods:
            if pod.status.phase == "Running":
                running = running + 1
        return running
    except Exception:
        return None

async def ask_kubernetes_apps():
    try:
        pods = [pod async for pod in kr8s.asyncio.get("pods", namespace=kr8s.ALL)]
        apps = {}
        for pod in pods:
            name = pod.labels.get("app") or pod.labels.get("app.kubernetes.io/name")
            if name is None:
                continue
            if name not in apps:
                apps[name] = {"name": name, "pods": 0, "running": 0}
            apps[name]["pods"] = apps[name]["pods"] + 1
            if pod.status.phase == "Running":
                apps[name]["running"] = apps[name]["running"] + 1
        return list(apps.values())
    except Exception:
        return None

async def ask_kubernetes_jobs():
    try:
        cronjobs = [job async for job in kr8s.asyncio.get("cronjobs", namespace=kr8s.ALL)]
        jobs = []
        for job in cronjobs:
            last_run = job.status.get("lastScheduleTime")
            last_success = job.status.get("lastSuccessfulTime")
            ok = last_run is not None and last_success is not None and last_success >= last_run
            jobs.append({"name": job.name, "last_run": last_run, "ok": ok})
        return jobs
    except Exception:
        return None

def pick_cards(entries, found):
    missing = {"pods": 0, "running": 0}
    if found is None:
        found = []
        missing = {"pods": None, "running": None}
    by_name = {}
    for item in found:
        by_name[item["name"]] = item
    cards = []
    for entry in entries:
        match = by_name.get(entry["app"], missing)
        cards.append({"title": entry["title"], "description": entry["description"], "pods": match["pods"], "running": match["running"]})
    return cards

heat_lamp = {"tray": None, "made": 0}

@app.get("/status")
async def status():
    if time.time() - heat_lamp["made"] < 30:
        return heat_lamp["tray"]
    nodes = await ask_kubernetes_nodes()
    found = await ask_kubernetes_apps()
    tray = {
        "cpu": await ask_prometheus("1 - avg(rate(node_cpu_seconds_total{mode=\"idle\"}[5m]))"),
        "memory": await ask_prometheus("1 - sum(node_memory_MemAvailable_bytes) / sum(node_memory_MemTotal_bytes)"),
        "restarts": await ask_prometheus("sum(increase(kube_pod_container_status_restarts_total[24h]))"),
        "tunnel": await ask_prometheus("sum(cloudflared_tunnel_ha_connections)"),
        "postgres": await ask_prometheus("sum(up{namespace=~\"applications|scorecard|wallabag|brasil\"})"),
        "uptime": await ask_prometheus("avg(avg_over_time((monitor_status{monitor_type=\"http\", monitor_name!~\"Authentik|pgAdmin\"} < 2)[90d:1m]))"),
        "services": await ask_prometheus_per_app("avg_over_time((monitor_status{monitor_type=\"http\", monitor_name!~\"Authentik|pgAdmin\"} < 2)[7d:1m])"),
        "cpu_chart": await ask_prometheus_range("1 - avg(rate(node_cpu_seconds_total{mode=\"idle\"}[5m]))"),
        "nodes_ready": nodes["ready"],
        "nodes_total": nodes["total"],
        "pods_running": await ask_kubernetes_pods(),
        "node_status": nodes["statuses"],
        "apps": pick_cards(guest_list["apps"], found),
        "brasil": pick_cards(guest_list["brasil"], found),
        "live_apps": len(guest_list["apps"]),
        "inbound_ports": guest_list["inbound_ports"],
        "security": guest_list["security"],
        "jobs": await ask_kubernetes_jobs(),
        "updated": time.time(),
    }
    heat_lamp["tray"] = tray
    heat_lamp["made"] = time.time()
    return tray
```

## Where each data contract row ended up

| Row in the contract | Plate | Supplier |
|---|---|---|
| Cluster CPU | `cpu` | Prometheus |
| Cluster Memory | `memory` | Prometheus |
| Pod Restarts | `restarts` | Prometheus |
| Cloudflare Tunnel | `tunnel` | Prometheus |
| Postgres clusters up | `postgres` | Prometheus |
| Uptime | `uptime` | Prometheus |
| Service 7-day availability | `services` | Prometheus |
| Grafana CPU chart | `cpu_chart` | Prometheus (range) |
| Nodes Ready | `nodes_ready`, `nodes_total` | Kubernetes API |
| Node status | `node_status` | Kubernetes API |
| Pods Running | `pods_running` | Kubernetes API |
| App pod count, App health | `apps` | Kubernetes API, filtered by `apps.yaml` |
| Brasil app pod count, Brasil app health | `brasil` | Kubernetes API, filtered by `apps.yaml` |
| Job status, Job last run | `jobs` | Kubernetes API |
| Live Apps | `live_apps` | `apps.yaml` |
| Inbound Ports | `inbound_ports` | `apps.yaml` |
| Security checklist | `security` | `apps.yaml` |
| Updated | `updated` | The app |

## Troubleshooting

| Symptom | Where to look | Likely cause |
|---|---|---|
| `uv: command not found` | The tab | `source ~/.bash_profile` was not run in this tab |
| curl hangs, or cannot connect | Last lines of tab 1 | The server could not load `main.py`. Indentation or syntax. The error names the line |
| `Internal Server Error` | Traceback in tab 1. Scroll up to the lines that name `main.py` | A cook crashed while filling the tray |
| `Not Found` on a path that exists | nvim | The file is not saved. Esc, then `:w` |
| `[Errno 48] Address already in use` | Other tabs, or `lsof -i :8000` | A server is already running |
| Prometheus plates are `null` | Tab 3, or `curl localhost:9090/-/ready` | The port-forward stopped. It does not survive forever |
| Not sure anything survived the Mac sleeping | `curl localhost:8000/healthz` and `curl localhost:9090/-/ready` | The first checks the server, the second checks the port-forward. Both answered for me after one night. Two days later the port-forward was gone |
| `__pycache__` shows up in `git status` | Do not add it | It is a copy Python makes for itself. Add files by name, like `git add main.py`, not `git add .` |
| Kubernetes plates are `null` | `kubectl get nodes` | The backend cannot reach the cluster |
| A change in `apps.yaml` does not show | Tab 1 | The server only reads it at start or reload. Save `main.py` to trigger a reload |
| A change does not show for up to 30 seconds | Nothing is wrong | The cache is handing out the kept tray |
| `grep -o` prints nothing | Run `curl localhost:8000/status` with no `-s` and no grep | grep only says there was no match. The plain curl shows the real error |

## Stuff that saved me time

- Look at the answer with curl or kubectl before writing any Python. Every cook in this file started that way.
- `uv run python -c "..."` runs one line in the project's Python. Use it to test a library call before building a cook on it.
- `curl -s ... | grep -o '<pattern>'` prints one plate. Without it, the CPU chart buries everything.
- In nvim, `/text` then Enter jumps to a line. `:set number` shows line numbers. `:15,21>` and `:15,21<` move a block. `:25,31d` deletes a block.
- Break it on purpose. Stop the port-forward. Start the server with `KUBECONFIG=/tmp/nope`. I did not want to just trust that safe failure worked.
- Push after every tested row.

## Docs I used

Pages I read while building:

- [FastAPI: First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/). The Hello World app that `main.py` started from.
- [uv: Creating projects](https://docs.astral.sh/uv/concepts/projects/init/). What `uv init --bare` makes and what it leaves out.
- [kr8s home](https://docs.kr8s.org/en/stable/). Why I picked it: it reads like kubectl.
- [kr8s: Authentication](https://docs.kr8s.org/en/stable/authentication.html). It looks for `~/.kube/config` or `KUBECONFIG` first, then the in-cluster ServiceAccount.
- [kr8s: Asyncio](https://docs.kr8s.org/en/stable/asyncio.html). Shows `get` with `async for`. This is the fix for my first nodes cook.
- [kubernetes_asyncio on GitHub](https://github.com/tomplus/kubernetes_asyncio). My backup library.

Official pages for the other pieces I used:

- [Prometheus: HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/). `/api/v1/query` (Instant queries) and `/api/v1/query_range` (Range queries).
- [HTTPX: Async Support](https://www.python-httpx.org/async/). `async with httpx.AsyncClient() as client`.
- [Python tutorial: Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html). The Handling Exceptions section, for `try` and `except`.
- [PyYAML Documentation](https://pyyaml.org/wiki/PyYAMLDocumentation). `yaml.safe_load`.

## Commits in this phase

1. `Backend: start Python project with uv and FastAPI`
2. `Backend: add FastAPI app with a healthz test endpoint`
3. `Backend: add /cpu endpoint that reads Cluster CPU from Prometheus`
4. `Backend: add /status with a Prometheus helper, CPU and memory`
5. `Backend: add pod restarts to /status`
6. `Backend: add tunnel, Postgres and uptime to /status`
7. `Backend: add per-app 7-day availability to /status`
8. `Backend: add 24-hour CPU chart points to /status`
9. `Backend: add kr8s for Kubernetes API reads`
10. `Backend: add Nodes Ready from the Kubernetes API to /status`
11. `Backend: add Pods Running from the Kubernetes API to /status`
12. `Backend: add Node status per laptop to /status`
13. `Backend: add per-app pod counts from the Kubernetes API to /status`
14. `Backend: add job status and last run to /status`
15. `Backend: add apps.yaml and send only listed apps on /status`
16. `Backend: add Inbound Ports from apps.yaml to /status`
17. `Backend: add Security checklist from apps.yaml to /status`
18. `Backend: Prometheus plates come back empty when Prometheus is down`
19. `Backend: Kubernetes plates come back empty when the cluster is down` (`33534e4`)
20. `Backend: keep the /status tray for 30 seconds and add Updated`
