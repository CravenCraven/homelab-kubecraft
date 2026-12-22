# Status Dashboard Phase 4: Frontend Runbook

Phase 4 of the Homelab Status Dashboard. Built on my Mac. Revision 3.

This is every step I did to put live numbers on my status page, in order, with what I typed, where I typed it, and what came back. The mistakes are in here too, at the step where they happened.

At the start, the backend sent all 21 numbers on `/status`, and the page was the P2 mockup with made-up numbers. At the end, every number on the page comes from `/status`, the page refreshes itself every 30 seconds, and it says "unknown" when it cannot get a number.

## Before you start

Three terminal tabs on the Mac. Each new tab needs `source ~/.bash_profile` first.

| Tab | What runs there |
|---|---|
| 1 | The server: `uv run fastapi dev main.py` |
| 2 | curl, git and nvim |
| 3 | The Prometheus port-forward: `kubectl -n monitoring port-forward svc/prometheus-operated 9090` |

Everything below runs from `~/Developer/status-dashboard`.

`static/index.html` keeps whole sections of the page on one line. Line 36 is all seven tiles. Line 48 is the whole Live Applications section. That is why most greps in this runbook use `-o`, which prints only the match and not the whole line.

---

## Step 4.1: Serve the page

1. Tab 2. Move the P2 file into the repo:

   ```bash
   mv ~/Downloads/status-dashboard-p2-index.html ~/Developer/status-dashboard/static/index.html
   ```

   No output. The `static` folder was already made.

2. I read the FastAPI Static Files page and the FastAPI Frontend page. Two ways to do it:

   - `app.mount("/static", StaticFiles(directory="static"), name="static")` puts the page at `localhost:8000/static/index.html`.
   - `app.frontend("/", directory="static")` puts the page at `localhost:8000`. My own endpoints are checked first, so `/status` and `/healthz` still work.

   I picked `app.frontend`.

3. Open `main.py` in nvim. On a new line at the very bottom, all the way to the left:

   ```python
   app.frontend("/", directory="static")
   ```

   No import needed. Save. Tab 1 reloaded with no errors.

4. Browser: `localhost:8000`. The first time it said "can't be reached". I looked at tab 1, tried again, and the page loaded. I never found out why.

5. Tab 2:

   ```bash
   git add main.py static/index.html
   git commit -m "Frontend: serve P2 from static with app.frontend"
   git push
   ```

   Commit `c513256`.

---

## Step 4.2: Live data in the tiles and pills

Every tile got the same moves: find the mockup number, check the plate on `/status`, give the tile an `id`, add the script lines, reload.

### Tile 1: Cluster CPU

1. Tab 2. Find the tile:

   ```bash
   grep -n -A 3 "Cluster CPU" static/index.html
   ```

   It printed the whole page. The page is a few giant lines.

2. Only the text around the label:

   ```bash
   grep -o '.\{0,150\}Cluster CPU.\{0,300\}' static/index.html
   ```

   ```
   grep: maximum repetition exceeds 255
   ```

   The grep on my Mac stops at 255.

   ![The 255 error](screenshots/04-frontend/f1-04-grep-repetition-over-255.png)

3. Same command with 250:

   ```bash
   grep -o '.\{0,150\}Cluster CPU.\{0,250\}' static/index.html
   ```

   Two matches. The first was the tile, with `18%` in the color `#cab356`. The second was the Grafana card's "Cluster CPU · 24h". I used the first.

4. nvim, `static/index.html`. Find and replace in the whole file to add the name tag. After it, the tile reads:

   ```html
   color: #cab356" id="cpu">18%
   ```

5. Tab 2. Check it is only there once:

   ```bash
   grep -o 'id="cpu">18%' static/index.html
   ```

   One line came back.

6. Find where the script goes:

   ```bash
   grep -n '</body>' static/index.html
   ```

   Line 67.

7. nvim. I was on the last line, `</html>`. I pressed `k` to go up one line and capital `O` to open a line above it, then typed the script:

   ```html
   <script>
   async function fillTray() {
     const reply = await fetch("/status");
     const tray = await reply.json();
     const cpu = tray.cpu;
     document.getElementById("cpu").textContent =
       cpu === null ? "unknown" : Math.round(cpu * 100) + "%";
   }
   fillTray();
   </script>
   ```

   - `fetch("/status")` asks my server for the tray. `reply.json()` opens it.
   - `getElementById("cpu")` finds the tile. `.textContent =` swaps its text.
   - `cpu === null ? "unknown" :` shows "unknown" if the plate is empty.
   - `Math.round(cpu * 100) + "%"` turns `0.11` into `11%`.
   - `fillTray();` runs it. The lines above only describe it.

8. The script landed below `</body>`, not above it.

   ![Script below body](screenshots/04-frontend/f1-08-script-below-body.png)

   I typed `:.67m` and got an invalid range error. Then, with the cursor on `</script>`:

   ```
   :67m.
   ```

   That moves line 67, `</body>`, to just below the line I am on.

9. Save. Browser, Command R. The tile said 11%.

10. Commit: `Frontend: fill the Cluster CPU tile from /status` (`5988107`).

### Tile 2: Cluster Memory

1. Tab 2. The mockup number is 54% in the color `#78cdd0`. Check it is there once:

   ```bash
   grep -o '#78cdd0">54%' static/index.html | wc -l
   ```

   `1`. `wc -l` counts the lines `grep -o` prints, so it counts matches.

2. nvim, name tag. After it: `color: #78cdd0" id="memory">54%`.

3. nvim. Inside `fillTray`, on new lines above its closing `}`:

   ```js
   const memory = tray.memory;
   document.getElementById("memory").textContent =
     memory === null ? "unknown" : Math.round(memory * 100) + "%";
   ```

   My lines went in two spaces further than the CPU lines. JavaScript ignores that.

4. Tab 2. Check the plate name before reloading. A wrong name gives no error, the tile just says `NaN%`:

   ```bash
   curl -s localhost:8000/status | grep -o '"memory":[^,]*'
   ```

   ```
   "memory":0.29
   ```

   `[^,]*` is everything up to the next comma.

5. Save, Command R. The tile said 29%.

6. Commit: `Frontend: fill the Cluster Memory tile from /status` (`2f6e221`).

### Tiles 3 and 4: Pods Running and Nodes Ready

1. Tab 2:

   ```bash
   curl -s localhost:8000/status | grep -o '"pods_running":[^,]*'
   ```

   `"pods_running":69`.

2. The mockup's 47 is in the color `#bb7125`:

   ```bash
   grep -o '#bb7125">47<' static/index.html | wc -l
   ```

   `1`.

3. Nodes Ready has two plates. curl came back with `nodes_ready` 3 and `nodes_total` 3.

4. The mockup's `3/3` is in `#cab356`:

   ```bash
   grep -o '#cab356">3/3<' static/index.html | wc -l
   ```

   `1`. In the nvim find and replace, the `/` in `3/3` needs a backslash: `3\/3`.

5. After the two name tags: `color: #bb7125" id="pods_running">47` and `color: #cab356" id="nodes">3/3`.

