# Monitoring for the status dashboard: getting Prometheus to see everything

This is my runbook for Part 1 of the status dashboard project. The status page is going to show live numbers, and those numbers come from Prometheus. kube-prometheus-stack was already running in my cluster, but it was only watching itself. Lots of numbers about Prometheus, almost nothing about my apps. In this part I got it to watch Traefik, my CloudNativePG databases, Uptime Kuma, and every Flux object.

I wrote this so I can rebuild it from scratch, and so I can explain every piece without looking it up.

## What I needed

- Prometheus picks up any PodMonitor or ServiceMonitor I add, not just the ones with a special label
- A Flux entry for a new `configs` folder to hold the monitors
- Traefik metrics (requests, errors and response times per app)
- Metrics from each CloudNativePG database
- Uptime Kuma's check results, which are behind an API key
- The Ready status of every Flux Kustomization, HelmRelease and source
- Proof that every new target is UP

## The big picture

```
                         ┌──────────────────────────────┐
                         │   Prometheus (monitoring ns) │
                         └──────────────┬───────────────┘
            reads the notes (PodMonitors / ServiceMonitors) and scrapes
     ┌──────────────┬───────────────────┼──────────────────┬────────────────────┐
     ▼              ▼                   ▼                  ▼                    ▼
  Traefik      CNPG databases       Uptime Kuma       kube-state-metrics    (built-in
 kube-system   applications-db     uptime-kuma ns      monitoring ns         targets)
 port metrics  scorecard-db        port http           reads Flux objects
               wallabag-db         + API key           → gotk_resource_info
               port metrics        (basic auth)
```

I think of a PodMonitor or ServiceMonitor as a note I leave for Prometheus: go to this neighborhood (namespace), find the house with this sign (label), and knock on this door (port) to read the meter.

## Where everything lives

Repo: `homelab-kubecraft`

```
homelab-kubecraft/
├── apps/base/uptime-kuma/service.yaml                 ← added my own label (Block E)
├── clusters/dev/monitoring.yaml                       ← monitoring-controllers + NEW monitoring-configs
└── infrastructure/monitoring/
    ├── controllers/
    │   └── base/kube-prometheus-stack/release.yaml    ← selector fix (A) + kube-state-metrics (F)
    └── configs/                                       ← NEW
        ├── base/
        │   ├── traefik-monitor/
        │   │   ├── kustomization.yaml                 lists podmonitor.yaml
        │   │   └── podmonitor.yaml
        │   ├── cnpg-monitor/
        │   │   ├── kustomization.yaml                 lists the 3 database files
        │   │   ├── applications-db.yaml
        │   │   ├── scorecard-db.yaml
        │   │   └── wallabag-db.yaml
        │   └── uptime-kuma-monitor/
        │       ├── kustomization.yaml                 lists servicemonitor.yaml
        │       └── servicemonitor.yaml
        └── staging/
            ├── kustomization.yaml                     lists the 3 folders below
            ├── traefik-monitor/kustomization.yaml     namespace: monitoring, ../../base/traefik-monitor/
            ├── cnpg-monitor/kustomization.yaml        namespace: monitoring, ../../base/cnpg-monitor/
            └── uptime-kuma-monitor/
                ├── kustomization.yaml                 ../../base/uptime-kuma-monitor/ + secret.yaml
                └── secret.yaml                        the SOPS-encrypted API key
```

### Why `controllers/` and `configs/` are separate

`controllers/` installs the tool. That is the kube-prometheus-stack HelmRelease, which brings in Prometheus and the PodMonitor and ServiceMonitor CRDs. `configs/` is what I tell the tool to do, which is the monitors.

The monitors cannot go on first. Kubernetes does not know what a PodMonitor is until the chart installs its CRD. So `monitoring-configs` has `dependsOn: monitoring-controllers`.

### Why the folders end in `-monitor`

So I do not mix up `traefik-monitor` with Traefik, or `uptime-kuma-monitor` with the Uptime Kuma app in `apps/`.

### Why every monitor lives in `monitoring`

I wanted all of them in one place, next to Prometheus. Each one uses `namespaceSelector` to reach into the app's namespace. Without it, Prometheus only looks in the monitor's own namespace.

### Why the Uptime Kuma Secret is in `staging/` and not `base/`

Same rule as my Renovate token. `base/` is the part any cluster would share. The API key belongs to this cluster's Uptime Kuma and is encrypted with this cluster's age key, so it goes in `staging/`.

### How Flux finds everything

A Flux Kustomization is an arrow that says "Flux, go to this folder." A Kustomize `kustomization.yaml` is a packing list that says "here is what is in this box."

```
clusters/dev/monitoring.yaml
 ├── monitoring-controllers → infrastructure/monitoring/controllers/staging
 └── monitoring-configs     → infrastructure/monitoring/configs/staging   (waits for controllers)
                                 └── staging/kustomization.yaml
                                      ├── traefik-monitor     → base/traefik-monitor
                                      ├── cnpg-monitor        → base/cnpg-monitor
                                      └── uptime-kuma-monitor → base/uptime-kuma-monitor + secret.yaml
```

## Reusing what I already had

I wrote almost nothing in this build from a blank file. Every new file started as a copy of one that already worked in my repo, or as an example from the docs. Then I went through it line by line and sorted every value: stays the same, or changes.

Why I work this way:

- The copy already fits my repo. My `sourceRef` is `flux-system-kubecraft`, not the `flux-system` every tutorial uses. My Secrets need `decryption` with `sops-age`. My packing lists follow a base/staging layout. A file written from scratch would not know any of that. A copy does.
- It is already proven. The file I copy from is running in my cluster right now, so the shape is right. If something breaks, it is in what I changed, not in what I kept.
- Less typing means fewer typos. Most of my mistakes in this build were in lines I typed by hand.
- The repo stays consistent. Every monitor looks the same, so the next one is easy, and anyone reading the repo sees one pattern, not five.

Where I reused files in this build:

| New file | Copied from | What I changed |
|---|---|---|
| `monitoring-configs` in `clusters/dev/monitoring.yaml` | the `monitoring-controllers` block in the same file | `name`, `path`, added `dependsOn` |
| `configs/staging/kustomization.yaml` | `controllers/staging/kustomization.yaml` | `kube-prometheus-stack` → `traefik-monitor` |
| `configs/base/traefik-monitor/kustomization.yaml` | `controllers/base/kube-prometheus-stack/kustomization.yaml` | three file names → `podmonitor.yaml` |
| `configs/staging/traefik-monitor/kustomization.yaml` | `controllers/staging/kube-prometheus-stack/kustomization.yaml` | deleted the two Secret lines, changed the base folder name |
| `traefik-monitor/podmonitor.yaml` | the "Using PodMonitors" example in the Prometheus Operator docs | my name, namespace, label, added `namespaceSelector` |
| `cnpg-monitor/applications-db.yaml` | my Traefik PodMonitor | name, namespace, label |
| `scorecard-db.yaml`, `wallabag-db.yaml` | `applications-db.yaml` | one find and replace each: `:%s/applications/scorecard/g` |
| `staging/cnpg-monitor/kustomization.yaml` | my Traefik staging packing list | one word |
| `uptime-kuma-monitor/servicemonitor.yaml` | my Traefik PodMonitor | `kind`, name, namespace, label, port, `podMetricsEndpoints` → `endpoints`, added `basicAuth` |
| both `uptime-kuma-monitor` packing lists | my Traefik packing lists | file name, base folder name, added `secret.yaml` |
| the `kube-state-metrics:` block in `release.yaml` | Flux's `kube-state-metrics-config.yaml` example | cut the image parts, `collectors` and `extraArgs` |

The Traefik PodMonitor ended up as the starting point for five files. Once one monitor worked, the rest were mostly copies.

### Why it matters for learning

Copying sounds like a shortcut. For me it was the opposite. It is how I actually learned what these files do.

