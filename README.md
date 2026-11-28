# Syntex Addon Launcher

Leichtgewichtiger, CurseForge-ähnlicher Windows Desktop-Launcher (`.exe`) für *World of Warcraft: Forever* Addons (**AzerothPoly**, **EchoBoard** & eigene Kataloge) — mit **vollautomatischem Launcher-Self-Update** über GitHub Releases und frei konfigurierbarer Addon-Download-Quelle.

## Download

Lade immer die neueste Version direkt über GitHub Releases herunter:

- **[SyntexAddonLauncher.exe (Latest Release)](https://github.com/syntex248/syntex-wow-addons/releases/latest/download/SyntexAddonLauncher.exe)**

Keine Installation von Python, Node oder Runtimes nötig — läuft direkt unter Windows 10/11 (`.NET Framework 4`).

## Funktionen

- **Installations-Assistent mit Desktop-Verknüpfungs-Wahl:** Beim ersten Start entscheidest du selbst, ob der Launcher in `AppData` installiert werden und eine Desktop- / Startmenü-Verknüpfung erhalten soll (auch direkt portabel nutzbar oder jederzeit in den Einstellungen umschaltbar).
- **Vollautomatisches Launcher-Self-Update:** Prüft bei jedem Start direkt auf neue GitHub Releases (`syntex248/syntex-wow-addons`), lädt neuere Versionen selbstständig herunter, ersetzt die laufende `.exe` und startet sich automatisch neu (optional in den Einstellungen umschaltbar).
- **Eigene Addon-Download-URL:** In diesem GitHub-Repository liegt **nur der Launcher**. Deine eigene Addon-Quelle (`manifest.json` URL oder lokaler/Netzwerk-Pfad) trägst du direkt im Launcher unter **Einstellungen** ein.
- **Automatische WoW-Pfad-Erkennung:** Findet `World of Warcraft\_forever_\Interface\AddOns` automatisch (auch manuell wählbar).
- **`.toc`-Versionsabgleich & SHA-256-Prüfung:** Erkennt installierte Addon-Versionen lokal und verifiziert heruntergeladene Addon-ZIPs per SHA-256 vor dem Entpacken.

## Eigene Addon-Quelle (`manifest.json`) nutzen

1. Starte `SyntexAddonLauncher.exe` und öffne links **Einstellungen**.
2. Trage unter **Update-Quelle** deine HTTPS-URL zur `manifest.json` (oder einen lokalen Pfad für Tests) ein und klicke **Speichern & Verbindung prüfen**.

Beispiel-Struktur einer `manifest.json`:

```json
{
  "addons": [
    {
      "id": "AzerothPoly",
      "name": "AzerothPoly",
      "category": "Minispiel",
      "slash": "/ap · /ap top",
      "tagline": "WoW-Monopoly (40 Felder) mit 3D-Wuerfeln & Elo Top-100",
      "description": "Vollbild-Brettspiel fuer 2-4 Spieler oder Bots in WoW: Forever.",
      "author": "AzerothPoly / Syntex",
      "accent": "#F59E0B",
      "version": "1.3.0",
      "downloadUrl": "https://dein-server.example/AzerothPoly.zip",
      "sha256": "<optional-sha256>"
    }
  ]
}
```

## Neue Launcher-Versionen veröffentlichen (für Maintainer)

1. Neuen Launcher-Build lokal kompilieren:
   ```bat
   D:\AI_Video_AutoCutter\.venv\Scripts\python.exe D:\SyntexAddonLauncher\build_release.py --launcher-version 1.0.1
   ```
2. Auf GitHub ein neues Release (z. B. Tag `v1.0.1`) anlegen und **nur die neue `SyntexAddonLauncher.exe`** anhängen.
3. Alle bestehenden Launcher-Installationen erkennen das neue Release beim nächsten Start automatisch und aktualisieren sich selbst auf `v1.0.1`.