6. nvim, inside `fillTray`, above the `}`:

   ```js
   const pods = tray.pods_running;
   document.getElementById("pods_running").textContent =
     pods === null ? "unknown" : pods;
   const ready = tray.nodes_ready;
   const total = tray.nodes_total;
   document.getElementById("nodes").textContent =
     ready === null ? "unknown" : ready + "/" + total;
   ```

7. Command R. 69 pods, 3/3 nodes.

8. Commit: `Frontend: fill Pods Running and Nodes Ready from /status` (`2499582`).

### Tiles 5, 6 and 7: Live Apps, Pod Restarts and Cloudflare Tunnel

1. Live Apps. Tab 2. curl gave `"live_apps":12`. The mockup's 13 showed up once.

2. nvim:

   ```
   :%s/#bb7125">13</#bb7125" id="live_apps">13</
   ```

3. Pod Restarts. curl gave `"restarts":0.0`. The `.0` means it needs rounding.

4. Find the mockup number:

   ```bash
   grep -o '.\{0,60\}Pod Restarts' static/index.html
   ```

   60 stopped short of the number. With 120 it showed the mockup's `2` in `#78cdd0`.

5. Cloudflare Tunnel. The same grep around "Cloudflare Tunnel" gave two matches. The first was the tile, `4/4` in `#cab356`. The second was a small label chip on another card. I left the chip alone.

6. Find the tunnel plate:

   ```bash
   curl -s localhost:8000/status | grep -oE '"tunnel[^,]*'
   ```

   ```
   "tunnel":8.0
   ```

   One plate, not two. The mockup shows two numbers. I chose to show the count over a fixed 8, typed into the page. If the number of cloudflared connections changes, I edit the `/8` by hand.

7. After the name tags: `id="live_apps">13`, `id="restarts">2`, `id="tunnel">4/4`.

8. nvim, inside `fillTray`, above the `}`:

   ```js
   const apps = tray.live_apps;
   document.getElementById("live_apps").textContent =
     apps === null ? "unknown" : apps;
   const restarts = tray.restarts;
   document.getElementById("restarts").textContent =
     restarts === null ? "unknown" : Math.round(restarts);
   const tunnel = tray.tunnel;
   document.getElementById("tunnel").textContent =
     tunnel === null ? "unknown" : Math.round(tunnel) + "/8";
   ```

9. Command R. 12 apps, 0 restarts, 8/8 tunnel.

10. Commit: `Frontend: fill Live Apps, Pod Restarts and Cloudflare Tunnel from /status` (`36f09b4`).

### The uptime pill

1. Tab 2. curl gave `uptime` 0.9944. That is 99.4%. Plain rounding would make it 99%, so this one uses `.toFixed(1)`, which keeps one number after the dot. The pill text is `99.6% up`, so the script has to put "up" back.

2. Check the mockup text:

   ```bash
   grep -o 'font-weight: 700">99.6% up' static/index.html | wc -l
   ```

   `1`.

3. After the name tag:

   ```html
   <span style="background: #bb7125; color: #111314; padding: 4.5px 13px; border-radius: 9999px; font-weight: 700" id="uptime">99.6% up</span>
   ```

4. nvim, inside `fillTray`:

   ```js
   const uptime = tray.uptime;
   document.getElementById("uptime").textContent =
     uptime === null ? "unknown" : (uptime * 100).toFixed(1) + "% up";
   ```

5. After this, nvim turned the whole file one color. The script was right and the page worked. I do not know why nvim did that.

   ![nvim all one color](screenshots/04-frontend/f1-21-waiter-with-uptime-all-one-color.png)

6. Command R. 99.4% up.

7. Commit: `Frontend: fill the uptime pill from /status` (`c2cf866`).

### The two header pills

These reuse `total` and `apps` from the tiles, so I did both together.

1. Tab 2:

   ```bash
   grep -o 'font-weight: 600">3-Node Cluster' static/index.html | wc -l
   grep -o 'font-weight: 600">13 Live Apps' static/index.html | wc -l
   ```

   `1` and `1`.

2. After the name tags: `font-weight: 600" id="pill_nodes">3-Node Cluster` and `font-weight: 600" id="pill_apps">13 Live Apps`.

3. nvim, inside `fillTray`:

   ```js
   document.getElementById("pill_nodes").textContent =
     total === null ? "unknown" : total + "-Node Cluster";
   document.getElementById("pill_apps").textContent =
     apps === null ? "unknown" : apps + " Live Apps";
   ```

4. Command R. 3-Node Cluster, 12 Live Apps.

5. Commit: `Frontend: fill the header pills from /status` (`66eb169`).

---

## Step 4.2: Live data in the lists

A list needs a loop: the script goes through every item on the plate.

### Which plate goes with which list

1. Tab 2. My first plain curl filled the screen with the CPU chart's pairs. This prints only the plate names:

   ```bash
   curl -s localhost:8000/status | python3 -c "import json,sys; print(list(json.load(sys.stdin)))"
   ```

2. What I matched up:

   | Section | Plate |
   |---|---|
   | Live Applications | `apps` |
   | Nodes | `node_status` |
   | Services | `services` |
   | Jobs and Databases | `jobs` and `postgres` |
   | Brasil Language Lab | `brasil` |
   | Security checklist | `security` |
   | CPU chart in the Grafana card | `cpu_chart` |

   Platform Engineering has no plate. It stays as text.

### Nodes

1. Tab 2. Look at the plate:

   ```bash
   curl -s localhost:8000/status | python3 -c "import json,sys; print(json.dumps(json.load(sys.stdin)['node_status'], indent=2))"
   ```

   A list of three, each with `name` and `ready`, and `ready` was `true` for all three. biggie-smalls came first. On P2, craventhegreat is first. The laptop model line, like "control plane · MacBook Pro 2018", is not on the plate, so it stays as text.

2. The word "Ready" is on the page three times, so I found each row by its laptop model:

   ```bash
   grep -o 'MacBook Pro 2018.*' static/index.html | cut -c1-600
   ```

   Near the end: a green dot (`#87c540`), then `Ready`. `cut -c1-600` keeps the first 600 characters.

3. Make sure each model is on the page once:

   ```bash
   grep -o 'MacBook Pro 2018' static/index.html | wc -l
   grep -o 'Dell Latitude 7490\|MacBook Air M2' static/index.html
   ```

   `1`, then one line each.

4. nvim, two name tags per row:

   ```
   :%s/MacBook Pro 2018.\{-}\zs<span style="width: 7px/<span id="dot-craventhegreat" style="width: 7px/
   :%s/MacBook Pro 2018.\{-}\zs>Ready</><span id="ready-craventhegreat">Ready<\/span></
   :%s/Dell Latitude 7490.\{-}\zs<span style="width: 7px/<span id="dot-dell-node" style="width: 7px/
   :%s/Dell Latitude 7490.\{-}\zs>Ready</><span id="ready-dell-node">Ready<\/span></
   :%s/MacBook Air M2.\{-}\zs<span style="width: 7px/<span id="dot-biggie-smalls" style="width: 7px/
   :%s/MacBook Air M2.\{-}\zs>Ready</><span id="ready-biggie-smalls">Ready<\/span></
   ```

   - `.\{-}` grabs as little as it can, so it stops at the first dot or "Ready" after the model.
   - `\zs` means start replacing here. The model stays as it is.
   - The tags end in the same names the plate uses.

