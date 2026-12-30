# ChatGPT Handoff Guide — Cantonese Listening Trainer v4.1

> **Purpose:** Upload this file, the **actual** `downloads/cantonese_listening_trainer.html`, and `downloads/cantonese_master.csv` (or the separately downloaded version-numbered personal equivalents) into a new ChatGPT conversation so another learner can ask ChatGPT to **add vocabulary, correct cards, or update app features** without needing the earlier development chat.
>
> **This document is guidance, not an automatic plugin or executable configuration.** ChatGPT must read the uploaded files, make the changes, and return **new downloadable files**. A new chat does not automatically know or update files stored in GitHub.

## 1. Starter prompt to paste into a new ChatGPT conversation

```text
I'm maintaining my own copy of the Cantonese Listening Trainer.
I uploaded the actual HTML app, master vocabulary CSV, and CHATGPT_HANDOFF.md.
Please read all three files and follow the handoff guide as the project's maintenance contract.

Keep all existing cards, IDs, 22 categories, Cantonese voice support, ratings,
search, local card edits, progress import/export, and category charts unless I
explicitly request a change. Keep the embedded HTML vocabulary synchronized
with the updated master CSV. Never insert my personal progress JSON into the
public app. When I provide new words, prepare them as a pending list and do not
rebuild until I ask. When I request a rebuild, return a new versioned standalone
HTML and a matching master CSV; give a change summary and test report.

Let's begin with my requested vocabulary or feature changes.
```

For reliable continuation **within a ChatGPT Project**, put these three files in that Project's files and use the same chat or Project. **For someone else**, share the files and let them upload the files to their own conversation or Project. They should not assume your previous chat history is available.

## 2. Project identity and current baseline

- Name: Cantonese Listening Trainer.
- Release baseline: **v4.1**.
- Built-in vocabulary: **1,829 cards**, grouped under **22 categories**.
- Input/output: a **self-contained single HTML file** (HTML, CSS, JavaScript, all embedded cards) and a matching, UTF-8 encoded **master CSV**.
- Audio uses the browser's Web Speech API (`speechSynthesis`) with **Traditional Chinese characters** as text, not the romanized Jyutping. A compatible installed HK Cantonese voice is required; do not silently fall back to English/Mandarin.
- Works as a locally opened HTML document when browser permissions/voices allow; also distributable as a local HTML download (optionally publishable with static GitHub Pages). No server and no API keys.
- All personal ratings and edit overrides are local to a user's browser/origin and can be backed up via timestamped JSON.
- `index.html` is an identical copy of the latest app for repository convenience. GitHub Pages is optional and currently not required. The public app and CSV use stable filenames in `downloads/`; personal version-numbered HTML is separate.

## 3. Current user-facing behavior — preserve by default

1. **Voice selection**, test Cantonese voice, and playback speed adjustment (browser voice availability varies). Voice choice saved locally.
2. Study filters, ordered **Deck Category**, **Study Mode**, **Confidence**.
3. **Play Cantonese**, **Replay**, **Reveal Answer** side by side with Replay (the special **Slow Replay** button is deliberately removed).
4. Answer reveals Chinese characters, Jyutping, English; learner gives a 1–5 rating (**Missed, Hard, Somewhat, Good, Easy**) and the app advances.
5. **Edit this card**: edit the English/Jyutping/Chinese/category locally, with a restore-original option. Local edits are in exported JSON.
6. **Search Vocabulary**: partial matching over all cards, English/Jyutping/Chinese, with playable/practicable results, independent of study filters.
7. Collapsible **Progress by Deck Category**: stacked bars for every category, **light gray unreviewed** plus the five rating colors, and overall progress; recalculate after ratings, edits, progress import, and reset.
8. Collapsible list of all 22 category names and the **How audio works** explanation near the bottom.
9. **Export Progress** includes ratings and edits in a timestamped JSON. **Import Progress** loads a JSON backup. Never include personal rating data in a public release.
10. Keep **Auto-play each new card** and **Reveal after audio** checkboxes together on their own playback-settings row; **Export Progress**, **Import Progress**, and **Reset** share a separate progress-actions row, which may wrap on narrow screens.
11. Beneath a revealed answer, present **Category**, **Character confidence**, and **Last rating** on three distinct lines (preserve the `white-space:pre-line` CSS and newline joining).

## 4. Data model (inspect real source before edits)

### Embedded cards

The HTML has one embedded JavaScript declaration similar to:

