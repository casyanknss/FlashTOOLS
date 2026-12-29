# FlashTOOLS

**Flashcards, picture cards, quizzes and lesson sheets for language learning — one web page, no install, no backend.**

Drop a spreadsheet (TSV) in a folder and FlashTOOLS turns it into vocabulary cards you can browse, quizzes you can take or print, and lesson sheets ready for the classroom — with images, audio and export to PNG, PDF and standalone HTML.

Built around Indonesian ↔ Romanian / English, but it works with **any language pair** you put in your table. The interface itself speaks Romanian, English and Bahasa Indonesia.
<img width="1070" height="951" alt="Screenshot 2026-10-20 at 20 57 34" src="https://github.com/user-attachments/assets/f78ef6a8-e248-45ee-80f2-82e2dd6057ee" />
<img width="1260" height="1157" alt="Screenshot 2026-10-20 at 21 12 15" src="https://github.com/user-attachments/assets/328aecb3-71ad-408d-953c-80b5246fb625" />
<img width="600" height="800" alt="105-lutung" src="https://github.com/user-attachments/assets/78efd237-bc75-406a-8e2d-72201d0b03ab" />
<img width="600" height="800" alt="01-angsa" src="https://github.com/user-attachments/assets/e40cab78-a62a-482f-b0a1-415085c7d753" />
<img width="1920" height="1080" alt="Screenshot 2026-10-20 at 21 05 52" src="https://github.com/user-attachments/assets/46b44c95-3ee1-4f19-9160-b1b1fa03143e" />
<img width="1414" height="1123" alt="Screenshot 2026-10-20 at 23 15 35" src="https://github.com/user-attachments/assets/38a4f6f4-48ba-42ec-93ef-12d241e9243b" />
<img width="1637" height="1117" alt="Screenshot 2026-10-06 at 14 56 28" src="https://github.com/user-attachments/assets/4140f7f7-2dcb-48ec-98ce-173269342cb6" />

---

## Four tools, one shared database

| Tool | What it does |
|---|---|
| **FlashCARD** | Visual vocabulary cards generated from your table. Browse in a 3D carousel, play a slideshow, hear the audio, export as print-ready PNG. |
| **FlashCARD+** | The same cards with one or more images each (carousel inside the card) — ideal for visual memorization. |
| **FlashQUIZ** | Multiple-choice tests built automatically from your vocabulary (4 options per question). Take them on screen, print them as a PDF with an answer key, or export a self-contained interactive test. Quiz+ shows the picture next to the options. |
| **FlashCLASS** | Complete lesson sheets — vocabulary, examples and explanations — for print (portrait) or presentation slides (landscape), with click-to-play audio on every word and sentence. |

FlashCARD, FlashCARD+ and FlashQUIZ read from the **same vocabulary file**: import or edit it once and all three update. FlashCLASS has its own lesson file.

---

## Why it is easy to use

