# Runbook: deploying Wallabag on the homelab, start to finish

This is how I deployed Wallabag into the homelab-kubecraft cluster, from picking the database to a public URL on Homepage. Every file, every command, in the order I ran them, with the check that it worked before the next step. The mistakes are where they happened.

If I had to rebuild Wallabag from nothing, this file is enough.

Cluster context: k3s on three nodes (craventhegreat is the control plane, dell-node and biggie-smalls are workers), Flux v2, two repos on one cluster. This work lives in `CravenCraven/homelab-kubecraft`, reconciled by the Flux GitRepository `flux-system-kubecraft`. Secrets are SOPS with age. Public exposure is the `homelab-kubecraft` Cloudflare tunnel in the `cloudflared` namespace. The CNPG operator is installed from `homelab-brasil`. I worked from `tupac`, in `~/Developer/homelab-kubecraft`.

---

## Contents

0. Step zero: decisions before any YAML
1. Folders and namespace
2. Database: CNPG Cluster
3. Redis
4. PVC for article images
5. Deployment, part one: the skeleton
6. Deployment, part two: env vars
7. Service and base kustomization
8. Staging: the secret
9. Staging: middleware, ingress, kustomization, enabling the app
10. Tunnel entry
11. Commit and push
12. DNS
13. Reconcile, restart the tunnel, watch it come up
14. The one-time install
15. Homepage tile
16. Verification commands
17. Rollback
18. What broke, consolidated
19. Decisions

---

## 0. Step zero: decisions before any YAML

| Question | Answer | Why |
|---|---|---|
| Behind Authentik? | No | Wallabag's phone app and browser extension sign in through its own API. Forward auth blocks that. Same call as Vaultwarden. Wallabag's own login protects it, with sign-ups turned off |
| Database | Postgres, through CNPG | I use Postgres whenever the app supports it. CNPG over a hand-built StatefulSet because the operator makes the password secret for me and has backups built in for later |
| Redis | Yes, now | Only needed for the background import worker (bulk imports). Cheap to add now, no PVC |
| Hostname | `wallabag.projectpattie.com` | Matches the app name |
| Nodes | Database `heavy`, Redis `light`, app `heavy` | Redis is tiny. Wallabag does real work downloading and cleaning up articles |

What the app needs, from the wallabag/docker README on GitHub (github.com/wallabag/docker):

- Image: `wallabag/wallabag`. Tags on Docker Hub. I took `2.6.19`, the newest stable on Nov 27. Skipped `2.7.0-alpha.2`, alpha means unfinished.
- Port: 80
- Images folder: `/var/www/wallabag/web/assets/images`
- Settings are all env vars starting with `SYMFONY__ENV__`
- With an existing empty database, the startup script does not set it up. You set `POPULATE_DATABASE=False` and run `wallabag:install` once by hand. That matters with CNPG, because CNPG creates the database before Wallabag ever starts.

The CNPG docs I used:

- Bootstrap page, "Bootstrap an empty cluster (initdb)": cloudnative-pg.io/documentation/current/bootstrap/
- Scheduling page, for `nodeSelector`: cloudnative-pg.io/documentation/current/scheduling/

---

## 1. Folders and namespace

```bash
cd ~/Developer/homelab-kubecraft
mkdir -p apps/base/wallabag apps/staging/wallabag
```

`apps/base/wallabag/namespace.yaml`, copied from pgAdmin's:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: wallabag
```

What broke: `name:` went in with 1 space. YAML takes it, but every other file uses 2. Fixed so nothing mixed sneaks in later.

---

## 2. Database: CNPG Cluster

Started from my scorecard-db Cluster file. Found it with:

```bash
grep -rl "kind: Cluster" apps/
```

`-r` searches every file under `apps/`, `-l` prints only file names.

`apps/base/wallabag/database.yaml`

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: wallabag-db
  namespace: wallabag
spec:
  instances: 1
  imageName: ghcr.io/cloudnative-pg/postgresql:16
  storage:
    size: 2Gi
    storageClass: local-path
  affinity:
    nodeSelector:
      workload: heavy
  bootstrap:
    initdb:
      database: wallabag
      owner: wallabag
  resources:
    requests:
      memory: 256Mi
      cpu: 100m
    limits:
      memory: 512Mi
```

