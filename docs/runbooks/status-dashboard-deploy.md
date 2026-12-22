# Deploying the status dashboard

This is my runbook for Phase 6 of my status dashboard project.

After Phase 5 I had an image on GHCR and nothing running it. The page only worked on my Mac, and it read the cluster with my own access. In Phase 6 I gave the app its own read-only access, wrote its manifests, had Flux deploy it, and put it on the internet at `status.projectpattie.com`.

It took one day. The first version I put on the internet was an old one, and for about ten minutes the lists, the cards and the chart showed the mockup's numbers. That is in Step 6.5.

These are the commands I ran, in the order I ran them, with what I got back and what I got wrong.

## Before I start a session

I work in two repos in this phase, and mixing them up cost me twice in Step 6.7:

| Repo | Folder on my Mac | What I change there |
|---|---|---|
| homelab-kubecraft | `~/Developer/homelab-kubecraft` | the manifests, the staging list, the tunnel |
| status-dashboard | `~/Developer/status-dashboard` | `apps.yaml` and the page |

## Step 6.1: read-only access

On my Mac the app uses my kubeconfig, so it can do anything I can do. In the cluster it gets its own access, and it only needs to read three things: nodes, pods and cronjobs.

### Looking for something to copy

I looked at my app folders, and then at Mealie's, because Mealie was the pattern I used for this whole phase:

```bash
ls ~/Developer/homelab-kubecraft/apps/base/
ls ~/Developer/homelab-kubecraft/apps/base/mealie/
```

Mealie has `deployment.yaml`, `kustomization.yaml`, `namespace.yaml`, `service.yaml` and `storage.yaml`, plus an `nginx-mealie.yaml` I did not use. No ServiceAccount. So I searched the whole repo for one:

```bash
grep -rln "kind: ServiceAccount" ~/Developer/homelab-kubecraft --include=*.yaml
```

`-r` looks in every folder, `-l` prints only file names, and `--include=*.yaml` only searches YAML files. Nothing came back. I had never written one.

I made the folder for my app:

```bash
mkdir ~/Developer/homelab-kubecraft/apps/base/status-dashboard
```

### The ServiceAccount

```bash
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/serviceaccount.yaml
```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: status-dashboard
  namespace: status-dashboard
```

I think of this as the app's badge. It has a name on it and it does not open anything yet.

After I saved it, I printed it to make sure the file had what I thought it had:

```bash
cat ~/Developer/homelab-kubecraft/apps/base/status-dashboard/serviceaccount.yaml
```

### The ClusterRole

This one says what the badge is allowed to do.

```bash
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/clusterrole.yaml
```

I started from the ClusterRole example on the Kubernetes RBAC page and pasted it in exactly how it was. That example is called `secret-reader`, and it reads secrets. So this is what I changed:

| Line in the example | Mine | Where I got it |
|---|---|---|
| `name: secret-reader` | `status-dashboard` | me |
| `resources: ["secrets"]` | `["nodes","pods"]` | the same names I use with `kubectl get` |
| `verbs: ["get", "watch", "list"]` | `["get", "list"]` | me. The app does not need `watch` |
| nothing | a second rule for `cronjobs` | cronjobs are `batch/v1`, so they are in the `batch` group |
| the `#` comments | deleted | |

Nodes and pods are in the core group, and the file writes that as `""`. Cronjobs are in `batch`. One rule only covers the groups it names, so I needed two rules.

My first save had three typos in it:

- `"list` with no closing quote
- `-apiGroups` with no space after the dash
- `resouces`

This is the file with those fixed:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: status-dashboard
rules:
- apiGroups: [""]
  resources: ["nodes","pods"]
  verbs: ["get", "list"]
- apiGroups: ["batch"]
  resources: ["cronjobs"]
  verbs: ["get", "list"]
