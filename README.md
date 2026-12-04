# LanguageStudy

**English** | [Português](README.pt.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

Personal study hub for **German** (Pre-A1 to C2, plus an IT vocabulary track with native HD audio and exercises) and **British English** (Pre-A1 to C2), published as a static site.

**Live site:** [https://briito-yuri.github.io/LanguageStudy/](https://briito-yuri.github.io/LanguageStudy/)

## Preview

![LanguageStudy hub with German V10 and British English cards in dark theme](docs/images/hub-dark.png)
*Unified language hub with German (V10) and British English entry cards in dark theme.*

![German Pre-A1 to C2 guide in the V10 three-zone layout](docs/images/alemao-v10.png)
*German Pre-A1 to C2 guide using the V10 three-zone layout with audio drawer and exercises.*

## Why I built this

I wanted my own study material without distractions, logins, or paywalls to learn German from scratch up to C2 (including technical IT vocabulary) and review British English in the same place, working cleanly on both phone and desktop.

Before this repository, the two guides lived separately (`GermanyStudy` and `EnglishStudy`). Merging them into a single hub gave me quick switching between languages, a shared light/dark theme, and a shortcut to resume the last language I studied.

## Technical decisions

- **Zero-build static site:** Pure HTML, CSS, and JavaScript served directly on GitHub Pages with a `.nojekyll` file, avoiding bundlers and build pipelines.
- **Offline-ready typography:** Fonts are embedded directly in the German V10 guide (`@font-face` in `woff2` base64) so the material still renders cleanly even without internet access.
- **100% relative paths:** Every link and media reference resolves relatively under `alemao/`, `alemao/audios/`, `alemao/exercicios/`, and `ingles/`, keeping the hub portable across GitHub Pages subpaths and local servers.
- **Structured German V10 content:** Preserves 78 HD MP3 audio tracks (`manifesto.json`), 470 word audio clips (`palavras-hd.json`), and 20 exercise sheets and commented answer keys (10 lists + 10 answer keys) organized in the 3-Zone model (Understand, Visualize, Test), alongside the full British English manual.
- **Shared browser state via `localStorage`:** Syncs light/dark theme preferences across both guides (`tema-v10` and `tema` keys) and stores the last opened language (`ultimo-idioma-estudo`) to display a quick resume bar on the home page.

## Project structure

```text
LanguageStudy/
├── index.html                  # Main hub with language cards, theme sync, and resume bar
├── .nojekyll                   # Serves static files directly on GitHub Pages
├── alemao/
│   ├── index.html              # Complete German guide (Pre-A1 to C2 + IT, V10 model)
│   ├── audios/
│   │   ├── manifesto.json      # Index of 78 HD MP3 tracks
│   │   ├── palavras-hd.json    # 470 pronunciation clips
│   │   └── *.mp3               # 78 MP3 audio files
│   └── exercicios/
│       ├── index.html          # Exercise hub
│       ├── lista-parte*.html   # 10 exercise lists
│       └── gabarito-parte*.html# 10 commented answer keys
└── ingles/
    └── index.html              # Complete British English manual (Pre-A1 to C2)
```

## Access online and run locally

- **Online:** [https://briito-yuri.github.io/LanguageStudy/](https://briito-yuri.github.io/LanguageStudy/)
- **Locally:** Clone the repository and start a local HTTP server so the browser can load the audio JSON manifests cleanly:

```bash
git clone https://github.com/briito-yuri/LanguageStudy.git
cd LanguageStudy
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
