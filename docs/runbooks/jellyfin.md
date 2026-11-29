# Runbook: Jellyfin

**What this does:** Jellyfin is my media server. Movies and shows live on a PVC, and I watch them in the browser or the Jellyfin apps at `https://jellyfin.<domain>`.

**Where it lives:**
- `apps/base/jellyfin/`: namespace, pvc, deployment, service, kustomization
- `apps/staging/jellyfin/`: ingress, kustomization
- Listed in `apps/staging/kustomization.yaml`
- Tunnel entry in `apps/base/cloudflared/configmap.yaml`
- Homepage tile in `apps/base/homepage/configmap.yaml` (Applications group)

**Secrets:** none in this repo. The Jellyfin admin login is in my password manager.

**Not behind Authentik.** The Jellyfin phone and TV apps talk to the API directly and can't do a forward-auth login. Same call as Vaultwarden. Jellyfin's own login protects it.

---

## Quick facts

| Thing | Value |
|---|---|
| Image | `jellyfin/jellyfin:12.4` |
| Port | 8096 (named `http`). Over 1024, so non-root is fine |
| Runs as | UID/GID 1000 |
| Node | `workload: heavy` (Dell). Transcoding wants the CPU |
| Config | PVC `jellyfin-config`, 5Gi, mounted at `/config` |
| Media | PVC `jellyfin-media`, 50Gi, mounted at `/media`. Moves to the NAS later |
| Cache | `emptyDir`, 10Gi, at `/cache`. Thumbnails and transcode scraps, rebuilds itself |
| Health | `/health` |
| Strategy | Recreate (single PVC app) |

**Version note:** Jellyfin dropped the "10." from its versions. 10.11 was followed by 12.0. Docker tags only go to `X.Y` (`12.4`), there's no `12.4.0`.

---

## 1. Deploy

```bash
cd ~/Developer/homelab-kubecraft
git pull --rebase
```

Always pull first. I work on this repo from more than one machine.

Build check before pushing:

```bash
kubectl kustomize apps/staging/jellyfin | grep -E "^kind"
```

| Part | What it does |
|---|---|
| `kubectl kustomize` | Builds the final YAML locally, the same way Flux will. Sends nothing to the cluster |
| `\|` | Hands the output to the next command |
| `grep -E "^kind"` | Keeps only lines that start with `kind` |

**Expected:** Namespace, Service, PersistentVolumeClaim ×2, Deployment, Ingress. If `kind` and the value show on separate lines, that's just the terminal display.

Make sure it's on Flux's list:

```bash
grep jellyfin apps/staging/kustomization.yaml
```

Prints nothing = not on the list. Add `- jellyfin` under `resources:`.

Then:

```bash
git add apps/base/jellyfin apps/staging/jellyfin apps/staging/kustomization.yaml
git diff --staged
git commit -m "Add: Jellyfin"
git push
flux reconcile kustomization apps --with-source
kubectl get pods -n jellyfin -w
```

Wait for `1/1 Running`. First start takes a while, the image is big.

## 2. Make the admin account before it's public

The setup wizard gives admin to whoever opens it first. So do it over port-forward, before the tunnel entry exists.

```bash
kubectl port-forward -n jellyfin svc/jellyfin 8096:80
```

Open `http://localhost:8096`.

| Wizard screen | What I picked |
|---|---|
| Server name | Left the default. It fills in from the pod name, so it looks random |
| Admin user | Saved in the password manager. My own user can be added later from the dashboard |
| Libraries | Movies → `/media/movies`, Shows → `/media/shows` |
| Remote access | **Allow remote connections: on.** Traffic through Cloudflare counts as remote |
| Automatic port mapping | Off. The tunnel handles it |

Ctrl+C to stop the port-forward.

## 3. Go public

1. Tunnel entry in `apps/base/cloudflared/configmap.yaml`, **above** `- service: http_status:404`:
   ```yaml
   - hostname: jellyfin.<domain>
     service: http://traefik.kube-system.svc.cluster.local:80
   ```
   Check the indent in `git diff`. A bad indent here takes every app down.
