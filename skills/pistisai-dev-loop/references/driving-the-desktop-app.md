# Driving the PistisAI desktop app to reproduce a bug

A bug that was reported from this machine gets reproduced on this machine, not reasoned about from source. These are the mechanics that worked, after several dead ends.

## The AppImage has two processes

`Pistisai-Linux-<v>-x86_64.AppImage` extracts and spawns a child called `./pistisai`. **The child holds the single-instance lock.** Killing the wrapper leaves the child alive, and the next launch exits with:

```
[Main] Another instance is already running (callback forwarded: false). Exiting.
```

Kill the child, and use a pattern that cannot match your own shell command:

```bash
P=$(pgrep -f "^./pistisai$" | head -1) && kill "$P"
```

A `pgrep -f Pistisai-Linux` in the same command line matches the shell running it and kills itself.

## It writes no log file

The only record of a failure is stdout. Launch it from a shell so you can keep it:

```bash
cd ~/Downloads && env -u PISTISAI_LOCAL_BRAIN_KEY GDK_BACKEND=x11 WAYLAND_DISPLAY= DISPLAY=:1 \
  ./Pistisai-Linux-<v>-x86_64.AppImage > /tmp/pistisai-<what>.log 2>&1
```

(with `terminal(background=true)` — a bare `&` is refused). The log carries the app's own `[Hermes]`, `[SetupWizard]`, `[ConversationStorage]` and `Bad state` lines, which is where every real answer in the a recorded date sessions came from.

## Wayland-native is invisible to the X11 tooling

Launched normally on COSMIC the window is a Wayland client: `computer_use` → `list_windows` shows nothing and a composited screen grab omits it. That is not a crash, and it does not mean the app failed to start — check the log. Setting `GDK_BACKEND=x11` (with `WAYLAND_DISPLAY=` and `DISPLAY=:1`) makes it an Xwayland client that X11 tooling can both see and click.

## Checking a running app without touching it

"Is the app OK?" is answered without clicking anything. Run these in order; each one proves a different link, and none of them needs the window:

```bash
ps -o pid,etime,%cpu,rss,cmd -C pistisai            # wrapper + child; the child is ./pistisai
ss -ltnp | grep -E '1337|27182'                     # 1337 = app router, 27182 = single-instance lock
curl -s http://127.0.0.1:1337/health                # OK
curl -s http://127.0.0.1:8642/health                # Hermes runtime: {"status":"ok","version":...}
curl -s http://127.0.0.1:1337/api/sessions          # proxies to Hermes with the app's key
curl -s http://127.0.0.1:1337/api/sessions/<id>/messages
cat ~/.local/share/app.pistisai.pistisai/shared_preferences.json
ls -l ~/.local/share/app.pistisai.pistisai/local_brain.sqlite-wal
```

- `/health` on 1337 is the app's own router; a 200 there with an empty `/api/sessions` means the app is up but pointed at a runtime with no history — read `settings_hermes_url` in the preferences file before blaming the app.
- `-wal` mtime moving forward means the local brain is being written: the keystore key is present and conversation storage is working. A frozen WAL plus a `Bad state` line is the keyring case below.
- `GET /v1/models` on 1337 lists only models whose provider is registered **inside the app**, so it returns `{"data":[]}` while the app is happily talking to a Hermes backend, which lists its own model at 8642. Empty here is not a fault; do not report it as one.
- A `bwrap` child under the app process is the desktop-control sandbox coming up, not a stray process.

## Screen capture on COSMIC

`grim` fails with `compositor doesn't support wlr-screencopy-unstable-v1`, and X11 tooling cannot see a Wayland-native window at all. Use the portal tool, non-interactively, into a directory:

```bash
cosmic-screenshot --interactive=false --modal=false --notify=false --save-dir /tmp
```

It writes `Screenshot_<date>_<time>.png` — on a multi-monitor desktop that is one wide image (e.g. 5760x1080, three 1920 panels). Read the whole thing, then crop each panel by pixel region when you need detail; a single full-frame read is easy to misdescribe (a Linux desktop can be reported as Windows, and a background app mistaken for the app under test).

## Clicks: trust the app, not the screenshot

- AT-SPI element clicks fail with *"no AT-SPI application for pid"* / *"element N not found"* for this app even when the tree lists the widgets. Use coordinates.
- Window position comes from `xdotool getwindowgeometry <id>`; screen point = window position + window-relative point. Click there with `xdotool mousemove <x> <y> click 1`, after `xdotool windowfocus --sync <id>`.
- **`computer_use` can answer `screen unchanged` after a click that landed.** Twice it reported no change while the app log showed `[SetupWizard] Setup deferred by user` — the click had worked and the capture was stale. Verify an action by its effect in the log or in the API, never by the capture alone.
- A window can be `WM_STATE: Normal` and still not be composited on screen; `scrot` on Xwayland returns a black frame for it. Neither is evidence of anything.

## Capture the request on the wire

The backend is local, so the failing call is capturable:

```bash
sudo -n tcpdump -i lo -s 0 -w /tmp/api.pcap 'tcp port 8642' -c 400   # background, then act
sudo -n tcpdump -A -r /tmp/api.pcap | grep -A25 'POST /api/sessions'
```

This is what turned "the agent could not complete that request" into the actual 400 body (`invalid_title`, session `api_…`). Follow the response past the headers with `sed -n '/400 Bad Request/,+30p'` on the `-A` dump; the body sits after `Content-Length`.

## Local state worth knowing before you touch it

- `~/.local/share/app.pistisai.pistisai/shared_preferences.json` — hermes URL, active backend, access profile, whether setup was deferred. No secrets.
- `local_brain.sqlite` — encrypted. If its key is not in the OS keystore the app throws `Bad state: An encrypted local_brain.sqlite exists … no encryption key was found` and the UI shows *"Chat history is not being saved"*. Archiving the trio (`sqlite`, `-wal`, `-shm`) is safe and reversible; deleting is not.
- The app reads that key from the OS keystore under `application=flutter_secure_storage_service, account=local_brain_encryption_key`. **Seeding that one entry** is the cleanest stopgap — a launch with no environment variable at all then opens the database, which is how you tell a real keyring problem from the app's own broken write path:

  ```bash
  KEY=$(openssl rand -hex 32)
  printf '%s' "$KEY" | secret-tool store --label="local_brain_encryption_key" \
    application flutter_secure_storage_service account local_brain_encryption_key
  secret-tool lookup application flutter_secure_storage_service account local_brain_encryption_key | wc -c   # expect 64
  ```

  A restart then logging `[ConversationStorage] Loaded N conversations` with no `Bad state` proves the read path works and the defect is the write. `secret-tool` ships in `libsecret-tools`. Prefer this over writing the key into an env file or a config: the code is explicit that keys do not belong in config files, and a seeded keystore entry needs no wrapper around the app.
- `GET /health` on the Hermes port answers 200 while chat still fails. "Connected" in the title bar proves the socket, nothing more.
- The app's own router listens on `127.0.0.1:1337`; `/api/sessions` there proxies to Hermes, `/v1/chat/completions` expects a provider-prefixed model and is not the UI path.