```

There is no `namespace:` line, because a ClusterRole does not live in a namespace. That is also why I could not use a plain Role. A Role covers one namespace, and my nodes are not in any namespace.

### The ClusterRoleBinding

The badge and the list of permissions have the same name, but that does not connect them. This file does.

```bash
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/clusterrolebinding.yaml
```

I was not sure where to find this one. It is on the same RBAC page, under the ClusterRoleBinding example. That example gives access to a Group. The shape for a ServiceAccount is further down, under "Referring to subjects".

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: status-dashboard
subjects:
- kind: ServiceAccount
  name: status-dashboard
  namespace: status-dashboard
roleRef:
  kind: ClusterRole
  name: status-dashboard
  apiGroup: rbac.authorization.k8s.io
```

`subjects` is who gets the access. `roleRef` is which access they get.

I did not push yet. These three files went up with the manifests in Step 6.2.

## Step 6.2: the manifests

I did have something to copy for these. I printed each of Mealie's files, kept what was the same and changed the rest.

### The namespace

```bash
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/namespace.yaml
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: status-dashboard
spec: {}
status: {}
```

`spec` and `status` are empty in Mealie's file too. I kept them so the two files match.

### The deployment

```bash
cat ~/Developer/homelab-kubecraft/apps/base/mealie/deployment.yaml
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/deployment.yaml
```

I needed my image's full name first. On GitHub I went to my profile, Packages, status-dashboard, and the page shows this:

```
docker pull ghcr.io/cravencraven/status-dashboard:latest
```

The name is everything after `docker pull`, without `:latest`. While I was there I opened Package settings and looked at Danger Zone, Change visibility. It is Public, so the cluster can pull it without a login. I did not change anything.

| Mealie's line | Mine | Why |
|---|---|---|
| `mealie` in the labels, name, namespace, selector and container name | `status-dashboard` | |
| `replicas: 1` | deleted | the default is 1 |
| `strategy: type: Recreate` | deleted | Mealie has to stop the old pod first because of its storage. My app has no storage, so the new pod can start first and the page does not go blank |
| nothing | `serviceAccountName: status-dashboard` | this is what puts the badge on the pod |
| Mealie's image | `ghcr.io/cravencraven/status-dashboard:0.1.0` | a version that does not move. `latest` changes on every push. The git tag has a `v` and the image tag does not |
| `containerPort: 9000` | `8000` | my Dockerfile runs `fastapi run main.py` with no port, and the default is 8000 |
| `volumeMounts` and `volumes` | deleted | no storage |

**The Prometheus address is where I got stuck.** On my Mac the app uses `localhost:9090`, because my port-forward answers there. There is no port-forward in the cluster. In Phase 5 I made the address a setting called `PROMETHEUS_URL`, and this file is where it gets its value.

Inside the cluster, a service has an address built like this:

```
http://<service>.<namespace>.svc:<port>
```

My first try was this, under `containerPort`, with no `env:` line above it:

```
http://<service>.status-dashboard.svc:<8000
```

I used my own app's namespace and port. But the app is not calling itself, it is calling Prometheus. All three pieces were in the port-forward command from the earlier phases:

```bash
kubectl -n monitoring port-forward svc/prometheus-operated 9090
```

The namespace is `monitoring`, the service is `prometheus-operated`, and the port is `9090`. I also thought it would be `https`. It is plain `http`, because it never leaves the cluster.

The file as I pushed it:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: status-dashboard
  name: status-dashboard
  namespace: status-dashboard
spec:
  selector:
    matchLabels:
      app: status-dashboard
  template:
    metadata:
      labels:
        app: status-dashboard
    spec:
      serviceAccountName: status-dashboard
      containers:
        - image: ghcr.io/cravencraven/status-dashboard:0.1.0
          name: status-dashboard
          ports:
            - containerPort: 8000
          env:
            - name: PROMETHEUS_URL
              value: http://prometheus-operated.monitoring.svc:9090
```

### The service

```bash
cat ~/Developer/homelab-kubecraft/apps/base/mealie/service.yaml
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: status-dashboard
  namespace: status-dashboard
spec:
  type: ClusterIP
  selector:
    app: status-dashboard         # must match the pod labels in deployment.yaml
  ports:
    - port: 8000         # the port you browse to
      targetPort: 8000   # the port the container listens on
      protocol: TCP
