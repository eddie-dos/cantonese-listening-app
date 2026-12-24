# Cantonese Listening Trainer 🎧

A **single-file, offline-friendly Cantonese listening flashcard app** with **1,816 cards** in **22 topic categories** (v4.0). Listen to a Hong Kong Cantonese voice, try to understand the audio, reveal the Jyutping, Traditional Chinese characters, and English meaning, then rate your confidence.

**No account, API key, build process, or server is needed to use the downloaded HTML.** Cantonese speech playback depends on your device/browser having a compatible voice installed.

## Start using it

**Online (after GitHub Pages is enabled):** `https://YOUR_USERNAME.github.io/cantonese-listening-trainer/` — replace `YOUR_USERNAME` with the repository owner's username.

**Download and use offline:** [Download the v4.0 HTML trainer](downloads/cantonese_listening_trainer_v4_0.html). Save it and open it in a browser. The vocabulary is already inside the HTML; there is no need to import the CSV.

**Export vocabulary:** [Download the v4.0 master CSV](downloads/cantonese_master_v4_0.csv). It contains 1,816 rows and columns `Deck`, `English`, `Jyutping`, `Chinese`, `Confidence`, `Note`, and `Card ID`.

**Customize your own copy using ChatGPT:** Download [CHATGPT_HANDOFF.md](docs/CHATGPT_HANDOFF.md) along with the HTML and CSV. Upload all three in a new ChatGPT conversation and ask ChatGPT to follow the handoff guide. The guide explains safe feature changes and vocabulary updates. Each person can keep their own version and progress, change and add features, and change and add vocabulary!

## Features

- **Chinese-character text-to-speech**, using installed compatible Cantonese/Hong Kong browser voices; supports the relevant voice formats used on Mac and Android. Does not send Jyutping to the speech engine.
- **Listen first, then reveal** Traditional Chinese, Jyutping, and English.
- **Five confidence ratings:** Missed, Hard, Somewhat, Good, Easy. Rating advances to another card.
- **Deck Category → Study Mode → Confidence** study filters.
- **Search all cards** by partial English, Jyutping, or Chinese characters; listen to or study a search result.
- **Progress by Deck Category** with stacked bars in five rating colors plus light gray for unreviewed cards.
- **Edit a card locally** (text and category); revert edits to the built-in card.
- **Export/import timestamped progress JSON**, including both ratings and local edits.
- **Replay** beside **Reveal Answer**; no Slow Replay control.

## Important: progress and privacy

- The HTML **includes vocabulary but does not include your personal ratings**. Progress and edits are saved in that browser's `localStorage` (origin-specific).
- **Export Progress** regularly and before upgrading, switching devices, or moving from a downloaded `file://` copy to a GitHub Pages URL. **Import Progress** on the new copy. A public website does **not** automatically synchronize progress between devices.
- Importing a progress JSON replaces the currently loaded progress and imports any saved edits from that JSON. Back up the current JSON before importing another.
- **Never commit your personal progress JSON** to a public GitHub repository unless you explicitly intend to publish it. `.gitignore` helps, but double-check uploads made through GitHub's web interface.
- The audio engine and voice availability depend on browser/platform support. If there is no Cantonese voice, the app intentionally does not substitute an English or Mandarin voice.

## Repository structure

```text
cantonese-listening-trainer/
├── index.html                              # App served by GitHub Pages; self-contained
├── README.md                               # This public introduction
├── .nojekyll                               # Serve static files as-is via GitHub Pages
├── .gitignore                              # Exclude personal progress exports
├── downloads/
│   ├── cantonese_listening_trainer_v4_0.html  # Portable, versioned offline download
│   └── cantonese_master_v4_0.csv             # Versioned vocabulary source/export
└── docs/
    └── CHATGPT_HANDOFF.md                   # Instructions for personal ChatGPT maintenance
```

`index.html` and the versioned HTML download are deliberately identical for v4.0. Future releases should update both while retaining a versioned downloadable snapshot.

## Publish on GitHub (no command line required)

1. Create a **new public repository** named `cantonese-listening-trainer` on GitHub. You do **not** need a GitHub Project (the separate task-board feature). One repository is sufficient.
2. Download and **unzip** the GitHub-ready ZIP package. Upload the **contents** of the extracted folder, including `index.html`, `README.md`, `downloads/`, and `docs/`, to the **repository root** via **Add file → Upload files → Commit changes**. Do not upload just the ZIP if you want GitHub Pages to serve the app.
3. In the repository, go to **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, **main**, folder **/(root)**, then **Save**.
4. Your website should become available at `https://YOUR_USERNAME.github.io/cantonese-listening-trainer/` after publication. Share this URL for online use.
5. On your repo homepage, use **Releases → Draft a new release**; tag it `v4.0`. Attach the portable HTML and master CSV (and optionally a ZIP) as **release assets**. Share the release page for especially easy versioned downloads.

For current UI details see GitHub's official [file upload docs](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository), [Pages publishing docs](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), and [release docs](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).

## Updating and customizing

Read [docs/CHATGPT_HANDOFF.md](docs/CHATGPT_HANDOFF.md) for the recommended workflow, built-in app data format, stable IDs, category mapping, how to update **both** the HTML and master CSV, how progress import/export works, and testing requirements.

For future releases: update `index.html`, put the matching versioned HTML and CSV in `downloads/`, update counts/links here, and attach files to a tagged GitHub Release. Keep prior releases available for users who prefer an older version.

## Attribution and sharing

This collection was assembled for language study and may include vocabulary adapted from earlier study decks. **Before making the repository public, confirm that you have the rights to redistribute the dataset and any third-party material included in it.** Review card content for personal details. No open-source license has been selected here; publishing code on GitHub by itself does not grant others a reuse license. If you want to invite modifications/forks, choose a license intentionally after reviewing your rights to both the code and vocabulary content.
