# Status Dashboard Phase 5: Container and CI Runbook

Phase 5 of the Homelab Status Dashboard. Built Dec 17 to Dec 18, 2026, on my Mac. Revision 2.

This was my first Dockerfile for my own app and my first GitHub Actions workflow. This runbook is what I actually did, in order. The commands are the real ones, the output is what I really got, and every mistake is in here too. It is not a general Docker guide.

## What this phase builds

At the start of this phase, the app only ran on my Mac with `uv run fastapi dev main.py`. At the end:

- The Prometheus address is a setting, so one image works on my Mac and in the cluster.
- The app asks only for the packages it uses, not the whole FastAPI bundle.
- A Dockerfile packs the app into an image, and the image runs on my Mac.
- A GitHub Actions workflow builds the image on every push to `main`, for both CPU types in my cluster, and pushes it to GHCR (GitHub's image store).
- A version tag like `v0.1.0` makes an image tag like `0.1.0` that never changes. Flux will point at that in Phase 6.

Nothing is deployed yet. That is Phase 6.

## The words I use in this runbook

| Word | What it means here |
|---|---|
| Image | My app packed up with everything it needs to run: Python, the packages, `main.py`, `apps.yaml` and the page |
| Container | That image running |
| Dockerfile | The recipe for the image. Each line is one step |
| Environment variable | A name and a value a program is handed when it starts. My app reads one to find Prometheus |
| GHCR | GitHub Container Registry, at `ghcr.io`. Where my images live |
| Workflow | A YAML file in `.github/workflows/`. GitHub runs it for me on every push |
| amd64 and arm64 | The two CPU types. `amd64` is Intel, for craventhegreat and dell-node. `arm64` is ARM, for biggie-smalls |

## The plan

| Step | What it is |
|---|---|
| 5.1 | The Prometheus address becomes a setting |
| 5.2 | Trim the packages |
| 5.3 | Write the Dockerfile |
| 5.4 | Build it and run it on the Mac |
| 5.5 | GitHub Actions workflow: both CPU types, push to GHCR |
| 5.6 | Tag a version and check the image |

Push points: after 5.1, after 5.2, after 5.3 and 5.4 together, and after the workflow. The workflow pushes came more often than planned, because a workflow only runs once GitHub sees it.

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

In 5.4 a fourth tab shows up, because the running container takes over a tab the same way the server does.

---

## Step 5.1: The Prometheus address becomes a setting

### Why

`main.py` had `http://localhost:9090` typed in three places. On my Mac that works, because my port-forward answers on `localhost:9090`. Inside a container, `localhost` means the container itself. My port-forward is not in there, so every Prometheus number would come back empty.

The fix is to move the address out of the code and into a setting the app reads when it starts. The same image can then use one address on my Mac and another in the cluster.

### Learning environment variables first

Before touching `main.py`, I practiced with a made-up setting. This is the example from the Environment Variables guide:

```python
import os
name = os.getenv("MY_NAME", "World")
print(f"Hello {name} from Python")
```

My first try went wrong. I typed it at the `$` prompt:

```
bash: syntax error near unexpected token `('
```

The error starts with `bash:`, so bash was the one complaining. Bash does not read Python. The code has to run inside Python.

How to tell who is listening:

- `$` is bash. `>>>` is Python.
- An error that starts with `bash:` came from bash. A Python error says `Traceback` or names the error, like `NameError`.
- `import`, `print(...)` and `name = something` are Python. `export`, `echo`, `cd` and `$NAME` are bash.
- If a doc shows code and then a line like `python main.py`, the code goes in a file and only that second line goes in the terminal.

So I started Python with a setting in front:

```bash
MY_NAME=Craven uv run python
```

Result: `Python 3.15.2` and the `>>>` prompt. Then the three lines, one at a time, pressing Enter after each. `import os` prints nothing. No output means it worked.

It printed `Hello World from Python`, not my name. I had typed `os.getenv("My_Name", "World")`. Capitals matter. `My_Name` is a different name from `MY_NAME`, so Python did not find it and used the default. There was no error. A wrong name fails quietly.

My second try was `os.getenv("My_Name=Craven" , "World")`. Still `World`. Only the name goes in the quotes. The value was already handed over in the terminal.

With `os.getenv("MY_NAME", "World")` it said `Hello Craven from Python`.

### How Python knows the value

Python does not reach back into the terminal. Every program starts with a list of names and values from whatever started it. That list is its environment.

1. `MY_NAME=Craven` in front of the command adds one line to that list, for that one program.
2. Bash starts `uv` and hands it the list.
3. `uv` starts Python and passes the same list along.
4. `os.getenv("MY_NAME", "World")` looks up `MY_NAME` in the list. If it is there, I get its value. If not, I get `World`.

A container also gets a list like this when it starts. That is how the cluster will hand my app the Prometheus address.

### The change in main.py

The three addresses were:

```
http://localhost:9090/api/v1/query
http://localhost:9090/api/v1/query
http://localhost:9090/api/v1/query_range
```

The front part, `http://localhost:9090`, is where Prometheus is. That changes between my Mac and the cluster. The part from `/api` on is what I am asking for. That stays the same. So only the front part goes in the setting.

Under `import yaml`:

```python
import os
```

My first try was `import os.getenv`. That is wrong. `os` is the toolbox and `getenv` is one tool in it. You import the toolbox. With `import os.getenv`, the app would crash on start.

On a new line under `guest_list = yaml.safe_load(file)`, all the way to the left:

```python
prometheus_url = os.getenv("PROMETHEUS_URL", "http://localhost:9090")
```

| Piece | What it does |
|---|---|
| `prometheus_url =` | Saves the answer under a name the rest of the file can use |
| `os.getenv(` | Looks up a setting |
| `"PROMETHEUS_URL"` | The name of the setting. Always first |
| `"http://localhost:9090"` | The default, used when the setting is not there. Always second |

My first try put the address first, where the name goes. Python would have looked for a setting called `http://localhost...`.

**Why the default is localhost and not the cluster address:** the cluster address only works from inside the cluster. If it were the default, every Prometheus number on my Mac would be empty. The cluster address gets set in Phase 6, in the deployment.

Then the three addresses. Each one replaces the old line:

```python
            f"{prometheus_url}/api/v1/query",          # ask_prometheus
            f"{prometheus_url}/api/v1/query",          # ask_prometheus_per_app
            f"{prometheus_url}/api/v1/query_range",    # ask_prometheus_range
```

The `f` in front means "this text has a value dropped in where the curly braces are."

### What went wrong in nvim

| What I saw | What happened | Fix |
|---|---|---|
| `/guest_list` landed near the bottom of the file | `/` searches down from the cursor. It found where `guest_list` is used, not where it is made | `:1` to go to the top, then `n` for the first match |
| I ended up at the very bottom | Capital `G` goes to the bottom. Lowercase `gg` goes to the top | `:1` |
| Lines 32 and 49 had two addresses each | I typed the new address next to the old one instead of replacing it | `^` to go to the start of the text, then `dtf` (delete up to the letter f) |

Two addresses on one line would not crash. My `except` would catch it and return `None`, so the Services list and the CPU chart would just come back empty. That is why I checked with `/localhost` and `n` until the only match left was the `prometheus_url` line.

![Two addresses on lines 32 and 49](screenshots/05-container/c2-07-old-and-new-address-side-by-side.png)

### Test 1: the default still works

Tab 3 had the port-forward. Starting it again gave `address already in use`, because one was already running. That was fine.

```bash
curl -s localhost:8000/status | grep -oE '"(cpu|services|cpu_chart)":.{0,30}'
```

- `curl -s localhost:8000/status` asks the app for all its numbers, quietly.
- `grep -oE` prints only the parts that match.
- `(cpu|services|cpu_chart)` means any of those three. Each one uses a different function I changed.
- `.{0,30}` also shows up to 30 characters after the name, so I can see the value.

Result: `cpu` 0.1124, `services` starting with paperless at 0.9978, and `cpu_chart` with a first point of 0.1126. All three real.

![Three real numbers](screenshots/05-container/c2-10-curl-three-real-numbers.png)

### Test 2: the setting really gets read

A second copy of the app, handed a wrong address on purpose:

```bash
PROMETHEUS_URL=http://localhost:9999 uv run fastapi dev main.py --port 8001
```

- `PROMETHEUS_URL=...` in front is the same trick as `MY_NAME=Craven`.
- Nothing runs on port 9999, so there is no Prometheus there.
- `--port 8001` keeps this copy away from the real server on 8000.

```bash
curl -s localhost:8001/status | grep -oE '"(cpu|services|cpu_chart)":[^,]*'
```

`[^,]*` means everything up to the next comma. The services came back `null`. That proves the app reads the setting. I did not take a screenshot of this one.

Commit: `Backend: read the Prometheus address from PROMETHEUS_URL` (`ae8c7a0`).

---

## Step 5.2: Trim the packages

### Why

Everything installed ends up in the image. Fewer packages means a smaller image and fewer things to patch.

In Phase 3 I installed `fastapi[standard]`. The `[standard]` part asks for FastAPI's whole recommended bundle. I looked at what it pulled in:

```bash
uv tree --depth 2
```

It shows the packages I asked for and what each one pulled in. `(extra: standard)` means it came from the bundle. There were 72 packages in `uv.lock`, counting the app itself. The bundle brought in things my app never uses, like `fastapi-cloud-cli`, `sentry-sdk` and OpenTelemetry.

![72 packages before trimming](screenshots/05-container/c2-11-uv-tree-72-packages.png)

### The choice

| Option | What it means |
|---|---|
| 1 | Keep `fastapi[standard]` |
| 2 (picked) | Ask only for what the app uses: plain `fastapi`, plus `httpx`, `uvicorn` and `fastapi-cli` by name |

The app needs `httpx` to call Prometheus, `uvicorn` as the server, and `fastapi-cli` for the `fastapi dev` and `fastapi run` commands. Without the bundle, those have to be asked for by name.

`fastapi-cli` already brings `uvicorn` with it. Asking for `uvicorn` by name is not strictly needed. I asked for it by name anyway.

The smaller list should land at about 43 packages in `uv.lock`. Two things to know before doing it:

- `uv add` leaves the old packages installed. Only `uv sync` takes them out. Without the sync, the server would start even if something was missing, so a test would prove nothing.
- `uv remove fastapi` then `uv add fastapi` also works, but it moved FastAPI from 0.165.2 to 0.168.3. Editing the file kept every version the same.

One correction: `opentelemetry-sdk` and its exporters go away, but `opentelemetry-api` stays. Plain FastAPI needs it.

### The steps

1. In `pyproject.toml`, this line replaces the old one:

   ```
   "fastapi>=0.165.2",
   ```

   It used to say `"fastapi[standard]>=0.165.2",`.

2. Ask for the three by name:

   ```bash
   uv add httpx uvicorn fastapi-cli
   ```

3. Take out what nobody asks for anymore:

   ```bash
   uv sync
   ```

### What actually happened: I ran them out of order

I ran `uv sync` before `uv add`. I do not remember running `uv add` at all.

```
Resolved 27 packages in 167ms
Uninstalled 43 packages in 293ms
```

The removed list had `uvicorn` and `fastapi-cli` in it. Those are two of the three I meant to keep. The sync only had my edited file to go on, so it took out everything that came from the bundle. Nothing was broken. They just had not been asked for by name yet.

![uv sync removed uvicorn and fastapi-cli](screenshots/05-container/c3-01-uv-sync-removed-uvicorn-and-fastapi-cli.png)

Then I ran `uv add`:

```
Resolved 44 packages, prepared 5 packages, installed 16 packages
```

44 was one more than the 43 I expected. At the time I thought my Mac was just a little different. It was not.

### The typo I did not catch until the write-up

When I read my repo back for this runbook, `pyproject.toml` said this:

```toml
dependencies = [
    "fastapi>=0.165.2",
    "fastapi-cli>=0.0.34",
    "httpx>=0.29.0",
    "kr8s>=0.20.15",
    "pyyaml>=6.0.4",
    "unicorn>=2.1.4",
]
```

`unicorn`, not `uvicorn`. I typed `uv add httpx unicorn fastapi-cli`. `unicorn` is a real package, a CPU emulator, so uv installed it with no complaint. That is the 44th package.

The app still worked, because `fastapi-cli` brings `uvicorn` with it. `uv.lock` has `uvicorn` 0.58.0. So nothing failed. A package my app never uses went into the image and into `v0.1.0`, which is the exact thing this step was supposed to stop.

<!-- CHECK WITH CRAVEN: did she fix it tonight? If yes, add the fix here: the commands, the package count after, and the commit. -->

**Lesson:** a wrong package name does not always fail. If the name exists on PyPI, uv installs it. Read `pyproject.toml` after every `uv add`.

### Restart the server: Address already in use

To test the smaller list, the server had to start fresh. Both of my tries ended like this:

```
[Errno 48] Address already in use
```

![Address already in use](screenshots/05-container/c3-02-address-already-in-use.png)

Only one program can use port 8000. The old server was still running in my other tab. I stopped it with Ctrl+C, then typed the curl in that same tab. It sat there blinking. While a server runs, its tab belongs to the server. Once I stopped it, nothing was answering on 8000, so the curl hung.

![Old server stopped, curl typed in the server tab](screenshots/05-container/c3-03-old-server-stopped-curl-in-server-tab.png)

That old server's last log line was `"GET /status HTTP/1.1" 200`. It does not count as a test. That server started before the trim.

Then both tabs said `Address already in use`, and both curls hung. So something else still held port 8000. Not either of my two tabs.

![Both tabs, Address already in use](screenshots/05-container/c3-04-both-tabs-address-in-use.png)

### Finding what holds the port

```bash
lsof -i :8000
```

- `lsof` lists what programs have open. On a Mac, network connections count.
- `-i :8000` narrows it to port 8000.

```
COMMAND     PID       USER   FD   TYPE  DEVICE  SIZE/OFF NODE NAME
python3.1 24049 cravencraven  3u  IPv4  0x70f0822a756c0844  0t0  TCP localhost:irdmi (LISTEN)
```

- `python3.1` is Python 3.15, cut short to fit the column.
- `24049` is the process number.
- `irdmi` is the Mac's name for port 8000.
- `LISTEN` means it is waiting for requests. It is a server.

![lsof shows an old Python on port 8000](screenshots/05-container/c3-06-lsof-old-python-on-port-8000.png)

It was most likely a copy of the app from earlier that never got stopped, maybe in a tab I had closed.

```bash
kill 24049
lsof -i :8000
```

`kill` tells that process to stop. If the second `lsof` prints nothing, the port is free.

That freed the port. The server started on the smaller package list, and `cpu`, `services` and `cpu_chart` came back with real numbers. The trim did not break anything the app uses.

### Tabs, so I do not mix them up again

| Tab | Only this |
|---|---|
| Server tab | `uv run fastapi dev main.py`. Wait for `Application startup complete`. A running server never gives the prompt back |
| Other tab | curl and git |

If the prompt comes back after starting the server, the server is not running. Read the last line.

Commit: `Backend: ask only for the packages the app uses` (`c8ccba8`). `pyproject.toml` and `uv.lock` go together.

---

## Step 5.3: Write the Dockerfile

### Before writing it

Four things from earlier steps decided what goes in it:

- `fastapi dev` listens on `127.0.0.1`, which is only the machine itself. `fastapi run` listens on `0.0.0.0`, which means every address. Inside a container, only `0.0.0.0` can be reached from outside. So the Dockerfile uses `fastapi run`.
- `main.py` opens `apps.yaml` and `static` by bare name. So the app has to start in the folder that holds them.
- `uv.lock` has the exact versions I tested with. The image should install from it and nothing else.
- My Mac uses Python 3.15 through mise, pinned in `mise.toml`. The image should match.

### The file

`Dockerfile`, at the top of the repo next to `main.py`. Eight lines:

```dockerfile
FROM python:3.15-slim
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /bin/
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen
COPY main.py apps.yaml ./
COPY static ./static
CMD ["uv", "run", "fastapi", "run", "main.py"]
```

![The Dockerfile](screenshots/05-container/c3-07-dockerfile-eight-lines.png)

### Line by line

| Line | What it does |
|---|---|
| `FROM python:3.15-slim` | Starts from the official Python 3.15 image. `slim` leaves out tools a server does not need |
| `COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /bin/` | Copies the `uv` program out of uv's own image into mine. `0.13.13` is the same uv I use on my Mac and Tupac. uv's Docker guide says to pin a version |
| `WORKDIR /app` | Makes `/app` the folder everything after this happens in. It is also where the app starts, so `apps.yaml` and `static` are found by bare name |
| `COPY pyproject.toml uv.lock ./` | Copies only the package list first |
| `RUN uv sync --frozen` | Installs the packages. `--frozen` means use `uv.lock` exactly as it is and do not change it |
| `COPY main.py apps.yaml ./` | Copies the app |
| `COPY static ./static` | Copies the page |
| `CMD ["uv", "run", "fastapi", "run", "main.py"]` | What runs when the container starts |

**Why the package list goes in before the code:** Docker saves the result of each step. If a step's files did not change, it reuses the saved result. My code changes a lot. My package list does not. With the list first, a code change only redoes the last few steps, and the slow install gets reused.

**Why `CMD` has brackets:** that is the exec form. FastAPI's container page says to always use it, so the app can shut down cleanly when the container is stopped.

**What is not in the image:** `.venv`, `mise.toml`, `docs`, the README and `.git`. Only what the app needs to run.

Nothing went wrong while I typed this file. It went in clean.

---

## Step 5.4: Build it and run it on the Mac

### Build

From inside `status-dashboard`:

```bash
docker build -t status-dashboard .
```

- `build` turns the recipe into an image.
- `-t status-dashboard` names the image, so I can run it by name.
- The dot at the end means "the recipe and files are in this folder." Do not drop it.

Each line of the Dockerfile runs as a step. If the `3.15-slim` tag did not exist, it would fail at the first step. It finished with no errors.

### Run

My dev server was still on port 8000, so the container goes on 8001:

```bash
docker run --rm -p 8001:8000 status-dashboard
```

- `run` starts a container from the image.
- `--rm` throws the container away when I stop it, so old ones do not pile up.
- `-p 8001:8000` means port 8001 on my Mac leads to port 8000 inside the container.

That tab turns into the container's log, like a server tab. So the check goes in a new tab:

```bash
curl localhost:8001/healthz
```

New tabs do not need `source ~/.bash_profile` for this. curl does not need mise.

### What went wrong

The first curl:

```
curl: (7) Failed to connect to localhost port 8001 after 0 ms: Couldn't connect to server
```

I had not run `docker run` yet. Nothing was on 8001. After I ran it and waited for `Application startup complete`, the same curl gave:

```json
{"status":"ok"}
```

![curl healthz on 8001](screenshots/05-container/c3-09-curl-healthz-ok-on-8001.png)

### What the container log says

```
Starting FastAPI in production mode
Server started at http://0.0.0.0:8000
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     172.17.0.1:37986 - "GET /healthz HTTP/1.1" 200 OK
```

- `production mode` and `0.0.0.0` are `fastapi run`, from the `CMD` line.
- `172.17.0.1` is Docker's own address on my Mac. My curl went in through `-p 8001:8000`, and this shows it arriving.

![The container starting](screenshots/05-container/c3-08-docker-run-startup-complete.png)

### What I did not test, and why

`/status` inside the container. The numbers would come back `null`. The container has no kubeconfig, so the Kubernetes numbers have nowhere to go. And `localhost:9090` inside the container is the container, not my port-forward, so the Prometheus numbers fail too. That is the safe failure from Phase 3 doing its job, not a bug. Real numbers come in Phase 6, inside the cluster.

To stop the container: Ctrl+C in its tab. `--rm` cleans it up.

Commit: `Container: add a Dockerfile that runs the app with fastapi run` (`e9bd092`).

---

## Step 5.5: GitHub Actions builds both CPU types and pushes to GHCR

### Why

My cluster has two kinds of CPU. biggie-smalls is ARM. craventhegreat and dell-node are Intel. An image is built for one CPU type, so one built on my Mac would not run on every laptop. GitHub builds both, on its own machines, every time I push.

### Where the file goes

```bash
mkdir -p ~/Developer/status-dashboard/.github/workflows
nvim ~/Developer/status-dashboard/.github/workflows/build.yml
```

- `mkdir -p` makes both folders at once and does not complain if one is already there.
- `.github/workflows` is the exact folder GitHub looks in. The dot makes it hidden.

The file lives on my Mac, in the repo, like the Dockerfile. It only gets to GitHub when I push. Once it is there, GitHub runs it on every push.

I ran `mkdir` and forgot the `nvim` line. No output from `mkdir` means it worked. An open empty file in nvim shows a column of `~` down the left.

### Block 1: name and trigger

```yaml
name: Build image

on:
  push:
    branches: [main]
```

- `name` is what the workflow is called on the Actions page.
- `on` is when it runs: every push to `main`.

### Block 2: the image name and permissions

```yaml
env:
  IMAGE: ghcr.io/cravencraven/status-dashboard

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
```

- `IMAGE` is the full image name, written once so the steps can reuse it. All lowercase. My GitHub name is CravenCraven, but GHCR does not take capitals.
- `jobs` is the work. There is one job, `build`.
- `runs-on: ubuntu-latest` is a fresh Linux machine GitHub lends me.
- `permissions` is what this job's token can do. `contents: read` reads my code. `packages: write` pushes images to GHCR. Nothing more.

![Trigger, env and permissions](screenshots/05-container/c3-11-build-yml-trigger-env-permissions.png)

### Block 3: log in to GHCR

`steps:` goes on the line under `packages: write`, pulled back four spaces in, so it lines up with `permissions`. Steps belong to the job, not to permissions.

```yaml
    steps:
      - name: Log in to GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
```

- `steps` is the list of things the job does, in order, top to bottom.
- The dash starts a new step.
- `uses` borrows an action someone else wrote. Here, Docker's login action, version 4.
- `${{ github.actor }}` fills in whoever pushed. That is me.
- `${{ secrets.GITHUB_TOKEN }}` is a token GitHub makes for each run. I do not make it. `packages: write` is what lets it push.

Depths: `steps` four spaces, the dash six, `uses` and `with` eight, the three lines under `with` ten. The thin bar nvim shows to the left of `steps` is an indent guide, not a character.

![The login step](screenshots/05-container/c3-12-build-yml-login-step.png)

### Block 4: QEMU and Buildx

```yaml
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v4

      - name: Set up Buildx
        uses: docker/setup-buildx-action@v4
```

- **QEMU** lets GitHub's Intel machine pretend to be ARM. That is how it builds the ARM image without an ARM machine.
- **Buildx** is Docker's newer builder. Plain `docker build` makes one CPU type at a time. Buildx makes both in one go.

From a cut-off view, these two dashes looked too far left. They were not. With the whole file in view, every dash lined up. When checking indentation, look at the whole file, not part of it. In nvim, the bottom right corner shows `line:column`. A step's dash should be in column 7.

![Cut off](screenshots/05-container/c3-13-build-yml-qemu-buildx-cropped.png)
![Full view](screenshots/05-container/c3-14-build-yml-qemu-buildx-full-view.png)

### Block 5: build and push

```yaml
      - name: Build and push
        uses: docker/build-push-action@v7
        with:
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ env.IMAGE }}:latest
```

- `platforms` names the two CPU types.
- `push: true` sends the image to GHCR when the build finishes. Without it, the image gets built and thrown away.
- `${{ env.IMAGE }}` fills in the name from the top, so the tag is `ghcr.io/cravencraven/status-dashboard:latest`.

There is no step that copies my code onto GitHub's machine. `build-push-action` uses the Git context by default, so it fetches the repo itself. I was not sure of that when I wrote the file. The v0.1.0 run proved it (see 5.6).

![The finished first version](screenshots/05-container/c3-15-build-yml-complete.png)

### Push and watch

```bash
git add .github/workflows/build.yml
git commit -m "Container: build both CPU types and push to GHCR"
git push
```

On GitHub: my repo, then the Actions tab. The run is named after the commit message. A yellow dot while it runs, then a green check or a red X. "Complete" only means it finished, not that it worked.

It was green.

### Check the image in GHCR

On the repo's main page, Packages is on the right, under About and Releases. Click `status-dashboard`. The package page listed `linux/amd64` and `linux/arm64`, plus one entry called `unknown`. As far as I know, the `unknown` one is a record of how the image was built that the build action attaches, not an image. I have not checked that.

Commit: `Container: build both CPU types and push to GHCR` (`112a5e1`).

---

## Step 5.6: Tag a version

### Why

Every push to `main` overwrites `latest`. I cannot tell one `latest` from another, and I cannot go back. A git tag like `v0.1.0` should make an image tag that never changes. In Phase 6, Flux points at an exact version like that.

### Change 1: run on version tags too

Under `branches: [main]`, a new line, lined up with `branches`:

```yaml
    tags: ['v*']
```

The workflow now also runs when I push a git tag that starts with `v`.

### Change 2: a step that works out the tag names

This step goes inside `steps`, right above Build and push:

```yaml
      - name: Work out the tags
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ${{ env.IMAGE }}
          tags: |
            type=semver,pattern={{version}}
            type=raw,value=latest,enable={{is_default_branch}}
```

- `id: meta` names the step, so the build step can use its answer.
- `images` is the image name from the top.
- `tags: |` means several lines follow.
- `type=semver,pattern={{version}}` turns a git tag like `v0.1.0` into the image tag `0.1.0`. The `v` gets dropped.
- `type=raw,value=latest,enable={{is_default_branch}}` adds `latest`, but only on a push to `main`.

**Version mix-up:** my first version said `@v5`. Docker's tags and labels page uses `@v6`. I changed the `5` with `r` then `6`. `r` replaces one character without going into typing mode.

### Change 3: Build and push uses those tags

In Build and push, this replaces the old `tags` line:

```yaml
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

- `steps.meta.outputs.tags` is the answer from the step with `id: meta`. On a push to `main` it is `latest`. On the tag `v0.1.0` it is `0.1.0`.
- `labels` stamps details into the image, like which repo and commit it came from. The build works without it. I chose to add it.

That is why the meta step has to come first. Steps run top to bottom, and Build and push uses its answer.

### What went wrong placing the step

| What I saw | What happened | Fix |
|---|---|---|
| The block sat at the top of the file, under `name: Build image` | It goes above "Build and push," not under "Build image." The names sound alike | `:2`, then `8dd` to cut the 8 lines, then move to `- name: Build and push` and press `P` |
| The block landed under Build and push | I pressed lowercase `p`. Lowercase pastes below the cursor's line. Capital `P` pastes above | `8dd` again, move up to Build and push, capital `P` |
| The dash was one space too far right | I do not know how the extra space got there | `0` to go to the very start of the line, `x` once to delete one space, `^` to check column 7 |
| Two `tags` lines in Build and push | I added the new one and kept the old `:latest` one | `dd` on the old line |

![The step at the top of the file](screenshots/05-container/c3-16-metadata-step-landed-at-top.png)
![The step pasted below Build and push](screenshots/05-container/c3-17-metadata-step-pasted-below-build-and-push.png)
![The step in the right place](screenshots/05-container/c3-18-metadata-step-above-build-and-push.png)
![Two tags lines](screenshots/05-container/c3-19-two-tags-lines-before-delete.png)
![The final file](screenshots/05-container/c3-20-build-yml-meta-tags-and-labels.png)

The blank line between `tags: ['v*']` and `env:` is gone in my file. YAML does not need it.

### Push the workflow change

```bash
git add .github/workflows/build.yml
git commit -m "Container: tag images by version with metadata-action"
git push
```

This push goes to `main`, so it still makes `latest`, now through the meta step. The run was green.

### Push the version tag

```bash
git tag v0.1.0
git push origin v0.1.0
```

- `git tag v0.1.0` puts a name on my latest commit.
- A plain `git push` does not send tags. `git push origin v0.1.0` sends that one tag by name.
- The `v` at the front is what the `v*` trigger watches for.

The first time, I got `Everything up-to-date`. That is what plain `git push` says when `main` has nothing new. I had not run the second line yet. A tag push says `new tag` with `v0.1.0` in it.

### The v0.1.0 run

| | |
|---|---|
| Triggered by | push of `v0.1.0`, commit `8c7ccda` |
| Status | Success |
| Total duration | 1m 11s |
| The `build` job | 1m 3s |

The build summary names the build's source as `https://github.com/CravenCraven/status-dashboard.git#8c7ccdaaa0b5cdab849c9cf32dca8f3b246b3d3b`. That is the Git context. The action fetched my code itself. No checkout step needed.

![The v0.1.0 run](screenshots/05-container/c3-21-v0-1-0-run-success.png)

On the repo's main page, Releases shows `1 tag`. That is the git tag. Under Packages, `status-dashboard` showed `0.1.0` next to `latest`. That is the image tag.

![Repo main page with Packages](screenshots/05-container/c3-22-repo-main-page-packages.png)

Commit: `Container: tag images by version with metadata-action` (`8c7ccda`). Tag: `v0.1.0`.

---

## The finished files

### Dockerfile

```dockerfile
FROM python:3.15-slim
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /bin/
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen
COPY main.py apps.yaml ./
COPY static ./static
CMD ["uv", "run", "fastapi", "run", "main.py"]
```

### .github/workflows/build.yml

```yaml
name: Build image

on:
  push:
    branches: [main]
    tags: ['v*']
env:
  IMAGE: ghcr.io/cravencraven/status-dashboard

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - name: Log in to GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v4

      - name: Set up Buildx
        uses: docker/setup-buildx-action@v4
      - name: Work out the tags
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ${{ env.IMAGE }}
          tags: |
            type=semver,pattern={{version}}
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push
        uses: docker/build-push-action@v7
        with:
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

### pyproject.toml

```toml
[project]
name = "status-dashboard"
version = "0.1.0"
requires-python = ">=3.15"
dependencies = [
    "fastapi>=0.165.2",
    "fastapi-cli>=0.0.34",
    "httpx>=0.29.0",
    "kr8s>=0.20.15",
    "pyyaml>=6.0.4",
    "unicorn>=2.1.4",
]
```

`unicorn` is the typo from 5.2.

## Troubleshooting

| Symptom | Where to look | Likely cause |
|---|---|---|
| `bash: syntax error near unexpected token '('` | The prompt | Python code typed at the `$` prompt. Start `uv run python` first |
| `os.getenv` gives the default when the setting is set | The name in quotes | Capitals do not match, or the value is in the quotes too |
| `uv sync` removes packages you need | `pyproject.toml` | They are not asked for by name. `uv add` them first |
| A package count is one off | `pyproject.toml` | A typo that is also a real package. Read the file after `uv add` |
| `[Errno 48] Address already in use` | `lsof -i :8000` | Another server holds the port. `kill` its PID |
| curl hangs | The tab | Nothing is answering on that port, or the curl is in a server tab |
| `Failed to connect to localhost port 8001` | The container tab | The container is not running. Run `docker run` and wait for `Application startup complete` |
| `/status` is all `null` in the container on the Mac | Nothing is wrong | No kubeconfig and no port-forward inside the container |
| The workflow never runs | `.github/workflows/` on GitHub | The file was not pushed, or is in the wrong folder |
| The run says Complete | The icon | Complete only means finished. Green check is success, red X is failure |
| A step does not run, or runs in the wrong order | Indentation and order in `build.yml` | A step outside `steps`, or below the step that needs its answer |
| `git push` says `Everything up-to-date` after tagging | The command | Tags need `git push origin <tag>` |
| Packages not on the repo page | The right column | It is under About and Releases. On a narrow window it drops below the file list |

## Stuff that saved me time

- Practice a new idea with a toy first. `MY_NAME` before `PROMETHEUS_URL`.
- Break it on purpose. A wrong address on port 9999 proved the app reads the setting.
- `lsof -i :8000` names the program that holds a port.
- One tab, one job. A server tab and a container tab never give the prompt back.
- In nvim: `r` replaces one character. `P` pastes above, `p` below. `8dd` cuts 8 lines. `0` goes to the very start of a line, `^` to the first character. The bottom right shows `line:column`.
- When checking YAML indentation, look at the whole file.
- Read the doc page for the version number. My `@v5` was out of date.

## Docs I used

- [Environment Variables guide](https://tiangolo.com/guides/environment-variables/), section "Read env vars in Python". The `MY_NAME` practice came from here.
- [Python `os` module](https://docs.python.org/3/library/os.html), `os.getenv`, section "Process Parameters".
- [FastAPI home page](https://fastapi.tiangolo.com/), sections "`standard` Dependencies" and "Without `standard` Dependencies". What the bundle brings and what is left without it.
- [uv: Locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/), section "Handling of extraneous packages". Why `uv sync` removes packages and `uv add` does not.
- [uv: Using uv in Docker](https://docs.astral.sh/uv/guides/integration/docker/), "Installing uv" and "Installing a project". Copying uv from its image, pinning the version, `uv sync` with the lock file.
- [FastAPI in Containers - Docker](https://fastapi.tiangolo.com/deployment/docker/), sections "Dockerfile", "Use `CMD` - Exec Form" and "Docker Cache". `fastapi run`, the brackets, and why the package list goes in before the code.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/). `FROM`, `COPY --from`, `WORKDIR`, `RUN`, `CMD`.
- [docker container run](https://docs.docker.com/reference/cli/docker/container/run/), "Publish or expose port (-p, --expose)" and the `--rm` option.
- [GitHub Docs: Publishing Docker images](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images), section "Publishing images to GitHub Packages". `packages: write`, logging in to `ghcr.io` with `github.actor` and `GITHUB_TOKEN`.
- [Docker Docs: Multi-platform image with GitHub Actions](https://docs.docker.com/build/ci/github-actions/multi-platform/). QEMU, Buildx, `platforms`, and the action versions.
- [Docker Docs: Manage tags and labels with GitHub Actions](https://docs.docker.com/build/ci/github-actions/manage-tags-labels/). The meta step, `@v6`, and the `tags` and `labels` lines.
- [docker/metadata-action](https://github.com/docker/metadata-action), sections "`type=semver`", "`type=raw`" and "`{{is_default_branch}}`". Why `v0.1.0` becomes `0.1.0`.
- [docker/build-push-action](https://github.com/docker/build-push-action), section "Git context". Why there is no checkout step.

## Commits in this phase

1. `Backend: read the Prometheus address from PROMETHEUS_URL` (`ae8c7a0`)
2. `Backend: ask only for the packages the app uses` (`c8ccba8`)
3. `Container: add a Dockerfile that runs the app with fastapi run` (`e9bd092`)
4. `Container: build both CPU types and push to GHCR` (`112a5e1`)
5. `Container: tag images by version with metadata-action` (`8c7ccda`), tagged `v0.1.0`

## Screenshots

All in `screenshots/05-container/`.

| File | What it shows |
|---|---|
| `c2-01-getenv-wrong-name-prints-world.png` | `My_Name=Craven` in the quotes, prints World |
| `c2-02-import-os-getenv-mistake.png` | `import os.getenv` |
| `c2-03-search-landed-on-wrong-guest-list.png` | Search stopped near the bottom |
| `c2-04-bottom-of-main-py.png` | Bottom of `main.py` |
| `c2-05-address-in-the-name-spot.png` | Address typed where the name goes |
| `c2-06-first-address-replaced.png` | `ask_prometheus` fixed |
| `c2-07-old-and-new-address-side-by-side.png` | Two addresses on lines 32 and 49 |
| `c2-08-all-addresses-fixed.png` | Lines 32 and 49 fixed |
| `c2-09-port-9090-already-in-use.png` | Port-forward already running |
| `c2-10-curl-three-real-numbers.png` | Test 1, all three real |
| `c2-11-uv-tree-72-packages.png` | Package list before trimming |
| `c3-01-uv-sync-removed-uvicorn-and-fastapi-cli.png` | `uv sync` run before `uv add` |
| `c3-02-address-already-in-use.png` | New server cannot start |
| `c3-03-old-server-stopped-curl-in-server-tab.png` | Old server stopped, curl in the server tab |
| `c3-04-both-tabs-address-in-use.png` | Both tabs, port taken |
| `c3-05-curl-hung-again.png` | curl hung again |
| `c3-06-lsof-old-python-on-port-8000.png` | PID 24049 on port 8000 |
| `c3-07-dockerfile-eight-lines.png` | The Dockerfile |
| `c3-08-docker-run-startup-complete.png` | Container log with the healthz request |
| `c3-09-curl-healthz-ok-on-8001.png` | Failed, then `{"status":"ok"}` |
| `c3-10-mkdir-workflows-folder.png` | `mkdir -p` with no output |
| `c3-11-build-yml-trigger-env-permissions.png` | First two blocks |
| `c3-12-build-yml-login-step.png` | Login step |
| `c3-13-build-yml-qemu-buildx-cropped.png` | Cut-off view |
| `c3-14-build-yml-qemu-buildx-full-view.png` | Full view, all lined up |
| `c3-15-build-yml-complete.png` | First version of the workflow |
| `c3-16-metadata-step-landed-at-top.png` | Meta step at the top of the file |
| `c3-17-metadata-step-pasted-below-build-and-push.png` | Meta step below Build and push |
| `c3-18-metadata-step-above-build-and-push.png` | Meta step in the right place |
| `c3-19-two-tags-lines-before-delete.png` | Old and new `tags` lines |
| `c3-20-build-yml-meta-tags-and-labels.png` | Final workflow |
| `c3-21-v0-1-0-run-success.png` | The v0.1.0 run, Success, 1m 11s |
| `c3-22-repo-main-page-packages.png` | Releases and Packages on the repo page |