```

The comments came from Mealie's file and I kept them. `ClusterIP` means the address only works inside the cluster, so nothing is open to the outside.

### The kustomization

```bash
cat ~/Developer/homelab-kubecraft/apps/base/mealie/kustomization.yaml
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/kustomization.yaml
```

I took `storage.yaml` off Mealie's list and added my three access files. The first time I saved it, `-serviceaccount.yaml` had no space after the dash, the same mistake I made in the ClusterRole.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - deployment.yaml
  - service.yaml
  - serviceaccount.yaml
  - clusterrole.yaml
  - clusterrolebinding.yaml
```

Flux only applies the files on this list.

### The push that got rejected

```bash
cd ~/Developer/homelab-kubecraft && git status
git add apps/base/status-dashboard
git commit -m "Add status-dashboard manifests with read-only access"
git push
```

GitHub rejected it and said "fetch first". It had a commit my Mac did not have: `157bdaa`, a runbook I had pushed from somewhere else.

```bash
git pull --rebase
git push
```

`--rebase` sets my commit aside, brings down the one I am missing, and puts mine back on top.

Commit: `6f99be5`, seven files.

## Step 6.3: getting Flux to deploy it

The files were on GitHub and nothing was running. A folder in `apps/base` just sits there until something points Flux at it.

### Finding the list

Mealie was already running, so I looked for where Mealie is listed:

```bash
grep -rn "mealie" ~/Developer/homelab-kubecraft/apps --include=kustomization.yaml
```

One match, line 8 of `apps/staging/kustomization.yaml`:

```
  - ../base/mealie
```

That file is the list of apps Flux deploys. `..` means up one folder.

### I added Mealie twice

```bash
nvim ~/Developer/homelab-kubecraft/apps/staging/kustomization.yaml
git diff apps/staging/kustomization.yaml
```

I put my new line under `littlelink`, line 11. Then the diff showed me what I had typed:

```
+  - ../base/mealie
```

Mealie was on the list twice and my app was not on it at all. This was before I committed anything. I changed line 11 and ran the same diff again:

```
@@ -8,6 +8,7 @@ resources:
   - ../base/mealie
   - ../base/ntfy
   - ../base/littlelink
+  - ../base/status-dashboard
   - audiobookshelf
   - scorecard
   - pgadmin
```

### Checking the build before the push

```bash
kubectl kustomize apps/staging > /dev/null && echo "build OK"
```

This builds the whole list on my Mac and does not touch the cluster. `> /dev/null` throws away the YAML it prints, and `&&` only runs the `echo` if the build worked. I got `build OK`.

```bash
git pull
git add apps/staging/kustomization.yaml
git commit -m "Add status-dashboard to staging apps"
git push
```

Commit: `aa49c7a`

I did not want to wait for Flux's timer:

```bash
flux reconcile kustomization apps --with-source
```

`apps` is the name of the Flux Kustomization that holds my apps. `--with-source` makes it pull the newest commit first.

```bash
kubectl get pods -n status-dashboard
```

One pod, `1/1`, `Running`.

### Checking that it can read

Running only told me the container started. I wanted to see real numbers, so I port-forwarded to the service:

```bash
kubectl -n status-dashboard port-forward svc/status-dashboard 8080:8000
```

That sends port 8080 on my Mac to port 8000 on the app. I opened `http://localhost:8080/status` and it looked crazy, because it is the raw data the page reads. What was in it:

| Number | What I got | Where it comes from |
|---|---|---|
| `cpu` | 0.1202 | Prometheus |
| `memory` | 0.3327 | Prometheus |
| `tunnel` | 8 | Prometheus |
| `nodes_ready` / `nodes_total` | 3 / 3 | Kubernetes API |
| `pods_running` | 79 | Kubernetes API |
| `live_apps` | 12 | `apps.yaml` |

No nulls. The Prometheus numbers were real, so the address was right. The Kubernetes numbers were real, so the read-only access worked.

Then I opened `http://localhost:8080` and the page loaded. Ctrl+C stops the port-forward.

## Step 6.4: putting it on the internet