2. DNS, from the Mac:
   ```bash
   cloudflared tunnel route dns homelab-kubecraft jellyfin.<domain>
   dig +short jellyfin.<domain>
   ```
3. Push, reconcile, restart the tunnel (it only reads its config on start):
   ```bash
   kubectl rollout restart deploy/cloudflared -n cloudflared
   ```
4. Open `https://jellyfin.<domain>`. Login page = good.

## 4. Homepage tile

In `apps/base/homepage/configmap.yaml`, under **Applications** (not Infra, Infra is what keeps the cluster running):

```yaml
- Jellyfin:
    href: https://jellyfin.<domain>
    description: Media server
    icon: jellyfin.png
    siteMonitor: http://jellyfin.jellyfin.svc.cluster.local/health
```

Push, then:

```bash
kubectl rollout restart deploy/homepage -n homepage
```

Homepage only reads its config on start.

## 5. Uptime Kuma monitor

| Field | Value |
|---|---|
| Monitor Type | **HTTP(s)**. Not Keyword |
| Friendly Name | `jellyfin` |
| URL | `https://jellyfin.<domain>` |
| Notifications | `ntfy homelab` (on by default) |

**Faster:** clone the pgAdmin monitor and change the name and URL.

## 6. Adding media

```bash
kubectl get pods -n jellyfin
kubectl exec -n jellyfin <pod> -- mkdir -p /media/movies
kubectl cp ./Movie.mkv jellyfin/<pod>:/media/movies/
```

Then Dashboard → **Scan All Libraries**.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `bash: apps/staging/jellyfin: Is a directory` | Typed a folder path by itself, so bash tried to run it | Put a command in front: `nvim apps/base/jellyfin/namespace.yaml`. The good news: the folder exists |
| Neovim opens a file finder showing just `jellyfin` | Opened Neovim on a folder, not a file | `Esc`, then `:e apps/base/jellyfin/namespace.yaml` |
| Command just sits there with a `>` | Missing closing quote, bash is waiting for more | Ctrl+C, retype with the quote |
| Ingress can't find the Service | No namespace on the Ingress | `namespace: jellyfin` in `apps/staging/jellyfin/kustomization.yaml` |
| Pushed but nothing deployed | Not in `apps/staging/kustomization.yaml` | Add `- jellyfin`, push, reconcile |
| `! [rejected] main -> main (fetch first)` | Another machine pushed first | `git pull --rebase`, then `git push`. Don't redo the commit |
| Uptime Kuma: `200 - OK, but keyword is not in [Healthy]` | Monitor type was HTTP(s) - Keyword | Change type to plain HTTP(s). 200 is enough |
| Uptime % stuck low after fixing the monitor | Old red checks still in the average | Monitor → **Clear Data** → **Heartbeats** |
| Pod crashes with `permission denied` on `/config` | Volume owned by someone other than UID 1000 | `kubectl logs -n jellyfin deploy/jellyfin`. Remove `securityContext` or fix folder ownership |
| Grep for `503` in Authentik logs shows matches | `503` inside request IDs and timestamps | Check the `"status":` field instead. 302 is a normal login redirect |

## Lessons

- **Set up the admin before going public.** A wizard that hands admin to the first visitor should never be on the internet.
- **`enableServiceLinks: false` on everything new.** Jellyfin reads env vars that start with `JELLYFIN_`, and a Service named `jellyfin` injects `JELLYFIN_PORT=tcp://...`. Same trap as Paperless.
- **Pull before you work.** Multiple machines, one repo.
- **Keep monitors boring.** Plain HTTP(s) with a 200 is enough. All my other monitors are set up that way.
- **One red monitor isn't an outage.** Look at which monitors are red before panicking. Only Jellyfin was red. Everything else was green.

## To do

- [ ] Set Retries to 2 on the Jellyfin monitor (nodes are on WiFi)
- [ ] Move `/media` to the NAS once it's built
- [ ] Look at Intel iGPU transcoding on the Dell
- [ ] Homepage Jellyfin widget (needs an API key in a SOPS secret)
- [ ] Add my own non-admin user