- `bootstrap.initdb` creates an empty database called `wallabag` owned by a user called `wallabag`.
- CNPG doesn't take a plain `nodeSelector:` at the top of the spec. It goes inside `affinity:`.
- CNPG makes two things I use later without writing them:
  - Secret `wallabag-db-app`: the `wallabag` user's password, key `password`
  - Service `wallabag-db-rw`: always points at the main database pod. `rw` means read-write.

What broke:

- I read "make it 2" (meaning 2 spaces of indent) as "type a 2" and ended up with `nodeSelector: 2`. That makes `nodeSelector` the value 2 instead of a map holding `workload: heavy`. Deleted the `2`.
- `name:` and `namespace:` at 1 space, `workload:` 1 space too deep, trailing spaces after `owner: wallabag` and `nodeSelector:`. `:set list` shows spaces so I could count them. Fixed the rest from Neovim's command line:

  ```
  :%s/^ \(name\|namespace\):/  \1:/
  :%s/\s\+$//
  ```

  The first swaps 1 leading space for 2 on those two lines. The second deletes every trailing space in the file (`\s\+` is one or more spaces, `$` is end of line).

Check:

```bash
kubectl apply --dry-run=client -f apps/base/wallabag/database.yaml
```

`cluster.postgresql.cnpg.io/wallabag-db created (dry run)`. That also proved the cluster knows what a CNPG `Cluster` is, so the operator's types are installed.

---

## 3. Redis

Paperless already runs Redis with no PVC. Found the file:

```bash
grep -il redis apps/base/paperless/*
```

It listed `deployment.yaml`, `kustomization.yaml` and `redis.yaml`. The first two only mention Redis. `redis.yaml` is the one.

```bash
cp apps/base/paperless/redis.yaml apps/base/wallabag/redis.yaml
nvim apps/base/wallabag/redis.yaml
```

Then `:%s/paperless/wallabag/g` and changed the node to `light`.

`apps/base/wallabag/redis.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: wallabag-redis
spec:
  selector:
    app: wallabag-redis
  ports:
    - name: redis
      port: 6379
      targetPort: redis
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wallabag-redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wallabag-redis
  template:
    metadata:
      labels:
        app: wallabag-redis
    spec:
      nodeSelector:
        workload: light
      containers:
        - name: redis
          image: redis:7.4-alpine
          args: ["--save", "", "--appendonly", "no"]
          securityContext:
            allowPrivilegeEscalation: false
          ports:
            - name: redis
              containerPort: 6379
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 256Mi
```

- The Service `selector`, the Deployment `matchLabels` and the pod label all say `app: wallabag-redis`. If any one is different, the Service can't find the pod.
- `targetPort: redis` points at the container port named `redis`.
- `--save "" --appendonly no` means Redis writes nothing to disk. That's why there's no PVC. A restart empties the queue, which is fine for import jobs.
- No `namespace:`. The kustomization stamps it on in section 7.

Check:

```bash
kubectl apply --dry-run=client -f apps/base/wallabag/redis.yaml
```

---

## 4. PVC for article images

Without this, saved article images disappear every time the pod restarts.

```bash
cp apps/base/pgadmin/pvc.yaml apps/base/wallabag/pvc.yaml
```

