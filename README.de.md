[🇬🇧 English](README.md) · 🇩🇪 Deutsch

# SAOS YT

Ein tastaturgesteuerter Musikplayer-Skin für YouTube, gemacht für ADHS-freundliche Nutzung: eigenes Konto, Playlists und Suche in einer schlichten Tabellen-Oberfläche ohne Thumbnails und Empfehlungen, lückenlose Queue, lokale Offline-Wiedergabe. Läuft als Brave/Chromium-Erweiterung auf einem Linux-Desktop.

Android-Version: [saos-yt-apk](https://github.com/Saos-EBB/saos-yt-apk)

## Warum, was, schwierigster Teil, als Nächstes

- **Warum:** Die normale YouTube-Seite ist zum Stöbern gebaut, nicht zum Hören. Thumbnails und Empfehlungen ziehen ständig meine Aufmerksamkeit weg. Ich wollte einen ruhigen Player, den ich komplett per Tastatur bediene, mit einer Queue, die nur den Teil eines Tracks spielt, der mich interessiert (DJ-Sets, Lieblingsstellen), und ohne Pausen zwischen den Titeln.
- **Was ich gebaut habe:** Eine MV3-Erweiterung, die `youtube.com/robots.txt` durch eine eigene Oberfläche ersetzt. Die Seite liegt auf YouTubes Origin, also funktionieren Login, Suche und Playlists, aber YouTubes eigenes JavaScript läuft dort nicht. Abgespielt wird in zwei unsichtbaren `/watch`-iframes, der Ton läuft über WebAudio. Drumherum: ein Native-Messaging-Host für systemweiten Bass-Boost und Downloads, ein lokaler Player und ein Userscript-Build.
- **Der schwierigste Teil:** Der lückenlose Übergang zwischen Titeln. Der nächste Eintrag wird stumm im zweiten unsichtbaren Player vorgeladen und wartet an seiner Startmarke, aber YouTubes Player spielt nicht mit: Werbung muss durchlaufen dürfen, direkt danach meldet er fälschlich „ended“, und er springt gern von der Startposition weg. Der Code erkennt Werbung, ignoriert das falsche Ende kurz und zieht den Player zur Marke zurück.
- **Als Nächstes:** Tests, Firefox-Support, Dateinamen auf Englisch.

Mit Claude Code als Helfer gebaut. Ich entscheide, prüfe und teste.

## Funktionen

- **Suche als Tabelle.** Titel, Kanal, Länge statt Thumbnail-Wand.
- **Konto-Playlists als Baum.** Aufklappen, ganz oder einzeln einreihen, Titel hinzufügen oder entfernen.
- **Queue mit Start/Ende je Eintrag.** Derselbe Track kann mehrfach mit verschiedenen Bereichen drinstehen. Drag & Drop, Verschieben mit Shift+Hoch/Runter, Doppeln, Umbenennen, drei Loop-Modi (aus / Eintrag / Queue).
- **Nahtlose Wiedergabe** durch Vorladen des nächsten Eintrags in einem zweiten unsichtbaren Player.
- **Visualizer** in der Player-Leiste.
- **Lokale Listen und Favs.** Lokale „Tile-Listen“ bleiben im Browser und gehen nie an YouTube. Ein umbenannter Queue-Eintrag landet mit Bereich in `favs`.
- **Auto-Download.** Favs und Tracks, die öfter als 5-mal gehört wurden, lädt `yt-dlp` als Opus mit Cover und Metadaten in den XDG-Musikordner (`~/Musik/YT`). Nur der gewählte Bereich wird behalten, nichts doppelt geladen, danach spielt der Track aus der lokalen Datei. Shift+Alt+D lädt die ganze Queue.
- **Globale Timestamps.** Meta+F1 geht aus jedem Fenster: erster Druck setzt den Anfang, zweiter das Ende, gespeichert unter dem Track.
- **System-Bass-Boost** (Taste `b`): PipeWire-Filter (−5 dB Vorverstärkung, +9 dB Low-Shelf bei 100 Hz) für das ganze System.
- **Kopfhörer-Erkennung.** Raus (Klinke oder Bluetooth) pausiert, wieder rein spielt weiter.
- **Strg+K** schaltet zwischen normalem YouTube und SAOS YT um und reiht das gerade offene Video ein.
- **Lokaler Player** (`saos-ytl`) spielt alles aus `~/Musik/YT` offline.
- **Userscript-Fassung** für Rechner ohne die Erweiterung (kein Bass, keine Downloads).

## Tech-Stack

JavaScript (Manifest-V3-Erweiterung, WebAudio), Bash, Python (Native-Messaging-Host), PipeWire/`pactl`, `yt-dlp`, `ffmpeg`, Hyprland für Starter und Hotkeys. Kommentare im Quellcode und einige Dateinamen sind deutsch.

## Schnellstart

Voraussetzungen: Linux mit Brave (andere Chromium-Browser über `--browser-dir`), `python3`, `yt-dlp`, `ffmpeg`, `node`, PipeWire mit `pactl`, `jq`, `notify-send`, `xdg-user-dir`. Hyprland ist optional: ohne es `brave --app=https://www.youtube.com/robots.txt` selbst öffnen.

```bash
git clone https://github.com/Saos-EBB/saos-yt.git ~/dev/saos-yt
cd ~/dev/saos-yt
./install.sh
```

`install.sh` verlinkt `bin/*` nach `~/.local/bin` und registriert den Native-Messaging-Host bei Brave. Danach `brave://extensions` öffnen, Entwicklermodus einschalten, Entpackte Erweiterung laden und `apps/yt-skin` wählen. Im selben Brave-Profil bei YouTube anmelden. Wenn du das Repo verschiebst, `./install.sh` erneut ausführen und die Erweiterung neu laden.

Hyprland-Tasten (Beispiel):

```ini
bind = SUPER, Y, exec, ~/.local/bin/saos-yt
bind = SUPER SHIFT, Y, exec, ~/.local/bin/saos-ytl
bind = SUPER, F1, exec, ~/.local/bin/saos-yt-mark
exec-once = ~/.local/bin/saos-bassboost wiederherstellen
```

Userscript: `apps/yt-skin/userscript-bauen [ziel.user.js]` baut eine `.user.js` für Tampermonkey oder Violentmonkey.

### Tasten

`/` suchen · `j k` / Pfeile bewegen · `Enter` spielen/öffnen · `n` / `m` als nächstes / hinten anhängen · `a` zu Playlist · `p` ganze Liste einreihen · `d` doppeln · `e` Bereich bearbeiten · `F2` umbenennen · `Shift/Alt+Hoch/Runter` Eintrag verschieben · `⌫` / `x x` entfernen · `Leertaste` Play/Pause · `l` Loop · `b` Bass-Boost · `Shift+Alt+L` Queue als lokale Liste · `Shift+Alt+D` Queue laden · `Meta+F1` Timestamp · `Strg+K` YouTube / SAOS YT umschalten.

### Wenn's hakt

- **Ewig „lädt“:** YouTube zeigt evtl. ein Captcha für deine IP, das der unsichtbare Player nicht anzeigen kann. Prüfen mit `curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" "https://www.youtube.com/watch?v=dQw4w9WgXcQ"`. Bei einem 302 auf `/sorry` das Captcha in einem normalen Brave-Tab lösen.
- **Bass, Meta+F1 oder Downloads reagieren nicht:** `./install.sh` erneut ausführen und die Erweiterung neu laden.

## Projektstruktur

```
apps/yt-skin/   die Erweiterung (UI, Hintergrund, Brücke, Userscript-Builder)
apps/yt-lokal/  lokaler Offline-Player
bin/            Starter- und Hilfsskripte, Native-Messaging-Host
native-host/    Vorlage für das Host-Manifest
install.sh      verlinkt Skripte, registriert den Host
```

## Verantwortungsvolle Nutzung

Inoffizielles Privatprojekt, nicht verbunden mit oder unterstützt von YouTube oder Google. Es nutzt YouTubes interne Web-Schnittstellen und kann kaputtgehen, wenn sich diese ändern; nur mit Inhalten verwenden, die du abspielen und behalten darfst, und die Nutzungsbedingungen von YouTube beachten.

## Lizenz

GPL-3.0, siehe [LICENSE](LICENSE). Copyright (c) 2026 Saos-EBB.