I went through Traefik, the same way Grafana does. The visitor goes from Cloudflare, down the tunnel, to Traefik, and Traefik sends them to my app by the name they typed.

### The Ingress

Jellyfin's Ingress has no Authentik in front of it, and this page is public, so I copied that one:

```bash
cp apps/staging/jellyfin/ingress.yaml apps/base/status-dashboard/ingress.yaml
```

`No such file or directory`. Most likely the command split into two lines when I pasted it. With the full paths it worked:

```bash
cp ~/Developer/homelab-kubecraft/apps/staging/jellyfin/ingress.yaml ~/Developer/homelab-kubecraft/apps/base/status-dashboard/ingress.yaml
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/ingress.yaml
cat ~/Developer/homelab-kubecraft/apps/base/status-dashboard/ingress.yaml
```

When I printed it, two things were wrong:

- The host was `status-dashboard.projectpattie.com`. It should be `status.projectpattie.com`.
- The namespace line was missing. Jellyfin's file does not have one, because its kustomization sets the namespace. Mine does not, so the file needs its own.

I went back in and fixed both:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: status-dashboard
  namespace: status-dashboard
spec:
  ingressClassName: traefik
  rules:
    - host: status.projectpattie.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: status-dashboard
                port:
                  number: 8000
```

Then I added it to my app's list, as the last line:

```bash
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/kustomization.yaml
```

```yaml
  - ingress.yaml
```

### The tunnel route

```bash
nvim ~/Developer/homelab-kubecraft/apps/base/cloudflared/configmap.yaml
```

Two lines, under Grafana's and above the 404 line:

```yaml
    - hostname: status.projectpattie.com
      service: http://traefik.kube-system.svc.cluster.local:80
    - service: http_status:404
```

The tunnel reads this list from the top. The last line catches any address that is not on it, so mine had to go above it.

```bash
kubectl kustomize apps/staging > /dev/null && echo "build OK"
git add apps/base/status-dashboard apps/base/cloudflared/configmap.yaml
git commit -m "Route status.projectpattie.com through the tunnel"
git pull --rebase
git push
```

Commit: `ae544ad`, three files.

### The DNS record

The record needs my tunnel's ID. I went looking for my tunnel on the Tunnels page in the Cloudflare dashboard and could not find it. Grafana's DNS record already has the same value in it, so I got it from there:

1. `projectpattie.com`, DNS, Records.
2. Edit on the `grafana` row.
3. Copy the whole Target, `<tunnel ID>.cfargotunnel.com`.
4. Close, without saving.
5. Add record: type `CNAME`, name `status`, paste the Target, proxy on (orange cloud), TTL Auto.
6. Save.

### Restarting cloudflared

cloudflared does not reload its configmap on its own. I ran these one at a time:

```bash
flux reconcile kustomization apps --with-source
kubectl -n cloudflared rollout restart deployment cloudflared
kubectl -n cloudflared rollout status deployment cloudflared
```

Flux goes first, so the new list is in the cluster before the new pods read it.

I opened `https://status.projectpattie.com` at 9:24 PM and it loaded. CPU 11%, memory 32%, 78 pods, 3/3 nodes, 12 live apps, 0 restarts.

The Cloudflare Tunnel tile said 13/8. I have two tunnel pods with 4 connections each, so it should say 8. I had just restarted them, so most likely the old pods were still being counted. A few minutes later it said 8/8.

## Step 6.5: the old image and the last card

### How I found out it was the wrong version

There was one card left, the one for this page. It needed an entry in `apps.yaml`, and `apps.yaml` is packed inside the image, so it needed a new version. That is when the version I had deployed got compared to the code on GitHub.

`deployment.yaml` said `0.1.0`. I tagged that three days earlier, and 14 commits to the page came after it. They were the commits that put the real numbers in the lists, the cards and the chart. None of them were in the image, so those parts of the public page were still the mockup.

These are the two commands I ran to see it for myself. `9ce585a` was the newest commit before I added the card:

```bash
cd ~/Developer/status-dashboard
git log --oneline v0.1.0..9ce585a
```