`apps/base/wallabag/pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wallabag-images
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

No `storageClassName` means the k3s default, `local-path`. local-path stores the files on whichever node the pod lands on first, so the app's `nodeSelector` keeps it on that node.

---

## 5. Deployment, part one: the skeleton

Started from pgAdmin's deployment, because it's also one container with one PVC.

```bash
cp apps/base/pgadmin/deployment.yaml apps/base/wallabag/deployment.yaml
nvim apps/base/wallabag/deployment.yaml
```

Then `:%s/pgadmin/wallabag/g`.

What broke: the find-and-replace was too greedy, and the copy brought pgAdmin's settings with it.

| Leftover | Problem | Fix |
|---|---|---|
| `image: dpage/wallabag4:9.18.0` | Find-and-replace turned `dpage/pgadmin4` into an image that doesn't exist | `wallabag/wallabag:2.6.19` |
| Pod `securityContext` with `runAsUser: 5050`, `runAsGroup: 0`, `fsGroup: 5050` | 5050 is pgAdmin's user. Wallabag's image starts as root to open port 80 and fix folder ownership, then drops to a safer user on its own. Forcing 5050 would crash it | Deleted the block. Kept the container-level `allowPrivilegeEscalation: false` |
| `env:` with `wallabag_DEFAULT_EMAIL`, `wallabag_DEFAULT_PASSWORD`, `wallabag_CONFIG_ENHANCED_COOKIE_PROTECTION` | pgAdmin settings renamed by the replace. Meaningless to Wallabag | Deleted, rebuilt in section 6 |
| Probes on `/misc/ping` | pgAdmin's health page. Wallabag doesn't have it, so the pod would fail its checks forever | Readiness on `/login`, liveness on `tcpSocket` |

Lesson: find-and-replace on a copied file is fine for names. Read every line after, because it also hits things that only look like names. Copy when you're changing values, write fresh when you're changing structure. This file needed structure changes.

Why the two probes are different:

- `readinessProbe` asks "can it take visitors?" If not, Kubernetes holds traffic back but doesn't restart the pod. `/login` with a 30 second delay.
- `livenessProbe` asks "is it dead?" If yes, Kubernetes restarts it. I used `tcpSocket`, which only checks that something is listening on port 80. On first start, `/login` errors until the one-time install runs (section 14). An `httpGet` liveness probe would have kept killing the pod while I tried to run that command.

---

## 6. Deployment, part two: env vars

What broke: pasting the `env:` block into Neovim mangled the indentation again. Wrote the whole file from the shell with a heredoc instead. No editor, nothing to re-indent it:

```bash
cat > apps/base/wallabag/deployment.yaml <<'EOF'
...file...
EOF
```

`cat >` writes everything up to the `EOF` line into the file. The quotes in `'EOF'` stop the shell from changing anything inside.

`apps/base/wallabag/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wallabag
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: wallabag
  template:
    metadata:
      labels:
        app: wallabag
    spec:
      enableServiceLinks: false
      nodeSelector:
        workload: heavy
      containers:
        - name: wallabag
          image: wallabag/wallabag:2.6.19
          securityContext:
            allowPrivilegeEscalation: false
          ports:
            - name: http
              containerPort: 80
          env:
            # Database (CNPG)
            - name: SYMFONY__ENV__DATABASE_DRIVER
              value: pdo_pgsql
            - name: SYMFONY__ENV__DATABASE_HOST
              value: wallabag-db-rw
            - name: SYMFONY__ENV__DATABASE_PORT
              value: "5432"
            - name: SYMFONY__ENV__DATABASE_NAME
              value: wallabag
            - name: SYMFONY__ENV__DATABASE_USER
              value: wallabag
            - name: SYMFONY__ENV__DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: wallabag-db-app
                  key: password
            - name: POPULATE_DATABASE
              value: "False"
            # Redis
            - name: SYMFONY__ENV__REDIS_HOST
              value: wallabag-redis
            - name: SYMFONY__ENV__REDIS_PORT
              value: "6379"
            # Site
            - name: SYMFONY__ENV__DOMAIN_NAME
              value: https://wallabag.projectpattie.com
            - name: SYMFONY__ENV__SERVER_NAME
              value: wallabag
            - name: SYMFONY__ENV__FOSUSER_REGISTRATION
              value: "false"
            - name: SYMFONY__ENV__FOSUSER_CONFIRMATION
              value: "false"
            - name: SYMFONY__ENV__MAILER_DSN
              value: null://null
            - name: SYMFONY__ENV__SECRET
              valueFrom:
                secretKeyRef:
                  name: wallabag-secrets
                  key: SYMFONY__ENV__SECRET
          volumeMounts:
            - name: data
              mountPath: /var/www/wallabag/web/assets/images
          readinessProbe:
            httpGet:
              path: /login
              port: http
            initialDelaySeconds: 30
          livenessProbe:
            tcpSocket:
              port: http
            initialDelaySeconds: 90
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              memory: 512Mi
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: wallabag-images
```

| Setting | Why |
|---|---|
| `strategy: Recreate` | One RWO disk. The old pod has to let go of it before the new one starts |
| `enableServiceLinks: false` | The Paperless lesson. Stops Kubernetes from injecting variables like `WALLABAG_REDIS_PORT=tcp://...` for every Service in the namespace |
| `DATABASE_HOST: wallabag-db-rw` | The CNPG Service. Same namespace, so the short name works |
| `DATABASE_PASSWORD` from `wallabag-db-app` | CNPG's secret. No SOPS for this one |
| `POPULATE_DATABASE: "False"` | CNPG already made the empty database. The startup script won't set up one that exists, so I run the install by hand |
| `REDIS_HOST: wallabag-redis` | The Redis Service from section 3 |
| `DOMAIN_NAME` | The public address. Wallabag builds its links from it |
| `FOSUSER_REGISTRATION: "false"` | Nobody can sign up. It matters because this is on the internet without Authentik |
| `FOSUSER_CONFIRMATION: "false"` and `MAILER_DSN: null://null` | No email server. Turns off confirmation emails and stops it from trying to send mail |
| `SECRET` from `wallabag-secrets` | Random string Wallabag uses to sign logins. My one SOPS secret, section 8 |
| Quotes on `"5432"`, `"false"` | Env values have to be text. Without quotes YAML reads a number or a true/false |