```javascript
const CARDS = [
  {
    "id": "<stable unique ID>",
    "deck": "deck_19454455",
    "english": "And",
    "jyutping": "Tung4",
    "chinese": "同",
    "confidence": "high",
    "note": ""
  }
  // ... 1,829 existing cards in v4.1
];
```

**Use the real v4.1 `CARDS` object as authoritative for the existing cards and IDs.** The sample above illustrates field names; don't copy it as a replacement deck.

### Master CSV

Header (keep this exact order unless deliberately coordinating changes):

```csv
Deck,English,Jyutping,Chinese,Confidence,Note,Card ID
```

`Deck` contains a **stable internal ID** such as `deck_19454455`, not a human-readable category name. `Card ID` maps to the embedded card object's `id`. The `confidence` field in this file is an **original data/conversion confidence label**, **not** the learner's five-level review rating. Never conflate the two.

### Category dictionary (22 stable IDs)

| Internal deck ID | Display label |
|---|---|
| `deck_19454455` | Connectors & Conversation Phrases |
| `deck_19467980` | Verbs & Actions |
| `deck_19468474` | Food, Dining & Restaurants |
| `deck_19468496` | Time, Dates & Scheduling |
| `deck_19473678` | Directions & Positions |
| `deck_19473700` | Places, Cities & Travel |
| `deck_19474140` | Comparisons & Superlatives |
| `deck_19480047` | Weather & Seasons |
| `deck_19480048` | Emotions, Feelings & States |
| `deck_19486743` | Adjectives & Descriptions |
| `deck_19486979` | People, Family & Relationships |
| `deck_19500822` | Everyday Objects & General Vocabulary |
| `deck_19617291` | Questions & Asking |
| `deck_19630773` | Sentences & Conversation Practice |
| `deck_19672850` | Colors |
| `deck_19687199` | Body Parts & Anatomy |
| `deck_19782889` | Vegetables, Ingredients & Cooking |
| `deck_19782941` | Fruit |
| `deck_20070284` | Measure Words & Counters |
| `deck_20375768` | Sports & Games |
| `deck_20397620` | Animals |
| `deck_21267500` | Numbers & Approximate Quantities |

Preserve the existing names and internal IDs unless the user explicitly requests a category change.

### Ratings / edits / backups

Existing browser keys in v4.1:

```javascript
const KEY = "cantonese_listening_trainer_v3";
const EDITS_KEY = "cantonese_listening_trainer_v3_edits";
const VOICE_KEY = "cantonese_listening_preferred_voice_v33";
```

**Do not rename keys just to match a new app version.** These historical names are deliberately retained to preserve locally saved data when the browser origin is the same.

Exported progress JSON has the outer structure:

```json
{
  "version": 3,
  "exported_at": "<ISO timestamp>",
  "progress": { "<card ID>": "<rating data from app>" },
  "edits": { "<card ID>": { "english": "...", "jyutping": "...", "chinese": "...", "deck": "..." } }
}
```

The `progress` and `edits` objects are keyed by **stable card IDs**. The example intentionally simplifies internal rating values: **inspect the app's real code** before transforming them. **The JSON field `version: 3` is the backup-schema version, not the app's v4.1 release number**; don't change it without migration support.

Importing a progress backup replaces the current progress object; if `edits` exists, it also updates local edits. Recommend exporting an existing backup before every import. Browser `localStorage` is origin-specific; progress in `file://` and on GitHub Pages will not automatically match.

## 5. Vocabulary addition and correction workflow

**When the user supplies new vocabulary:**

- Prepare a **pending list** unless the user explicitly asks for a rebuild. Do not quietly rebuild after each addition.
- For each entry record **Traditional Chinese, tone-numbered Jyutping, natural conversational English, and one of the existing 22 categories**; also preserve special usage notes when helpful.
- Treat Jyutping numerals (`1` through `6`) as **tone markers, not audible syllables**. For example, `gaau3` is spoken with tone 3; never verbalize the digit. Jyutping `j` represents a y-like onset in standard notation.
- Prefer **colloquial Hong Kong Cantonese**, natural examples, and accurate tones/characters. If the user provides a pronunciation variant, preserve their intended common reading and document alternatives separately when helpful.
- One word and one example sentence are **separate cards only when requested**. Avoid duplicate standalone cards, but do not automatically remove meaningful sentence examples because the word appears inside a sentence.
- Before building, check **both exact duplicates** and **semantic near-duplicates**, including existing sentence cards. Share duplicates/uncertain cases rather than silently discarding requested entries.
- Append cards using **new, deterministic or random stable IDs** that cannot collide with existing IDs. **NEVER regenerate the existing 1,829 card IDs**. Never reorder IDs or strip rating-associated cards just because the text changed.
- Update **embedded HTML `CARDS` and master CSV together**. A CSV-only update does not change what the app studies; the app does not automatically read the CSV.
- When editing existing vocabulary, update its built-in HTML card and corresponding CSV row **without changing its ID**. Note: a user's locally saved edit override can supersede a corrected built-in value; explain that they may need to restore original on that card.
- Keep card category totals, search results, and chart calculations in sync by updating the embedded source rather than hardcoding new totals everywhere.