- **Sorting every line is the lesson.** To decide if a line stays or changes, I have to know what it does. I cannot keep `namespaceSelector` or change it without understanding it. Writing from scratch, I would copy a tutorial and never look at half the fields.
- **I learn the pattern, not just the file.** After Traefik, the first database, and then the second, I could tell what would change before I opened the next one: name, namespace, label, port. That is the part I want to remember. The rest is the same every time.
- **Putting two files side by side shows the difference.** Looking at the controllers files next to mine is how I saw that a base packing list names files and a staging one names folders. It is how I saw that a Flux Kustomization and a Kustomize `kustomization.yaml` are two different things with the same name. And copying a PodMonitor into a ServiceMonitor is how I learned that one says `podMetricsEndpoints` and the other says `endpoints`.
- **The leftovers taught me the most.** Every leftover line made me ask why it was there in the first place. The three file names in the Traefik packing list taught me what a base list is for. The `collectors` line in Flux's example taught me what kube-state-metrics does when I am not using Flux.
- **I do not have to memorize a whole file.** I have trouble remembering commands and fields. With a copy, the file holds the parts I do not need to think about, and I only focus on the few lines that change.
- **The docs pile stays small.** I only look up what my own files cannot tell me. For the Uptime Kuma ServiceMonitor that was two questions, and both were answered by one example. I am working on getting better at reading docs, and going in with one specific question is much easier than reading a whole page.
- **It is how the job works.** On a real team I will not be writing manifests from nothing. I will be reading what is already in someone's repo and adding to it in the same style. Reading existing YAML and extending it without breaking it is the skill.

### Copying is not the same as keeping everything

The catch with reusing a file is that it brings along things that only made sense where it came from. Every one of these came from a copy, not from something I typed:

- The Traefik base packing list still listed `namespace.yaml`, `repository.yaml` and `release.yaml` from the kube-prometheus-stack one. Those files are not in my folder, so Flux would have failed.
- The Uptime Kuma packing lists still said `podmonitor.yaml` and `../../base/traefik-monitor/`.
- The Uptime Kuma file still said `podMetricsEndpoints`, which is a PodMonitor field. A ServiceMonitor calls it `endpoints`.
- The docs PodMonitor example came with a whole `kind: Prometheus` object under it. Keeping it would have created a second Prometheus.
- Flux's example had `collectors: []` and `--custom-resource-state-only=true`. Keeping those would have switched off every normal pod and node metric.

So the rule is: copy the file, then read every line and decide. Nothing stays just because it was already there. That sorting is the shopping list: a "me" pile of values I find in my own cluster, and a "docs" pile of things I have to look up. Then `kubectl kustomize` before every push, to catch what I missed.

## The shopping list method

This is how I worked through every block. It goes with reusing files: the copy is where I start, and the shopping list is how I go through it.

1. Start from a file I already have, or a docs example.
2. Go through it line by line.
3. Sort every value into one of two piles:
   - **"Me" pile:** things I can find myself, in my own repo or my own cluster, with `kubectl`, `cat` or `ls`.
   - **"Docs" pile:** things I cannot find myself, because they depend on how the tool works.
4. Turn each item in the docs pile into one specific question.
5. Look up each question, on the exact page and section that answers it.
6. Write the file, test it with `kubectl kustomize`, then review it before pushing.

The point is that I go to the docs with a question, not to read the whole page. And I never look up something my own cluster can already tell me.

### How to use it

This is what I do, step by step, the next time I add a monitor for a new app.

**1. Pick the closest file I already have and copy it.** For an app with a metrics port on its pod, that is the Traefik PodMonitor. For an app that serves `/metrics` on its Service, the Uptime Kuma ServiceMonitor.

```bash
mkdir -p infrastructure/monitoring/configs/base/<app>-monitor
cp infrastructure/monitoring/configs/base/traefik-monitor/podmonitor.yaml infrastructure/monitoring/configs/base/<app>-monitor/podmonitor.yaml
```

Then the same for its two packing lists, and add `- <app>-monitor` to `configs/staging/kustomization.yaml`. The packing lists go through the same sorting.

**2. Write the list out before touching the file.** Every line that might change goes in a table, with a blank for the value and where it will come from:

| Line | Stays or changes | Pile | Value | Where from |
|---|---|---|---|---|
| `name:` | changes | me | | my choice, named after the app |
| `namespace:` | stays | | `monitoring` | |
| `matchNames:` | changes | me | | the app's namespace |
| `matchLabels:` | changes | me | | a label that never changes |
| `port:` | changes | me | | the port's name, not its number |
| anything I do not recognize | ? | docs | | turn it into a question |

**3. Fill the me pile from my own cluster.**

```bash
k get pods -A --show-labels | grep <app>
k -n <ns> describe pod -l <label>
k -n <ns> get pod -l <label> -o jsonpath='{.items[0].spec.containers[0].ports}'; echo
kubectl get svc -A --show-labels | grep -i <app>
kubectl -n <ns> get svc <name> -o jsonpath='{.spec.ports}'; echo
```

The first one finds the namespace and labels. `describe` shows the labels and annotations. The jsonpath commands show the port names, which `describe` does not.

**4. Turn the docs pile into questions.** One question per thing, and specific. Not "how do PodMonitors work," but "what is the ports field called in a ServiceMonitor."

**5. Find the exact page and section for each question.** The app's own docs first (they often have a "Monitoring" or "Prometheus" page), then the Prometheus Operator API reference for field names. I write down the page and section, because it goes in the runbook later.

**6. Fill in the file, then test it before pushing.**

```bash
kubectl kustomize infrastructure/monitoring/configs/staging
```

**7. Prove it.** After Flux applies it, in Prometheus Query:

```
up{namespace="<app namespace>"}
```

`1` means done.

### Examples from this build

**Block A, the selector fix**

- Me pile: where it goes in my `release.yaml`. Under `values:`, next to `grafana:`.
- Docs pile: what is the setting called that stops kube-prometheus-stack from ignoring my monitors?
- Answer: the kube-prometheus-stack README, "prometheus.io/scrape", and ArtifactHub's Default values: `podMonitorSelectorNilUsesHelmValues` and `serviceMonitorSelectorNilUsesHelmValues`.

**Block B, the Flux arrow**

- Me pile: the `name` (after the folder it deploys), the `path` (my own folders), and everything I kept from `monitoring-controllers`.
- Docs pile: how do I make one Kustomization wait for another?
- Answer: Flux Kustomization docs, "Dependencies": `dependsOn`. I had also used it before in `apps.yaml`.

**Block C, Traefik**

- Me pile:

| What | Value | How I found it |
|---|---|---|
| label | `app.kubernetes.io/name: traefik` | `k -n kube-system describe pod -l app.kubernetes.io/name=traefik` |
| namespace | `kube-system` | the `-n` in my command |
| port name | `metrics` | `-o jsonpath='{.items[0].spec.containers[0].ports}'` |
| path | `/metrics` | the annotations in `describe` |
| where the monitor lives | `monitoring` | `cat .../kube-prometheus-stack/namespace.yaml` |

- Docs pile, two questions: what does a PodMonitor look like, and how does a monitor in `monitoring` find pods in another namespace?
- Answers: Prometheus Operator Getting Started, "Using PodMonitors", for the shape. The PodMonitor API reference for `namespaceSelector`.

**Block D, the databases**

- Me pile: every database's namespace and `cnpg.io/cluster` label, from `k get pods -A --show-labels | grep cnpg`. The port name, from jsonpath on `applications-db-1`.
- Docs pile: which label and port does CloudNativePG expect a PodMonitor to use, and should I use `enablePodMonitor` instead of writing my own?
- Answer: CloudNativePG Monitoring, "Creating a PodMonitor": `cnpg.io/cluster`, port `metrics`, and `enablePodMonitor` is deprecated.

**Block E, Uptime Kuma**

- Me pile: `kind: ServiceMonitor`, name `uptime-kuma`, namespace `uptime-kuma`, port `http` from `kubectl -n uptime-kuma get svc uptime-kuma -o jsonpath='{.spec.ports}'`, and the Secret's name from `grep -A3 "^metadata" secret.yaml`. Looking for the label is also how I found out the Service did not have one of its own.
- Docs pile, three questions: how does Uptime Kuma want the API key sent, what is the ports field called in a ServiceMonitor, and how does a ServiceMonitor point at a Secret?
- Answers: the Uptime Kuma wiki (basic auth, username ignored, key as password). Red Hat's "Sample YAML for Basic authentication" answered the other two in one example: `endpoints`, and `basicAuth` with `name` and `key`.