The two dots mean "in the second one and not in the first one." 14 commits:

```
9ce585a Frontend: write The Story in the footer
42aa6bb Frontend: show a long dash on the stat tiles when there's no data
7b25f7c Frontend: fix the page title, the health label and Jellyfin's link
c1b28ab Frontend: unknown for the Nodes list and chart label when data is missing
a3ec1f1 Frontend: show unknown when the server can't be reached
0cfff13 Frontend: refresh every 30 seconds, live Updated time, unknown instead of mockup numbers
50dee67 Frontend: fill the CPU chart from /status
7dd11eb Frontend: fill the security checklist from /status
ae319a5 Frontend: fill the Live Applications cards from /status
16f8ae7 Frontend: fill the Brasil cards from /status
c13779d Frontend: fill the Postgres line from /status
e45f1b7 Frontend: fill the Jobs list from /status
1ce7710 Frontend: fill the Services list from /status
1f18dae Frontend: fill the Nodes list from /status
```

```bash
git show v0.1.0:static/index.html | grep -o 'getElementById("[^"]*"' | sort -u
```

`git show v0.1.0:static/index.html` prints the page the way it was in that version. The script puts each live number on the page by its name, and the `grep` pulls out just those names. `sort -u` drops the repeats. 10 names:

```
getElementById("cpu"
getElementById("live_apps"
getElementById("memory"
getElementById("nodes"
getElementById("pill_apps"
getElementById("pill_nodes"
getElementById("pods_running"
getElementById("restarts"
getElementById("tunnel"
getElementById("uptime"
```

Those are the seven tiles and the three pills in the header. Nothing else on the page was live.

The page was giving it away too:

- It said "Updated 12 seconds ago" and stayed on 12. 12 is the mockup's number.
- Services said This page was up 100%, and nothing was checking this page yet.
- The Grafana card said 7 pods. The live count is 1.

The page was like that from about 9:24 to 9:34 PM.

### Adding the card

```bash
cd ~/Developer/status-dashboard && git pull
nvim apps.yaml
```

Three lines under Jellyfin's `description`:

```yaml
  - app: status-dashboard
    title: This page
    description: Live status of the homelab
```

`app` is the label on my pod. `title` has to match the name on the card exactly, with a capital T.

```bash
git add apps.yaml
git commit -m "Add the This page card"
git push
git tag v0.2.0
git push origin v0.2.0
```

Commit: `d75087c`, tag `v0.2.0`. A plain `git push` does not send tags, so the tag gets its own push, and that is what starts the build.

On the Actions page there were two runs. `main` took 1m 8s and `v0.2.0` took 52s. I was looking for a green check and thought they were still going. Mine show a blue circle with a check when they are done.

### Deploying 0.2.0

```bash
cd ~/Developer/homelab-kubecraft && git pull
nvim apps/base/status-dashboard/deployment.yaml
```

One line changed, with no `v`:

```
-        - image: ghcr.io/cravencraven/status-dashboard:0.1.0
+        - image: ghcr.io/cravencraven/status-dashboard:0.2.0
```

```bash
git add apps/base/status-dashboard/deployment.yaml
git commit -m "Update status-dashboard to 0.2.0"
git push
flux reconcile kustomization apps --with-source
kubectl -n status-dashboard rollout status deployment status-dashboard
```

Commit: `8840bd1`

I refreshed the page. 13 live apps where it said 12 before, so the new image was running. CPU 12%, memory 32%, 78 pods, 3/3 nodes, 0 restarts, tunnel 8/8, uptime 99.5%, Postgres 4/4 UP. The lists, the cards and the chart were real this time.

## Step 6.6: the row that said unknown, and my phone

The This page row in the Services list said "unknown", so I was not done. Those numbers come from Uptime Kuma, and I had no monitor for this page. At `https://uptime.projectpattie.com` I clicked Add New Monitor:

| Field | What I put |
|---|---|
| Monitor Type | `HTTP(s)` |
| Friendly Name | `This page` |
| URL | `https://status.projectpattie.com/healthz` |