## 6. Feature change workflow

- Work from the **most recent actual HTML uploaded** and read it before modifying. The exact app's event handlers and data model are the source of truth.
- Preserve browser TTS constraints and the existing Mac/Android HK voice detection (`yue-HK`, `zh-HK`, and script-tagged voice locale variants).
- Preserve search/filter semantics, edit logic, ratings, local backups, and visual charts unless change is explicitly requested.
- Keep UI ergonomic on small screens. Use existing design language; place controls in the requested order.
- Avoid external JS/CSS or APIs that break offline use without the user's explicit consent.
- Use a versioned app title and filename consistently (e.g. v4.1); keep the public `index.html` and downloadable HTML identical.
- Do not embed private progress or secrets in HTML, CSV, README, or the GitHub repo.

## 7. Required checks before returning a rebuilt release

1. Count embedded `CARDS`, CSV rows, and unique IDs; all should agree. Confirm every old ID survives unchanged unless explicitly authorized for removal.
2. Ensure embedded card `id`, `deck`, `english`, `jyutping`, `chinese`, `confidence`, and `note` match the corresponding CSV fields.
3. Validate CSV UTF-8, commas, Chinese characters, and multiline fields, and check newly introduced tone numbers/Jyutping and Traditional Chinese.
4. Validate the HTML and JavaScript syntax; check no broken events or missing element IDs. Ideally interactively test core controls in a browser: Play/Replay, Reveal, ratings, filters, search, edits, exports/imports, charts.
5. Test both desktop and mobile layout when practicable. **Do not claim audio or interactive browser verification if only a syntax check was run.**
6. Check data export/import with a sample backup where available; ensure previously saved progress works on stable IDs.
7. Provide a concise release summary, card counts, any duplicate decisions, files, limitations, and migration instructions.

## 8. Versioning, packaging and GitHub

Recommended structure:

```text
index.html                        # Latest app copy; updated to current version
README.md                         # Public introduction and links
downloads/cantonese_listening_trainer.html
downloads/cantonese_master.csv
docs/CHATGPT_HANDOFF.md
.nojekyll
.gitignore
```

For each new release: keep personal HTML version-numbered; publish the latest HTML and CSV under stable `downloads/` names; update `index.html`, README version/counts, and this handoff guide. Use **GitHub Releases** for optional historical versions.

**Distribution options:** GitHub Pages URL for zero-install browser use; versioned HTML asset in a **GitHub Release** for offline use; CSV for data reuse; this guide for a fork/user-owned ChatGPT maintenance workflow. Avoid GitHub Projects: a standard repository is enough. GitHub does not automatically receive updates that ChatGPT creates; commit/push new files deliberately.

## 9. Sharing caveats

- **Rights/licensing:** The vocabulary collection may contain content from an earlier learning platform. Confirm rights to redistribute before making public. The project currently has **no explicit license**. Anyone who forks/modifies should respect copyright/licensing of both original cards and code.
- **Privacy:** do not distribute other learners' progress JSON, notes, or personal corrections without permission. Review the CSV for accidental personal content before publication.
- **Quality:** historical cards can include unverified translations or Jyutping. Do not treat every inherited entry as automatically correct; correct verified errors in place while keeping the stable IDs.
- **New chats:** never claim to have inspected files when they were not actually uploaded or opened. If the learner omits the app/CSV, ask for them before attempting a release build.

## v4.1 design boundary

This release deliberately does **not** include a “My Vocabulary” card-creation UI, vocabulary collection selector, login, or cloud synchronization. To add vocabulary, edit the source HTML and master CSV together (for example via ChatGPT using this guide), preserving card IDs and the JSON export/import behavior. The 1,829 built-in cards are shared in both the personal download and the GitHub distribution.