**Block F, Flux status**

- Me pile: which Flux object types my cluster actually has, from `kubectl get crds | grep fluxcd`. No `image.toolkit.fluxcd.io`.
- Docs pile: how do I get Flux's Ready status into Prometheus now that Flux's own metrics are deprecated, and which parts of the example do I need?
- Answer: Flux docs, "Flux custom Prometheus metrics", "Set up kube-state-metrics", and the example file it links to. Reading it with that second question in mind is how I caught `collectors` and `extraArgs`.

### Why it works for me

The me pile is usually most of the file. Uptime Kuma was the biggest one in this build, and the docs pile was still only three questions. That keeps the docs from feeling like a wall. I know exactly what I am looking for before I open a page.

It also means every value in my files has a reason I can point to. Either I found it in my cluster, or I found it on a specific page. Nothing is in there because a tutorial had it.

## Block A: the selector fix

### The problem

By default, kube-prometheus-stack only reads PodMonitors and ServiceMonitors that have the label `release: kube-prometheus-stack`. Anything else gets ignored. No error, no warning. The monitor sits there and Prometheus never reads it. I wanted to fix this before writing any monitors, so I would not spend an hour wondering why they were not showing up.

Two settings in the chart's values work together:

- `serviceMonitorSelector: {}` is the filter. Empty means take everything.
- `serviceMonitorSelectorNilUsesHelmValues: true` means that if the filter is empty, the chart fills in `release: kube-prometheus-stack` for you.

Setting the second one to `false` stops the chart from filling it in, so the empty filter really does take everything. PodMonitors have the same pair: `podMonitorSelector` and `podMonitorSelectorNilUsesHelmValues`.

The chart's README explains it under the heading "prometheus.io/scrape". It writes the settings as a dotted path, like `prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues`.

### What I changed

`infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml`, under `values:`:

```yaml
  values:
    grafana:
      ...
    prometheus:
      prometheusSpec:
        podMonitorSelectorNilUsesHelmValues: false
        serviceMonitorSelectorNilUsesHelmValues: false
```

There was no `prometheus:` block in my file yet. I added it in the same column as `grafana:`, so both sit inside `values:`.

When I saved, LazyVim's formatter also changed my `grafana:` block from 3-space to 2-space indents. That is why the commit shows more changed lines than the four I added. None of the Grafana values changed.

### Where I got stuck

My first search found `kubelet.serviceMonitor`. It has "serviceMonitor" in the name, but it is for the kubelet's own built-in monitor, how Prometheus logs in to the kubelet over TLS. Wrong setting.

Then I found an example in the Prometheus Operator docs with `kind: Prometheus` and `podMonitorSelector: matchLabels: team: frontend`. That is the operator on its own, not my chart, but it helped me see what the filter actually is.

The real names were on ArtifactHub: kube-prometheus-stack 92.0.0, Default values, searching for `SelectorNilUsesHelmValues`.

I also kept looking for `prometheus:` in my file, but it was not there. I had to write it myself.

The dotted path took me a minute. Each dot is one level deeper. My file already had an example I had not noticed: `grafana.ingress.enabled` is `grafana:`, then `ingress:` under it, then `enabled: true` under that.

The indentation took two tries. After my first shift, the two settings lined up with `prometheusSpec:`, so YAML read them as next to it instead of inside it. I selected both lines again with `V` and `j` and pressed `>` once more. Then they were 1 space in where the rest of the file uses 2, so I added a space to each line.

```bash
git pull
nvim infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml
git add infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml
git commit -m "fix(monitoring): let Prometheus discover all PodMonitors and ServiceMonitors"
git push
```

### Proving it worked

```bash
flux reconcile kustomization monitoring-controllers --with-source
k -n monitoring get prometheus -o jsonpath='{.items[0].spec.podMonitorSelector}{"\n"}'
```

The second command reads the Prometheus object the chart actually built and prints just its PodMonitor filter. Before the fix it would have printed `{"matchLabels":{"release":"kube-prometheus-stack"}}`. After the fix it printed `{}`, so there is no filter anymore.

Commit: `59cf90f`

## Block B: the Flux arrow for `configs/`

### Why

Flux only applies folders that something in `clusters/dev/` points at. `configs/` did not exist yet, and nothing pointed at it. If I had written the Traefik monitor and pushed it, nothing would have happened.

The field that makes one Kustomization wait for another is `dependsOn`. I had used it before in `apps.yaml` for Authentik. The Flux docs explain it on the Kustomization page, in the section "Dependencies": https://fluxcd.io/flux/components/kustomize/kustomizations/

### Step 1: open the file

My first two tries did not open anything:

```
bigcraven@tupac:~/Developer/homelab-kubecraft$ clusters/dev/monitoring.yaml
bash: clusters/dev/monitoring.yaml: Permission denied
bigcraven@tupac:~/Developer/homelab-kubecraft$ cd clusters/dev/monitoring.yaml
bash: cd: clusters/dev/monitoring.yaml: Not a directory
```

A path with no command in front makes bash try to run the file like a program. A YAML file is not a program, so: Permission denied. And `cd` only goes into folders, so it cannot go into a file. The command comes first, then the path.

```bash
nvim clusters/dev/monitoring.yaml
```

### Step 2: copy the `monitoring-controllers` block and sort it

The file already had one Kustomization, `monitoring-controllers`. I copied it below itself, with a `---` line in between. `---` starts a second YAML document in the same file.

Then I went through every line of the copy:

| Field | Stays or changes | Why |
|---|---|---|
| `apiVersion`, `kind`, `namespace` | stays | same kind of object |
| `interval`, `retryInterval`, `timeout`, `prune` | stays | same timing |
| `sourceRef` | stays | same repo, `flux-system-kubecraft` |
| `decryption` | stays | the Uptime Kuma Secret in Block E will be SOPS-encrypted |
| `name` | changes | `monitoring-configs`, named after the folder it deploys, like `monitoring-controllers` |
| `path` | changes | `./infrastructure/monitoring/configs/staging` |
| `dependsOn` | adds | wait for `monitoring-controllers` |

My first draft had `name: monitoring` and `path: ./infrastructure/monitoring/`. The name was too general. The path was worse. It pointed at the whole `monitoring` folder, which includes `controllers/`, so two Kustomizations would both deploy the Prometheus chart and fight over it.

### Step 3: leave the old commented-out lines alone

The top block has these:

```yaml
  # dependsOn:
  #   - name: infra-configs
```

They are left over from the course template. They are not the start of a new Kustomization. They would make `monitoring-controllers` wait on something called `infra-configs`. I left them commented out. If controllers waited on configs and configs waited on controllers, each would wait on the other and neither would ever apply.

### What it ended up as

`clusters/dev/monitoring.yaml`, the new block under the `---`:

