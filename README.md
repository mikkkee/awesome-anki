# Awesome Anki

A curated list of tools, add-ons, integrations, and resources to help you get the absolute most out of Anki.

Anki is a free, open-source flashcard app built around spaced repetition. This guide is organized by task so you can quickly find what you need.

## Labels

| Label | Meaning |
|-------|---------|
| ![free](https://img.shields.io/badge/free-brightgreen) | Free to use |
| ![freemium](https://img.shields.io/badge/freemium-yellow) | Free tier with paid upgrades |
| ![paid](https://img.shields.io/badge/paid-red) | Paid |
| ![oss](https://img.shields.io/badge/open--source-blue) | Source code is public |
| ![local](https://img.shields.io/badge/local-lightgrey) | Works without sending data to a server |
| ⭐ | Recommended |

## Contents

- [Awesome Anki](#awesome-anki)
  - [Labels](#labels)
  - [Contents](#contents)
  - [The Basics](#the-basics)
  - [Essential Add-ons](#essential-add-ons)
  - [Card Creation \& AI](#card-creation--ai)
    - [Card Builders \& Generators](#card-builders--generators)
    - [Built-in Formats \& Templating](#built-in-formats--templating)
  - [Language Learning](#language-learning)
    - [Dictionaries \& Extensions](#dictionaries--extensions)
    - [Video, Audio \& Subtitles](#video-audio--subtitles)
    - [Language Support Add-ons](#language-support-add-ons)
  - [Importing \& Integrations](#importing--integrations)
    - [Obsidian](#obsidian)
    - [Notion, Kindle \& Web](#notion-kindle--web)
  - [FSRS \& Scheduling](#fsrs--scheduling)
  - [Stats \& Progress Tracking](#stats--progress-tracking)
  - [Mobile \& Syncing](#mobile--syncing)
  - [Pre-made Decks \& Collaboration](#pre-made-decks--collaboration)
  - [Developer Tools](#developer-tools)
  - [Learning Strategy \& Theory](#learning-strategy--theory)
  - [Contributing](#contributing)
  - [License](#license)

---

## The Basics

- ⭐ [Anki Official Site](https://apps.ankiweb.net/) - Download desktop apps and find official mobile links. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- ⭐ [Anki Manual](https://docs.ankiweb.net/) - The ultimate reference guide for setups, card formats, syncing, and troubleshooting. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Anki FAQ](https://faqs.ankiweb.net/) - Quick fixes for common issues, platform bugs, and database errors. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Anki Forums](https://forums.ankiweb.net/) - Active community support, add-on discussion, and developer updates. ![free](https://img.shields.io/badge/free-brightgreen)
- [Shared Decks Directory](https://ankiweb.net/shared/decks) - AnkiWeb's public library of user-submitted decks. ![free](https://img.shields.io/badge/free-brightgreen)

## Essential Add-ons

*Note: Add-ons can break during major Anki updates. Back up your collection before installing new ones.*

- ⭐ [AnkiConnect](https://ankiweb.net/shared/info/2055492159) - Exposes a local API so external apps, browser extensions, and scripts can talk to Anki. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [FSRS Helper](https://ankiweb.net/shared/info/759844606) - Adds extra scheduling power (load balancing, easy days, post-review tweaks) on top of built-in FSRS. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Review Heatmap](https://ankiweb.net/shared/info/1771074083) - Adds a GitHub-style activity calendar to track daily review streaks and future workload. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [HyperTTS](https://ankiweb.net/shared/info/111623432) - Generates high-quality text-to-speech audio for cards using various free and paid services. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Edit Field During Review](https://ankiweb.net/shared/info/385888438) - Fix typos or update card details instantly while reviewing, without opening the editor. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Batch Editing](https://ankiweb.net/shared/info/291119185) - Append, replace, or edit fields across hundreds of notes simultaneously. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Advanced Browser (kaiu mod)](https://ankiweb.net/shared/info/1334324384) - Expands the default card browser with custom columns and data controls. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)

## Card Creation & AI

### Card Builders & Generators

- [2anki](https://2anki.net/) - Converts PDFs, Markdown, Notion pages, EPUBs, and Kindle clips into `.apkg` decks. Features optional AI generation. ![freemium](https://img.shields.io/badge/freemium-yellow) ![oss](https://img.shields.io/badge/open--source-blue)
- [Limbiks](https://www.limbiks.com/) - Upload documents, slides, videos, or web links to generate flashcards and image occlusions automatically. ![freemium](https://img.shields.io/badge/freemium-yellow)
- [Revisely Flashcard Generator](https://www.revisely.com/flashcard-generator) - Extracts flashcard prompts from notes, PDFs, and slide decks. ![freemium](https://img.shields.io/badge/freemium-yellow)
- [Flashka](https://www.flashka.ai/) - AI notebook that generates cards and image occlusions from PDFs with an option to export to Anki. ![freemium](https://img.shields.io/badge/freemium-yellow)

### Built-in Formats & Templating

- ⭐ [Image Occlusion](https://docs.ankiweb.net/editing.html#image-occlusion) - Hide parts of a diagram, map, or anatomy chart to test yourself. Built into modern Anki releases. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Cloze Deletions Guide](https://docs.ankiweb.net/editing.html#cloze-deletion) - Standard guide to using `{{c1::fill-in-the-blank}}` cards. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Anki Card Templates](https://docs.ankiweb.net/templates/intro.html) - How to style card layouts using HTML and CSS. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [CrowdAnki](https://github.com/Stvad/CrowdAnki) - Export decks as JSON files to manage, version-control, and edit them via Git. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Brain Brew](https://github.com/ohare93/brain-brew) - A developer-friendly build tool for creating decks from local CSVs and text files. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)

## Language Learning

### Dictionaries & Extensions

- ⭐ [Yomitan](https://yomitan.wiki/) - Popup dictionary extension that instantly creates detailed cards using AnkiConnect. Exceptional for Japanese and broad language study. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [VocabSieve](https://github.com/FreeLanguageTools/vocabsieve) - Pulls sentence context, frequency data, and definitions from local dictionaries straight into Anki. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- ⭐ [Wordwise](https://wordwise.me/) - Look up words while reading in your browser and send them to Anki in one click, with context, audio, and polished card template. ![freemium](https://img.shields.io/badge/freemium-yellow)
- [Migaku](https://migaku.com/) - All-in-one suite for sentence mining across web pages, videos, and ebook formats. ![paid](https://img.shields.io/badge/paid-red)

### Video, Audio & Subtitles

- ⭐ [asbplayer](https://docs.asbplayer.dev/) - Media player extension that extracts audio clips, screenshots, and dual-subtitles from streaming sites straight into Anki. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [mpvacious](https://github.com/Ajatt-Tools/mpvacious) - Keybindings for the `mpv` player to turn media playback into context-rich vocabulary cards in one click. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Language Reactor](https://www.languagereactor.com/) - Adds side-by-side subtitles to Netflix and YouTube with CSV/Anki export features. ![freemium](https://img.shields.io/badge/freemium-yellow)
- [subs2srs](https://sourceforge.net/projects/subs2srs/) - Classic Windows utility for turning video clips and subtitle files into full decks. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)

### Language Support Add-ons

- [Japanese Support](https://ankiweb.net/shared/info/3918629684) - Automatically appends furigana and reading fields. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Chinese Support 3](https://ankiweb.net/shared/info/1752008591) - Auto-fills Pinyin, definitions, audio, and tone coloring. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Korean Support](https://ankiweb.net/shared/info/1336389630) - Pulls Korean readings, definitions, translations, and pronunciations. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [HyperTTS](#essential-add-ons) - Also great for adding pronunciation audio in many languages. See [Essential Add-ons](#essential-add-ons).

## Importing & Integrations

### Obsidian

*Requires Anki Desktop and the AnkiConnect add-on to be active.*

- [Anki Flashcard Sync](https://community.obsidian.md/plugins/anki-cloze-sync) - Full-featured plugin syncing Q&A, cloze, and image occlusion directly from Obsidian notes. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Yanki](https://community.obsidian.md/plugins/yanki) - Lightweight option to turn local Markdown folders into synced decks. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Anki Integration](https://community.obsidian.md/plugins/anki-integration) - Manage card creation and updates directly within Obsidian's editor. ![free](https://img.shields.io/badge/free-brightgreen) ![local](https://img.shields.io/badge/local-lightgrey)
- [Obsidian Flashcards](https://github.com/becknik/obsidian-anki-flashcards) - Maintained fork of the original Markdown-to-Anki exporter. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)

### Notion, Kindle & Web

- [Notion2Anki](https://www.notion2anki.com/) - Converts Notion toggle lists, callouts, and pages directly into Anki decks. ![freemium](https://img.shields.io/badge/freemium-yellow)
- [2anki](#card-builders--generators) - Also handles Notion, Kindle, EPUB, Markdown, and more. See [Card Builders & Generators](#card-builders--generators). ![freemium](https://img.shields.io/badge/freemium-yellow) ![oss](https://img.shields.io/badge/open--source-blue)
- [kindle2anki](https://github.com/psamim/kindle2anki) - Python script for parsing Kindle's `My Clippings.txt` and Vocabulary Builder logs into CSV/Anki entries. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Readwise Exporter](https://docs.readwise.io/readwise/docs/exporting-highlights/markdown-csv) - Export saved book and article highlights to CSV for manual import. ![paid](https://img.shields.io/badge/paid-red)
- [Anki CSV/Text Import Guide](https://docs.ankiweb.net/importing/text-files.html) - Official guide on formatting spreadsheets and text files for native importing. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)

## FSRS & Scheduling

- ⭐ [FSRS Official Documentation](https://docs.ankiweb.net/deck-options.html#fsrs) - How to activate and tune Anki's modern, built-in scheduling algorithm. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [FSRS4Anki Wiki](https://github.com/open-spaced-repetition/fsrs4anki/wiki) - Detailed guide explaining retention settings, optimization math, and best practices. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Anki FSRS Visualizer](https://open-spaced-repetition.github.io/anki_fsrs_visualizer/) - Interactive web tool to graph how parameters alter card interval progression over time. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [FSRS Helper](#essential-add-ons) - Extra scheduling tools for FSRS. See [Essential Add-ons](#essential-add-ons).
- [Awesome FSRS](https://github.com/open-spaced-repetition/awesome-fsrs) - Index of academic research, benchmarks, and software implementations of the FSRS model. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [SRS Benchmark](https://github.com/open-spaced-repetition/srs-benchmark) - Standardized dataset comparisons analyzing spaced-repetition algorithms. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)

## Stats & Progress Tracking

- [Anki Statistics Guide](https://docs.ankiweb.net/stats.html) - How to read built-in graphs for retention, workload estimates, and intervals. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [Review Heatmap](#essential-add-ons) - Track daily review output visually. See [Essential Add-ons](#essential-add-ons).
- [FSRS Visualizer](#fsrs--scheduling) - Predict upcoming study workloads based on current retention rates. See [FSRS & Scheduling](#fsrs--scheduling).

## Mobile & Syncing

- [AnkiMobile (iOS)](https://apps.apple.com/app/ankimobile-flashcards/id373493387) - The official iPhone/iPad app. One-time paid purchase that directly funds core Anki development. ![paid](https://img.shields.io/badge/paid-red)
- [AnkiDroid (Android)](https://ankidroid.org/) - Free, open-source native app for Android devices. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [AnkiWeb](https://ankiweb.net/) - Free cloud service that syncs collections across devices and allows basic browser reviews. ![free](https://img.shields.io/badge/free-brightgreen)

## Pre-made Decks & Collaboration

*Tip: Always inspect third-party decks before importing to ensure card formatting suits your workflow.*

- [Ultimate Geography](https://github.com/anki-geo/ultimate-geography) - High-quality open-source deck covering flags, capitals, maps, and territories. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [AnkiHub](https://www.ankihub.net/) - Collaborative deck-hosting platform featuring crowd-sourced improvements, automated updates, and medical decks. ![freemium](https://img.shields.io/badge/freemium-yellow)
- [AnKing Step Deck](https://www.ankihub.net/step-deck) - Massive community-maintained deck designed for USMLE medical exams. ![paid](https://img.shields.io/badge/paid-red)
- [AnkiCollab](https://www.ankicollab.com/) - Free alternative for co-authoring and sharing decks with friends or study groups. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)

## Developer Tools

- [Anki Source Code](https://github.com/ankitects/anki) - Official Rust/Python repository for Desktop Anki. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Writing Anki Add-ons Guide](https://addon-docs.ankiweb.net/) - Official developer introduction to Python hooks, UI manipulation, and add-on distribution. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [AnkiConnect API Docs](https://git.sr.ht/~foosoft/anki-connect) - API endpoint list for controlling Anki features headlessly over HTTP. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [genanki](https://github.com/kerrickstaley/genanki) - Python library for generating valid `.apkg` files programmatically without launching Anki. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue) ![local](https://img.shields.io/badge/local-lightgrey)
- [FSRS Implementations](https://github.com/open-spaced-repetition/awesome-fsrs#implementation) - FSRS core code libraries available in Rust, Python, Go, TypeScript, Swift, and Java. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)

## Learning Strategy & Theory

- ⭐ [20 Rules of Formulating Knowledge](https://www.supermemo.com/en/blog/twenty-rules-of-formulating-knowledge) - Piotr Wozniak's timeless essay on how to frame complex ideas into clear, effective flashcards. ![free](https://img.shields.io/badge/free-brightgreen)
- [Augmenting Long-Term Memory](https://augmentingcognition.com/ltm.html) - Michael Nielsen's detailed essay on applying spaced repetition to research, personal reading, and deep work. ![free](https://img.shields.io/badge/free-brightgreen)
- [Anki Background & Principles](https://docs.ankiweb.net/background.html) - Core principles behind active recall, retention curves, and learning theory. ![free](https://img.shields.io/badge/free-brightgreen) ![oss](https://img.shields.io/badge/open--source-blue)
- [Refold Anki Setup](https://refold.la/roadmap/stage-1/a/anki-setup/) - Practical guide tailored for immersion-based language learners. ![free](https://img.shields.io/badge/free-brightgreen)
- [AnKing Mastery Course](https://courses.theanking.com/mastery-course) - Comprehensive video series covering basic setup through advanced add-on configurations. ![free](https://img.shields.io/badge/free-brightgreen)

---

## Contributing

Pull requests are always welcome! Check [CONTRIBUTING.md](CONTRIBUTING.md) for details on formatting and guidelines before submitting. Please open an [issue](https://github.com/mikkkee/awesome-anki/issues) to report broken links or outdated add-ons.

## License

Released under [CC0 1.0 Universal](LICENSE) (Public Domain).
