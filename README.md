# Cantonese Listening Trainer 🎧

A free, **downloadable Cantonese listening flashcard app** for practicing everyday Hong Kong Cantonese. Version **4.0** contains **1,816 cards across 22 categories**, with Traditional Chinese characters, Jyutping, and English meanings.

The app is a **single HTML file**. Download it, open it in a browser, listen to a word or sentence, reveal its meaning, and rate how well you understood it. **No account, server, installation, API key, or command line is required.** Audio playback requires a compatible Cantonese voice available to your browser/device.

The app and the vocabulary can be customizable using ChatGPT. One can upload the necessary files available in this repo to a ChatGPT conversation to update the app. There, you can change features, add new vocabulary words and phrases suited to your personal interests, and still maintain your progress. Please see **Customize your own version using ChatGPT** section below. 

## Download and start studying

**[Download the Cantonese Listening Trainer (v4.0)](downloads/cantonese_listening_trainer_v4_0.html)**

1. Click the link above, then use GitHub's **Download raw file** button (or the download icon) to save the `.html` file.
2. Open the downloaded HTML file in your browser. All vocabulary is already included.
3. Choose a **Deck Category**, **Study Mode**, and **Confidence** filter, then start listening.
4. Reveal the answer and rate your understanding from **1 (Missed)** to **5 (Easy)**.
5. Export your progress as a JSON file regularly to keep a backup.

> **Audio note:** The app uses speech voices available through your browser and operating system. A compatible Cantonese/Hong Kong voice is needed for playback; not every device has one by default. The app does not replace a missing Cantonese voice with an English or Mandarin voice.

### Other downloads

- **[Master vocabulary CSV (v4.0)](downloads/cantonese_master_v4_0.csv)** — all 1,816 entries, with English, Jyutping, Chinese, and stable card IDs. This is for reference and customization; **you do not need to import it to use the app**.
- **[ChatGPT customization and maintenance guide](docs/CHATGPT_HANDOFF.md)** — instructions for adding vocabulary, editing features, and safely creating your own version.

## Features

- **Listen first, reveal second:** Cantonese text-to-speech reads Chinese characters; the answer reveals Traditional Chinese, Jyutping, and English.
- **Five confidence ratings:** Missed, Hard, Somewhat, Good, and Easy.
- **22 categories** with Deck Category → Study Mode → Confidence filters.
- **Vocabulary search** across English, Jyutping, and Chinese characters, including partial matches.
- **Progress by Deck Category:** collapsible stacked bars showing your ratings and unreviewed cards.
- **Replay** and **Reveal Answer** displayed together for convenient practice.
- **Edit cards locally** and restore their built-in versions.
- **Export/import progress JSON** to back up or move ratings and local edits between devices or app versions.

## Your progress and privacy

Your vocabulary is embedded in the HTML, but **your ratings and card edits are not**. They are saved locally in your browser's storage.

- Your progress is **not synced automatically** between browsers, devices, or a locally downloaded file and any separately hosted copy.
- Use **Export Progress** to save a JSON backup, then **Import Progress** on the device or newer app version where you want to continue.
- **Importing progress can replace existing local data.** Export a backup from the destination first if it contains anything you want to keep.
- Do **not** upload your personal progress JSON to a public repository unless you intend to share it.

## Customize your own version using ChatGPT

You can use ChatGPT to add vocabulary or modify the trainer without needing to write the code yourself.

1. Download the [HTML file](downloads/cantonese_listening_trainer_v4_0.html), [master vocabulary CSV](downloads/cantonese_master_v4_0.csv), and [ChatGPT handoff guide](docs/CHATGPT_HANDOFF.md).
2. Open a **new ChatGPT conversation** and upload all three files.
3. Ask ChatGPT: **“Please read the handoff guide and use these files as the basis for my own Cantonese Listening Trainer. Help me add vocabulary or change features without breaking existing card IDs or progress compatibility.”**
4. Describe the words or features you want to add. Ask for an updated standalone HTML, matching CSV, and a version number when you're ready.
5. Export your progress JSON from your old version before opening/importing it in your updated copy.

The handoff guide explains the data format, the 22 category names, card IDs, versioning, and testing expectations. **Each person's changes are independent**; editing your copy won't change the original repository.

If you use GitHub, you can also **fork this repository** to keep your own versions. A fork is optional; you can simply download the files.

## Repository files

```text
cantonese-listening-trainer/
├── README.md                              # This guide
├── index.html                             # App copy kept in the repository
├── downloads/
│   ├── cantonese_listening_trainer_v4_0.html  # Standalone app download
│   └── cantonese_master_v4_0.csv             # Vocabulary CSV
└── docs/
    └── CHATGPT_HANDOFF.md                 # Guide for ChatGPT customization
```

The repository may also contain `.gitignore` and `.nojekyll` configuration files. **The app is distributed primarily as a downloadable HTML file; GitHub Pages hosting is not required.**

## Updates and versions

New versions will include an updated HTML file and corresponding vocabulary CSV. Download the newer HTML, then import your most recent progress JSON. Previous versions can remain available in the `downloads/` folder or GitHub Releases.

## Attribution and reuse

This vocabulary collection was assembled for language study and may include content adapted from earlier study decks. Please check redistribution rights before reusing third-party content. Review any card text for personal details before sharing it publicly.

No open-source license has been selected for this repository. Public access to the files does not, by itself, grant broad rights to redistribute or modify them. If you plan to publish a fork or derivative, review the applicable permissions and consider an appropriate license.