Check:

```bash
kubectl apply --dry-run=client -f apps/base/wallabag/deployment.yaml
```

The dry run doesn't care that the two secrets don't exist yet. It only checks the shape.

---

## 7. Service and base kustomization

`apps/base/wallabag/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: wallabag
spec:
  selector:
    app: wallabag
  ports:
    - name: http
      port: 80
      targetPort: http
```

`apps/base/wallabag/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: wallabag
resources:
  - namespace.yaml
  - database.yaml
  - redis.yaml
  - pvc.yaml
  - deployment.yaml
  - service.yaml
```

`namespace: wallabag` puts everything in this folder into the namespace. That's why Redis, the PVC, the Deployment and the Service have no `namespace:` line.

Check the whole folder the way Flux will build it:

```bash
kubectl kustomize apps/base/wallabag | head -40
```

Every object came out with `namespace: wallabag`.

---

## 8. Staging: the secret

```bash
SECRET=$(openssl rand -hex 32)
cat > apps/staging/wallabag/secret.yaml <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: wallabag-secrets
type: Opaque
stringData:
  SYMFONY__ENV__SECRET: "$SECRET"
EOF
```

- `openssl rand -hex 32` makes a random 64 character string. `SECRET=$( ... )` saves it in a variable.
- `EOF` without quotes this time, so the shell swaps `$SECRET` for the real value.

Placeholder check, then encrypt, then prove it:

```bash
grep -E "paste-|pick-a|CHANGE_ME|\\\$SECRET" apps/staging/wallabag/secret.yaml
sops -e -i apps/staging/wallabag/secret.yaml
grep SYMFONY apps/staging/wallabag/secret.yaml
```

The first prints nothing. The last shows `ENC[AES256_GCM,...`. If I can read the random string, it didn't encrypt and it doesn't get committed.

---

## 9. Staging: middleware, ingress, kustomization, enabling the app

Vaultwarden was the template, because it's public with no Authentik. ZenTao had the `forwarded-proto-https` fix.

`apps/staging/wallabag/forwarded-proto.yaml`

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: forwarded-proto-https
spec:
  headers:
    customRequestHeaders:
      X-Forwarded-Proto: https