The page looks each app up by name, so the Friendly Name has to match the page exactly. I saved it, gave it a couple of minutes and refreshed. 100%.

Then I turned the Wi-Fi off on my phone and opened `status.projectpattie.com`, so I was coming in from outside. Everything was correct.

## Step 6.7: the wrong namespace on the card

The This page card said `status ns` in two places. That was left over from the mockup. The namespace is `status-dashboard`.

```bash
nvim ~/Developer/status-dashboard/static/index.html
```

```
:%s#status ns#status-dashboard ns#g
```

Both of them are on line 48, so it needs the `g`. Without it, nvim only changes the first one on the line.

I checked it and got an error:

```bash
grep -o 'status-dashboard ns' static/index.html
```

```
grep: static/index.html: No such file or directory
```

My terminal was in `homelab-kubecraft`. With the full path:

```bash
grep -o 'status-dashboard ns' ~/Developer/status-dashboard/static/index.html
```

```
status-dashboard ns
status-dashboard ns
```

New version:

```bash
cd ~/Developer/status-dashboard
git add static/index.html
git commit -m "Fix the namespace on the This page card"
git push
git tag v0.2.1
git push origin v0.2.1
```

Commit: `08731df`, tag `v0.2.1`. Blue checks on Actions.

Then I did the same thing the other way around. I opened the deployment with a short path:

```bash
nvim apps/base/status-dashboard/deployment.yaml
```

A blank file. Now my terminal was in `status-dashboard`, and that path does not exist there. `:q!`, then the full path:

```bash
nvim ~/Developer/homelab-kubecraft/apps/base/status-dashboard/deployment.yaml
```

I changed `0.2.0` to `0.2.1` on the image line.

```bash
cd ~/Developer/homelab-kubecraft
git add apps/base/status-dashboard/deployment.yaml
git commit -m "Status dashboard image 0.2.1"
git push
flux reconcile kustomization apps --with-source
kubectl -n status-dashboard rollout status deployment status-dashboard
```

Commit: `1b14eba`. It rolled out, and the card says `status-dashboard ns` in both places.

## Decisions I made, and why

| Decision | Why |
|---|---|
| The app gets its own ServiceAccount | on my Mac it had my access, and this page is public |
| `get` and `list` only, on nodes, pods and cronjobs | that is all the page reads |
| ClusterRole, not Role | nodes are not in a namespace |
| A version number in the deployment, not `latest` | I can look at the file and know what is running |
| No `Recreate` | the app has no storage, so the new pod can start before the old one stops |
| Through Traefik, not straight to the app | Traefik counts requests, errors and response times for each app |
| No Authentik in front of it | the page is public |
| Uptime Kuma checks `/healthz`, not `/status` | it does not make the app collect every number each time |

## Time savers and troubleshooting

- **Compare the version I am about to deploy with the code.** `git log --oneline <old tag>..<newest commit>` lists everything that is missing from the image.
- **`git diff` before every commit.** It caught Mealie on the list twice.
- **`kubectl kustomize apps/staging > /dev/null && echo "build OK"`** checks every app's files before the push.
- **To find which list an app is on, search for an app that already works.**
- **A YAML dash needs a space after it.** I got that wrong in two different files.
- **Full paths work from any folder.** Short ones gave me `No such file or directory` once and a blank file once.
- **`git pull` before I start.** I push to homelab-kubecraft from more than one place.
- **Another app's DNS record has the tunnel ID in it.**
- **The tunnel tile can go over 8 right after cloudflared restarts.** It went back by itself.
- **A job can say not OK while it is still running.** Renovate did at 9:00:38 PM, 38 seconds after it started. By 9:24 PM it was OK.
- **On Actions, my finished builds are a blue circle with a check, not green.**

## Health check

```bash
kubectl get pods -n status-dashboard
kubectl -n status-dashboard rollout status deployment status-dashboard
```

- One pod, `1/1`, `Running`.
- `https://status.projectpattie.com` loads, and "Updated" changes when the page refreshes.
- The This page card says Healthy, 1 pod.
- The This page row in Services has a percentage.

## Commits

