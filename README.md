🇬🇧 English · [🇩🇪 Deutsch](README.de.md)

# SAOS YT

A keyboard-driven music player skin for YouTube, made for ADHD-friendly use: your own account, playlists and search in a plain table UI without thumbnails or recommendations, a gapless queue and local offline playback. Runs as a Brave/Chromium extension on a Linux desktop.

Android version: [saos-yt-apk](https://github.com/Saos-EBB/saos-yt-apk)

## Why, what, hard part, next

- **Why:** The normal YouTube page is built for browsing, not for listening. Thumbnails and recommendations pull my attention away all the time. I wanted a calm player I can drive entirely from the keyboard, with a queue that plays only the part of a track I care about (DJ sets, favourite sections) and no gaps between tracks.
- **What I built:** An MV3 extension that replaces `youtube.com/robots.txt` with its own interface. That page lives on YouTube's origin, so login, search and playlists work, but YouTube's own JavaScript does not run there. Playback happens in two hidden `/watch` iframes, the sound goes through WebAudio. Around it: a native messaging host for system-wide bass boost and downloads, a local player, and a userscript build.
- **The hard part:** Making hand-over between tracks gapless. The next entry is preloaded muted in the second hidden player and waits at its start mark, but YouTube's player does not cooperate: ads must be allowed to run through, it reports `ended` right after an ad, and it likes to jump away from the start position. The code detects ads, ignores the false end signal for a moment and keeps pulling the player back to the mark.
- **Next:** Tests, Firefox support, English file names.

Built with Claude Code as a helper. I decide, review and test.

## Features

- **Search as a table.** Title, channel, length instead of a thumbnail wall.
- **Account playlists as a tree.** Open, queue all or single tracks, add or remove tracks.
- **Queue with a start/end range per entry.** The same track can appear several times with different ranges. Drag and drop, Shift+Up/Down to move, duplicate, rename, three loop modes (off / entry / queue).
- **Gapless playback** by preloading the next entry in a second hidden player.
- **Visualizer** in the player bar.
- **Local lists and favs.** Local "tile lists" stay in the browser and are never sent to YouTube. A renamed queue entry goes into `favs`, range included.
- **Auto-download.** Favs and tracks played more than 5 times are fetched with `yt-dlp` as Opus with cover and metadata into your XDG music folder (`~/Music/YT`). Only the chosen range is kept, nothing is downloaded twice, and the track then plays from the local file. Shift+Alt+D downloads the whole queue.
- **Global timestamps.** Meta+F1 works from any window: first press marks a start, second press marks the end, saved under the track.
- **System bass boost** (key `b`): a PipeWire filter (-5 dB pre-gain, +9 dB low shelf at 100 Hz) for the whole system.
- **Headphone awareness.** Unplugging headphones (jack or Bluetooth) pauses, plugging in resumes.
- **Ctrl+K** switches between normal YouTube and SAOS YT, and queues the video you were watching.
- **Local player** (`saos-ytl`) plays everything in `~/Music/YT` offline.
- **Userscript build** for machines without the extension (no bass, no downloads).

## Tech stack

JavaScript (Manifest V3 extension, WebAudio), Bash, Python (native messaging host), PipeWire/`pactl`, `yt-dlp`, `ffmpeg`, Hyprland for launcher and hotkeys. Source comments and some file names are in German.

## Quick start

Requirements: Linux with Brave (other Chromium browsers via `--browser-dir`), `python3`, `yt-dlp`, `ffmpeg`, `node`, PipeWire with `pactl`, `jq`, `notify-send`, `xdg-user-dir`. Hyprland is optional: without it, open `brave --app=https://www.youtube.com/robots.txt` yourself.

```bash
git clone https://github.com/Saos-EBB/saos-yt.git ~/dev/saos-yt
cd ~/dev/saos-yt
./install.sh
```

`install.sh` links `bin/*` into `~/.local/bin` and registers the native messaging host for Brave. Then open `brave://extensions`, enable Developer mode, choose Load unpacked and pick `apps/yt-skin`. Log in to YouTube in the same Brave profile. If you move the repo, run `./install.sh` again and reload the extension.

Hyprland keybinds (example):

```ini
bind = SUPER, Y, exec, ~/.local/bin/saos-yt
bind = SUPER SHIFT, Y, exec, ~/.local/bin/saos-ytl
bind = SUPER, F1, exec, ~/.local/bin/saos-yt-mark
exec-once = ~/.local/bin/saos-bassboost wiederherstellen
```

Userscript: `apps/yt-skin/userscript-bauen [target.user.js]` builds a `.user.js` for Tampermonkey or Violentmonkey.

### Keys

`/` search · `j k` / arrows move · `Enter` play/open · `n` / `m` queue next / append · `a` add to playlist · `p` queue whole list · `d` duplicate · `e` edit range · `F2` rename · `Shift/Alt+Up/Down` move entry · `Backspace` / `x x` remove · `Space` play/pause · `l` loop · `b` bass boost · `Shift+Alt+L` save queue as local list · `Shift+Alt+D` download queue · `Meta+F1` timestamp · `Ctrl+K` switch YouTube / SAOS YT.

### Troubleshooting

- **"Loading" forever:** YouTube may show a captcha for your IP, which the hidden player cannot display. Check with `curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" "https://www.youtube.com/watch?v=dQw4w9WgXcQ"`. On a 302 to `/sorry`, solve the captcha in a normal Brave tab.
- **Bass, Meta+F1 or downloads do not react:** run `./install.sh` again and reload the extension.

## Project structure

```
apps/yt-skin/   the extension (UI, background, bridge, userscript builder)
apps/yt-lokal/  local offline player
bin/            launcher and helper scripts, native messaging host
native-host/    host manifest template
install.sh      links scripts, registers the host
```

## Responsible use

Unofficial personal project, not affiliated with or endorsed by YouTube or Google. It uses YouTube's internal web endpoints and may break when they change; use it only with content you are allowed to play and keep, and respect YouTube's Terms of Service.

## License

GPL-3.0, see [LICENSE](LICENSE). Copyright (c) 2026 Saos-EBB.