```

Cloudflare talks https to the visitor but the tunnel hands Traefik plain http. Without this header, Wallabag thinks visitors came in on http and builds its login redirects with `http://`. ZenTao's installer broke on exactly this.

`apps/staging/wallabag/ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: wallabag
  annotations:
    traefik.ingress.kubernetes.io/router.middlewares: wallabag-forwarded-proto-https@kubernetescrd
spec:
  ingressClassName: traefik
  rules:
    - host: wallabag.projectpattie.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: wallabag
                port:
                  number: 80
```

The annotation format is `<namespace>-<middleware name>@kubernetescrd`. ZenTao chains Authentik after it. Wallabag only has the one.

`apps/staging/wallabag/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: wallabag
resources:
  - ../../base/wallabag
  - secret.yaml
  - forwarded-proto.yaml
  - ingress.yaml
```

Check:

```bash
kubectl kustomize apps/staging/wallabag > /dev/null && echo OK
```

`> /dev/null` throws the output away. `&& echo OK` only prints if the build worked.

Enable it. Checked that the app list is the last thing in the file, then appended:

```bash
tail -3 apps/staging/kustomization.yaml
echo "  - wallabag" >> apps/staging/kustomization.yaml
tail -3 apps/staging/kustomization.yaml
kubectl kustomize apps/staging > /dev/null && echo OK
```

`>>` adds to the end. One `>` would have wiped the file.

---

## 10. Tunnel entry

This is the file where one bad indent took every app down during the pgAdmin build. So I looked first:

```bash
grep -n -B4 "http_status:404" apps/base/cloudflared/configmap.yaml
```

`-B4` shows the 4 lines before the match. `- hostname:` sits at 4 spaces, `service:` at 6, and the catch-all 404 has to stay last.

Inserted above the 404 line with awk instead of an editor:

```bash
awk '/- service: http_status:404/{
  print "    - hostname: wallabag.projectpattie.com"
  print "      service: http://traefik.kube-system.svc.cluster.local:80"
} {print}' apps/base/cloudflared/configmap.yaml > /tmp/cm.yaml && mv /tmp/cm.yaml apps/base/cloudflared/configmap.yaml
```

When awk reaches the 404 line it prints my two lines first, then `{print}` prints every original line. Result goes to a temp file and only replaces the real one if that worked.

Check:

```bash
grep -n -B6 "http_status:404" apps/base/cloudflared/configmap.yaml
git diff apps/base/cloudflared/configmap.yaml
```

Exactly 2 lines with `+`, lined up with `feeds`.

---

## 11. Commit and push

```bash
git status
git add apps/base/wallabag apps/staging/wallabag apps/staging/kustomization.yaml apps/base/cloudflared/configmap.yaml
git status
git commit -m "Add wallabag: CNPG Postgres, Redis, public via tunnel"
git push origin main
```

Added by name, never `git add .`. The repo root still has untracked leftovers (`cnpg_for_specific_namespace.yaml`, `kube-plugin.deb`, `kube-plugin.rpm`, `operator.yaml`, `sre-coding-practice/`).

What broke, twice:

1. **The commit never happened.** Paste trouble ate the commands (section 18). I didn't notice until `kubectl get pods -n wallabag` said `No resources found`. Found it with:

   ```bash
   git log origin/main --oneline -3
   ```

   The top commit was still `fix(commafeed): rotate and encrypt secrets`. Flux had nothing new to apply. Redid the add and commit by typing.

2. **Push rejected:** `! [rejected] main -> main (fetch first)`. GitHub had a commit my laptop didn't: the Uptime Kuma runbook, pushed from my other Mac.

   ```bash
   git fetch origin
   git log --oneline main..origin/main
   git pull --rebase origin main
   git push origin main
   ```

   - `main..origin/main` lists commits on GitHub that aren't on my laptop. One: `docs: add runbook for Getting Uptime Kuma to Actually Tell Me Something`.
   - `--rebase` lifts my commit off, brings theirs in, sets mine back on top. Straight history, no merge commit.
   - `Successfully rebased`, then the push went through.