5. Tab 2:

   ```bash
   grep -o 'id="\(dot\|ready\)-[a-z-]*"' static/index.html
   ```

   Six lines.

6. Find what the tray is called inside `fillTray`:

   ```bash
   grep -n -A 3 'async function fillTray' static/index.html
   ```

   `tray`, on line 70.

7. nvim, inside `fillTray`, above the `}`:

   ```js
   const nodes = tray.node_status ?? [];
   for (const node of nodes) {
     const ready = node.ready;
     document.getElementById("ready-" + node.name).textContent = ready ? "Ready" : "Not Ready";
     document.getElementById("dot-" + node.name).style.background = ready ? "#87c540" : "#e31f26";
   }
   ```

   - `?? []` uses an empty list if the plate is empty, so the script does not crash there.
   - `for (const node of nodes)` runs once per node.
   - `"ready-" + node.name` builds `ready-craventhegreat`.
   - Green `#87c540` if ready, red `#e31f26` if not.

8. The six lines went in above `async function fillTray() {`, outside the function. I cut them with `6dd` to move them. Then I checked:

   ```bash
   grep -n 'const nodes\|async function fillTray\|^fillTray();' static/index.html
   ```

   Two lines came back, not three. `const nodes` was not in the file. The lines were cut and never pasted back, and they were gone once nvim closed.

   ![Six tags, no script lines](screenshots/04-frontend/f2-01-node-name-tags-saved-script-lines-missing.png)

9. nvim, `:99`, which is the line ending in `" Live Apps";`. Lowercase `o`, then the six lines again. Save.

10. All three nodes are up, so the page says Ready whether the script works or not. To see if the script ran at all, I looked at the Live Apps pill. The mockup says 13. It said 12 Live Apps, so the script ran all the way through.

11. Commit: `Frontend: fill the Nodes list from /status` (`1f18dae`).

### Services

1. Tab 2:

   ```bash
   curl -s localhost:8000/status | grep -o '"services":{[^}]*}' | tr ',' '\n'
   ```

   `tr ',' '\n'` puts each app on its own line. 12 apps:

   | Plate name | Value |
   |---|---|
   | paperless | 0.99813 |
   | LINKDING | 0.99813 |
   | n8n | 0.99792 |
   | CommaFeed | 0.99942 |
   | wallabag | 0.99942 |
   | mealie | 0.99981 |
   | jellyfin | 0.99981 |
   | Grafana | 0.99962 |
   | Homepage | 0.99962 |
   | Vault | 1.0 |
   | Uptime Kuma | 1.0 |
   | Audio bookshelf | 1.0 |

   ![Services plate](screenshots/04-frontend/f2-03-services-plate-12-apps.png)

2. Seven names on the page did not match the plate. They come from my Uptime Kuma monitors:

   | Page | Plate |
   |---|---|
   | Linkding | LINKDING |
   | Audiobookshelf | Audio bookshelf |
   | Paperless-ngx | paperless |
   | Vaultwarden | Vault |
   | Mealie | mealie |
   | Wallabag | wallabag |
   | Jellyfin | jellyfin |

   The page has a 13th row, This page. It has no monitor until it is deployed.

3. I tagged each row on the page with the plate's name instead of changing `apps.yaml` and `main.py`. I did not rename the monitors. Prometheus would treat a renamed monitor as a new one and split its history.

4. Tab 2. Make sure each name is on the page once in that form:

   ```bash
   for n in Linkding Grafana Homepage Audiobookshelf n8n Mealie Wallabag "Uptime Kuma" Paperless-ngx CommaFeed Vaultwarden Jellyfin; do printf "%s " "$n"; grep -o "<span>$n</span>" static/index.html | wc -l; done
   ```

   A `1` next to every name.

5. nvim, one at a time:

   ```
   :%s#<span>\(Grafana\|Homepage\|n8n\|Uptime Kuma\|CommaFeed\|This page\)</span>#<span data-service="\1">\1</span>#g
   :%s#<span>\(Mealie\|Wallabag\|Jellyfin\)</span>#<span data-service="\L\1\E">\1</span>#g
   :%s#<span>Linkding</span>#<span data-service="LINKDING">Linkding</span>#
   :%s#<span>Audiobookshelf</span>#<span data-service="Audio bookshelf">Audiobookshelf</span>#
   :%s#<span>Paperless-ngx</span>#<span data-service="paperless">Paperless-ngx</span>#
   :%s#<span>Vaultwarden</span>#<span data-service="Vault">Vaultwarden</span>#
   ```

   - `data-service` and not `id`, because an id cannot have spaces.
   - `#` between the parts, so `</span>` needs no backslash.
   - `\(a\|b\)` matches any of them, and `\1` puts back the one it matched.
   - `\L\1\E` puts it back in lowercase.
   - `g` changes every match on the line. All 13 rows are on one line.

6. `:wq`. Tab 2:

   ```bash
   grep -o 'data-service="[^"]*">[^<]*' static/index.html
   ```

   10 lines. Mealie, Wallabag and Jellyfin were missing, so the lowercase command did not go in. I do not know why.

   ![10 of 13](screenshots/04-frontend/f2-05-services-tags-missing-mealie-wallabag.png)

7. nvim, the lowercase command again. `:wq`. Then:

   ```bash
   grep -o 'data-service="[^"]*">[^<]*' static/index.html | wc -l
   ```

   `13`.

8. nvim, `:105`, the `}` that closes the Nodes loop. Lowercase `o`:

   ```js
   const services = tray.services ?? {};
   for (const label of document.querySelectorAll("[data-service]")) {
     const up = services[label.dataset.service];
     const bar = label.nextElementSibling;
     const percent = bar.nextElementSibling;
     bar.firstElementChild.style.width = up === undefined ? "0%" : up * 100 + "%";
     bar.firstElementChild.style.background = up < 0.99 ? "#fcb315" : "#87c540";
     percent.textContent = up === undefined ? "unknown" : (up * 100).toFixed(1) + "%";
     percent.style.color = up < 0.99 ? "#fcb315" : "#78cdd0";
   }
   ```

   - It goes through the rows on the page and looks each one up on the plate, so This page says "unknown".
   - `label.dataset.service` reads the tag, like `LINKDING`.
   - Each row is name, bar, percent. `nextElementSibling` steps from one to the next.
   - Yellow below 99%. P2 has Mealie yellow at 97.4% and n8n green at 99.2%, but no cutoff. 0.99 is my pick.

9. `:wq`. Command R. This page said unknown with an empty bar. Mealie was green at 100.0%, because 0.99981 rounds up.

10. Commit: `Frontend: fill the Services list from /status` (`1ce7710`).

### Jobs

1. Tab 2:

   ```bash
   curl -s localhost:8000/status | grep -o '"jobs":\[[^]]*\]' | tr '{' '\n'
   ```

   Three jobs, each with `name`, `last_run` (UTC) and `ok`.

   | Page | Plate |
   |---|---|
   | sheet sync | applications-sync |
   | fsi-scraper | fsi-scraper-conversa |
   | renovate | renovate |

