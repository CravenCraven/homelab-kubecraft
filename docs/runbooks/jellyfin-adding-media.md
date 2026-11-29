# Runbook: Adding media to Jellyfin

**What this does:** copies a movie or show from my Mac into Jellyfin's media volume on the cluster, then gets Jellyfin to show it.

**Where the files end up:** the `jellyfin-media` PVC (50Gi, on the Dell), mounted in the pod at `/media`. The copy on my Mac is only passing through. I can delete it after.

Setup is in [jellyfin.md](jellyfin.md).

---

## 1. Name the file

Jellyfin matches movies by title and year. Name it before copying.

| Type | Name it like |
|---|---|
| Movie | `Movie Name (2019).mkv` |
| TV show | `Show Name (2015)/Season 01/Show Name S01E01.mkv` |

## 2. Go to the folder the file is in

```bash
cd ~/Downloads
ls
```

Make sure the file is actually there. If it's not in the list, it didn't download yet.

## 3. Get the pod name

```bash
kubectl get pods -n jellyfin
```

Copy the whole name, like `jellyfin-69d79f787c-qjqbc`.

**No `< >` around it.** In instructions, `<pod>` means "put the name here". Bash reads `<` as "read from a file" and fails with `No such file or directory`.

The pod name changes every time the pod restarts, so get it fresh each time.

## 4. Check there's room

```bash
kubectl exec -n jellyfin jellyfin-69d79f787c-qjqbc -- df -h /media
```

| Part | What it does |
|---|---|
| `kubectl exec` | Runs a command inside the pod |
| `-n jellyfin` | In the jellyfin namespace |
| `--` | Everything after this is the command to run inside |
| `df -h /media` | Shows used and free space on the media volume |

Look at the `Avail` column. The volume is 50Gi total.

## 5. Make the folder (first time only)

```bash
kubectl exec -n jellyfin jellyfin-69d79f787c-qjqbc -- mkdir -p /media/movies
```

`-p` means "don't complain if it already exists". For shows, use `/media/shows`.

## 6. Copy the file in

```bash
kubectl cp "Movie Name (2019).mkv" jellyfin/jellyfin-69d79f787c-qjqbc:/media/movies/
```

| Part | What it does |
|---|---|
| `kubectl cp` | Copies a file between my machine and a pod |
| `"Movie Name (2019).mkv"` | The file on my Mac. Quotes because of the spaces |
| `jellyfin/` | Namespace |
| `jellyfin-69d79f787c-qjqbc` | Pod |
| `:/media/movies/` | Folder inside the pod |

No progress bar. It's done when the prompt comes back. Big files take a while over WiFi.

## 7. Check it landed

```bash
kubectl exec -n jellyfin jellyfin-69d79f787c-qjqbc -- ls -lh /media/movies
```

The size should match the file on my Mac. `0` or something tiny means the copy failed. Copy it again.

## 8. Make sure there's a library (first time only)

The setup wizard doesn't always create one.

1. Profile icon → **Dashboard** → **Libraries**
2. If there's no Movies library: **Add Media Library**
3. Content type: **Movies**
4. **Folders** → **+** → `/media/movies` → **OK** → **OK**

For shows: content type **Shows**, folder `/media/shows`.

## 9. Scan

Dashboard → Libraries → **Scan All Libraries**.

## 10. Watch it

**Not from the Dashboard.** The Movies card on the Libraries page is a settings card. Clicking it opens settings, not the movie.

1. Click the **house icon** (top left) to go Home
2. **My Media** → **Movies**
3. Click the movie → **Play**

## 11. Clean up

```bash
rm "Movie Name (2019).mkv"
```

From `~/Downloads`. Only after step 7 shows the right size.

---

## Faster: save the pod name once

```bash
POD=$(kubectl get pods -n jellyfin -o jsonpath='{.items[0].metadata.name}')
echo $POD
```

| Part | What it does |
|---|---|
| `POD=` | Makes a variable called `POD` in this terminal |
| `$( ... )` | Runs the command inside and uses its output |
| `-o jsonpath='{.items[0].metadata.name}'` | Prints only the name of the first pod, nothing else |
| `echo $POD` | Shows what got saved |

Then use `$POD` anywhere the pod name goes:

```bash
kubectl cp "Movie Name (2019).mkv" jellyfin/$POD:/media/movies/
kubectl exec -n jellyfin $POD -- ls -lh /media/movies
```

The variable only lasts until I close that terminal.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `bash: jellyfin-...: No such file or directory` | `< >` around the pod name | Remove them |
| `... does not exist` on `kubectl cp` | File isn't in this folder, or the name is different | `ls` and check the exact name. Download it first |
| `error: unable to upgrade connection` or `pods not found` | Pod restarted, name changed | `kubectl get pods -n jellyfin` again |
| Jellyfin says nothing is here | No library, or not scanned | Step 8, then step 9 |
| Clicking the Movies card opens a settings menu | That's the Dashboard | Go Home (step 10) |
| Movie shows with no poster | Name doesn't match a real title, or no year | Rename to `Title (Year)` and rescan |
| File is `0` bytes in the pod | Copy got cut off | Copy again |
| Out of space | 50Gi PVC is full | Delete something, or wait for the NAS |

## Later

- Movies on my Mac could be shared over the network, but Jellyfin would need an SMB driver on the cluster and the Mac would have to stay awake. The NAS does this better.
- When the NAS is built, `/media` moves there and copying files in gets a lot easier.