Rule for working from two Macs: `git pull --rebase origin main` before I start, not after I'm rejected.

---

## 12. DNS

What I ran:

```bash
cloudflared tunnel route dns homelab-kubecraft wallabag.projectpattie.com
```

It said `wallabag.projectpattie.com is already configured to route to your tunnel`. So the record already existed in Cloudflare.

This was the wrong tool. DNS for this tunnel is managed by OpenTofu now (`opentofu/dns.tf`, see `docs/runbooks/opentofu.md`), and `wallabag` isn't in `tunnel_hosts`. The site works, but the record lives outside Git. Adopting it into `dns.tf` is on my task board.

The right way for the next app is the "Add a public app" steps in `opentofu/README.md`: add the hostname to `tunnel_hosts`, `tofu plan` (expect `1 to add`), `tofu apply`, commit with the configmap.

---

## 13. Reconcile, restart the tunnel, watch it come up

```bash
flux reconcile kustomization apps --with-source
kubectl rollout restart deploy/cloudflared -n cloudflared
kubectl get pods -n wallabag -w
```

- The tunnel only reads its config when it starts. No restart, no Wallabag.
- `-w` keeps watching. `Ctrl+C` to stop.

```
NAME                              READY   STATUS    RESTARTS   AGE
wallabag-6ddbbf4b44-mrp22         0/1     Running   0          79s
wallabag-db-1                     1/1     Running   0          64s
wallabag-redis-59cd4b4446-fm2xp   1/1     Running   0          79s
```

Wallabag at `0/1` is expected here. The readiness probe on `/login` can't pass until the install runs. The tcpSocket liveness probe leaves it alone.

---

## 14. The one-time install

```bash
kubectl exec -it deploy/wallabag -n wallabag -- su -c "/var/www/wallabag/bin/console wallabag:install --env=prod" -s /bin/sh nobody
```

- `kubectl exec -it deploy/wallabag` runs a command inside the Wallabag pod. `-it` so I can answer its questions.
- `--` everything after this runs inside the pod.
- `su -c "..." -s /bin/sh nobody` runs it as `nobody`, the user the wallabag/docker README says to use, so the files it creates have the right owner.

Step 1 of 4, system requirements, all OK: `pdo_pgsql`, database connection, database version, `curl_exec`, `curl_multi_init`. That proved the env vars and the CNPG password were right.

Step 2 asked: `It appears that your database already exists. Would you like to reset it? (yes/no) [no]`. Answer `no`. CNPG made it and it's empty. Reset would try to drop and recreate it, and the `wallabag` user isn't allowed to.

Then it asks to create an admin user. Answer yes, and don't use `wallabag` as the username: it's the default, and this site is public. Password goes in Vaultwarden.

```bash
kubectl get pods -n wallabag
```

```
NAME                              READY   STATUS    RESTARTS   AGE
wallabag-6ddbbf4b44-mrp22         1/1     Running   0          4m43s
wallabag-db-1                     1/1     Running   0          4m28s
wallabag-redis-59cd4b4446-fm2xp   1/1     Running   0          4m43s
```

Zero restarts on all three.

---

## 15. Homepage tile

Looked at the Vaultwarden tile first:

```bash
grep -n -B2 -A4 "vault.projectpattie.com" apps/base/homepage/configmap.yaml
```

`- Name:` at 8 spaces, the lines under it at 12. Inserted right after Vaultwarden's icon line:

```bash
awk '{print} /icon: vaultwarden.png/{
  print "        - Wallabag:"
  print "            href: https://wallabag.projectpattie.com"
  print "            description: Read-it-later"
  print "            icon: wallabag.png"
}' apps/base/homepage/configmap.yaml > /tmp/hp.yaml && mv /tmp/hp.yaml apps/base/homepage/configmap.yaml
```

Same trick as the tunnel, but `{print}` first so the new lines land after the match instead of before.