- **No installation, no build, no server code.** It is plain HTML, CSS and JavaScript that run entirely in your browser. Your data never leaves your computer.
- **Drop-in content.** Put numbered files in a folder (`cards_1.tsv`, `lesson_1.tsv`, `quiz_1.tsv`) and the newest one loads automatically at start. Or press *Choose file* / drag a file in.
- **Pick your columns.** One table can hold several languages (`term id`, `term en`, `term ro` …). A column picker lets you choose which one is the **Term**, which is the **Translation** and which **Category** is shown — switching language also switches the audio.
- **Images and audio are found by name.** Name a file after the card ID and put it in the right folder; the app indexes the folder once and picks everything up. No manual linking.
- **One-step updates.** New language packs arrive as a `.zip`; choose it in **Update FlashTOOLS…** and everything is put in place automatically (see [Updates and language packs](#updates-and-language-packs)).
- **A built-in sample set** loads when your folders are empty, so you can see everything working in seconds.
- **Works on desktop and phone.** Swipe through cards on mobile; use the keyboard on desktop.
- **Three interface languages** — switch with the flags in the side menu (drawn as SVG, so they look the same on every OS).

---

## Highlights

### Browse and listen
- 3D carousel with a progress bar, jump-by-click, fullscreen (desktop) and a slideshow that waits for the **full audio** of each card before moving on.
- Audio per card, per language: choose *term en* as the Term and the English audio is read instead.
- **75 %** button for slower audio on cards and lesson sentences (the slideshow timing adapts automatically).
- Keyboard and touch controls (see below).

### Test yourself
- Quizzes are generated from your vocabulary: choose a category and the number of questions.
- Correct answer → moves on by itself. Wrong answer → stays until you continue.
- **Export PDF:** question sheet + answer key, with a *Name / Test no. / Date* box on every page.
- **Export interactive test:** a **single `.html` file** you can send to students. They enter their name, take the test with a timer, and get locked results they can save as a PDF. Correct answers are stored only as salted hashes.
- Optional **phrasing** and **test name** columns let you customise the question text and the test title.

### Teach with lesson sheets
- Rows that share a *lesson* value become one sheet with header, explanation, vocabulary and examples.
- Portrait for printing, landscape for slides; adjustable font size and header height.
- The default font size is calculated for you — the largest size at which every lesson fits without anything being cut.
- Lessons can come as separate packs per language pair and level: `lesson_1_en-id_b.tsv` (b / i / a = basic / intermediate / advanced), with dropdowns to filter by pair and level.

### Make it yours
- Background images for the whole window and separately for cards, quizzes and lessons — or the traditional **Kawung** and **Parang** batik patterns, or none.
- Adjustable glass effect for the main background.
- Random accent colour for the cards at the click of a dice.

### Export everything
| Export | Result |
|---|---|
| Cards | PNG images, Standard or HD, saved into folders per category and language pair (or one `.zip` where the browser cannot write folders). |
| Quiz | PDF with answer key, or one standalone interactive `.html` test. |
| Lessons | PDF, portrait or landscape. |
| Player | A packaged copy of the carousel (cards or lessons) with images and audio, opening from any folder — even without a server. |

---

## Quick start

> **First time on macOS or Windows?** Follow [`FirstRUN.md`](FirstRUN.md) — it covers unlocking the files, the desktop app and the one-click local server.

1. **Download** this repository.
2. Start a local server in the project folder (needed so the app can read the `date/` folder):
   ```bash
   python3 -m http.server 8000
   ```
3. Open **http://localhost:8000** in Chrome, Edge or Opera (Firefox and Safari work too, with downloads instead of folder export).
4. Click a tab — the sample set is already loaded. Add your own files whenever you are ready.

> Opening `index.html` directly as a file also works for browsing and importing files by hand, but automatic loading from the `date/` folder, images and audio need the local server.

### Libraries and fonts
The JavaScript libraries the app needs for exporting (`jspdf.umd.min.js`, `jszip.min.js` and `dom-to-image-more.min.js`) are **provided** in `date/js/`. The fonts **Fraunces**, **Nunito** and **JetBrains Mono** go in `date/fonts/`.

---

## Desktop app (macOS and Windows)

Prefer a regular application? FlashTOOLS also runs as a desktop app for **macOS and Windows**, packaged with Electron. You can check it out in the Payhip store: **[payhip.com/flashtools](https://payhip.com/flashtools)**.

---

## Updates and language packs

When a new language pack (or a new release) is published you don't copy files into folders by hand. Download the update `.zip`, run the updater, choose the zip — everything is **put in place automatically**.

**Desktop app (macOS and Windows):** open **Update FlashTOOLS…** in the application menu (on macOS it is `⌘U`). The menu item is simply a one-click shortcut to the updater script of your system (`FlashUPdate.command` or `FlashUPdate.bat`, described below) — the update itself works exactly the same.

![Update FlashTOOLS… in the macOS application menu](docs/screenshots/update-menu.png)

**Running from localhost / a plain folder:** run the updater script for your system yourself. It sits in the FlashTOOLS folder and updates that folder.

| System | Script | How |
|---|---|---|
| macOS | `FlashUPdate.command` | Double-click it |
| Windows | `FlashUPdate.bat` | Double-click it (uses the PowerShell that is built into Windows) |

What the updater does:

1. Asks you to **choose the update ZIP**. Cancel and nothing is changed.
2. Unpacks it with a progress bar and **merges it into the app folder**, replacing files that have the same name. Files that are not in the zip are left untouched.
3. Finds the right place for the content by itself — it understands zips with or without a wrapper folder, and content packed as `date/…`, `index.html`, `FlashTOOLS.app`, or as plain `tsv/`, `fonts/`, `js/` and `backgrounds/` folders (those go into `date/`). Mac leftovers (`__MACOSX`, `.DS_Store`) are skipped.
4. Shows a notification — *Successfully updated FlashTOOLS (N files, date and time)* — and closes its window after 5 seconds.

> Use update zips only from the official release.

### macOS: unlocking the scripts and the app (first time only)

Files downloaded from the internet are blocked by macOS until you allow them. `UNlock.sh` does that for everything in the folder it sits in:

1. Open **Terminal**.
2. **Drag `UNlock.sh` onto the Terminal window** and press **Enter**.

It finds every `.command` file and every `.app` bundle in that folder, makes them executable and removes the macOS quarantine flag, then prints how many items it unlocked and closes the Terminal window after 5 seconds.

---

## Your data

### Folder layout

```
index.html
FlashUPdate.command          macOS updater (double-click)
FlashUPdate.bat              Windows updater (double-click)
UNlock.sh                    macOS: unlocks the .command files and .app bundles
date/
├── js/                      app code, libraries, profile.png, favicon.ico
├── fonts/                   Fraunces.ttf, Nunito.ttf, JetBrainsMono.ttf
├── tsv/                     cards_1.tsv, quiz_1.tsv, lesson_1_en-id_b.tsv …
├── img_cards/
│   └── <category en>/       1.png, 2.png …            (card images, by ID)
├── audio_cards/
│   └── <category en>/
│       ├── ID/              1.wav, 2.wav …            (audio of the Term column's language)
│       ├── EN/
│       └── RO/
├── audio_lessons/
│   └── <lesson file name>/  1_term.wav, 1_example.wav …
├── backgrounds/             main.png, flashcards.png, quiz.png, lesson.png
├── SAMPLE/                  cards_SAMPLE.tsv, lesson_SAMPLE.tsv, quiz_SAMPLE.tsv + their media
└── READ ME/                 CHANGELOG.md, README.md, TERMS_OF_USE.md
```

Images are `.png`, audio is `.wav`. The app reads the `date/` folder once at start, so it only ever requests files that exist.

### Vocabulary file (FlashCARD, FlashCARD+, FlashQUIZ)

A tab- or comma-separated table with a header row:

```
term id    term en   term ro    cat id   cat en    cat ro    id
kucing     cat       pisică     hewan    animals   animale   1
anjing     dog       câine      hewan    animals   animale   2
```

- `term xx` — one column per language; the first two are the default Term and Translation.
- `cat xx` — category per language (the image/audio folders use `cat en`).
- `id` — links the row to `1.png` / `1.wav`. Several images can be listed (`1,2`) for the card carousel.
- Optional for quizzes: `phrasing` and `test name`.

### Lesson file (FlashCLASS)

```
lesson     category   term   translation   example   example translation   explanation   note   id
```

Rows with the same `lesson` value become one sheet. Lesson audio is read from a folder named after the file, using the pattern `<id>_<column name>.wav` (for example `1_example.wav`, `1_example_translation.wav`).

### File names the app understands

| Pattern | Meaning |
|---|---|
| `cards_N.tsv`, `quiz_N.tsv` | Numbered materials — the highest N loads first; the others appear in a dropdown. |
| `lesson_N.tsv` | A lesson file. |
| `lesson_N_en-id.tsv` | A lesson pack for a language pair. |
| `lesson_N_en-id_b.tsv` | The same pack at a level: `b` basic, `i` intermediate, `a` advanced. |

---

## Controls

| Where | Keys | Action |
|---|---|---|
| Carousel | `←` `A` / `→` `D` | Previous / next card |
| Carousel | `Space` | Start / stop the slideshow |
| Carousel | `↑` / `↓` | Faster / slower slideshow |
| Carousel | `F` | Fullscreen (desktop) |
| Carousel | `Esc` | Leave fullscreen / close the list |
| Quiz | `←` `A` / `→` `D` | Previous / next question |
| Quiz | `Space` | Continue after a wrong answer |
| Phone | swipe left / right | Previous / next card |
| Phone | swipe down / up | Show the top bar / the player controls |

Right-click the logo, a **?** button or a custom card background to open the **About** window.

---

## Browser notes

- Saving exports **straight into folders** uses the File System Access API (Chrome, Edge, Opera). In other browsers, cards download as a `.zip` and PDFs as normal downloads.
- Everything runs locally; there are no accounts, trackers or network calls to third parties.

---

## Documentation

More details live in `date/READ ME/`:

- [`README.md`](date/READ%20ME/README.md)
- [`CHANGELOG.md`](date/READ%20ME/CHANGELOG.md)
- [`TERMS_OF_USE.md`](date/READ%20ME/TERMS_OF_USE.md)

## Author

Made with love by **Casian Balaban**.

- Instagram — [@adventure.iot](https://www.instagram.com/adventure.iot/)
- Patreon — [Adventure_IOT](https://www.patreon.com/cw/Adventure_IOT)
- Payhip — [FlashTOOLS](https://payhip.com/flashtools)

## License

See [`TERMS_OF_USE.md`](date/READ%20ME/TERMS_OF_USE.md).