```yaml
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: monitoring-configs
  namespace: flux-system
spec:
  interval: 1m0s
  dependsOn:
    - name: monitoring-controllers
  retryInterval: 1m
  timeout: 5m
  sourceRef:
    kind: GitRepository
    name: flux-system-kubecraft
  path: ./infrastructure/monitoring/configs/staging
  prune: true
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

I did not push it yet. The folder in `path` did not exist, and Flux would have marked `monitoring-configs` as failed. Blocks B and C went in one commit, so Flux had a real monitor to apply the first time it read this.

### What broke in nvim

None of this reached the cluster. nvim showed me all of it before I pushed.

LazyVim's autocomplete added `provider` after my `---`. The line said `---provider`, indented. The `---` has to be on its own line, all the way left. I pressed `0` to go to the start of the line, `D` to clear it, `i`, typed `---`, and pressed `Esc` right away. Enter and Tab accept the popup's suggestion, so I do not press either while it is open.

`sops-age` lost its last letter and became `sops-ag`. That is the name of my SOPS key Secret, so Flux would not have been able to decrypt anything. `A` to jump to the end of the line, `e`, `Esc`.

I wrote `path: configs`. Flux starts looking from the top of the repo, so it would look for a `configs` folder there, and there is none. I copied the top block's path and changed `controllers` to `configs`.

I deleted the `dependsOn` lines when I meant to uncomment them. I put them back with `O` on the `retryInterval` line, which opens a new line above it, then typed `dependsOn:`, Enter, `- name: monitoring-controllers`, `Esc`.

Then `dependsOn:` was indented one level deeper than `interval:`. YAML read it as part of `interval`, but `interval` already has a value (`1m0s`), so the file stopped making sense and every color below it went gray. That gray is how I knew. I put my cursor on `dependsOn:`, pressed `V`, then `j` to select both lines, then `<` once to move them left. The colors came back.

The dash under `dependsOn:` ended up lined up with `dependsOn` instead of two spaces in. YAML accepts both, so I left it. Then `dd` on the empty line under it, and `:w`.

![monitoring.yaml with both Kustomizations](images/monitoring-flux-two-kustomizations.png)

### Step 4: look at how `controllers/` is laid out

`configs/` copies the same layout, so I looked at it first:

```bash
cat infrastructure/monitoring/controllers/staging/kustomization.yaml
```

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - kube-prometheus-stack
```

```bash
cat infrastructure/monitoring/controllers/base/kustomization.yaml
```

```
cat: infrastructure/monitoring/controllers/base/kustomization.yaml: No such file or directory
```

That error is not a problem. `base/` has no packing list at the top. Each app gets its own subfolder in `base/` instead.

This file is a different "Kustomization" from the one I just wrote. Same word, two tools:

- The Flux Kustomization (`kustomize.toolkit.fluxcd.io`) is the arrow: "Flux, go to this folder."
- The Kustomize `kustomization.yaml` (`kustomize.config.k8s.io`) is the packing list inside the folder: "here is what is in this box."

```bash
ls -R infrastructure/monitoring/controllers
```

```
infrastructure/monitoring/controllers:
base  staging

infrastructure/monitoring/controllers/base:
kube-prometheus-stack

infrastructure/monitoring/controllers/base/kube-prometheus-stack:
kustomization.yaml  namespace.yaml  release.yaml  repository.yaml

infrastructure/monitoring/controllers/staging:
kube-prometheus-stack  kustomization.yaml

infrastructure/monitoring/controllers/staging/kube-prometheus-stack:
kustomization.yaml  secret.yaml  tls-secret.yaml
```

`-R` lists every folder and everything inside it, all the way down.

### Step 5: make `configs/` and its top packing list

```bash
mkdir -p infrastructure/monitoring/configs/base infrastructure/monitoring/configs/staging
cp infrastructure/monitoring/controllers/staging/kustomization.yaml infrastructure/monitoring/configs/staging/kustomization.yaml
nvim infrastructure/monitoring/configs/staging/kustomization.yaml
```

`cp` is copy. The first path is where it comes from, the second is where it goes. In the copy I changed `kube-prometheus-stack` to `traefik-monitor`, the first monitor folder.

## Block C: Traefik

### Step 1: find the label and the namespace

To write a PodMonitor I need three things: the namespace, a label on the pod, and the name of the metrics port.

```bash
k -n kube-system describe pod -l app.kubernetes.io/name=traefik
```

The part I needed:

```
Labels:               app.kubernetes.io/instance=traefik-kube-system
                      app.kubernetes.io/managed-by=Helm
                      app.kubernetes.io/name=traefik
                      helm.sh/chart=traefik-40.1.3_up40.1.0
                      pod-template-hash=6cd8c7cd89
Annotations:          prometheus.io/path: /metrics
                      prometheus.io/port: 9100
                      prometheus.io/scrape: true
```

Which label to use:

| Label | Use it? | Why |
|---|---|---|
| `app.kubernetes.io/name=traefik` | yes | never changes |
| `app.kubernetes.io/instance` | not needed | `name` already finds the only Traefik pod |
| `app.kubernetes.io/managed-by=Helm` | no | every Helm app has it |
| `helm.sh/chart` | no | changes every time Traefik upgrades, and the monitor would go blind |
| `pod-template-hash` | no | changes every restart |

The pod name (`traefik-6cd8c7cd89-m4ms6`) is no good either. The random part at the end changes every restart.

The `prometheus.io/*` annotations are an old way of saying "scrape me here." kube-prometheus-stack ignores them, which is why Traefik needs a PodMonitor. They did confirm the metrics are at `/metrics` on port 9100.

### Step 2: find the port name

`describe` shows port numbers, not port names. I thought it did. It does not.

```bash
k -n kube-system get pod -l app.kubernetes.io/name=traefik -o jsonpath='{.items[0].spec.containers[0].ports}'
```

```
[{"containerPort":9100,"name":"metrics","protocol":"TCP"},{"containerPort":8080,"name":"traefik","protocol":"TCP"},{"containerPort":8000,"name":"web","protocol":"TCP"},{"containerPort":8443,"name":"websecure","protocol":"TCP"}]
```

`-o jsonpath` pulls out one piece instead of printing everything. `{.items[0].spec.containers[0].ports}` means the first pod, its first container, its port list. Port 9100 is named `metrics`.

My "me" pile:

| What the monitor needs | Value | Where I got it |
|---|---|---|
| label | `app.kubernetes.io/name: traefik` | `describe` |
| namespace the pod is in | `kube-system` | `-n` in my command |
| port name | `metrics` | jsonpath |
| path | `/metrics` | annotations |

### Step 3: write the PodMonitor

Docs pile: Prometheus Operator, Getting Started, section "Using PodMonitors": https://prometheus-operator.dev/docs/developer/getting-started/

```bash
mkdir -p infrastructure/monitoring/configs/base/traefik-monitor
nvim infrastructure/monitoring/configs/base/traefik-monitor/podmonitor.yaml
```

I pasted the docs example. It came with a second object under it, `kind: Prometheus`. I deleted that whole part. It creates a Prometheus, and the chart already made mine. The docs start from nothing, I do not.

Then I changed the PodMonitor:

- `name: example-app` became `traefik`
- added `namespace:` under it. I checked the real name first:

```bash
cat infrastructure/monitoring/controllers/base/kube-prometheus-stack/namespace.yaml
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
```

- deleted `labels: team: frontend`. Block A means I do not need it.
- `app: example-app` became `app.kubernetes.io/name: traefik`. The terminal writes it with `=`. In YAML it is `: `.
- added `namespaceSelector`, lined up with `selector`, with `matchNames:` and one item, `kube-system`. The docs example does not have it, because it assumes the monitor sits next to the app. Mine sits in `monitoring`, and without it Prometheus only looks in its own namespace.

I was not sure I had it right, so I wrote out what each part means:

| Part | Plain English | Value |
|---|---|---|
| `namespaceSelector` | which neighborhood | `kube-system` |
| `selector` | the sign on the house | `app.kubernetes.io/name: traefik` |
| `podMetricsEndpoints` → `port` | which door has the meter | `metrics` |

`infrastructure/monitoring/configs/base/traefik-monitor/podmonitor.yaml`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: traefik
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames:
      - kube-system
  selector:
    matchLabels:
      app.kubernetes.io/name: traefik
  podMetricsEndpoints:
    - port: metrics
```

### Step 4: the base packing list

Every folder Flux reads needs a `kustomization.yaml` listing what is in it. I looked at the one next door:

```bash
cat infrastructure/monitoring/controllers/base/kube-prometheus-stack/kustomization.yaml
```

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - repository.yaml
  - release.yaml
```

The difference from the staging one: a staging list names folders, a base list names the actual files.

```bash
cp infrastructure/monitoring/controllers/base/kube-prometheus-stack/kustomization.yaml infrastructure/monitoring/configs/base/traefik-monitor/kustomization.yaml
nvim infrastructure/monitoring/configs/base/traefik-monitor/kustomization.yaml
```

I added my file, but I left the three old lines in, and I wrote `-podmonitor.yaml` with no space after the dash. Those three files do not exist in my folder, so Flux would fail with file not found. And without the space, YAML does not read it as a list item.

