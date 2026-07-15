# Starlink Orbit

Offline-Browsergame im Starlink-Thema: Du steuerst einen **Starlink-Satelliten** im Low Earth Orbit, baust **Laser-Links**, versorgst **Terminals** und **Bodenstationen** — und weichst **Weltraumschrott** sowie anderen Satelliten aus.

Läuft in jedem modernen Browser, **ohne Backend** und **ohne Internet** (nach dem ersten Laden als PWA).

## Spielen

### Lokal (Datei)

Doppelklick auf `index.html` oder:

```bash
open index.html
```

### Lokal (Server — empfohlen für PWA/Sound)

Service Worker und App-Installation brauchen `http://` oder `https://`:

```bash
cd browser-minigame
python3 -m http.server 8080
```

Dann im Browser: [http://localhost:8080](http://localhost:8080)

### GitHub Pages

Nach Aktivierung unter **Settings → Pages** (Branch `main`, Ordner `/`):

`https://cookiecr2nk.github.io/browser-minigame/`

## Steuerung

Maus/Touch und Tastatur greifen **nicht gleichzeitig**. Die zuerst genutzte (bzw. zuletzt gewählte) Steuerung gilt exklusiv — Wechsel jederzeit möglich.

| Eingabe | Aktion |
|--------|--------|
| Maus klicken/ziehen oder Touch | **Pointer-Modus:** Satellit folgt dem Zeiger |
| `WASD` / Pfeiltasten | **Tastatur-Modus:** manuelles Steuern (Maus wird ignoriert) |
| `M` | Sound an/aus |
| `Leertaste` / `Enter` | Mission starten (Menü) |
| 🔊-Button | Sound stummschalten |

## Ziel

**So lange wie möglich nicht zerstört werden.** Das Spiel ist endlos — die Schwierigkeit steigt mit der Zeit.

### Orbit & Erde

- Die **Erde** ist als rotierender Limbus sichtbar (nur ein Teil des Globus, mit Atmosphäre, Ozeanen und Landmassen).
- **User-Terminals** und **Gateways** sitzen **fest auf der Erdoberfläche** und drehen mit der Erde mit.
- Terminals kommen **häufiger** vor; pro Pass/View typischerweise **1–2 Gateways** (wie in der echten Konstellation).
- Andere Sats fliegen in LEO-Shells vorbei — **ISL-Laser-Links** für Bonus.

### Punkte

- Basispunkte für Überlebenszeit
- Bonus durch **ISL-Laser-Links** zu anderen Starlink-Satelliten
- Downlink-Bonus über **User-Terminals** und **Gateways** (Satellit muss sie überfliegen)
- **Multiplikator** steigt mit der Anzahl gleichzeitiger Verbindungen

### Gefahren

| Objekt | Effekt |
|--------|--------|
| Weltraumschrott | Kollision → Game Over |
| Andere Starlink-Sats | Zu nah → Game Over; in Reichweite → ISL + Score |

### Power-ups

Erscheinen periodisch im Orbit — einsammeln durch Berühren:

| Icon | Name | Wirkung |
|------|------|---------|
| 🛡 | Schild | Absorbiert einen Treffer |
| 🧲 | Magnet | Größere Link-Reichweite |
| ⏱ | Zeitlupe | Schrott & Objekte langsamer |
| ⚡ | Score-Boost | ×2 Score für kurze Zeit |
| 💥 | EMP-Puls | Zerstört Schrott in der Nähe |

Aktive Power-ups erscheinen unten links mit Restlaufzeit.

## Features

- **Endlos-Orbit** mit steigender Schwierigkeit
- Laser-Links (cyan), Terminals (grün), Bodenstationen (gold)
- Power-ups mit HUD und Toast-Meldungen
- **Web-Audio-SFX** (synthetisch, keine Audio-Dateien)
- Highscore in `localStorage`
- **PWA**: Installierbar, Offline-Cache, Vollbild-tauglich
- Responsive, Touch-tauglich, Safe-Area für Notch/Home-Indicator

## Projektstruktur

```
browser-minigame/
├── index.html              # Spiel (HTML + CSS + Canvas/JS)
├── manifest.webmanifest    # PWA-Manifest (fullscreen)
├── sw.js                   # Service Worker (Offline-Cache)
├── icons/                  # App-Icons (192 / 512, maskable)
├── .nojekyll               # GitHub Pages ohne Jekyll
└── README.md
```

Keine Build-Tools, keine Dependencies — reines Frontend.

## PWA installieren

1. Seite über **HTTPS** oder `localhost` öffnen
2. Browser-Menü: **App installieren** / **Zum Home-Bildschirm**
3. Optional erscheint ein Install-Banner im Spiel

Nach der Installation startet die App im **Fullscreen/Standalone**-Modus und bleibt offline spielbar.

## Technik

- **Canvas 2D** für Rendering
- **Web Audio API** für Soundeffekte
- **Service Worker** + Cache für Offline
- **Web App Manifest** (`display: fullscreen`)
- Highscore-Key: `starlink_orbit_hs_v1`

## Lizenz / Hinweis

Fan-Projekt / Minispiel zum Starlink-Thema. Nicht offiziell von SpaceX oder Starlink.
