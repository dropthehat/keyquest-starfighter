# KeyQuest: Starfighter Edition

> **Story mode** — open [`story.html`](story.html). A 4-act, 19-level touch-typing campaign following the 15-lesson TypingStudy.com progression and drill arc (Locate → Key Pairs → Clusters → Doubled Words → Word Drills → Blind Drill → Text Drill → Decrypt & Combat) in both EN (QWERTY) and UA (ЙЦУКЕН): **Act 1 · Cold Boot** (home row), **Act 2 · First Contact** (E/I, R/U, W/O, C/N, `,`/`.`), **Act 3 · Cipher War** (opposite-hand Shift capitals, V/M, T/Y, G/H/`'`/`"`, Q/P), and **Act 4 · Admiral's Armada** (X/B, Z/`?`/`:`/`<`/`>`/`/`, Numbers `1–0`, and all Symbols). `index.html` is the original Starfighter build.

A single-file, browser-based typing trainer that turns touch typing into a space shooter. Type English or Ukrainian words to fire weapons at an incoming armada, while a vinyl-style synth soundtrack speeds up and slows down with your typing tempo.

## Features

- **Bilingual curriculum**: 12 progressive levels each for English (QWERTY) and Ukrainian (ЙЦУКЕН), ending in a mixed-language boss wave.
- **Auto-Map**: physical keys type the active track's layout, so you can practise Ukrainian without switching your OS input language.
- **Word Armada combat**: every key fires plasma, Space launches homing missiles, commas trigger an EMP wave, apostrophes and hyphens fire an ion beam, and . ! ? unleash a supernova.
- **Vinyl Groove music**: a Web Audio synth whose pitch and speed follow your typing cadence. Typos cause a record scratch.
- **On-screen keyboard**: highlights the next key, colour-codes finger zones, and shows animated cat paws or cyber hands reaching for each key.
- **Live stats**: WPM, accuracy, combo and score, with a summary after each level.
- **Zen mode** for distraction-free practice.

## Run it

No build step or dependencies to install. Open `index.html` in a modern browser. Tailwind, fonts and icons load from CDNs, so you need an internet connection on first load.

## Controls

| Key | Action |
| --- | --- |
| Any letter | Fire plasma |
| `Space` | Homing missile salvo |
| `Tab` | Retry current wave |
| `Esc` | Reset stats |
| `Space` / `Enter` | Continue after a level |

## Tech

Vanilla JavaScript, HTML5 Canvas, Web Audio API, Tailwind CSS (CDN), Font Awesome.