| Repo | Commit | What |
|---|---|---|
| homelab-kubecraft | `6f99be5` | the access files and the manifests |
| homelab-kubecraft | `aa49c7a` | my app on the staging list |
| homelab-kubecraft | `ae544ad` | the Ingress and the tunnel route |
| status-dashboard | `d75087c`, tag `v0.2.0` | the This page card |
| homelab-kubecraft | `8840bd1` | image 0.2.0 |
| status-dashboard | `08731df`, tag `v0.2.1` | the namespace on the card |
| homelab-kubecraft | `1b14eba` | image 0.2.1 |

## Command cheat sheet

| Command | What it does |
|---|---|
| `grep -rln "<text>" <repo> --include=*.yaml` | which YAML files contain it |
| `grep -rn "<text>" <folder> --include=kustomization.yaml` | which kustomization lists it, with the line number |
| `git diff <file>` | what I changed and have not committed |
| `git pull --rebase` | bring GitHub's commits down and put mine on top |
| `git log --oneline <tag>..<commit>` | commits that came after the tag |
| `git show <tag>:<file>` | a file the way it was at that tag |
| `git tag <version>` then `git push origin <version>` | name a version and send it, which starts the build |
| `kubectl kustomize apps/staging > /dev/null && echo "build OK"` | test the build without touching the cluster |
| `flux reconcile kustomization apps --with-source` | pull and apply now |
| `kubectl get pods -n <namespace>` | the pods in one namespace |
| `kubectl -n status-dashboard port-forward svc/status-dashboard 8080:8000` | open the app at localhost:8080 |
| `kubectl -n cloudflared rollout restart deployment cloudflared` | new pods, which read the new configmap |
| `kubectl -n <namespace> rollout status deployment <name>` | wait until the new pods are up |

## How I explain this out loud

**How did you give the app access to the cluster?**
"I gave the app its own ServiceAccount, with a read-only ClusterRole limited to the three resources it needs, tied together with a ClusterRoleBinding. It is a ClusterRole because nodes are not in a namespace."

**How does it get deployed?**
"GitHub Actions builds the image when I push a version tag. The version is one line in my deployment file. I change it, push it, and Flux applies it."

**Tell me about something that broke.**
"I put my status page on the internet and part of it was still showing mockup numbers. The image was from three days earlier, and 14 commits to the page came after it. I found out when I went to add one more card and needed a new version. `git log` from the old tag to the newest commit shows exactly what was missing. I tagged a new version and changed one line in the deployment."

## Things to know about this setup

- `apps.yaml` and `static/index.html` are packed inside the image. A change to either one needs a new tag and a new number in `deployment.yaml`.
- The app runs as one pod.
- The tunnel's routes only live in `apps/base/cloudflared/configmap.yaml`. The Cloudflare dashboard does not have them.
- The page finds Uptime Kuma's numbers by monitor name. If I rename the `This page` monitor, the row goes back to unknown.

## Links

- Kubernetes, Using RBAC Authorization, ClusterRole example: https://kubernetes.io/docs/reference/access-authn-authz/rbac/#clusterrole-example
- Kubernetes, Using RBAC Authorization, ClusterRoleBinding example: https://kubernetes.io/docs/reference/access-authn-authz/rbac/#clusterrolebinding-example
- Kubernetes, Using RBAC Authorization, Referring to subjects: https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-subjects
- Kubernetes, Deployments, Strategy: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy
- Kubernetes, DNS for Services and Pods: https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- Kubernetes, Define Environment Variables for a Container: https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/
- Kubernetes, Ingress: https://kubernetes.io/docs/concepts/services-networking/ingress/
- Kubernetes, kubectl kustomize: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_kustomize/
- Flux, flux reconcile kustomization: https://fluxcd.io/flux/cmd/flux_reconcile_kustomization/
- Cloudflare Tunnel, Configuration file: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/configuration-file/
- git log, Description: https://git-scm.com/docs/git-log
- git show, Examples: https://git-scm.com/docs/git-show
- Phase 5 runbook: `docs/runbooks/status-dashboard-container.md`