2. nvim. The first one:

   ```
   :%s#>sheet sync<# data-job="applications-sync">sheet sync<#
   ```

   Then `:` and the up arrow to bring it back and change three spots for fsi-scraper. I wrote the renovate one myself and checked it before running it:

   ```
   :%s#>renovate<# data-job="renovate">renovate<#
   ```

3. `:wq`. Tab 2:

   ```bash
   grep -o 'data-job="[^"]*">[^<]*' static/index.html
   ```

   Only sheet sync. The other two did not go in. I do not know why.

4. nvim, fsi-scraper and renovate again, one at a time:

   ```
   :%s#>fsi-scraper<# data-job="fsi-scraper-conversa">fsi-scraper<#
   :%s#>renovate<# data-job="renovate">renovate<#
   ```

   The grep showed three.

5. nvim, `:115`, the `}` that closes the Services loop. Lowercase `o`. The first two lines are mine, the Services lines with `jobs`, `[]` and `data-job`. The rest under them:

   ```js
   const jobs = tray.jobs ?? [];
   for (const label of document.querySelectorAll("[data-job]")) {
     const job = jobs.find((one) => one.name === label.dataset.job);
     const badge = label.nextElementSibling;
     const word = job === undefined ? "unknown" : job.ok ? "OK" : "Not OK";
     badge.lastChild.textContent = word;
     badge.firstElementChild.style.background = word === "OK" ? "#87c540" : "#fcb315";
   }
   ```

   `jobs.find` hands back the job whose name matches the row's tag.

6. Three mistakes before it saved right:

   | What the screenshot showed | Fix |
   |---|---|
   | The five pasted lines, without the first two | `:115`, `o`, typed the two lines |
   | The `for` line said `data-service` | `:s/data-service/data-job/` on that line |
   | Then it said `data-jobs` | `:s/data-jobs/data-job/` |

   `data-jobs` gives no error. The loop finds no rows and the mockup's OK stays on the page. So I checked the file:

   ```bash
   grep -n '\[data-\|^}\|^fillTray' static/index.html
   ```

   Four lines in this order: `[data-service]`, `[data-job]`, `}`, `fillTray();`.

   ![data-jobs typo](screenshots/04-frontend/f2-13-jobs-loop-data-jobs-typo.png)

7. nvim, `:122`, the `badge.firstElementChild` line. Lowercase `o`:

   ```js
   const line = label.parentElement.nextElementSibling;
   const schedule = line.textContent.split(" · ")[0];
   const ran = job?.last_run;
   const minutes = Math.round((Date.now() - new Date(ran)) / 60000);
   const ago = minutes < 60 ? minutes + " min ago" : minutes < 1440 ? Math.round(minutes / 60) + " h ago" : Math.round(minutes / 1440) + " d ago";
   line.textContent = schedule + " · last run " + (ran ? ago : "unknown");
   ```

   - `.split(" · ")[0]` keeps "Hourly" and "Sundays 03:00".
   - `job?.last_run` only reads it if there is a job.
   - `/ 60000` turns milliseconds into minutes.

8. `:wq`, Command R. sheet sync 21 min ago, renovate 21 min ago, fsi-scraper 7 d ago.

9. Commit: `Frontend: fill the Jobs list from /status` (`e45f1b7`).

### Postgres

1. The Postgres line says `4/4 UP`. The text got its own span with a name tag:

   ```html
   <span id="postgres">4/4 UP</span>
   ```

2. nvim, inside `fillTray`:

   ```js
   const postgres = tray.postgres;
   document.getElementById("postgres").textContent =
     postgres === null ? "unknown" : Math.round(postgres) + "/4 UP";
   ```

   The `/4` is typed by hand, like the tunnel's `/8`.

3. Command R. 4/4 UP.

4. Commit: `Frontend: fill the Postgres line from /status` (`c13779d`).

### Brasil Language Lab

1. Tab 2. The `brasil` plate had Navidrome, Ollama and Open WebUI, each with `title`, `pods` 1 and `running` 1.

2. nvim. Navidrome first:

   ```
   :%s#>Navidrome</div># data-app="Navidrome">Navidrome</div>#
   ```

   `</div>` is in there because "Ollama" is also in the tools strip near the top of the page.

3. Tab 2:

   ```bash
   grep -no 'data-app="[^"]*">[^<]*' static/index.html
   ```

   Only Navidrome.

4. I wrote the other two and checked them before running them, one at a time:

   ```
   :%s#>Ollama</div># data-app="Ollama">Ollama</div>#
   :%s#>Open WebUI</div># data-app="Open WebUI">Open WebUI</div>#
   ```

   The grep showed three, all on line 55.

5. My first three lines for the loop:

   ```js
   const jobs = tray.brasil ?? [];
       for (const label of document.querySelectorAll("[data-brasil]")) {
         const job = jobs.find((one) => one.name === label.dataset.brasil);
   ```

   - `const jobs` was already used. The same name twice stops the whole script. It became `cards`.
   - The tag is `data-app`, not `data-brasil`.
   - This plate says `title`, not `name`.

6. nvim, under line 132, the Postgres line:

   ```js
   const cards = tray.brasil ?? [];
   for (const label of document.querySelectorAll("[data-app]")) {
     const app = cards.find((one) => one.title === label.dataset.app);
     const header = label.parentElement.parentElement.parentElement;
     const badge = header.lastElementChild.lastElementChild;
     const pods = header.parentElement.lastElementChild.firstElementChild;
     const missing = app === undefined || app.pods === null;
     const healthy = !missing && app.pods > 0 && app.running === app.pods;
     badge.lastChild.textContent = missing ? "unknown" : healthy ? "Healthy" : "Not Healthy";
     badge.firstElementChild.style.background = healthy ? "#87c540" : "#fcb315";
     pods.textContent = missing ? "unknown" : app.pods === 1 ? "1 pod" : app.pods + " pods";
   }
   ```

   Healthy means at least one pod and every pod running.

7. Save, Command R. All three said Healthy, 1 pod.

8. Commit: `Frontend: fill the Brasil cards from /status` (`16f8ae7`).

### Live Applications

1. nvim, tag the other 13 cards:

   ```
   :%s#>\(Audiobookshelf\|n8n\|Linkding\|Grafana\|Homepage\|Paperless-ngx\|CommaFeed\|Uptime Kuma\|Vaultwarden\|Mealie\|Wallabag\|Jellyfin\)</div># data-app="\1">\1</div>#g
   :%s#>This page</div># data-app="This page">This page</div>#
   ```

2. Change the `const cards` line so the loop reads both plates:

   ```js
   const cards = [...(tray.apps ?? []), ...(tray.brasil ?? [])];
   ```

3. The old `const cards` line was still above the new one. Two lines with the same name stop the script. I deleted the old one.

   ![Two const cards lines](screenshots/04-frontend/f2-22-two-const-cards-lines.png)

4. The app cards say "1 pod · n8n ns". The Brasil pods line would erase the "· n8n ns". These two lines replace the `pods.textContent` line:

   ```js
   const rest = pods.textContent.split(" · ")[1];
   pods.textContent = (missing ? "unknown" : app.pods === 1 ? "1 pod" : app.pods + " pods") + (rest ? " · " + rest : "");
   ```

