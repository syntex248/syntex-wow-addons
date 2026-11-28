# Syntex Addon Launcher

Leichtgewichtiger, CurseForge-ähnlicher Windows Desktop-Launcher (`.exe`) für *World of Warcraft* Addons (**AzerothTour**, **EchoBoard**, **AzerothGoldTycoon**, **GrindTracker**, **ForeverDungeonJournal** & beliebige CurseForge-Projekte) — mit **vollautomatischem Launcher-Self-Update** über GitHub Releases, **Multi-Source / CurseForge-Import** und eigenem Addon-Host-Sync.

## Download

Lade immer die neueste Version direkt über GitHub Releases herunter:

- **[SyntexAddonLauncher.exe (Latest Release)](https://github.com/syntex248/syntex-wow-addons/releases/latest/download/SyntexAddonLauncher.exe)**

Keine Installation von Python, Node oder Runtimes nötig — läuft direkt unter Windows 10/11 (`.NET Framework 4`).

## Funktionen

- **Installations-Assistent mit Desktop-Verknüpfungs-Wahl:** Beim ersten Start entscheidest du selbst, ob der Launcher in `AppData` installiert werden und eine Desktop- / Startmenü-Verknüpfung erhalten soll (auch direkt portabel nutzbar oder jederzeit in den Einstellungen umschaltbar).
- **Multi-Source & CurseForge-Import:** In den **Einstellungen** kannst du beliebig viele Addon-Quellen untereinander kombinieren — eigene `manifest.json`-URLs (z. B. Cloudflare R2, FTP/Webspace, lokaler/Netzwerk-Pfad) **und** direkte **CurseForge-Addon-Links** (z. B. `https://www.curseforge.com/wow/addons/azerothtour`).
- **Vollautomatisches Launcher-Self-Update + Changelog:** Prüft bei jedem Start direkt auf neue GitHub Releases (`syntex248/syntex-wow-addons`), lädt neuere Versionen selbstständig herunter, ersetzt die laufende `.exe`, startet sich automatisch neu und zeigt auf Klick den vollständigen Release-Changelog an.
- **Saubere Deinstallation & Auto-Cleanup:** Bereinigt alte Temp-/Update-Reste automatisch; in den Einstellungen lässt sich der Launcher inkl. Shortcuts & Config jederzeit sauber entfernen (ohne deine WoW-Addons anzutasten).
- **Automatische WoW-Pfad-Erkennung & `.toc`-Check:** Findet `Interface\AddOns` automatisch, vergleicht installierte `.toc`-Versionen und prüft SHA-256 vor dem Entpacken.

## Eigenes Addon-Hosting (`sync_release.py`)

Da in diesem GitHub-Repository bewusst **nur** `SyntexAddonLauncher.exe` liegt, enthält `D:\SyntexAddonLauncher\` ein leichtgewichtiges Sync-Skript ohne Zusatzpakete (`sync_release.py`):

1. Kopiere `sync_config.example.json` nach `sync_config.json` und trage **Cloudflare R2 / S3**, **FTP/FTPS** oder einen **Sync-Ordner** ein.
2. Baue deine Addon-ZIPs + `manifest.json` und lade sie automatisch auf deinen Host hoch (ohne `.exe`):
   ```bat
   D:\AI_Video_AutoCutter\.venv\Scripts\python.exe D:\SyntexAddonLauncher\build_release.py --launcher-version 1.0.3 --sync-config D:\SyntexAddonLauncher\sync_config.json
   ```
3. Gib Freunden die `public_manifest_url` deines Hosts (oder deinen CurseForge-Link) für die Launcher-Einstellungen.

## Neue Launcher-Versionen veröffentlichen (für Maintainer)

1. Neuen Launcher-Build lokal kompilieren:
   ```bat
   D:\AI_Video_AutoCutter\.venv\Scripts\python.exe D:\SyntexAddonLauncher\build_release.py --launcher-version 1.0.3
   ```
2. Auf GitHub ein neues Release (z. B. Tag `v1.0.3`) anlegen und **nur die neue `SyntexAddonLauncher.exe`** anhängen.
3. Alle bestehenden Launcher-Installationen erkennen das neue Release beim nächsten Start automatisch, zeigen den Release-Changelog an und aktualisieren sich selbst.