Fix: cursor on `- namespace.yaml`, `3dd` to delete three lines at once, `^` to jump to the dash on `-podmonitor.yaml`, `a`, space, `Esc`, `:wq`.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - podmonitor.yaml
```

### Step 5: the staging packing list

```bash
cat infrastructure/monitoring/controllers/staging/kube-prometheus-stack/kustomization.yaml
```

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: monitoring
resources:
  - ../../base/kube-prometheus-stack/
  - secret.yaml
  - tls-secret.yaml
```

- `namespace: monitoring` puts everything from this folder in `monitoring`.
- `../../base/kube-prometheus-stack/` points back at base. `..` is up one folder. From `staging/kube-prometheus-stack`, up twice lands in `controllers`, then down into `base/kube-prometheus-stack`.
- `secret.yaml` and `tls-secret.yaml` only exist in staging. The Traefik monitor has none.

```bash
mkdir -p infrastructure/monitoring/configs/staging/traefik-monitor
cp infrastructure/monitoring/controllers/staging/kube-prometheus-stack/kustomization.yaml infrastructure/monitoring/configs/staging/traefik-monitor/kustomization.yaml
nvim infrastructure/monitoring/configs/staging/traefik-monitor/kustomization.yaml
```

I deleted the two Secret lines and changed `kube-prometheus-stack` to `traefik-monitor`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: monitoring
resources:
  - ../../base/traefik-monitor/
```

### Step 6: test before pushing

```bash
kubectl kustomize infrastructure/monitoring/configs/staging
```

This follows the same packing lists Flux will (staging → `traefik-monitor` → base → `podmonitor.yaml`) and prints the final YAML, without touching the cluster. If a file or path is wrong, the error names it.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: traefik
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames:
    - kube-system
  podMetricsEndpoints:
  - port: metrics
  selector:
    matchLabels:
      app.kubernetes.io/name: traefik
```

It looks a little different from what I wrote. Kustomize sorts the fields alphabetically and tightens the dashes when it prints. The values are mine.

### Step 7: push and check

```bash
git status
git add clusters/dev/monitoring.yaml infrastructure/monitoring/configs
git commit -m "Add monitoring-configs Kustomization and Traefik PodMonitor"
git push
flux get kustomizations
```

```
monitoring-configs        main@sha1:0562ebeb  False  True  Applied revision: main@sha1:0562ebeb
monitoring-controllers    main@sha1:0562ebeb  False  True  Applied revision: main@sha1:0562ebeb
```

Flux followed the arrow, waited for `monitoring-controllers`, and applied the PodMonitor. That finished Block B.

```bash
kubectl -n monitoring port-forward svc/prometheus-operated 9090
```

At localhost:9090: Status → Target health (older versions call it Targets), filter `traefik`. `podMonitor/monitoring/traefik/0` showed 1/1 up. The `/0` is the first item in my `podMetricsEndpoints` list.

Commit: `0562ebe`

![Traefik target UP in Prometheus](images/monitoring-traefik-target-up.png)

## Block D: the CloudNativePG databases

### Step 1: find the labels

```bash
k get pods -A --show-labels | grep cnpg
```

Every database pod had `cnpg.io/cluster=<cluster name>`:

| Database | Namespace | Label |
|---|---|---|
| applications-db | `applications` | `cnpg.io/cluster: applications-db` |
| scorecard-db | `scorecard` | `cnpg.io/cluster: scorecard-db` |
| wallabag-db | `wallabag` | `cnpg.io/cluster: wallabag-db` |

The `cnpg-cloudnative-pg-...` pod in `cnpg-system` showed up too. That is the operator that manages the databases, not a database, so I skipped it.

Docs pile: CloudNativePG, Monitoring, section "Creating a PodMonitor": https://cloudnative-pg.io/docs/1.30/monitoring. The example matches one label, `cnpg.io/cluster`, and reads the port named `metrics` (9187). The same page says `.spec.monitoring.enablePodMonitor` in the Cluster resource is deprecated, which is why I write these by hand. The docs example also has no namespace parts, because it assumes the monitor sits next to the database. Mine sit in `monitoring`, so they need `namespace` and `namespaceSelector`, same as Traefik.

### Step 2: the first database

One `cnpg-monitor` folder, one file per database, so all the Postgres monitors stay together.

```bash
mkdir -p infrastructure/monitoring/configs/base/cnpg-monitor
cp infrastructure/monitoring/configs/base/traefik-monitor/podmonitor.yaml infrastructure/monitoring/configs/base/cnpg-monitor/applications-db.yaml
nvim infrastructure/monitoring/configs/base/cnpg-monitor/applications-db.yaml
```

| Line | Stays or changes | New value |
|---|---|---|
| `name: traefik` | changes | `applications-db` |
| `namespace: monitoring` | stays | |
| `- kube-system` | changes | `- applications` |
| `app.kubernetes.io/name: traefik` | changes, both sides of the `:` | `cnpg.io/cluster: applications-db` |
| `- port: metrics` | stays | CNPG uses the same port name |

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: applications-db
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames:
      - applications
  selector:
    matchLabels:
      cnpg.io/cluster: applications-db
  podMetricsEndpoints:
    - port: metrics
```

### Step 3: the other two

Every place that says `applications` just needs the other database's name, so I copied the file and used find and replace:

```bash
cp infrastructure/monitoring/configs/base/cnpg-monitor/applications-db.yaml infrastructure/monitoring/configs/base/cnpg-monitor/scorecard-db.yaml
nvim infrastructure/monitoring/configs/base/cnpg-monitor/scorecard-db.yaml
```

```
:%s/applications/scorecard/g
```

`%` is every line, `s` is substitute, `/applications/scorecard/` is find this and replace it with that, `g` is every match on the line, not just the first. Then the same for `wallabag-db.yaml` with `wallabag`.

### Step 4: the packing lists

`base/cnpg-monitor/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - applications-db.yaml
  - scorecard-db.yaml
  - wallabag-db.yaml
```

For staging I did the same as Traefik: made `staging/cnpg-monitor`, copied the Traefik staging `kustomization.yaml` into it, and changed the one word in the `../../base/` line.

```bash
mkdir -p infrastructure/monitoring/configs/staging/cnpg-monitor
cp infrastructure/monitoring/configs/staging/traefik-monitor/kustomization.yaml infrastructure/monitoring/configs/staging/cnpg-monitor/kustomization.yaml
nvim infrastructure/monitoring/configs/staging/cnpg-monitor/kustomization.yaml
```

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: monitoring
resources:
  - ../../base/cnpg-monitor/
```

Last, I added `- cnpg-monitor` to the main list, `infrastructure/monitoring/configs/staging/kustomization.yaml`. A faint gray dash showed up after it. That was autocomplete's ghost suggestion, not real text. `Esc` made it go away.

### Step 5: test, push, check

```bash
kubectl kustomize infrastructure/monitoring/configs/staging
```

Four PodMonitors, sorted alphabetically: `applications-db`, `scorecard-db`, `traefik`, `wallabag-db`.

```bash
git add infrastructure/monitoring/configs
git commit -m "Add CloudNativePG PodMonitors"
git push
```

### What confused me

I filtered Target health for `cnpg`, and the databases did not show. So first I checked the port name was not the problem:

```bash
kubectl -n applications get pod applications-db-1 -o jsonpath='{.spec.containers[0].ports}'; echo
```

```
[{"containerPort":5432,"name":"postgresql","protocol":"TCP"},{"containerPort":9187,"name":"metrics","protocol":"TCP"},{"containerPort":8000,"name":"status","protocol":"TCP"}]
```

`metrics`, same as my monitors. The `; echo` just adds a new line at the end so my prompt does not land on the same line.

Then I asked Prometheus directly, in the Query tab:

```
up{namespace=~"applications|scorecard|wallabag"}
```

`up` is a number Prometheus records for every target it tries. `=~` means match this pattern, and `|` means or. All three came back `1`. They were up the whole time. The Target health filter just was not showing them.

`1` means Prometheus reached it. `0` means it found the target but could not reach it. An empty result means Prometheus has not picked up the monitor at all.

Commit: `0af7f56`

![up query showing all three databases at 1](images/monitoring-cnpg-up-query.png)