5. Save, Command R. Paperless-ngx went from the mockup's 3 pods to 1 pod · paperless ns. Grafana went from 7 to 1 pod · monitoring ns. Each card counts only the app's own pods, my Phase 3 decision. This page says unknown.

6. Commit: `Frontend: fill the Live Applications cards from /status` (`ae319a5`).

### Security checklist

1. Tab 2:

   ```bash
   curl -s localhost:8000/status | grep -o '"security":\[[^]]*\]' | tr '{' '\n'
   ```

   Five items, same order as the page:

   | item | done |
   |---|---|
   | no inbound ports | true |
   | secrets encrypted in git (SOPS) | true |
   | this page: read-only RBAC | true |
   | SSO via Authentik | true |
   | containers run as non-root (in progress) | false |

2. One tag for the whole list, on line 43, the only `<ul>` in the file. nvim:

   ```
   :%s#<ul style=#<ul id="security" style=#
   ```

3. Tab 2:

   ```bash
   grep -no '<ul id="security"' static/index.html
   ```

   `43:<ul id="security"`.

4. nvim, `:145`, the `}` that closes the cards loop. New line under it:

   ```js
   const checks = tray.security ?? [];
   const rows = document.getElementById("security").children;
   for (const [spot, check] of checks.entries()) {
     const mark = rows[spot].firstElementChild;
     mark.textContent = check.done ? "✓" : "○";
     mark.style.color = check.done ? "#87c540" : "#fcb315";
     rows[spot].lastElementChild.textContent = check.item;
   }
   ```

   First item goes to the first line, second to the second. `entries()` gives the position and the item.

5. To see it work, I made the last item true for a minute. nvim, `apps.yaml`:

   ```
   :63s/false/true/
   ```

   Tab 1: Ctrl+C, then `uv run fastapi dev main.py`. `apps.yaml` is only read when the server starts.

6. Command R. Still yellow. Tab 2:

   ```bash
   sed -n '63p' apps.yaml
   curl -s localhost:8000/status | grep -o '"item":"containers[^}]*'
   grep -c 'const checks' static/index.html
   ```

   ```
   done: false
   "done":false
   0
   ```

   Neither edit was saved. The loop was on my screen in nvim but not in the file. I do not know why.

   ![Neither edit saved](screenshots/04-frontend/f3-06-neither-edit-saved.png)

7. Both edits again. Tab 2:

   ```bash
   grep -c 'const checks' static/index.html
   sed -n '63p' apps.yaml
   ```

   `1` and `done: true`. Restart, Command R. Green ✓.

8. nvim, `apps.yaml`, `:63s/true/false/`. Restart. It stays yellow until it is true.

9. Tab 1 showed a kr8s warning on restart: Kubernetes 1.36 is newer than the versions it lists. `/status` still answered.

10. Commit: `Frontend: fill the security checklist from /status` (`7dd11eb`). `apps.yaml` on GitHub still says `done: false`.

"Zero open ports" in the heading stays as typed text. Filling it from `inbound_ports` would lose the sienna color on "ports.".

### CPU chart

1. Tab 2:

   ```bash
   curl -s localhost:8000/status | uv run python -c "import json,sys; c=json.load(sys.stdin)['cpu_chart']; print(len(c)); print(c[:3])"
   ```

   `145`. The first three values were 11.7%, 11.2% and 13.6%. 145 because both ends of the 24 hours count.

2. The chart is 16 bars in one `<svg>` on line 48. 144 readings, 9 per bar, so each bar is an hour and a half.

3. My first tag command:

   ```
   :%s#<ul style=#<ul id="cpu_chart" style=#
   ```

   That is the checklist's tag. The chart starts with `<svg role="img"`:

   ```
   :%s#<svg role="img"#<svg id="cpu_chart" role="img"#
   ```

4. Tab 2:

   ```bash
   grep -no '<svg id="cpu_chart"' static/index.html
   ```

   `48:<svg id="cpu_chart"`.

5. nvim, `:153`, the `}` that closes the checklist loop. New line under it:

   ```js
   const points = (tray.cpu_chart ?? []).slice(-144);
   const averages = [];
   for (let start = 0; start < points.length; start += 9) {
     let sum = 0;
     for (const [time, value] of points.slice(start, start + 9)) {
       sum += value;
     }
     averages.push(sum / 9);
   }
   const tallest = Math.max(...averages);
   const bars = document.getElementById("cpu_chart").children;
   for (const [spot, bar] of [...bars].entries()) {
     const height = ((averages[spot] ?? 0) / tallest) * 62;
     bar.setAttribute("height", height);
     bar.setAttribute("y", 64 - height);
   }
   ```

   - `.slice(-144)` drops the oldest reading.
   - The first loop makes 16 averages of 9.
   - The tallest bar is the busiest hour and a half. The others are sized next to it, starting at zero.
   - `64 - height` keeps each bar on the bottom, because `y` in an svg counts from the top.

6. Tab 2:

   ```bash
   grep -c 'const tallest' static/index.html
   ```

   `1`. Command R. The bars were almost level. The mockup's climbed left to right. My CPU was steady all day.

   ![Live chart](screenshots/04-frontend/f3-11-cpu-chart-live-in-grafana-card.png)

7. The other option was starting the bars just under the lowest value instead of at zero, for more movement. Then 1% would look like a big jump. I kept zero.

8. Commit: `Frontend: fill the CPU chart from /status` (`50dee67`).

---

## Step 4.3: Refresh, Updated, and "unknown"

### Refresh every 30 seconds

1. nvim, `:171`, the `fillTray();` line. Lowercase `o`:

   ```js
   setInterval(fillTray, 30000);
   ```

   Runs `fillTray` every 30 seconds. No `()` after `fillTray`, so the timer gets the function and not its result. 30 seconds matches how long the server keeps a tray.

2. Tab 2:

   ```bash
   grep -n 'setInterval' static/index.html
   ```

   `173`, not 172.

3. Look at those lines:

   ```bash
   cat -n static/index.html | sed -n '170,174p'
   ```

   The line was below `</script>`. It would show as text on the page and never run.

   ![Below the script tag](screenshots/04-frontend/f4-02-setinterval-below-script-tag.png)

4. nvim:

   ```
   :173m171
   ```

   The grep said 172.

5. Command R, then watch tab 1. A `GET /status` line when the page loaded, then one every 30 seconds with no reload.

   ![GET /status every 30 seconds](screenshots/04-frontend/f4-05-get-status-every-30-seconds.png)

### Four tiles said unknown

1. CPU, Memory, Pod Restarts and Tunnel said "unknown". Pods, Nodes and Live Apps were fine. The first four come from Prometheus.

2. Tab 2:

   ```bash
   curl -s localhost:9090/-/ready
   ```

   With the port-forward up, this prints `Prometheus Server is Ready.` Tab 3 had stopped.

3. Tab 3, start it again:

   ```bash
   kubectl -n monitoring port-forward svc/prometheus-operated 9090
   ```

   The four tiles filled in on the next refresh, by themselves.

4. "unknown" was too wide for those tiles. It ran out of the tile and Tunnel dropped to a second row.

   ![Four tiles unknown](screenshots/04-frontend/f4-06-prometheus-tiles-unknown.png)