```bash
git diff apps/base/homepage/configmap.yaml
git add apps/base/homepage/configmap.yaml
git commit -m "Add wallabag to homepage"
git push origin main
flux reconcile kustomization apps --with-source
kubectl rollout restart deploy/homepage -n homepage
```

Homepage reads its config at startup, same as cloudflared.

---

## 16. Verification commands

```bash
flux get kustomizations
kubectl get pods,pvc,svc,ingress -n wallabag -o wide
kubectl get cluster wallabag-db -n wallabag
kubectl get secret wallabag-db-app -n wallabag
kubectl logs deploy/wallabag -n wallabag --tail=30
curl -s -o /dev/null -w '%{http_code}\n' https://wallabag.projectpattie.com/login
dig +short wallabag.projectpattie.com @1.1.1.1
```

Password for pgAdmin, if I register this database there:

```bash
kubectl get secret wallabag-db-app -n wallabag -o jsonpath='{.data.password}' | base64 -d; echo
```

Host `wallabag-db-rw.wallabag.svc.cluster.local`, maintenance DB `wallabag`, user `wallabag`.

---

## 17. Rollback

- **Take it off the internet, keep it running:** remove the `wallabag.projectpattie.com` lines from the cloudflared configmap, push, reconcile, `kubectl rollout restart deploy/cloudflared -n cloudflared`.
- **Remove it entirely:** delete `- wallabag` from `apps/staging/kustomization.yaml`, push, reconcile. Flux prunes everything, including the CNPG cluster and the images PVC. Data is gone. Take the Homepage tile and tunnel entry out in the same commit.
- **Undo one bad commit:** `git revert <sha>`, push, reconcile, restart whatever reads a ConfigMap at startup.
- **Start the database over** (bad first boot): `kubectl delete cluster wallabag-db -n wallabag`, reconcile so CNPG builds a fresh one, then rerun section 14.

---

## 18. What broke, consolidated

| Symptom | Cause | Fix |
|---|---|---|
| `nodeSelector: 2` | Read "make it 2" (spaces) as type a 2 | Deleted the `2`. Indent is spaces, never a number in the file |
| 1-space indents, trailing spaces | Hand edits in Neovim | `:set list` to see them, `:%s/\s\+$//` for trailing spaces |
| `image: dpage/wallabag4:9.18.0` | `:%s/pgadmin/wallabag/g` also hit the image name | Read every line after a find-and-replace |
| pgAdmin's `runAsUser: 5050`, env vars and `/misc/ping` probes | Copied file kept pgAdmin's settings | Deleted. Copy for values, write fresh for structure |
| Pasted `env:` block came out mangled | Neovim auto-indent on paste | Whole file written from the shell with `cat > file <<'EOF'` |
| `bash: [200~kubectl: command not found...` | Bracketed paste: the terminal wrapped my paste in invisible markers and bash read them as part of the command | Type it, or `bind 'set enable-bracketed-paste off'` for the session |
| `bash: ux: command not found...` | Same paste problem ate the `fl` in `flux` | Type it |
| `No resources found in wallabag namespace` | The commit never happened | `git log origin/main --oneline -3`, redo the commit |
| `! [rejected] main -> main (fetch first)` | Other Mac pushed a runbook first | `git fetch`, `git log main..origin/main`, `git pull --rebase origin main`, push |
| `already configured to route to your tunnel` | Record already existed. Also the wrong tool, DNS is OpenTofu's job now | Adopt it into `dns.tf` (on my task board) |

---

## 19. Decisions

- **No Authentik.** The phone app and browser extension need Wallabag's API. Registration off instead.
- **CNPG over a StatefulSet.** One short file, CNPG makes the password secret, backups to S3 are built in for when I get there. Cost: a dependency on an operator that lives in my other repo, and the manual install step.
- **Redis now, no PVC.** It only holds a work queue.
- **Liveness on `tcpSocket`, readiness on `/login`.** So the pod survives the window before the install runs.
- **Heredocs and awk over Neovim** for whole files and for the two files where one bad indent breaks other apps (cloudflared and Homepage).
