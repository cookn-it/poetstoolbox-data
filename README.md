# Poet's Toolbox — word data

Dictionary data for **Poet's Toolbox** by Cook'N-IT: the GCIDE dictionary (Webster 1913), CMU sounds and rhymes, the
thesaurus (WordNet 3.1 + Moby), the IPA dictionary, and since v13.0.13 Wiktionary's Modern English, Español
(Wikcionario) and Spanish → English, the Spanish rhyme index and wordfreq's "how common" lists.

**You don't need to download anything here.** Poet's Toolbox (v13.0.12 or newer) ships with this data, and gets newer
copies itself: *Settings ▸ Dictionaries ▸ Check for updates*. The app checks only when you click that button.

## How it works

Each release (`data-YYYY.MM.DD`) holds:

| File | What it is |
|---|---|
| `manifest.json` | The data version, the oldest app that can use it, and every file's size + SHA-256 |
| `gcide__a.json.gz` … | One gzipped file per data file (`gcide/a.json` → `gcide__a.json.gz`) |
| `LICENSE-*.txt` | The licences of the data sets |

The app reads `releases/latest/download/manifest.json`. It downloads only the files that changed and checks each one
twice (the `.gz` file and the unpacked file). Only when every file is good does it use them.

## Publishing (Cook'N-IT team)

From the Poet's Toolbox source folder: `tools\publish-data.bat` (or `node tools\publish-data.js`). It builds the
files from `data\`, makes a release here marked **Latest**, and sets `data\data-version.json` so the next app build
bundles the same version. `tools\publish-data.bat dry` only builds `dist-data\` so you can look first. It needs the
[gh CLI](https://cli.github.com) logged in (`gh auth login`).

## Licences

- GCIDE — GPL-3.0-or-later (`LICENSE-GPL-3.0-GCIDE.txt`, `LICENSE-GPL-3.0.txt`)
- CMU Pronouncing Dictionary — BSD-2-Clause (`LICENSE-BSD-2-CMUdict.txt`, `LICENSE-ISC-cmu-pronouncing-dictionary.txt`)
- WordNet 3.1 — Princeton WordNet licence (`LICENSE-WordNet-Princeton.txt`)
- Moby Thesaurus — public domain (`LICENSE-PD-Moby-Thesaurus.txt`)
- Wiktionary / Wikcionario — CC BY-SA 4.0 + GFDL (`LICENSE-CC-BY-SA-4.0-Wiktionary.txt`, `LICENSE-CC-BY-SA-4.0.txt`, `LICENSE-GFDL-1.3.txt`)
- wordfreq data — CC BY-SA 4.0 (`LICENSE-CC-BY-SA-4.0-wordfreq.txt`)

The data here is converted from those sources by the tools in the Poet's Toolbox source (`tools\build-*.js`).