## Block E: Uptime Kuma

Uptime Kuma has a `/metrics` page, but it is locked. Once you create an API key, it uses basic auth: it ignores the username and uses the API key as the password. So I needed three things: the key, an encrypted Secret to hold it, and a ServiceMonitor that sends it.

### 1. Make the API key

In Uptime Kuma, Settings → API Keys → Add API Key. I named it `prometheus` and did not set an expiry. If it expired, Prometheus would stop getting uptime data without telling me, and the status page would go stale.

![Uptime Kuma API key page](images/monitoring-uptime-kuma-api-key.png)

### 2. Hold the key in a hidden variable

```bash
read -s KUMA_KEY
```

Press Enter, then paste the key on the empty line and press Enter again. Nothing shows on screen.

```bash
echo ${#KUMA_KEY}
```

This prints how long the key is, not the key itself. Mine was `44`.

### 3. Create the Secret and encrypt it

```bash
mkdir -p infrastructure/monitoring/configs/staging/uptime-kuma-monitor
kubectl create secret generic uptime-kuma-metrics --namespace=monitoring --from-literal=username= --from-literal=password="$KUMA_KEY" --dry-run=client -o yaml > infrastructure/monitoring/configs/staging/uptime-kuma-monitor/secret.yaml
sops --age=$AGE_PUBLIC --encrypt --encrypted-regex '^(data|stringData)$' --in-place infrastructure/monitoring/configs/staging/uptime-kuma-monitor/secret.yaml
grep -E "recipient|password" infrastructure/monitoring/configs/staging/uptime-kuma-monitor/secret.yaml
unset KUMA_KEY
```

The Secret goes in `monitoring` because the ServiceMonitor that uses it lives there, and a ServiceMonitor can only read Secrets in its own namespace.

After encrypting, the password starts with `ENC[` and the recipient is my cluster's age key. `username: ""` stays in plain text. SOPS does not encrypt empty values, and there is nothing secret about it anyway.

### 4. Find the Service

This monitor points at a Service instead of pods. Uptime Kuma already has a Service, and `/metrics` is on the same web port, so a ServiceMonitor was the simpler choice. If the pod gets replaced, the Service still finds the new one.

```bash
kubectl get svc -A --show-labels | grep -i kuma
```

```
uptime-kuma  authentik-server  ExternalName  ...  kustomize.toolkit.fluxcd.io/name=apps,kustomize.toolkit.fluxcd.io/namespace=flux-system
uptime-kuma  uptime-kuma       ClusterIP     ...  kustomize.toolkit.fluxcd.io/name=apps,kustomize.toolkit.fluxcd.io/namespace=flux-system
```

The namespace is `uptime-kuma`, the Service is `uptime-kuma`, and it is on port 80. The problem was the labels. The Service only had the two that Flux adds, and `authentik-server` in the same namespace has the exact same two. A ServiceMonitor finds Services by label, so it had no way to tell them apart.

```bash
kubectl -n uptime-kuma get svc uptime-kuma -o jsonpath='{.spec.ports}'; echo
```

```
[{"name":"http","port":80,"protocol":"TCP","targetPort":"http"}]
```

The port is named `http`.

### 5. Give the Service its own label

I decided to add my own label to the Service instead of using Flux's. Flux's labels would have worked for now, since `authentik-server` is an ExternalName with no pods behind it. But any Service I add to that namespace later would get picked up too.

```bash
grep -rl "kind: Service$" apps | xargs grep -l "uptime-kuma"
```

The `$` means end of line, so this finds `kind: Service` and skips `ServiceAccount` and `ServiceMonitor`. It found `apps/base/uptime-kuma/service.yaml`.

```yaml
metadata:
  name: uptime-kuma
  labels:
    app.kubernetes.io/name: uptime-kuma
```

### 6. The ServiceMonitor

I used the Traefik files as my starting point:

```bash
mkdir -p infrastructure/monitoring/configs/base/uptime-kuma-monitor
cp infrastructure/monitoring/configs/base/traefik-monitor/podmonitor.yaml infrastructure/monitoring/configs/base/uptime-kuma-monitor/servicemonitor.yaml
cp infrastructure/monitoring/configs/base/traefik-monitor/kustomization.yaml infrastructure/monitoring/configs/base/uptime-kuma-monitor/
cp infrastructure/monitoring/configs/staging/traefik-monitor/kustomization.yaml infrastructure/monitoring/configs/staging/uptime-kuma-monitor/
```

From what I had already found, I knew `kind: ServiceMonitor`, the name `uptime-kuma`, the namespace `uptime-kuma`, the label `app.kubernetes.io/name: uptime-kuma`, and the port `http`.

I had to look up two things: what the ports field is called in a ServiceMonitor, and how to point it at the Secret. Both are in one example in Red Hat's OpenShift monitoring docs, "Sample YAML for Basic authentication". It is the same Prometheus Operator ServiceMonitor I use. In `basicAuth`, `name:` is the Secret's name and `key:` is the field inside the Secret.

To get the Secret's name, I printed the top of the file. Only the data is encrypted, so the name is readable:

```bash
grep -A3 "^metadata" infrastructure/monitoring/configs/staging/uptime-kuma-monitor/secret.yaml
```

`infrastructure/monitoring/configs/base/uptime-kuma-monitor/servicemonitor.yaml`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: uptime-kuma
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames:
      - uptime-kuma
  selector:
    matchLabels:
      app.kubernetes.io/name: uptime-kuma
  endpoints:
    - port: http
      basicAuth:
        username:
          key: username
          name: uptime-kuma-metrics
        password:
          key: password
          name: uptime-kuma-metrics