### Updated, seconds ago

1. nvim. Line 21 is "Updated 12 seconds ago" after a green dot:

   ```
   :21s#<span #<span id="updated" #
   ```

2. At the end of `fillTray`, before its `}`:

   ```js
   const updated = tray.updated;
   const age = Math.round(Date.now() / 1000 - updated);
   document.getElementById("updated").lastChild.textContent =
     updated == null ? "Updated unknown" : "Updated " + age + " seconds ago";
   ```

   `updated` is in seconds, from Python's `time.time()`. `Date.now()` is in milliseconds, so divide by 1000. `.lastChild` is the text after the dot. I chose to have it change every 30 seconds with the refresh, not count up every second.

3. Command R. It said "Updated 12 seconds ago" and never changed. 12 is the mockup's number.

4. The four lines were below the `}` that ends `fillTray`. Outside the function, `tray` does not exist. The browser stopped with `tray is not defined` before `fillTray();` and the timer, so nothing filled in. Every tile was back to the mockup: 18%, 47, 4/4. The page looked fine.

   ![Lines outside fillTray](screenshots/04-frontend/f4-07-updated-lines-outside-filltray.png)

5. nvim:

   ```
   :170m174
   ```

   That moved the `}` from line 170 to below line 174, so the four lines are inside.

6. Tab 2:

   ```bash
   sed -n '168,177p' static/index.html
   ```

   The four lines, `}`, `fillTray();`, `setInterval(fillTray, 30000);`, `</script>`.

### No mockup numbers on the page

1. nvim, eleven swaps, each on its own line and with its name tag:

   ```
   :36s#id="cpu">18%<#id="cpu">unknown<#
   :36s#id="memory">54%<#id="memory">unknown<#
   :36s#id="pods_running">47<#id="pods_running">unknown<#
   :36s#id="nodes">3/3<#id="nodes">unknown<#
   :36s#id="live_apps">13<#id="live_apps">unknown<#
   :36s#id="restarts">2<#id="restarts">unknown<#
   :36s#id="tunnel">4/4<#id="tunnel">unknown<#
   :22s#id="pill_nodes">3-Node Cluster<#id="pill_nodes">unknown<#
   :23s#id="pill_apps">13 Live Apps<#id="pill_apps">unknown<#
   :24s#id="uptime">99.6% up<#id="uptime">unknown<#
   :54s#id="postgres">4/4 UP<#id="postgres">unknown<#
   ```

2. Tab 2:

   ```bash
   grep -o '>unknown<' static/index.html | wc -l
   ```

   `7` after the tiles, `11` after the rest. `grep -c` would say 1 for the tiles, because it counts lines.

3. Commit: `Frontend: refresh every 30 seconds, live Updated time, unknown instead of mockup numbers` (`0cfff13`).

### Catch the error when the server is down

1. nvim, whole file:

   ```
   :%s/=== null/== null/g
   ```

   With an empty tray, `tray.cpu` is `undefined`, not `null`. `===` only matches `null`, so the tile would say `NaN%`. `==` matches both.

2. nvim, delete the two old fetch lines:

   ```
   :69,70d
   ```

3. `:68`, lowercase `o`, then:

   ```js
   let tray;
   try {
     const reply = await fetch("/status");
     tray = await reply.json();
   } catch {
     tray = {};
   }
   ```

   If the fetch fails, the tray is empty and every plate shows unknown. `let tray;` sits above the `try` because a name made inside curly braces only exists inside them.

4. What happened:

   | What I saw | Fix |
   |---|---|
   | The paste jumped around and landed in the wrong place | `:e!` to throw out unsaved changes, then the edit again |
   | `grep -c '=== null'` gave 0, but the block had no `let tray;` and no `try {`. A `catch` with nothing before it stops the whole script: `Unexpected token 'catch'` | `:68`, `o`, the two lines |
   | They went in under `const reply`, so `fetch` was outside the `try` | `:69m71` |

5. Tab 2:

   ```bash
   sed -n '68,77p' static/index.html
   ```

   `async function`, `let tray;`, `try {`, `const reply`, `tray = await`, `} catch {`, `tray = {};`, `}`, then `const cpu`.

   ![Right order](screenshots/04-frontend/f4-12-try-catch-in-the-right-order.png)

6. Command R. Tab 1, Ctrl+C. Within 30 seconds the tiles and pills said unknown and the header said "Updated unknown".

   ![Server stopped](screenshots/04-frontend/f4-13-page-unknown-with-server-stopped.png)

7. Tab 1, `uv run fastapi dev main.py`. The numbers came back by themselves.

8. Commit: `Frontend: show unknown when the server can't be reached` (`a3ec1f1`).

### Nodes list and chart label

1. nvim, line 50, the Nodes list:

   ```
   :50s#>Ready<#>unknown<#g
   :50s/#87c540/#fcb315/g
   ```

   Unknown with yellow dots, like the job and app badges.

2. `:105`, the line ending in `" Live Apps";`. Lowercase `o`:

   ```js
   for (const word of document.querySelectorAll('[id^="ready-"]')) {
     word.textContent = "unknown";
     word.previousElementSibling.style.background = "#fcb315";
   }
   ```

   This sets all three to unknown first, then the Nodes loop under it puts the real ones in. Without it, if the server dies while the page is open, the old Ready stays.

3. Tab 2:

   ```bash
   grep -o '>unknown<' static/index.html | wc -l
   sed -n '104,111p' static/index.html
   ```

   `14`, and the four lines sit between the Live Apps line and `const nodes`.

4. nvim, line 48, the chart label. `">Live<` is on that line once:

   ```
   :48s#">Live<#" id="chart_label">unknown<#
   ```

5. `:164`, the `const points` line. Lowercase `o`:

   ```js
   document.getElementById("chart_label").textContent =
     points.length === 0 ? "unknown" : "Live";
   ```

6. Tab 2:

   ```bash
   grep -o '>unknown<' static/index.html | wc -l
   sed -n '163,167p' static/index.html
   ```

   `15`, and the two lines sit between `const points` and `const averages`.

7. Command R. Live with bars, and the nodes Ready with green dots.

8. Commit: `Frontend: unknown for the Nodes list and chart label when data is missing` (`c1b28ab`).

---

## Step 4.4: Leftover mockup text

### Title, header label, Jellyfin link

1. Tab 2:

   ```bash
   grep -n '<title>' static/index.html
   ```

   Line 6: "L layout in Wada #255 Night and sienna, balanced".

2. nvim:

   ```
   :6s#<title>.*</title>#<title>status.projectpattie.com</title>#
   ```

   Tab 2, `sed -n '6p' static/index.html` showed the new title.

3. Tab 2:

   ```bash
   grep -n 'Health from Prometheus' static/index.html
   ```

   It printed the whole Live Applications section, because the whole section is one line.

   ![grep -n whole section](screenshots/04-frontend/f5-03-grep-prints-whole-long-line.png)

4. nvim:

   ```
   :%s/Health from Prometheus/Health from Kubernetes/g
   ```

   App health comes from Kubernetes. Tab 2:

   ```bash
   grep -no 'Health from [A-Za-z]*' static/index.html
   ```

   `48:Health from Kubernetes`.