```

`key: password` is not the actual password. It tells Prometheus which field in the Secret to read.

### 7. The packing lists

- In `base/uptime-kuma-monitor/kustomization.yaml`, I changed `podmonitor.yaml` to `servicemonitor.yaml`. The list has to match the file that is actually in the folder.
- In `staging/uptime-kuma-monitor/kustomization.yaml`, I changed `../../base/traefik-monitor/` to `../../base/uptime-kuma-monitor/` and added `- secret.yaml` on the next line.
- In `staging/kustomization.yaml`, I added `- uptime-kuma-monitor`.

```bash
kubectl kustomize infrastructure/monitoring/configs/staging
```

The output had the Secret (password still `ENC[...]`), the four PodMonitors and the new ServiceMonitor.

### What broke

The first time, I put the key on the same line as `read -s`. Bash took the key as the variable name, and since it has dashes in it, I got `not a valid identifier`. Bash saves every line to history, even ones that fail. So the one thing I was trying to keep out of my history went straight into it. I deleted that key in Uptime Kuma and made a new one. The right way is two separate steps: `read -s KUMA_KEY`, Enter, then paste.

The second time, I pasted the wrong thing at the hidden prompt. You cannot see what you pasted, so there is no way to check. I ran `unset KUMA_KEY` and did `read -s` again.

I put the label on the same line as `labels:`. `labels: app.kubernetes.io/name: uptime-kuma` has two colons on one line, and that is not valid YAML. The label goes on the next line, two spaces further in.

When I renamed `podMetricsEndpoints:` to `endpoints:`, it ended up two spaces too far left. `endpoints`, `selector` and `namespaceSelector` all belong to `spec:`, so they have to line up exactly. I fixed it with `>>` on that line.

![ServiceMonitor with endpoints lined up](images/monitoring-uptime-kuma-servicemonitor.png)

### 8. Push and check

```bash
git add apps/base/uptime-kuma/service.yaml infrastructure/monitoring/configs
git commit -m "Add Uptime Kuma ServiceMonitor with basic auth and Service label"
git push
flux reconcile kustomization monitoring-configs --with-source
kubectl -n monitoring get servicemonitors
```

```
up{namespace="uptime-kuma"}
```

It came back `1`. Commit: `da57419`

## Block F: Flux status

### Why

The status page needs to show whether each deployment is healthy. Flux used to export `gotk_reconcile_condition` on its own, but that is deprecated now. The current way is to set up kube-state-metrics, which already comes with kube-prometheus-stack, so it reads Flux's objects and turns their Ready status into a metric called `gotk_resource_info`.

### Where the config came from

The Flux docs page "Flux custom Prometheus metrics", section "Set up kube-state-metrics", links to an example file, `kube-state-metrics-config.yaml`, in the `fluxcd/flux2-monitoring-example` repo. It has three parts:

- `rbac.extraRules`, which gives kube-state-metrics permission to list and watch Flux objects
- `customResourceState`, which describes how each Flux object becomes a `gotk_resource_info` row
- `collectors: []` and `extraArgs: --custom-resource-state-only=true`

### The gotcha

I did not copy `collectors` or `extraArgs`. Together, those two tell kube-state-metrics to only report Flux objects and stop reporting pods, nodes and deployments. That would break kube-prometheus-stack's own dashboards and anything I build in Grafana later. Copy the whole example, and Flux status shows up while everything else disappears.

### Only the Flux types I actually have

A CRD (Custom Resource Definition) is how a tool teaches Kubernetes a new kind of object. Flux's CRDs are what let `kubectl` understand Kustomization, HelmRelease and the rest.

```bash
kubectl get crds | grep fluxcd
```

There was no `image.toolkit.fluxcd.io`, because I do not run Flux's image controllers. The docs say you can take that group out if you do not use them, so I removed the image API group, its three resources and its three metric entries. My cluster also has `externalartifacts`, which is newer than the example, so I left that out.

### How I edited it

The config goes in `release.yaml` as a new `kube-state-metrics:` block under `values:`, in the same column as `grafana:` and `prometheus:`.

My first try was pasting it straight into `release.yaml` and cutting from there. That went badly. I threw it out:

```bash
git restore infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml
```

That only throws away uncommitted changes to that one file. My Block A fix was already committed, so it stayed.

What worked was a scratch file outside the repo. I made the cuts there by line number, then added the result to the end of `release.yaml`.

```bash
nvim /tmp/ksm.yaml
```

I pasted the example, then cut from the bottom up so each cut did not change the line numbers of the ones above it:

```
:224,277d      the three image metric entries
:27,29d        the three image resources in rbac
:15d           the image API group in rbac
:2,7d          the comment, collectors and extraArgs
:%s/^/    /    add 4 spaces to every line, to sit under values:
:wq
```

Then I checked that the cuts worked. Both of these should print `0`:

```bash
grep -c image /tmp/ksm.yaml
grep -c collectors /tmp/ksm.yaml
```

Then I added it to the end of `release.yaml`. Two `>` signs add to the end of the file. One `>` would replace the whole file.

```bash
cat /tmp/ksm.yaml >> infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml
git diff --stat
```

It showed `213 insertions(+)` and no deletions, so the append worked and nothing else changed.

```bash
sed -n '44,60p' infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml
```

That printed the spot where the old part ends and the new part starts, and `kube-state-metrics:` lined up under `prometheus:`.

```bash
kubectl kustomize infrastructure/monitoring/controllers/staging > /dev/null && echo OK
```

This builds everything without printing it, and only says `OK` if the YAML is valid.

### What broke

I typed `15d` and it went into the file as text instead of running as a command. The `:` has to show up at the bottom of the screen first. I pressed `Esc`, then `u` to undo.

The Mac's nvim is not set up like the one on Tupac, so there were no line numbers. `:set number` turned them on.

`:%>>` did not shift anything on the Mac. `:%s/^/    /` did the same job by putting four spaces at the start of every line.

After the append, nvim showed `release.yaml` as empty. `git diff --stat` showed the file was fine. When the editor is confusing me, I can check the file with `git diff`, `sed -n` or `cat` instead.

### Push and check

```bash
git add infrastructure/monitoring/controllers/base/kube-prometheus-stack/release.yaml
git commit -m "Add Flux custom resource metrics to kube-state-metrics."
git push
flux reconcile kustomization monitoring-controllers --with-source
flux get helmreleases -n monitoring
```

`kube-prometheus-stack` said `Unknown` while the upgrade was running, then `True` about a minute later.

```
gotk_resource_info
```

There was a row for each Flux object: every Kustomization, the three HelmReleases, the GitRepositories, HelmCharts and HelmRepositories. All of them had `ready="True"`.

Two of the labels look alike. `namespace="monitoring"` is where kube-state-metrics runs, so it is the same on every row. `exported_namespace` is where the Flux object lives, and that is the one to filter on.

Last, I checked that the normal metrics still worked:

```
kube_pod_info
```

It returned a row for every pod on all three nodes.

Commit: `11bf10e`

![gotk_resource_info rows in Prometheus](images/monitoring-gotk-resource-info.png)

## Decisions

| Decision | Why |
|---|---|
| Started every new file from a copy of one that already works in my repo | it already has my `sourceRef`, my `decryption` and my layout, and it is proven. I read every line of the copy before keeping it |
| Selector fix instead of adding `release: kube-prometheus-stack` to every monitor | one change, and I never have to remember the label |
| Separate `monitoring-configs` Kustomization with `dependsOn: monitoring-controllers` | the monitors cannot go on until the chart installs the CRDs |
| All monitors in `monitoring`, reaching out with `namespaceSelector` | one place to look, next to Prometheus |
| Folder names end in `-monitor` | so I do not mix them up with the apps |
| One `cnpg-monitor` folder, one file per database | a new database is one new file and one line in the packing list |
| PodMonitors for Traefik and CNPG, ServiceMonitor for Uptime Kuma | Traefik and CNPG do not have their metrics port on a Service. Uptime Kuma serves `/metrics` on its existing Service |
| My own label on the Uptime Kuma Service | Flux's labels are shared with `authentik-server` and anything I add later |
| No expiry on the Uptime Kuma API key | if it expires, the uptime data stops without any warning |
| `read -s` for the key, SOPS for the Secret, Secret in `staging/` | keeps it out of my history and out of Git in plain text, and it belongs to this cluster |
| Left `collectors` and `extraArgs` out of Flux's example | keeps all the normal kube-state-metrics metrics |
| Left out the image API group | I do not run Flux's image controllers |
| `kubectl kustomize` before every push | catches broken YAML and wrong packing lists on my machine |
| `up{...}` in Query to prove targets | the Target health filter did not show my database targets |

## Health check

```bash
flux get kustomizations
flux get helmreleases -n monitoring
kubectl -n monitoring get podmonitors,servicemonitors
kubectl -n monitoring port-forward svc/prometheus-operated 9090
```

Then go to localhost:9090 and run these in Query:

```
up{namespace=~"applications|scorecard|wallabag|uptime-kuma"}
up{namespace="kube-system", pod=~"traefik.*"}
gotk_resource_info{ready!="True"}
kube_pod_info
```

- `monitoring-controllers` and `monitoring-configs` should both be `READY True`.
- Every `up` row should be `1`.
- `gotk_resource_info{ready!="True"}` should come back empty. Anything that shows up is a Flux object that is not Ready.
- `kube_pod_info` should return rows. If it is empty, kube-state-metrics has been switched to Flux-only mode.

`Ctrl+C` stops the port-forward.

## Commits

| Commit | What |
|---|---|
| `59cf90f` | Selector fix (Block A) |
| `0562ebe` | `monitoring-configs` Kustomization and Traefik PodMonitor (Blocks B, C) |
| `0af7f56` | CloudNativePG PodMonitors (Block D) |
| `da57419` | Uptime Kuma ServiceMonitor with basic auth and Service label (Block E) |
| `11bf10e` | Flux custom resource metrics in kube-state-metrics (Block F) |

## Command cheat sheet

| Command | What it does | When I use it |
|---|---|---|
| `nvim <file>` | open a file to edit | a path alone tries to run the file, and `cd` only works on folders |
| `ls -R <folder>` | every folder and file inside, all the way down | seeing a layout before copying it |
| `cat <file>` | print a file | reading a file I am about to copy |
| `cp <from> <to>` | copy a file | starting a new file from one I already have |
| `k -n <ns> describe pod -l <label>` | full details of the pods with that label | finding an app's labels |
| `k -n <ns> get pod -l <label> -o jsonpath='{.items[0].spec.containers[0].ports}'` | just the container ports, with their names | `describe` does not show port names |
| `k get pods -A --show-labels \| grep <word>` | every pod with its labels, filtered | finding a label across namespaces |
| `kubectl get svc -A --show-labels \| grep -i <word>` | every Service with its labels | finding the Service for a ServiceMonitor |
| `kubectl -n <ns> get svc <name> -o jsonpath='{.spec.ports}'; echo` | a Service's ports with names | getting the port name for a ServiceMonitor |
| `grep -rl "kind: Service$" apps \| xargs grep -l "<word>"` | finds the Service file for an app | changing a Service I did not write recently |
| `k -n monitoring get prometheus -o jsonpath='{.items[0].spec.podMonitorSelector}{"\n"}'` | the PodMonitor filter Prometheus is actually using | proving the selector fix worked (`{}` = no filter) |
| `kubectl get crds \| grep fluxcd` | which Flux object types exist on the cluster | deciding what kube-state-metrics should read |
| `read -s VAR`, then paste on the next line | stores a secret without showing it or saving it to history | API keys, tokens |
| `echo ${#VAR}` | the length of a variable, not its value | checking a secret variable is not empty |
| `unset VAR` | deletes a variable | when I am done with a secret, or stored the wrong thing |
| `kubectl create secret generic ... --dry-run=client -o yaml > file` | builds a Secret file without touching the cluster | making a Secret to encrypt and commit |
| `sops --age=$AGE_PUBLIC --encrypt --encrypted-regex '^(data\|stringData)$' --in-place file` | encrypts only the data in a Secret | right after creating a Secret file |
| `grep -A3 "^metadata" file` | the metadata part of a file | reading an encrypted Secret's name |
| `kubectl kustomize <folder>` | builds the final YAML locally | before every push |
| `kubectl kustomize <folder> > /dev/null && echo OK` | same thing, but just pass or fail | checking a big file is valid |
| `git restore <file>` | throws away uncommitted changes to one file | when an edit gets messy |
| `git diff --stat` | how many lines changed in each file | checking an edit did what I meant |
| `sed -n '44,60p' file` | prints only lines 44 to 60 | looking at one spot without opening an editor |
| `cat a >> b` | adds a to the end of b | appending a block. One `>` overwrites |
| `grep -c <word> file` | counts matching lines | checking a cut worked |
| `flux reconcile kustomization <name> --with-source` | fetches, then re-applies one Kustomization | right after a push |
| `flux get kustomizations` | every Kustomization and whether it is Ready | after every reconcile |
| `flux get helmreleases -n monitoring` | the HelmRelease and whether the upgrade finished | after changing chart values |
| `kubectl -n monitoring get podmonitors` / `servicemonitors` | the monitors that exist | after Flux applies them |
| `kubectl -n monitoring port-forward svc/prometheus-operated 9090` | opens Prometheus at localhost:9090 | checking targets and queries |

nvim: `:set number`, `:224,277d` (delete a range of lines), `:%s/old/new/g` (find and replace), `:%s/^/    /` (indent every line), `>>` (indent one line), `u` (undo), `:q!` (quit without saving).

## How I explain this out loud

**What did you build?**
"I set up kube-prometheus-stack to monitor everything my status page needs. That is Traefik for request rates and errors, each CloudNativePG database, Uptime Kuma's uptime checks, and the Ready status of every Flux object. Each one is a PodMonitor or ServiceMonitor that Flux deploys from Git, and I checked every target with a PromQL query."

**Why were not your monitors being picked up at first?**
"By default, kube-prometheus-stack only selects monitors that have its release label. There is a setting, `serviceMonitorSelectorNilUsesHelmValues`, and when it is true, an empty selector gets that label filled in for you. You do not get an error, the monitors just get ignored. I set it and the PodMonitor version to false, so Prometheus picks up all of them."

**How do you decide between a PodMonitor and a ServiceMonitor?**
"If the metrics port is on a Service, I use a ServiceMonitor, because the Service keeps finding the pod even if it gets replaced. Traefik and CloudNativePG do not have their metrics port on a Service, so those are PodMonitors. Uptime Kuma serves `/metrics` on its normal web Service, so that one is a ServiceMonitor."

**How do you handle the Uptime Kuma API key?**
"I read it into a hidden shell variable so it does not end up in my history. Then I build the Secret with a client-side dry run and encrypt the data with SOPS and age before it goes into Git. The ServiceMonitor uses it for basic auth, and Flux decrypts it inside the cluster."

**How do you monitor Flux itself?**
"Flux deprecated its own resource metrics, so I set up kube-state-metrics to read the Flux objects and export `gotk_resource_info` with a `ready` label. Flux's example runs kube-state-metrics in custom-resource-only mode, which would have turned off all the normal pod and node metrics. I left those lines out and checked that `kube_pod_info` still returned data."

**How do you write a new manifest?**
"I almost never start from a blank file. I copy one that already works in my repo, because it already has my source name, my SOPS decryption and my folder layout. Then I go through every line and decide if it stays or changes. For this build, one Traefik PodMonitor turned into five monitors that way. The risk is leftovers, like a packing list still naming files that are not in the folder, so I read every line and run `kubectl kustomize` before I push."

**How do you figure out what goes in a new manifest?**
"I sort every value into two piles. The first is what I can find in my own cluster, like labels, namespaces and port names, with `kubectl describe` or jsonpath. The second is what depends on how the tool works, and I turn each of those into one question and look it up on a specific docs page. For the Uptime Kuma ServiceMonitor, almost everything came from my cluster, and the docs part was three questions."

**Tell me about something that broke.**
"I was adding a ServiceMonitor for Uptime Kuma, and its Service only had the labels Flux adds. Another Service in the same namespace had the exact same labels, so the selector could not tell them apart. I added my own `app.kubernetes.io/name` label to the Service so the monitor matches only that one."

**How do you know a target is really up?**
"I query `up` in Prometheus. 1 means it scraped successfully, 0 means it tried and failed, and no result means Prometheus does not know about it. The Target health page did not show my database targets even though they were up, so I trust the query."

## Things to know about this setup

- If a new monitor does not show up, check `flux get kustomizations` first. `monitoring-configs` waits for `monitoring-controllers`.
- The Uptime Kuma key never expires. If I ever delete it in Uptime Kuma, Prometheus cannot log in and `up{namespace="uptime-kuma"}` drops to `0`. To fix it, make a new key, redo Block E steps 2 and 3, and push.
- Nothing new in the `uptime-kuma` namespace will get picked up by accident, because the ServiceMonitor matches my own label.
- If I ever install Flux's image controllers, I need to add `image.toolkit.fluxcd.io` back into kube-state-metrics' `rbac` and `customResourceState`.
- Filter Flux queries on `exported_namespace`, not `namespace`.
- homelab-brasil runs on this same cluster and uses this same Prometheus. Its database monitor lives in the homelab-brasil repo.

## Links

- kube-prometheus-stack on ArtifactHub, version 92.0.0 → Default values, search `SelectorNilUsesHelmValues`: https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack
- kube-prometheus-stack README, "prometheus.io/scrape": https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/README.md
- Prometheus Operator Getting Started, "Using PodMonitors": https://prometheus-operator.dev/docs/developer/getting-started/
- Prometheus Operator API reference (PodMonitor, ServiceMonitor): https://prometheus-operator.dev/docs/api-reference/api/
- CloudNativePG Monitoring, "Creating a PodMonitor": https://cloudnative-pg.io/docs/1.30/monitoring
- Uptime Kuma API keys and metrics auth: https://github.com/louislam/uptime-kuma/wiki/Internal-API
- ServiceMonitor basic auth example (Red Hat, "Sample YAML for Basic authentication"): https://docs.redhat.com/zh-cn/documentation/openshift_dedicated/4/html/monitoring/sample-yaml-basic-auth_configuring-metrics-uwm
- Flux custom Prometheus metrics: https://fluxcd.io/flux/monitoring/custom-metrics/
- Flux's kube-state-metrics example: https://github.com/fluxcd/flux2-monitoring-example/blob/main/monitoring/controllers/kube-prometheus-stack/kube-state-metrics-config.yaml