5. Jellyfin's Visit link was `#`. I opened `jellyfin.projectpattie.com` on my phone with Wi-Fi off, and it loaded. Tab 2:

   ```bash
   grep -o 'href="#"' static/index.html | wc -l
   ```

   `1`. nvim:

   ```
   :%s#href="\#"#href="https://jellyfin.projectpattie.com"#
   ```

   `\#` because `#` is also the divider.

6. Commit: `Frontend: fix the page title, the health label and Jellyfin's link` (`7b25f7c`).

### A dash on the big tiles

1. "unknown" ran past the right edge of the seven big tiles. I could make the font smaller or show something shorter. I picked a long dash, on those seven tiles only.

2. nvim. To type the long dash: Ctrl+K, then `-`, then capital `M`.

   ```
   :36s/>unknown</>—</g
   :79,98s/"unknown"/"—"/
   ```

   Line 36 is the HTML for the seven tiles. Lines 79 to 98 are the seven tile lines in the script.

3. Tab 2:

   ```bash
   grep -o unknown static/index.html | wc -l
   sed -n '79p' static/index.html
   grep -c '"-"' static/index.html
   ```

   `20` (it was 34). Line 79 has `cpu == null ? "—"`. `0` plain hyphens, so it is the long dash.

4. Tab 1, Ctrl+C. The page still said "Health from Prometheus" and "unknown" cut off in the tiles. The 30-second refresh only fetches `/status`, never the page itself, so the open tab was the old page.

   ![Old page](screenshots/04-frontend/f5-09-tiles-still-unknown-before-reload.png)

5. Tab 2:

   ```bash
   curl -s localhost:8000/ | grep -c '—'
   ```

   `8`. The server was sending the new file.

6. Cmd+Shift+R. Server stopped: seven dashes inside the tiles, chart label unknown.

7. Commit: `Frontend: show a long dash on the stat tiles when there's no data` (`42aa6bb`).

### The Story

1. Line 61 had the placeholder `[YOUR STORY: two or three sentences on why you built this, in your own words.]`, in capitals with a square bracket.

2. A swap looking for "Your story" in lowercase did nothing. This one works:

   ```
   :61s#\[YOUR STORY[^<]*#This started with one question I kept asking my own cluster: is the lab up, and how is it doing? The answer lives on three old laptops, with zero open ports and everything driven from git. Every number on this page is live, and I wrote every query behind it.#
   ```

   `\[` is a real bracket. `[^<]*` is everything up to the next tag.

3. Tab 2:

   ```bash
   grep -c 'YOUR STORY' static/index.html
   ```

   `0`.

4. Commit: `Frontend: write The Story in the footer` (`9ce585a`).

---

## Step 4.5: Check against P2

1. Server in tab 1, port-forward in tab 3. Browser, `localhost:8000`, Cmd+Shift+R.
2. Full width window, P2 open next to it. Top to bottom: header and pills, hero, "Built on three old laptops", the seven tiles, section buttons, Live Applications, Nodes, Services, Jobs and Databases, Brasil, Platform Engineering, footer.
3. Same at phone width.
4. It matched. Nothing changed.

At about 1100 pixels wide or less, the Tunnel tile drops to a second row. The tile row is `repeat(auto-fit, minmax(140px, 1fr))`, so each tile is at least 140 pixels and the window width decides how many fit.

---

## Troubleshooting

| What I saw | Cause | Fix |
|---|---|---|
| grep prints half the page | One line is a whole section | `grep -o` or `grep -no` |
| `maximum repetition exceeds 255` | The Mac's grep limit | 250 or less |
| A tile says `NaN%` | Wrong plate name | Check it with curl first |
| Every mockup number is back | The script stopped | `sed -n` around the last edit. A line outside `fillTray`, below `</script>`, a name used twice, or a `catch` with no `try` |
| A list keeps the mockup values, no error | Typo in the `data-` name | grep the file for the name |
| Four tiles unknown, three fine | Port-forward down | `curl -s localhost:9090/-/ready`, then restart tab 3 |
| My edits are not on the page | Old page in the browser | Cmd+Shift+R |
| An `apps.yaml` change does not show | Read only at start | Restart the server |
| On screen in nvim, not in the file | Not saved | `grep -c` or `sed -n` on the file |
| A paste lands in the wrong place | Not in insert mode | `:e!`, then again |

## Docs I used

- [FastAPI: Static Files](https://fastapi.tiangolo.com/tutorial/static-files/)
- [FastAPI: Frontend](https://fastapi.tiangolo.com/tutorial/frontend/)
- [MDN: Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN: Document.getElementById()](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById)
- [MDN: Document.querySelectorAll()](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll)
- [MDN: HTMLElement.dataset](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dataset)
- [MDN: Element.nextElementSibling](https://developer.mozilla.org/en-US/docs/Web/API/Element/nextElementSibling)
- [MDN: Array.prototype.find()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
- [MDN: Array.prototype.entries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)
- [MDN: Nullish coalescing operator (??)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
- [MDN: Optional chaining (?.)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
- [MDN: Element.setAttribute()](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttribute)
- [MDN: setInterval()](https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval)
- [MDN: Date.now()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now)
- [MDN: try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
- [MDN: Equality comparisons and sameness](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness)
- [MDN: repeat()](https://developer.mozilla.org/en-US/docs/Web/CSS/repeat)
- [Neovim: substitute](https://neovim.io/doc/user/change.html#%3Asubstitute), [patterns](https://neovim.io/doc/user/pattern.html) and [digraphs](https://neovim.io/doc/user/digraph.html)

## Commits in this phase

1. `Frontend: serve P2 from static with app.frontend` (`c513256`)
2. `Frontend: fill the Cluster CPU tile from /status` (`5988107`)
3. `Frontend: fill the Cluster Memory tile from /status` (`2f6e221`)
4. `Frontend: fill Pods Running and Nodes Ready from /status` (`2499582`)
5. `Frontend: fill Live Apps, Pod Restarts and Cloudflare Tunnel from /status` (`36f09b4`)
6. `Frontend: fill the uptime pill from /status` (`c2cf866`)
7. `Frontend: fill the header pills from /status` (`66eb169`)
8. `Frontend: fill the Nodes list from /status` (`1f18dae`)
9. `Frontend: fill the Services list from /status` (`1ce7710`)
10. `Frontend: fill the Jobs list from /status` (`e45f1b7`)
11. `Frontend: fill the Postgres line from /status` (`c13779d`)
12. `Frontend: fill the Brasil cards from /status` (`16f8ae7`)
13. `Frontend: fill the Live Applications cards from /status` (`ae319a5`)
14. `Frontend: fill the security checklist from /status` (`7dd11eb`)
15. `Frontend: fill the CPU chart from /status` (`50dee67`)
16. `Frontend: refresh every 30 seconds, live Updated time, unknown instead of mockup numbers` (`0cfff13`)
17. `Frontend: show unknown when the server can't be reached` (`a3ec1f1`)
18. `Frontend: unknown for the Nodes list and chart label when data is missing` (`c1b28ab`)
19. `Frontend: fix the page title, the health label and Jellyfin's link` (`7b25f7c`)
20. `Frontend: show a long dash on the stat tiles when there's no data` (`42aa6bb`)
21. `Frontend: write The Story in the footer` (`9ce585a`)

The finished `static/index.html` is in the [status-dashboard repo](https://github.com/CravenCraven/status-dashboard/blob/main/static/index.html).

## Screenshots

All in `screenshots/04-frontend/`.

| File | What it shows |
|---|---|
| `f1-03-grep-whole-page-one-line.png` | grep printing the whole page |
| `f1-04-grep-repetition-over-255.png` | The 255 limit error |
| `f1-05-grep-cluster-cpu-slice.png` | Slice around "Cluster CPU", with 18% |
| `f1-06-id-cpu-added.png` | `id="cpu">18%` found once |
| `f1-07-index-html-end-of-file.png` | `</body>` on line 67 |
| `f1-08-script-below-body.png` | Script typed below `</body>` |
| `f1-09-grep-cluster-memory-54.png` | Memory tile, 54% |
| `f1-10-memory-id-substitute.png` | The memory name tag command |
| `f1-11-waiter-memory-lines.png` | Memory lines two spaces too far in |
| `f1-12-curl-pods-running-69.png` | `pods_running` 69 |
| `f1-13-curl-nodes-ready-and-total.png` | `nodes_ready` 3, `nodes_total` 3 |
| `f1-14-waiter-nodes-lines.png` | Nodes tile lines |
| `f1-15-curl-live-apps-12-and-check.png` | `live_apps` 12, mockup 13 found once |
| `f1-16-curl-restarts-and-short-grep.png` | `restarts` 0.0, grep too short |
| `f1-17-grep-pod-restarts-mockup-2.png` | Pod Restarts tile, 2 |
| `f1-18-grep-cloudflare-tunnel-4-of-4.png` | Tunnel tile 4/4 |
| `f1-19-curl-tunnel-8.png` | `tunnel` 8.0 |
| `f1-20-curl-uptime-and-pill.png` | `uptime` 0.9944, pill 99.6% up |
| `f1-21-waiter-with-uptime-all-one-color.png` | nvim all one color |
| `f1-22-grep-header-pills.png` | The two header pills |
| `f2-01-node-name-tags-saved-script-lines-missing.png` | Six node tags, no script lines |
| `f2-02-nodes-loop-in-filltray.png` | The Nodes loop |
| `f2-03-services-plate-12-apps.png` | Services plate |
| `f2-04-services-names-found-once.png` | Each name found once |
| `f2-05-services-tags-missing-mealie-wallabag.png` | 10 of 13 tags |
| `f2-06-services-13-tags.png` | 13 tags |
| `f2-07-services-loop-in-filltray.png` | The Services loop |
| `f2-08-jobs-plate-three-jobs.png` | Jobs plate |
| `f2-09-jobs-tags-only-sheet-sync.png` | One of three job tags |
| `f2-10-jobs-three-tags.png` | Three job tags |
| `f2-11-jobs-block-missing-first-two-lines.png` | Jobs block with no start |
| `f2-12-jobs-loop-still-says-data-service.png` | Wrong label name |
| `f2-13-jobs-loop-data-jobs-typo.png` | The `data-jobs` typo |
| `f2-14-jobs-loop-check-four-lines.png` | Loop fixed |
| `f2-16-jobs-last-run-lines.png` | Last run lines |
| `f2-17-postgres-lines.png` | Postgres lines |
| `f2-18-brasil-plate-three-apps.png` | Brasil plate |
| `f2-19-brasil-tags-only-navidrome.png` | One of three Brasil tags |
| `f2-20-brasil-three-tags.png` | Three Brasil tags |
| `f2-21-brasil-loop-in-filltray.png` | The Brasil loop |
| `f2-22-two-const-cards-lines.png` | Two `const cards` lines |
| `f2-23-live-apps-loop-finished.png` | The finished cards loop |
| `f3-01-security-plate-five-items.png` | Security plate |
| `f3-02-security-tag-line-43.png` | Tag on line 43 |
| `f3-03-security-loop-in-filltray.png` | The checklist loop |
| `f3-04-security-card-still-yellow.png` | Still yellow |
| `f3-05-server-restarted-kr8s-version-warning.png` | Restart and the kr8s warning |
| `f3-06-neither-edit-saved.png` | `done: false`, `"done":false`, `0` |
| `f3-07-security-loop-pasted-again.png` | The loop the second time |
| `f3-08-both-edits-saved.png` | `1` and `done: true` |
| `f3-09-cpu-chart-plate-145-readings.png` | CPU plate, 145 readings |
| `f3-10-cpu-chart-tag-line-48.png` | Tag on line 48 |
| `f3-11-cpu-chart-live-in-grafana-card.png` | The live chart |
| `f4-01-setinterval-on-line-173.png` | The grep says 173 |
| `f4-02-setinterval-below-script-tag.png` | The line below `</script>` |
| `f4-03-setinterval-moved-above-script-tag.png` | After the move |
| `f4-04-setinterval-on-line-172.png` | The grep says 172 |
| `f4-05-get-status-every-30-seconds.png` | Server log in tab 1 |
| `f4-06-prometheus-tiles-unknown.png` | Four tiles unknown, Tunnel on a second row |
| `f4-07-updated-lines-outside-filltray.png` | The four lines below the `}` |
| `f4-08-paste-landed-in-the-wrong-place.png` | The paste in the wrong place |
| `f4-09-try-missing-from-catch-block.png` | `let tray` and `try` missing |
| `f4-10-fetch-outside-the-try.png` | `const reply` above `let tray` |
| `f4-11-let-tray-inside-the-try.png` | `let tray` under `const reply` |
| `f4-12-try-catch-in-the-right-order.png` | The right order |
| `f4-13-page-unknown-with-server-stopped.png` | Server stopped |
| `f4-14-nodes-reset-lines-in-place.png` | The four Nodes lines, count 14 |
| `f4-15-chart-label-before-the-two-lines.png` | Count 14 |
| `f4-16-chart-label-lines-in-place.png` | Count 15 |
| `f5-01-title-on-line-6.png` | The mockup title on line 6 |
| `f5-02-title-changed.png` | The new title |
| `f5-03-grep-prints-whole-long-line.png` | `grep -n` printing a whole section |
| `f5-04-health-from-kubernetes-on-48.png` | `48:Health from Kubernetes` |
| `f5-05-jellyfin-link-in-place.png` | The Jellyfin link |
| `f5-06-unknown-count-20.png` | Count 20 |
| `f5-07-line-79-has-the-dash.png` | Line 79 with the dash |
| `f5-08-no-plain-hyphens.png` | `grep -c '"-"'` gives 0 |
| `f5-09-tiles-still-unknown-before-reload.png` | Old page, tiles cut off |
| `f5-10-old-page-health-from-prometheus.png` | Old page, old header |
| `f5-11-tiles-live-after-restart.png` | Live tiles, Tunnel on its own row |
| `f5-12-header-still-prometheus.png` | Header still old before the hard reload |
| `f5-13-story-placeholder-on-61.png` | The placeholder |
| `f5-14-story-pushed.png` | The push |
