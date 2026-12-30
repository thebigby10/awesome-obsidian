# Awesome Obsidian [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A massive, curated guide to the [Obsidian](https://obsidian.md/) ecosystem—covering essential plugins, themes, CSS snippets, publishing engines, CLI workflows, companion apps, converters, starter vaults, and developer tools.

**Legend:** `⭐` Essential / Foundational | `🖥️` Desktop Only | `🌐` Official Tool

**Actively maintained.** Last reviewed December 2026. Entries for abandoned or archived projects are flagged or removed, and the list covers newer tooling such as the Obsidian CLI, Bases, Headless Sync and MCP servers. Star or watch the repo to follow additions.

---

## Table of Contents

* [Official Ecosystem Tools](#official-ecosystem-tools)
* [Community Plugins](#community-plugins)
  * [Essentials & Power Tools](#essentials--power-tools)
  * [Note Creation, Properties & Templating](#note-creation-properties--templating)
  * [Task & Project Management](#task--project-management)
  * [Calendar & Daily Notes](#calendar--daily-notes)
  * [Knowledge Management & PKM](#knowledge-management--pkm)
  * [Visual Thinking, Canvas & Diagrams](#visual-thinking-canvas--diagrams)
  * [Editor & Writing Enhancements](#editor--writing-enhancements)
  * [UI, Layout & Navigation](#ui-layout--navigation)
  * [Data, Databases & Spreadsheets](#data-databases--spreadsheets)
  * [AI, LLMs & Automation](#ai-llms--automation)
  * [Read-It-Later, Citations & Sync](#read-it-later-citations--sync)
  * [Academic, Math & Science](#academic-math--science)
  * [Media, PDF & Attachments](#media-pdf--attachments)
  * [Developer & Code Tools](#developer--code-tools)
  * [Backup, Security & Maintenance](#backup-security--maintenance)
* [Themes](#themes)
* [CSS Snippets & Collections](#css-snippets--collections)
* [Publishing & Digital Gardens](#publishing--digital-gardens)
* [External Companion Apps, Launchers & Mobile](#external-companion-apps-launchers--mobile)
* [Importers & Converters](#importers--converters)
* [Starter Vaults & Template Kits](#starter-vaults--template-kits)
* [Plugin & Theme Development](#plugin--theme-development)
* [Community & Learning Resources](#community--learning-resources)
* [Contributing](#contributing)

---

## Official Ecosystem Tools

First-party tools maintained by the Obsidian team that extend the core application.

* **[Obsidian Web Clipper](https://obsidian.md/clipper)** `🌐` `⭐` — Free, open-source browser extension (Chrome, Firefox, Safari, Edge) to highlight web pages, extract Schema.org/meta variables, and save clean offline Markdown using custom templates.
* **[Obsidian CLI](https://obsidian.md/cli)** `🌐` `🖥️` `⭐` — Official command-line interface and TUI (introduced in v1.12) to search vaults, append to daily notes, manage properties/tags, inspect backlinks, and automate workflows safely through Obsidian's internal API.
* **[Obsidian Sync & Headless Sync](https://obsidian.md/sync)** `🌐` — End-to-end encrypted multi-device synchronization with version history, shared vaults, and a headless CLI client for servers and automated publishing pipelines.
* **[Obsidian Publish](https://obsidian.md/publish)** `🌐` — First-party hosting service for turning notes into a fast, graph-enabled public wiki or digital garden.
* **[Obsidian Bases](https://help.obsidian.md/Bases)** `🌐` `⭐` — Core database functionality turning folders and YAML properties into native table and card views without external plugins.
* **[Obsidian Canvas](https://obsidian.md/canvas)** `🌐` `⭐` — Native infinite spatial canvas for laying out notes, media, web pages, and cards visually using the open [JSON Canvas](https://jsoncanvas.org/) format.
* **[Obsidian Importer](https://github.com/obsidianmd/obsidian-importer)** `🌐` — Official plugin for migrating notes from Notion, Evernote, OneNote, Apple Notes, Bear, Roam Research, Google Keep, and HTML/Markdown archives.

---

## Community Plugins

> **Note:** Browse and install these inside Obsidian via **Settings → Community plugins → Browse**.

### Essentials & Power Tools

* **[Dataview](https://github.com/blacksmithgu/obsidian-dataview)** `⭐` — Treat your vault as a database using SQL-like queries (`DQL`) or JavaScript (`DataviewJS`) to generate dynamic tables, lists, and task views.
* **[Templater](https://github.com/SilentVoid13/Templater)** `⭐` — Advanced templating engine supporting JavaScript execution, system commands, cursor placement, and dynamic file manipulation.
* **[QuickAdd](https://github.com/chhoumann/quickadd)** `⭐` — Rapidly capture notes, append text to specific headings, and chain multi-step macros bound to hotkeys.
* **[Omnisearch](https://github.com/scambier/obsidian-omnisearch)** `⭐` — Fast, relevance-weighted search engine for large vaults with built-in OCR for images and PDFs.
* **[Style Settings](https://github.com/mgmeyers/obsidian-style-settings)** `⭐` — Exposes user-friendly UI toggles, sliders, and color pickers for themes and CSS snippets.
* **[Commander](https://github.com/phibr0/obsidian-commander)** — Add custom commands and macros to the ribbon, file menu, tab bar, page header, or status bar.
* **[Linter](https://github.com/platers/obsidian-linter)** — Automatically formats Markdown notes and YAML frontmatter according to customizable style rules.
* **[Meta Bind](https://github.com/mProjectsCode/obsidian-meta-bind-plugin)** — Embed interactive inputs (toggles, sliders, dropdowns, buttons) directly into notes bound to frontmatter properties.

### Note Creation, Properties & Templating

* **[Note Refactor](https://github.com/lynchjames/note-refactor-obsidian)** — Extract highlighted text into new notes or split long notes automatically by headings.
* **[Folder Notes](https://github.com/LostPaul/obsidian-folder-notes)** — Associate an index note with a folder so clicking the folder opens its overview note.
* **[ID from Title](https://github.com/silidev/obsidian-id-from-title)** — Generate a URL-friendly camelCase `id` in YAML frontmatter from the note title.
* **[Auto Note Mover](https://github.com/farux/obsidian-auto-note-mover)** — Automatically routes notes into target folders based on tags or title regex rules.
* **[Metadata Menu](https://github.com/mdelobelle/metadatamenu)** — Define `fileClass` schemas with preset field types, dropdown values, and bulk frontmatter editing.
* **[Modal Form](https://github.com/danielo515/obsidian-modal-form)** — Build clean popup forms to collect structured metadata before generating a note.
* **[Waypoint](https://github.com/IdreesInc/Waypoint)** — Automatically generates and updates dynamic Maps of Content (MOCs) inside folder notes.
* **[Zoottelkeeper](https://github.com/akosbalasko/zoottelkeeper-obsidian-plugin)** — Maintains automated index files across your folder hierarchy.
* **[Buttons](https://github.com/shabegom/buttons)** — Create clickable inline buttons to trigger templates, open links, or run commands.
* **[Fieldmerge](https://github.com/ahulax/fieldmerge)** — Fill your Word templates with note properties. Filling from one note at a time is free; a one-time paid license adds folder and base batch filling and repeating table rows.

### Task & Project Management

* **[Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks)** `⭐` — Vault-wide task management supporting due/scheduled dates, recurring tasks, priorities, dependencies, and query blocks.
* **[Kanban](https://github.com/mgmeyers/obsidian-kanban)** `⭐` — Create Markdown-backed Kanban boards with drag-and-drop cards, due dates, and archive lanes.
* **[Projects](https://github.com/marcusolsson/obsidian-projects)** — Manage plain-text project workflows across table, board, calendar, and gallery layouts.
* **[Day Planner](https://github.com/ivan-lednev/obsidian-day-planner)** — Time-block your day with an interactive visual timeline synced to your daily notes.
* **[Checklist](https://github.com/delashum/obsidian-checklist-plugin)** — Aggregates unchecked tasks from across your vault into a persistent sidebar panel.
* **[CardBoard](https://github.com/roovo/obsidian-card-board)** — Kanban-style task board powered by tags and due dates across multiple notes.
* **[Reminder](https://github.com/uphy/obsidian-reminder)** — Adds date/time reminders to Markdown tasks with native desktop notifications.
* **[Toggl Track](https://github.com/mcndt/obsidian-toggl-track)** — Start, stop, and report Toggl time entries directly from Obsidian.
* **[Supercharged Links](https://github.com/mdelobelle/obsidian-supercharged-links)** — Style internal links dynamically with icons and colors based on the target note's YAML properties or tags.
* **[TaskNotes](https://github.com/callumalpass/tasknotes)** — Note-based task management where every task is its own Markdown note, with Bases-powered list, Kanban, and calendar views plus Pomodoro and time tracking.
* **[Kiri Focus Timer](https://github.com/kiriproject/kiri-obsidian-plugin)** — Sidebar focus timer for tasks in your notes, with breaks, locally generated brown, pink or white noise and a focus log in the daily note.

### Calendar & Daily Notes

* **[Calendar](https://github.com/liamcain/obsidian-calendar-plugin)** `⭐` — Minimalist sidebar calendar widget for jumping between Daily and Weekly notes. *(See also **Calendar Plus** for an actively maintained evolution.)*
* **[Periodic Notes](https://github.com/liamcain/obsidian-periodic-notes)** `⭐` — Extends core Daily Notes with Weekly, Monthly, Quarterly, and Yearly review notes.
* **[Journals](https://github.com/srg-kostyrko/obsidian-journal)** — Multi-journal manager supporting custom schedules, calendar views, and chronological timelines.
* **[Natural Language Dates](https://github.com/argenos/nldates-obsidian)** — Parse human-readable dates (`@today`, `@next monday`, `@in 2 weeks`) into linked dates. ⚠️ Original is unmaintained; use the [community fork](https://github.com/community-archive/nldates) or [nldates-redux](https://github.com/tbergeron/obsidian-nldates-redux).
* **[Heatmap Calendar](https://github.com/Richardsl/heatmap-calendar-obsidian)** — Render GitHub-style contribution heatmaps for habits, workouts, or daily word counts.
* **[Tracker](https://github.com/pyrochlore/obsidian-tracker)** — Collect numeric metrics or habit occurrences from notes and plot line charts, bar graphs, and heatmaps.
* **[Chronology](https://github.com/Canna71/obsidian-chronology)** — Browse your vault's created and modified notes along an interactive timeline.
* * **[Calendar Plus](https://github.com/mattmaiorana/calendar-plus)** — Actively maintained evolution of the Calendar plugin with extended features.
* **[Vault Wrapped 2026](https://github.com/Dreamt-Deer-Waking-Fish/vault-wrapped-2026)** — Generate a 100% local, zero-telemetry 2026 year-in-review dashboard with a 52-week writing heatmap, bilingual Latin+CJK word counting, writer archetype, and 1-click 1080×1350 PNG summary card export (desktop & mobile).
* **[ReMynd](https://remyndai.com)** — macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

### Knowledge Management & PKM

* **[Spaced Repetition](https://github.com/st3v3nmw/obsidian-spaced-repetition)** `⭐` — Review flashcards and entire notes inside Obsidian using SM-2 spaced repetition scheduling.
* **[Various Complements](https://github.com/tadashi-aikawa/obsidian-various-complements-plugin)** — IDE-style autocomplete for vault words, note titles, aliases, and frontmatter keys.
* **[Strange New Worlds](https://github.com/TfTHacker/obsidian42-strange-new-worlds)** — Displays inline reference counters beside links and blocks showing where else they appear.
* **[Breadcrumbs](https://github.com/SkepticMystic/breadcrumbs)** — Build structured parent/sibling/child hierarchies in flat or non-hierarchical vaults.
* **[Tag Wrangler](https://github.com/pjeby/tag-wrangler)** — Rename, merge, delete, and search tags across your entire vault in bulk.
* **[Obsidian_to_Anki](https://github.com/Pseudonium/Obsidian_to_Anki)** — Sync Markdown-formatted flashcards and cloze deletions directly to Anki decks.
* **[Juggl](https://github.com/HEmile/juggl)** — Interactive, expandable local graph workspace designed for visual sensemaking.
* **[Graph Analysis](https://github.com/SkepticMystic/graph-analysis)** — Discover hidden note connections using similarity algorithms (Co-Citations, Jaccard, Adamic-Adar).
* **[See the Forest Atlas](https://github.com/SeeTForest/seetheforest-obsidian-plugin)** `🖥️` — Renders local vault links as an interactive knowledge constellation with personal knowledge card export and two star mini-games for resurfacing old notes.
* **[Smart Random Note](https://github.com/erichalldev/obsidian-smart-random-note)** — Surface random notes filtered by search queries or tags to rediscover forgotten ideas.
* **[Library](https://github.com/Kigrok/obsidian-library-plugin)** — Track movies, series, books, anime, comics, games and music as notes in a cover-card gallery, with in-app search, episode/chapter tracking, and graph links.

### Visual Thinking, Canvas & Diagrams

* **[Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin)** `⭐` — Full hand-drawn whiteboarding and sketching inside Obsidian with bidirectional note embedding and OCR.
* **[Advanced Canvas](https://github.com/Developer-Mike/obsidian-advanced-canvas)** — Supercharges core Canvas with presentation mode, nested portals, custom shapes, and edge styling.
* **[Canvas MindMap](https://github.com/TfTHacker/obsidian-canvas-mindmap)** — Adds keyboard-driven mind-mapping shortcuts (`Tab` for child, `Enter` for sibling) to Obsidian Canvas.
* **[Enhancing Mindmap](https://github.com/MarkMindCkm/obsidian-enhancing-mindmap)** — Edit and view Markdown outlines interactively as visual mind maps.
* **[Diagrams.net](https://github.com/jens-koster/obsidian-diagrams-net)** — Create and edit Draw.io flowcharts and architecture diagrams natively in your vault.
* **[Mermaid Tools](https://github.com/dartungar/obsidian-mermaid)** — Adds a visual helper toolbar for inserting and editing Mermaid.js syntax.
* **[PlantUML](https://github.com/joethei/obsidian-plantuml)** — Render UML sequence, class, and component diagrams directly from code blocks.
* **[Easy TikZ](https://community.obsidian.md/plugins/easy-tikz)** — Render LaTeX TikZ diagrams, mathematical plots, and vector graphics directly in your notes.
* **[Handwriting](https://community.obsidian.md/plugins/handwriting)** — Handwritten note-taking plugin optimized for mobile and tablet input.

### Editor & Writing Enhancements

* **[Outliner](https://github.com/vslinko/obsidian-outliner)** `⭐` — Work with bulleted lists like Workflowy/Logseq (hoisting/zooming, folding, keyboard item reordering).
* **[Editing Toolbar](https://github.com/PKM-er/obsidian-editing-toolbar)** — Customizable Notion/Word-style formatting toolbar at the top of the editor.
* **[Zoom](https://github.com/vslinko/obsidian-zoom)** — Focus on a single heading or bullet branch by temporarily hiding the rest of the document.
* **[Typewriter Scroll](https://github.com/deathau/cm-typewriter-scroll-obsidian)** — Keeps your active typing line vertically centered on the screen.
* **[Longform](https://github.com/kevboh/longform)** — Manage multi-chapter books, screenplays, and theses with scene reordering and manuscript compilation.
* **[cMenu](https://github.com/chetachiezikeuzor/cMenu-Plugin)** — Compact floating formatting palette for quick text styling.
* **[Slash Commander](https://github.com/phibr0/obsidian-slash-commander)** — Trigger any Obsidian command via a customizable `/` slash menu.
* **[Slashtype](https://github.com/founden-bot/slashtype-obsidian)** — Expands `/keyword` text snippets while you type on desktop and mobile, with date, clipboard, selection and cursor placeholders, and skips code blocks, URLs and file paths.
* **[Auto Link Title](https://github.com/zolrath/obsidian-auto-link-title)** — Automatically fetches the webpage title when pasting raw URLs.
* **[Paste URL into selection](https://github.com/denolehov/obsidian-url-into-selection)** — Pasting a URL over highlighted text wraps it automatically as `[selection](url)`.
* **[Novel Word Count](https://github.com/isaaclyman/novel-word-count-obsidian)** — Displays word, character, and page counts next to files and folders in the File Explorer.
* **[Better Word Count](https://github.com/lukeleppan/better-word-count)** — Accurate live word/character counts for selections while ignoring frontmatter and comments. ⚠️ Original is unmaintained; One possible alternative is [Better Better Word Count](https://community.obsidian.md/plugins/better-better-word-count).
* **[LanguageTool Integration](https://github.com/Clemens-E/obsidian-languagetool-plugin)** — Grammar, spellcheck, and style suggestions inside the editor.
* **[Creases](https://github.com/liamcain/obsidian-creases)** — Granular folding commands and fold markers for headings and lists.
* **[StoryLine](https://github.com/PixeroJan/obsidian-storyline)** — Book-planning workspace with corkboard, timeline, plotlines, and character tracking for long-form fiction. *Caveat: character relationships don't sync bidirectionally, so the cast list has to be maintained by hand.*
* **[Doubleshift](https://community.obsidian.md/plugins/obsidian-doubleshift)** — Trigger commands by double-pressing a modifier key (e.g. Shift+Shift).
* **[Tandem Comments](https://github.com/leonpawelzik/obsidian-tandem-comments)** — Google Docs-style comment threads anchored to quoted text and stored in a fenced block at the end of the note, so the prose stays untouched.


### UI, Layout & Navigation

* **[Iconize](https://github.com/FlorianWoelki/obsidian-iconize)** `⭐` — Add icons (Lucide, FontAwesome, Remix, custom SVGs) to folders, files, and tabs.
* **[Hover Editor](https://github.com/nothingislost/obsidian-hover-editor)** `⭐` — Converts the page preview popover into a full, editable, pinnable, and resizable floating window.
* **[Banners](https://github.com/noatpad/obsidian-banners)** — Add Notion-style cover banner images and page icons to notes. ⚠️ Reportedly broken for some users after an update; consider **Banners Reloaded**.
* **[Minimal Theme Settings](https://github.com/kepano/obsidian-minimal-settings)** — Companion plugin for the Minimal theme to toggle color schemes, fonts, and card grids.
* **[File Tree Alternative](https://github.com/ozntel/file-tree-alternative)** — Splits the File Explorer into a two-pane folder + file list layout (similar to Ulysses or Bear).
* **[Quiet Outline](https://github.com/guopenghui/obsidian-quiet-outline)** — Searchable, auto-expanding Table of Contents sidebar that tracks your scroll position.
* **[Bartender](https://github.com/phibr0/obsidian-bartender)** — Drag-and-drop reordering for status bar and ribbon icons.
* **[Hider](https://github.com/kepano/obsidian-hider)** — Toggle visibility of UI chrome such as scrollbars, tooltips, ribbon, and status bar.
* **[Workspaces Plus](https://github.com/nothingislost/obsidian-workspaces-plus)** — Quickly switch between saved window and pane layouts from the status bar.
* **[Home Tab](https://github.com/olrenso/obsidian-home-tab)** — Replaces blank new tabs with a browser-style search bar and recent/pinned files.
* **[MAKE.md](https://github.com/Make-md/makemd)** — Reimagines Obsidian with Notion-like spaces, flow blocks, and visual navigation.
* **[Note Toolbar](https://github.com/chrisgurney/obsidian-note-toolbar)** — Attach customizable toolbars to individual notes, folders, or the whole vault, with buttons that run commands, open links, or insert text. Works on mobile.
* **[Notebook Navigator](https://github.com/johannrichard/obsidian-notebook-navigator)** — Sidebar notebook-style navigation with nested folders, drag-and-drop, and quick note creation.
* **[Banners Reloaded](https://github.com/johnny091/obsidian-banners-reloaded)** — Maintained fork of Banners with cover images and page icons; recommended over the original (which broke after an update).

### Data, Databases & Spreadsheets

* **[Advanced Tables](https://github.com/tgrosinger/advanced-tables-obsidian)** `⭐` — Excel-like keyboard navigation (`Tab`/`Enter`), auto-padding, sorting, and spreadsheet formulas in Markdown tables.
* **[DB Folder](https://github.com/RafaelGB/obsidian-db-folder)** — Notion-style relational databases built on top of folders, tags, or Dataview queries.
* **[Charts](https://github.com/phibr0/obsidian-charts)** — Render interactive Chart.js visualizations (Line, Bar, Pie, Radar) from Markdown tables or DataviewJS.
* **[Agate](https://github.com/Casyfill/Agate)** — Create interactive, data-driven visualizations in Obsidian using Vega and Vega-Lite, with dynamic data, native Bases views, and extensive flexibility in chart types and visual design.
* **[Table Extended](https://github.com/alx-plugins/table-extended)** — Adds cell merging (`colspan`/`rowspan`) and multi-line cells to Markdown tables.
* **[Edit CSV](https://github.com/jon-heard/obsidian-csv-table)** — Open and edit `.csv` files directly in a spreadsheet grid inside Obsidian.
* **[Obsidian Bases Formula Recipes](https://github.com/fbq4thgt/obsidian-bases-recipes)** — Copy-paste formulas and filters for the core Bases plugin (dates, numbers, text, lists) plus common pitfalls, each tested in Obsidian 1.15.

### AI, LLMs & Automation

* **[AI Detector by AssetFeed](https://github.com/assetfeed/obsidian-ai-detector)** — Checks the current note or selected text for AI-written content and shows the estimated AI-written share, the verdict and the flagged paragraphs (English only, needs an AssetFeed API key).
* **[AI Session Atlas](https://github.com/OlegTestov/obsidian-ai-session-atlas)** `🖥️` — Searches, monitors and resumes local Claude Code, Codex, OpenCode and Antigravity sessions, with live session cards, usage statistics and agent terminal tabs; macOS only.
* **[Smart Connections](https://github.com/brianpetro/obsidian-smart-connections)** `⭐` — Local and cloud AI embeddings that surface semantically related notes in real time alongside a vault-aware chat assistant.
* **[Copilot](https://github.com/logancyang/obsidian-copilot)** `⭐` — Multi-provider AI assistant (OpenAI, Anthropic, Gemini, Ollama) for note chatting, vault QA, and custom prompts.
* **[Text Generator](https://github.com/nhaouari/obsidian-text-generator-plugin)** — Generate summaries, outlines, and completions directly in the editor using customizable prompt templates.
* **[Whisper](https://github.com/nikdanilov/whisper-obsidian-plugin)** — Record voice notes and transcribe them straight into Markdown using Whisper speech-to-text.
* **[Local REST API](https://github.com/coddingtonbear/obsidian-local-rest-api)** `🖥️` — Exposes a local HTTPS API allowing external scripts, n8n, Raycast, and AI agents to read/write notes safely.
* **[Shell Commands](https://github.com/Taitava/obsidian-shellcommands)** `🖥️` — Run OS terminal commands and custom scripts from Obsidian hotkeys or file events.
* **[BulkPublish](https://github.com/azeemkafridi/obsidian-bulkpublish)** — Publish or schedule the current note or a selection to 15 social networks through BulkPublish, with channels set in frontmatter and embedded images uploaded with the post.
* **[Chat to Markdown for Obsidian](https://github.com/artyomshimanski/obsidian-chat-to-markdown)** — Renders the Claude dashboards and ChatGPT interactive answers that the Chat to Markdown extension saves as HTML inside the note, in a sandboxed frame, and shows the extension's sync markers as short labels in Live Preview.
* **[Wiro AI](https://github.com/wiroai/Wiro-Obsidian)** — Generates, edits and upscales images, makes video, speech and music, transcribes voice notes, and summarizes, rewrites or translates text with 1,000+ models from the Wiro AI catalog, saving each result in the vault and showing the price before each run (needs a Wiro AI API key).
* **[Mengram](https://github.com/alibaizhanov/mengram/tree/main/obsidian-plugin)** — Syncs your vault with Mengram's AI memory so notes become searchable knowledge that AI agents can use.
* **[VaultBridge AI](https://github.com/amaduesCS/obsidian-vaultbridge-ai)** `🖥️` — Connects your Obsidian vault to local LLMs (Ollama, LM Studio) or OpenAI-compatible APIs with zero-dependency secret redaction, folder allowlists, and an optional localhost `127.0.0.1` MCP bridge for Cursor and Claude Desktop (MIT free core; optional offline Pro unlock).

### Read-It-Later, Citations & Sync

* **[Zotero Integration](https://github.com/mgmeyers/obsidian-zotero-integration)** `⭐` — Import bibliographic metadata, citations, and color-coded PDF annotations directly from Zotero.
* **[Readwise Official](https://github.com/readwiseio/obsidian-readwise)** `⭐` — Automatically syncs highlights from Kindle, Readwise Reader, Instapaper, Pocket, and Apple Books.
* **[Remotely Save](https://github.com/remotely-save/remotely-save)** — Open-source multi-cloud sync supporting S3, WebDAV, Dropbox, OneDrive, and Google Drive.
* **[Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync)** — Real-time, end-to-end encrypted synchronization powered by self-hosted CouchDB.
* **[Obsidian Git](https://github.com/Vinzent03/obsidian-git)** `⭐` — Automated Git commits, pulls, and pushes to back up and version-control your vault on GitHub/GitLab.
* **[Slurp](https://github.com/inhumantsar/slurp)** — Paste any URL to download the article as clean, formatted Markdown directly into your note.
* **[specgit for Obsidian](https://github.com/fnfirst/specgit-obsidian)** — Live multiplayer editing, background sync to draft reviews, inline GitHub pull request comments, and free vault upload to a GitHub repository.
* **[Helenite](https://helenite.net)** — End-to-end encrypted Obsidian sync hosted on your own computer instead of a third-party cloud, with QR + four-word pairing for iPhone and Android (paid with 7-day card-free trial; host PC must be running to sync).
* **[VoxCarrel](https://github.com/gvdb-dev/voxcarrel-obsidian)** `🖥️` — Shows the book a note is about in the side panel, with cover, series and formats owned, from a VoxCarrel library on the same Mac.

### Academic, Math & Science

* **[Latex Suite](https://github.com/artisticat1/obsidian-latex-suite)** `⭐` — Accelerates LaTeX math input with snippet expansion, matrix shortcuts, and auto-closing delimiters.
* **[Pandoc Plugin](https://github.com/OliverBalfour/obsidian-pandoc)** `🖥️` — Export notes to `.docx`, `.pdf`, `.epub`, `.html`, and LaTeX slides via Pandoc.
* **[Enhancing Export](https://github.com/mokeyish/obsidian-enhancing-export)** `🖥️` — GUI wrapper around Pandoc supporting dozens of academic and publishing export formats.
* **[HWPX Export](https://github.com/nanikastudio/obsidian-hwpx-export)** — Exports the current note or a whole folder to Hancom Hangul `.hwpx` files (OWPML 1.x) fully offline; free for single-note export, one-time Pro for batch export, wikilink cleanup, frontmatter tables and Korean font and margin presets.
* **[HypePaper](https://github.com/ca1773130n/hypepaper-obsidian)** — Turns an arXiv link or number into a paper note with title, authors, date and code link as properties, plus a one-sentence summary, key ideas and the original abstract, fetched from the hypepaper.app service.
* **[Citations](https://github.com/hans/obsidian-citation-plugin)** — Search BibTeX / CSL-JSON libraries and generate standardized literature notes.
* **[DocReady Export](https://github.com/errachakmed-png/docready-export)** — Exports notes to Word and PDF without Pandoc. Free single-note export, with optional paid folder merging and custom Word templates.
* **[TikZJax](https://github.com/artisticat1/obsidian-tikzjax)** — Compile and render LaTeX TikZ graphics and commutative diagrams natively.
* **[Admonition](https://github.com/javalent/admonitions)** — Create custom callout blocks (Theorem, Proof, Lemma, Example) with tailored icons and colors. *Core callouts (`> [!note]`) now cover most styling needs — reach for this only when you need custom callout types.*
* **[Paper Sets](https://github.com/ahulax/paper-sets)** — Export test questions in a note to a Word student paper and answer key for free. A one-time paid license adds shuffled versions A to F, their keys and a marking grid.

### Media, PDF & Attachments

* **[PDF++](https://github.com/RyotaUshio/obsidian-pdf-plus)** `⭐` — Next-gen PDF workflow: copy text with automatic deep backlinks, multi-color highlights, and embed PDF regions without altering the source file.
* **[Paste Image Rename](https://github.com/reorx/obsidian-paste-image-rename)** `⭐` — Automatically renames clipboard screenshots using the current note's title or custom date patterns.
* **[QR Code & Barcode Scanner](https://github.com/qrcode-ai-com/qrcode-barcode-scanner-obsidian)** - Reads the QR codes and barcodes in an image of the vault and inserts their text into a note, on the device.
* **[Image Toolkit](https://github.com/sissilab/obsidian-image-toolkit)** — Click any embedded image to zoom, rotate, invert colors for dark mode, or inspect full-screen.
* **[Annotator](https://github.com/elias-sundqvist/obsidian-annotator)** — Side-by-side annotation viewer for PDF and EPUB files stored in your vault.
* **[Local Images Plus](https://github.com/Sergei-Korneev/obsidian-local-images-plus)** — Downloads external web images referenced in notes into local folders to prevent link rot.
* **[Clear Unused Images](https://github.com/ozntel/oz-clear-unused-images-obsidian)** — Scans your vault for orphaned images and attachments no longer linked anywhere.
* **[Media Extended](https://github.com/PKM-er/media-extended)** — Embed YouTube, Vimeo, and local videos with clickable timestamp links and playback speed controls.
* **[YouTube Transcript](https://github.com/tubeagentkit/youtube-transcript-obsidian)** — Inserts a YouTube video's transcript at the cursor or creates a new note with source, channel and language properties, with optional clickable timestamps; requires a getyoutubetranscript.com API key.
* **[NiceScribe](https://github.com/nicescribe/nicescribe-obsidian)** — Transcribe audio files, video recordings, or YouTube links and sync timestamped, speaker-labeled transcripts and AI summaries into your vault via OAuth 2.1 (desktop and mobile; requires a NiceScribe account, 2 hours/month free).
* **[Scholar PDF](https://github.com/prdai-archive/obsidian-scholar-pdf)** — PDF++ fork that adds a selection popup for highlights and comments, an annotation sidebar, and one Markdown annotation file per PDF; installs through BRAT.
* **[TranscriptFetch](https://github.com/TranscriptFetch/obsidian-transcriptfetch)** - Inserts transcripts of YouTube, TikTok and Instagram videos into notes with timestamps, using a TranscriptFetch API key.
* **[Image Upload Toolkit](https://github.com/addozhang/obsidian-image-upload-toolkit)** — Uploads local images to Imgur, GitHub, Cloudflare R2, AWS S3 and other hosts and rewrites the Markdown links; useful when publishing to static sites.
* **[AccessTag ADA PDF & WCAG Auditor](https://github.com/NeuramanceHQ/obsidian-accesstag-ada-auditor)** — Offline ISO 14289-1 (PDF/UA-1) and WCAG 2.2 AA accessibility auditor for vault PDFs and Markdown notes powered by an embedded 0-import Wasm64 kernel (desktop and mobile; MIT, installable via BRAT).

### Developer & Code Tools

* **[Execute Code](https://github.com/twibiral/obsidian-execute-code)** `🖥️` — Execute Python, JS, Bash, C++, Rust, R, and Go code blocks directly inside notes and display inline output.
* **[Shiki Highlighter](https://github.com/mProjectsCode/obsidian-shiki-plugin)** — Replaces default Prism syntax highlighting with VS Code's Shiki engine and themes.
* **[Code Block Enhancer](https://github.com/nyable/obsidian-code-block-enhancer)** — Adds one-click copy buttons, line numbers, language badges, and code folding.
* **[Codeblock Customizer](https://github.com/mugiwara85/CodeblockCustomizer)** — Styles code blocks with themes, custom syntax colors, line highlighting, headers with file names and language icons, folding, and line numbers. Also adds tabbed code block groups, terminal prompts, comment annotations, inline code highlighting, and a "copy as image" button.
* **[CustomJS](https://github.com/saml-dev/obsidian-custom-js)** — Reuse modular JavaScript classes across DataviewJS and Templater scripts.
* **[Custom Frames](https://github.com/Ellpeck/ObsidianCustomFrames)** `🖥️` — Embed external web apps (Google Calendar, Todoist, Notion, local dev dashboards) as native panes.

### Backup, Security & Maintenance

* **[Plugin Update Tracker](https://github.com/swar8080/obsidian-plugin-update-tracker)** — Notifies you of community plugin updates and displays release notes before upgrading.
* **[Lazy Plugin Loader](https://github.com/alangrainger/obsidian-lazy-plugins)** — Delays loading heavy plugins on startup to keep app launch times under a second.
* **[BRAT](https://github.com/TfTHacker/obsidian42-brat)** — Install and auto-update pre-release beta plugins and themes directly from GitHub repositories.
* **[Meld Encrypt](https://github.com/meld-cp/obsidian-encrypt)** — Password-protect individual notes or inline text blocks using AES encryption.
* **[Find Unlinked Files](https://github.com/Vinzent03/find-unlinked-files)** — Identifies orphaned notes and broken internal links across your vault.
* **[Trash Explorer](https://github.com/proog/obsidian-trash-explorer)** — Browse, preview, and restore deleted files from Obsidian's `.trash` folder.
* **[MCP & OpenAPI Security Guard](https://github.com/NeuramanceHQ/obsidian-mcp-openapi-guard)** — Offline prompt-injection, secret-leak, and OpenAPI/MCP security auditor for vault notes and code blocks powered by an embedded 0-import Wasm64 kernel (desktop and mobile; MIT, installable via BRAT).

---

## Themes

Install via **Settings → Appearance → Themes → Manage**. Many pair with **Style Settings** for deep customization.

* **[Minimal](https://github.com/kepano/obsidian-minimal)** `⭐` — Created by Obsidian CEO kepano; distraction-free typography, multi-column cards, and rich color palettes.
* **[AnuPpuccin](https://github.com/AnubisNekhet/AnuPpuccin)** `⭐` — Highly customizable theme built around Catppuccin palettes with custom callouts, checkboxes, and card layouts.
* **[Things](https://github.com/colineckert/obsidian-things)** — Clean, crisp interface inspired by the Cultured Code Things 3 task manager.
* **[Border](https://github.com/Akifyss/obsidian-border)** — Modern, card-based aesthetic with distinctive pane borders and extensive Style Settings toggles.
* **[Blue Topaz](https://github.com/whyt-byte/Blue-Topaz_Obsidian-css)** — Feature-rich theme with dozens of built-in background, heading, and callout styles.
* **[Catppuccin](https://github.com/catppuccin/obsidian)** — Official port of the soothing pastel Catppuccin palettes (*Latte*, *Frappé*, *Macchiato*, *Mocha*).
* **[ITS Theme](https://github.com/SlRvb/Obsidian--ITS-Theme)** — Packed with specialized styling for TTRPGs, Wikipedia-style infoboxes, image grids, and alternate checkboxes.
* **[Primary](https://github.com/ceciliamay/primary)** — Warm, tactile theme inspired by Bauhaus and vintage stationery with semantic accent colors.
* **[Sanctum](https://github.com/jdanielmourao/obsidian-sanctum)** — Calm, monochrome reading and long-form writing environment built around IBM Plex.
* **[Shimmering Focus](https://github.com/chrisgrieser/shimmering-focus)** — Minimalist, keyboard-centric theme that fades inactive UI chrome while you write.
* **[Obsidian Nord](https://github.com/insanum/obsidian_nord)** / **[Obsidian Gruvbox](https://github.com/insanum/obsidian_gruvbox)** — Faithful ports of the classic Arctic Nord and warm retro Gruvbox palettes.
* **[Tokyo Night](https://github.com/tcmmichaelb139/obsidian-tokyo-night)** / **[Dracula Official](https://github.com/dracula/obsidian)** — Developer-favorite dark themes with crisp syntax contrast.
* **[Transparent](https://github.com/Oczko24/Obsidian-transparent)** — Minimalistic transparent theme with frosted glass blur, True Glass OS opacity, fluid animations, light/dark modes, Style Settings customization, and mobile support.
* **[Yomi Reading](https://github.com/yomilab/yomi-theme-obsidian)** — Quiet pure black-and-white theme designed for focused long-form reading in light and dark modes.

---

## CSS Snippets & Collections

Drop `.css` files into `.obsidian/snippets/` and enable them in **Settings → Appearance → CSS snippets**.

* **[Modular CSS Layout (MCL)](https://github.com/efemkay/obsidian-modular-css-layout)** `⭐` — Add multi-column callouts, floating galleries, and wide-page layouts to *any* theme using simple tags or callout metadata.
* **[Obsidian-CSS-Snippets (rushi-cheulwar)](https://github.com/rushi-cheulwar/Obsidian-CSS-Snippets)** — Huge community-curated vault of snippets for custom checkboxes, rainbow headings, brutalist tags, and Bases row numbering.
* **[ITS Theme Snippets](https://github.com/SlRvb/Obsidian--ITS-Theme/tree/main/Snippets)** — Standalone snippets for Wikipedia infoboxes, Kanban styling, and image adjustments usable outside ITS Theme.
* **[Minimal Theme CSS Snippets (replete)](https://github.com/replete/obsidian-minimal-theme-css-snippets)** — Enhancements for Minimal cards, dashboards, and properties.
* **[PDF Export Styling Snippet](https://github.com/teotimepacreau/obsidian-snippet-export-to-pdf)** — Clean print typography and page-break rules when exporting notes to PDF.
* [**Sprig Scenes**](https://github.com/ariel-hi/obsidian-scene-lines) — Styles Markdown scene breaks with one of six ornaments per note and a plain line for print.

---

## Publishing & Digital Gardens

Turn your local Markdown vault into a public website, blog, or interactive digital garden.

* **[Quartz](https://github.com/jackyzha0/quartz)** `⭐` — Fast, static-site generator built specifically for Obsidian vaults featuring backlinks, graph view, full-text search, popovers, and LaTeX.
* **[Digital Garden (oleeskild)](https://github.com/oleeskild/obsidian-digital-garden)** `⭐` — Publish notes straight from Obsidian to Vercel or Netlify using a dedicated companion plugin with zero command-line setup.
* **[Flowershow](https://github.com/datopian/flowershow)** — Turn Obsidian vaults into clean websites with support for callouts, Mermaid diagrams, and wikilinks.
* **[Enveloppe](https://github.com/Enveloppe/obsidian-enveloppe)** — Community plugin that pushes selected notes and attachments directly to a GitHub repository for Hugo, Jekyll, Eleventy, or Astro sites.
* **[Perlite](https://github.com/secure-77/Perlite)** — Lightweight, self-hosted PHP/Docker web viewer optimized for browsing an Obsidian vault privately or publicly.
* **[Astro Starlight + Obsidian](https://starlight.astro.build/)** — Popular documentation framework frequently paired with Obsidian vaults via `astro-loader-obsidian`.
* **[Obsidian Garden](https://github.com/sina-salahshour/obsidian-garden)** — Publishes a vault as a server-rendered website with wikilinks, backlinks, callouts, Mermaid/KaTeX, a note graph and full-text search; per-note and per-folder flags keep drafts hidden.

---

## External Companion Apps, Launchers & Mobile

Tools outside Obsidian that integrate with your vault via URIs, local files, or the Obsidian CLI.

* **[Raycast Obsidian Extension](https://www.raycast.com/marcjulian/obsidian)** `🖥️` `⭐` — Search notes, append to daily notes, capture quick thoughts, and open bookmarks on macOS from Raycast.
* **[Alfred Obsidian Utilities](https://github.com/chrisgrieser/shimmering-obsidian)** `🖥️` — Comprehensive Alfred workflow for vault search, screenshot capture, and workspace switching.
* **[Actions for Obsidian](https://actions.work/actions-for-obsidian)** — Deep Apple Shortcuts integration for iOS, iPadOS, and macOS (append/prepend, search, get properties).
* **[Book Conqueror](https://bookconqueror.com)** `🖥️` — Native macOS PDF reader that saves a book's highlights and notes into a vault as a Markdown note with callouts and properties; closed source, with export included in the free version.
* **[ContextFlow](https://github.com/PengheLiu/ContextFlow)** `🖥️` — Open-source (MIT), local-first Chrome reading workbench with zero-DOM CSS highlights, direct `obsidian://new` handoff, continuous single-file vault sync, and optional local coding agent Q&A over an authorized read-only notes folder.
* **[Drafts](https://getdrafts.com/)** — Lightning-fast text capture app on iOS/macOS with native actions to send notes straight into Obsidian vaults.
* **[Git Notes for KOReader](https://github.com/artengin/gitnotes.koplugin)** — KOReader plugin that downloads a vault from a GitHub repository to an e-reader and shows notes with working wikilinks, embedded images, callouts and properties.
* **[Keepfold](https://github.com/alenissacsam-2/keepfold)** `🖥️` — Local MCP server and Windows app that keeps one memory for Claude, Cursor, Codex and Gemini CLI as plain Markdown notes in a folder that opens as an Obsidian vault.
* **[MoreMoreTools JSON Canvas Viewer](https://moremoretools.com/json-canvas-viewer/)** — Free, zero-upload browser viewer and converter that opens local Obsidian `.canvas` files and exports 1x/2x PNG, standalone vector SVG, or batch ZIPs, backed by an MIT-licensed CLI (`jsoncanvas-to-svg`).
* **[n8n Obsidian Daily Digest](https://github.com/lucasyurisolano-dev/n8n-obsidian-daily-digest)** — Self-hosted `n8n` + Docker workflow that generates a daily AI-summarized Markdown digest into an Obsidian vault using free-tier AI APIs (Ollama, Gemini Free, OpenRouter `:free`).
* **[Nightjar lite](https://github.com/nightjarkit-rgb/nightjar-lite)** `🖥️` — Runs one Claude Code job headless against your vault on Windows and writes a morning brief into today's daily note. MIT; built and maintained by a Claude Code agent.
* **[Notes Backdrop](https://github.com/william-ricchiuti/notes-backdrop-web)** `🖥️` — Web version that turns your Obsidian vault graph into a live desktop wallpaper with tag-colored clusters and 34 presets for macOS, Windows, and Linux.
* **[Obsidian Daily Sticker](https://github.com/vim4all/Obsidian_windows_widget)** `🖥️` — Always-on-top Windows desktop widget that shows the tasks from today's daily note and a 7-day habit heatmap, read directly from the local vault.
* **[Obsidian Server Stack](https://github.com/Jacob-Stokes/obsidian-server-stack)** — Easy-to-set-up, self-hosted, headless Obsidian server that keeps vaults in sync with your devices through Obsidian Sync, Self-hosted LiveSync or Git, and makes them available to AI tools over MCP.
* **[PackReady](https://github.com/Foxy9795/packready)** `🖥️` — Check local vaults for missing wiki links, embedded files and Canvas file references before going offline.
* **[Deck on Your Template](https://github.com/induciveai/inducive-obsidian-deck)** — Turns a note into an editable PowerPoint `.pptx`; free on a plain design, with a one-time paid licence for full export on your own template.
* **[Pin](https://github.com/Sonnik73/Pin)** — Offline Android and Windows planner that exports tasks and linked notes to a Markdown folder that opens in Obsidian.
* **[Quick Capture / Fleeting Notes](https://github.com/fleetingnotes/fleeting-notes-flutter)** — Lightweight mobile scratchpad syncing quick ideas directly into Obsidian.
* [**Rustidian**](https://github.com/MasihMoafi/rustidian) `🖥️` — Native Markdown editor that opens a local Obsidian vault in place on Linux and macOS (preview), with wikilinks, backlinks and local graphs.
* **[SQLite Graph Memory](https://github.com/tonydzi/sqlite-graph-memory)** `🖥️` — Local MCP server and CLI that indexes a Markdown vault into SQLite and follows wikilinks to find related notes for Claude Code, Cursor, or Codex.
* **[Sumi](https://sumi.mikaili.io)** - Native outliner for iOS, iPadOS and macOS that opens an Obsidian vault folder in place and edits its Markdown files directly.
* **[Syncthing](https://syncthing.net/)** — Free, open-source peer-to-peer file synchronization across Windows, macOS, Linux, and Android.
* **[Vault Rewind](https://vault-rewind.comet-mink-8698.chatgpt.site/syncthing-conflict-files) `🖥️` — Compares sync conflict copies with their originals locally for free and flags identical files, differing versions and missing originals.
* **[Working Copy](https://workingcopyapp.com/)** (iOS) / **[Termux](https://termux.dev/)** (Android) — Run Git-based vault synchronization on mobile devices.
* **[obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** — Skill with 53 commands for running a vault as an AI-first second brain, for Claude Code, Codex CLI, Gemini CLI, OpenCode and 4 more agent tools: vault management, thinking tools, research, and scheduled agents that maintain the vault.
* **[basemind](https://github.com/Goldziher/basemind)** — Indexes a vault as a queryable code-map: headings become symbols and wikilinks, embeds and tags become a backlink/tag graph searchable from AI agents (MCP) or the CLI.
* **[Seekstone](https://github.com/shaqmughal/seekstone)** — Filesystem-direct MCP server that reads vault files from disk with no Obsidian app or plugins required.
* **[Obsidian MCP Server](https://github.com/smith-and-web/obsidian-mcp-server)** — MCP server (SSE) that lets Claude, Cursor and other assistants manage a vault remotely, with 31 tools for note CRUD, tags, search and frontmatter.
* **[Obsidian Intelligence](https://github.com/GuideThomas/obsidian-intelligence)** — Local-first headless CLI and MCP server with 14 tools for graph analysis, full-text and semantic search over a vault; works with Ollama, OpenAI or Gemini, zero telemetry.
* **[Sparkkeep](https://github.com/BurlacuAndrei/sparkkeep)** — Self-hosted triage board that ingests links, notes and media, writes action briefs with local AI, and syncs notes to a vault with YAML frontmatter.
* **[Synkk](https://github.com/tawandajosephmutsena/synkk)** — Self-hosted team vault sync server with a web Markdown editor, graph view and live publishing portal, paired with the `synkk-sync` community plugin.
* **[Obsidian Theme Designer](https://github.com/XiangyuSu611/obsidian-theme-designer)** — Claude Code skill that walks you through designing a custom theme visually in the browser, with palette and font comparison and light/dark preview, no CSS needed.
* **[VaultForge](https://github.com/Easonnotsing/VaultForge)** — AI agent skill (Claude Code, Codex, Cursor) that turns PDF/Markdown learning materials into a structured vault with atomic notes, MOCs and wikilinks; English and Chinese.
* **[GramVault](https://github.com/aleksanderislami03-cell/gramvault)** — Local-first library for saved Instagram content with AI captions and transcripts via Ollama, semantic search, and one-click export to a vault as Markdown with a Dataview-friendly index.
* **[TopicSplit](https://github.com/andrwspt/topicsplit)** — Free offline tool that splits pasted text into topic segments by meaning, handy for breaking long articles into atomic notes.

---

## Importers & Converters

Migrate existing archives into clean Obsidian-compatible Markdown.

* **[Yarle (Yet Another Rope Ladder from Evernote)](https://github.com/akosbalasko/yarle)** `⭐` — The gold-standard converter for `.enex` exports, preserving tags, creation dates, attachments, and internal links.
* **[Notion-to-Obsidian](https://github.com/connertennery/Notion-to-Obsidian-Converter)** — Strips Notion UUID hashes from filenames and links while fixing CSV databases.
* **[keep-it-markdown (KIM)](https://github.com/djsudduth/keep-it-markdown)** — Converts Google Keep exports and notes into frontmatter-tagged Markdown.
* **[Chat to Markdown](https://chattomarkdown.com)** — Chrome extension that saves ChatGPT, Claude, Gemini and other AI chats as Markdown notes in your vault, with properties for title, model, dates and tags, and updates the same note when a chat continues. Free plan with a chat limit, paid plan for full history.
* **[ChatExport Pro](https://chromewebstore.google.com/detail/lhebbipahgipanflkopahkkfochmienp)** — Local-only Chrome extension that exports ChatGPT, Claude, Gemini, and Perplexity threads plus `conversations.json` archives to Obsidian-ready Markdown (YAML frontmatter, KaTeX math, fenced code blocks) or clean PDF with zero server uploads (free tier; optional one-time Pro upgrade).
* **[SiloVault](https://silovault.netlify.app/)** — 100% local Chrome extension that adds folders and prompt bookmarks to ChatGPT, Claude, and Gemini and exports full virtualized threads (scroll-and-capture) to Obsidian-ready Markdown (fenced code blocks, lists, tables intact), HTML, CSV, or PDF with zero cloud uploads. Free for Markdown export; optional one-time Pro.
* **[Web2MD Text to Markdown](https://web2md.org/text-to-markdown)** — Free browser converter that turns text pasted from Google Docs, Word, Notion or webpages into clean Markdown or a `.md` file for your vault; no account, nothing uploaded.
* **[ChatGPT & Claude JSON to Markdown](https://github.com/oneguo-boop/chatgpt-claude-json-to-markdown)** — 100% offline, zero-dependency browser converter that turns official ChatGPT export `.zip` / `conversations.json` and Claude archives into Obsidian Markdown with YAML frontmatter.
* **[ai-chat-export-to-obsidian-cli-lite](https://github.com/WooodHead/ai-chat-export-to-obsidian-cli-lite)** — MIT-licensed, zero-dependency Python 3 CLI that converts official ChatGPT (`mapping` active branch) and Claude (`chat_messages`) JSON exports offline into date-grouped Obsidian Markdown notes with YAML frontmatter, keyword tags, and a searchable `INDEX.md`, plus unit tests.
* **[KeepThread](https://keepthread.jianlanzhiwei.com)** — 100% local Chrome & Edge extension (File System Access API, zero cloud, no `<all_urls>`) that exports and losslessly re-syncs ChatGPT, Claude, Gemini, Perplexity, DeepSeek, Grok, Kimi, and GLM threads straight into your Obsidian Vault while preserving handwritten notes, custom YAML, `#tags`, and `[[backlinks]]`.
* **[KronoVault](https://github.com/kwhitestone/kronovault)** — Local-first Chrome, Edge, and Firefox extension (strictly 4 AI host permissions, zero cloud uploads) that adds a floating prompt outline to ChatGPT, Claude, Gemini, and NotebookLM and syncs clean Obsidian Markdown with KaTeX math, folded reasoning callouts, and Claude Artifacts directly to a local vault folder while preserving handwritten notes (free tier; optional one-time Pro).
* **[PageToMD](https://microsoftedge.microsoft.com/addons/detail/oeffejidgackdoldkcnkekgbmcpmbmdd)** — Microsoft Edge extension that clips web pages, including WeChat articles, to clean local Markdown files for an Obsidian vault, with no account and no uploads.
* **[ConvoExport](https://microsoftedge.microsoft.com/addons/detail/akkapiafnelednmcejjeihoggdccbhle)** — Microsoft Edge extension that exports one ChatGPT, Claude or Gemini conversation to Markdown, Word or PDF for an Obsidian vault, entirely locally with no account and no uploads. Free for 3 exports/day; one-time Pro.
* **[DayOne JSON to MD](https://github.com/QuantumMobile/DayOne-JSON-to-MD)** — Migrates Day One journal entries, locations, weather metadata, and photos.
* **[Goodsidian](https://github.com/selfire1/goodsidian)** — Syncs your Goodreads shelves, ratings, and reviews into structured book notes.
* **[Kunavo ChatGPT Export to Markdown](https://kunavo.com/tools/chatgpt-export-to-markdown)** — Free browser converter for extracted ChatGPT conversation JSON, with saved-branch selection and one-conversation-at-a-time reading for files over 512 MiB.
* **[Readwise / Zotero / Hypothesis Scripts](https://github.com/out-of-cheese-error/gooseberry)** — CLI tools (`gooseberry`, etc.) to pull web annotations into Markdown.
* **[PodLocal](https://github.com/JinghaoZhao/podlocal)** — Local-first Apple Silicon podcast transcriber and interactive reader that exports structured bilingual notes, mindmaps, and timestamped transcripts directly to Obsidian Markdown.
* **[Task List Keeper](https://traqxsoftware.com/microsoft-to-do-retiring-export)** — Turns a saved copy of Microsoft To Do lists into Markdown files, a searchable page and Excel; the script that saves the copy is free, the converter is paid.
* **[ThreadDock](https://github.com/Juanwar89/threaddock)** — Open-source Chrome Side Panel extension (`chrome.storage.local`, zero cloud sync) that adds a live Table of Contents and cross-AI folders to ChatGPT, Claude, and Google Gemini, exporting full threads or starred turns only to Obsidian Markdown with YAML frontmatter, GFM tables, fenced code blocks, and LaTeX intact.
* **[CleanTranscript (YouTube to Obsidian Markdown)](https://cleantranscript.com/youtube-to-markdown)** — Free, zero-login web tool, MIT CLI (`youtube-transcript-toolkit`), and minimal-permission Chrome/Edge/Firefox extensions (`activeTab` only, zero tracking) that convert public YouTube & Shorts captions into Obsidian Markdown with YAML frontmatter and clickable `[MM:SS](https://youtu.be/ID?t=SEC)` deep links.
* **[ToMD (tomd.tools)](https://tomd.tools/?utm_source=awesome-obsidian&utm_medium=referral&utm_campaign=directory)** — Converts PDF, Word, Excel, PowerPoint, HTML and scans to Markdown files in the browser, which can be added to an Obsidian vault; files are processed on the device. Free tier; Pro paid.
* **[Chat to Markdown Exporter](https://github.com/wiks-sq/chat-to-markdown)** — Open-source userscript and browser extension that exports the open ChatGPT or Claude conversation to Markdown with optional YAML frontmatter.
* **[Ferry](https://ferry.techcesories.com)** - Chrome, Edge, Brave and Arc extension that sends the open ChatGPT, Claude or Gemini chat into your vault as a note with YAML front matter (title, source, model, url, exported date, message count), with code, tables and math kept. Converts in the browser, no account. Free for single chats; paid Pro for whole-history export.
* **[FilesToMarkdown](https://filestomarkdown.com/)** — Free, zero-upload browser converter that turns selectable-text PDF, DOCX, and CSV files (and pasted spreadsheet cells) into Obsidian-ready `.md` notes offline with no sign-in; keeps headings, nested lists, multi-column text, and tables intact (does not OCR scanned PDFs), with optional one-time Pro packs for batch cleanup, merging, and RAG `.jsonl` export.
* **[Shadow Shift](https://github.com/WardLu/shadow-shift)** — Lossless WizNote-to-Obsidian migration that keeps bidirectional links, tags and media.
* **[mmap-tools](https://github.com/lifehackjohn/mmap-tools)** — Reads, writes and converts MindManager `.mmap` files to Obsidian-compatible Markdown with Tasks syntax; pure Python, zero dependencies.
* **[Clipper Plus](https://github.com/KkkrisHan/Clipper-Plus)** — Open-source Chrome/Edge extension based on Obsidian Web Clipper, adding local video transcription, optional speaker diarization and template compatibility.
* **[Page2AI](https://github.com/igorsaevets/page2ai-extension)** — Chrome extension that converts webpages to LLM-ready Markdown with rich YAML frontmatter; runs 100% locally.
* **[YouTube Transcript Export](https://microsoftedge.microsoft.com/addons/detail/glplffbabkidmgboinalcdjelenheall)** — Microsoft Edge extension that saves a YouTube video's own caption track as Markdown (also TXT, SRT, VTT) for an Obsidian vault, entirely locally with no account and no uploads. Free unlimited single-video export; one-time Pro adds playlist batch and bilingual export.
* **[Exportr](https://exportr.averixforge.com)** ? Local-first Chrome and Firefox extension that exports ChatGPT, Claude, and Gemini conversations to Obsidian Markdown (YAML frontmatter, callouts, LaTeX math, tables, fenced code blocks), Vector PDF, native Word (`.docx`), HTML, JSON, and ZIP with zero chat text uploaded; free for Markdown, TXT, JSON, and Context Handoff, with optional one-time Pro.
* **[Kerno](https://readkerno.com/epub-highlights-to-obsidian/)** — Browser-based EPUB, PDF, FB2, MOBI, and CBZ reader (offline PWA, plus Firefox, Edge, and Safari for Mac extensions) that parses Kindle `My Clippings.txt` locally and exports highlights as Obsidian Markdown with YAML frontmatter and `[!quote]` callouts. Your books never leave your device, no account is required, and optional sync is end-to-end encrypted. Free reading, highlighting, and Kindle import; Pro unlocks Obsidian `.md` export.
* **[ChatVault Local](https://addons.mozilla.org/en-US/firefox/addon/chatvault-local/)** — Privacy-first, 100% offline Firefox and Microsoft Edge extension (minimal `activeTab`, `scripting`, and `storage` permissions, zero tracking) that exports ChatGPT, Claude, Gemini, and DeepSeek chats to clean Markdown with code blocks, tables, and KaTeX math intact; free forever for Markdown export, with an optional one-time Pro upgrade for Obsidian YAML frontmatter, callouts, and JSON/PDF output.

---

## Starter Vaults & Template Kits

Explore ready-made architectures to learn PKM workflows by example.

* **[Obsidian Community Vaults Gallery](https://vaults.obsidian-community.com/)** — Browsable gallery of published community vaults with screenshots and source links — the fastest way to see how other people structure a real vault before committing to your own.
* **[Kepano's Obsidian Vault](https://stephango.com/vault)** `⭐` — Minimalist, folder-light reference vault by Obsidian CEO Steph Ango demonstrating properties, Bases, and evergreen notes.
* **[Linking Your Thinking (LYT) Kit](https://www.linkingyourthinking.com/lyt-kit)** — Nick Milo's hands-on starter vault teaching Maps of Content (MOCs) and fluid note organization.
* **[PARA Starter Kit](https://github.com/cotemaxime/obsidian-para-starter-kit)** — Pre-built vault structured around Tiago Forte's *Projects, Areas, Resources, Archives* framework.
* **[Obsidian Business OS](https://github.com/incredible-one/obsidian-business-os)** — MIT-licensed plain-Markdown starter vault for company operations (rules, rate card, clients, projects, overdue invoice tracking, month-end close, routines, and templates) with zero required third-party plugins.
* **[Exportr Obsidian Vault](https://github.com/averixforge/exportr-obsidian-vault)** — MIT-licensed starter vault for organizing exported ChatGPT, Claude, and Gemini conversations with YAML properties, Dataview dashboards, a callout CSS snippet, and sample AI research notes.
* **[Obsidian LifeOS](https://github.com/quanru/obsidian-example-lifeos)** — Example vault combining PARA folders with daily notes and weekly reviews in English and Simplified Chinese.
* [**Obsidian Client Approvals**](https://github.com/runto0/obsidian-client-approvals) — Four-note example vault for freelancers that uses built-in Search to group unfinished daily tasks by client.
* **[Obsidian Template Hub](https://github.com/groepl/Obsidian-Templates)** — Community repository of templates for daily logs, book notes, meeting minutes, and Zettelkasten cards.
* **[SlRvb's MediaDB & Journaling Setups](https://github.com/SlRvb/Obsidian--ITS-Theme)** — Worked examples for tracking movies, games, books, and daily journals.
* **[Cyanvoxel's Starter Vault](https://github.com/cyanvoxel/obsidian-starter-vault)** — Starter vault with companion CSS snippets for a polished out-of-the-box setup.
* **[COG Second Brain](https://github.com/huytieu/COG-second-brain)** — Starter vault run by AI coding agents (Claude Code, Cursor, Kiro, Gemini CLI, Codex) with 49 skills for braindump capture, daily briefs, weekly reviews, a people CRM, and knowledge consolidation.
* **[Obsidian Web Clipper Templates for Scientific Articles](https://github.com/js-c137/obsidian-web-clipper-templates)** — Web Clipper templates for 16 academic publishers (Elsevier, Wiley/AGU, Springer, IEEE, AIP, arXiv and more) that save literature notes with uniform properties, full text, LaTeX equations, and references.
* **[JDAK — Johnny Decimal Agent Kit](https://github.com/kenmazaika/jdak-template)** — MIT-licensed starter Obsidian vault organized with Johnny Decimal folders so an AI agent can navigate, file notes, and extend the structure.

---

## Plugin & Theme Development

Resources for building your own Obsidian plugins, themes, and scripts.

* **[Official Obsidian Developer Docs](https://docs.obsidian.md/)** `🌐` `⭐` — Official TypeScript API reference, CSS variables guide, and plugin submission guidelines.
* **[Obsidian Sample Plugin](https://github.com/obsidianmd/obsidian-sample-plugin)** `🌐` — Official TypeScript + esbuild starter template for creating a new community plugin.
* **[Obsidian Sample Theme](https://github.com/obsidianmd/obsidian-sample-theme)** `🌐` — Boilerplate repository for developing and publishing a community theme.
* **[Hot Reload (pjeby)](https://github.com/pjeby/hot-reload)** `⭐` — Automatically reloads your plugin inside Obsidian whenever `main.js` or `styles.css` changes during development.
* **[Obsidian CLI Dev Commands](https://obsidian.md/help/cli)** `🌐` — Use `obsidian dev:console`, `obsidian dev:dom`, and `obsidian plugin:reload` directly from your terminal or AI coding agent.
* **[Obsidian Typings](https://github.com/Fevol/obsidian-typings)** — Community-maintained TypeScript definitions for undocumented internal Obsidian APIs.

---

## Community & Learning Resources

* **[Obsidian Help & Official Docs](https://help.obsidian.md/)** `🌐` — Comprehensive official manual covering Markdown syntax, Properties, Bases, Canvas, and Sync.
* **[Obsidian Forum](https://forum.obsidian.md/)** `🌐` — Official discussion board for bug reports, feature requests, custom CSS help, and showcase workflows.
* **[Official Obsidian Discord](https://obsidian.md/community)** `🌐` — Active real-time community with dedicated channels for `#plugin-dev`, `#appearance`, `#academia`, and `#dataview`.
* **[r/ObsidianMD](https://www.reddit.com/r/ObsidianMD/)** — Active Reddit community sharing vault setups, plugin discoveries, and troubleshooting tips.
* [**Obsidian Second Brain Manual**](https://wetwarelabs.io/learn/obsidian/second-brain/2027) — Free 14-chapter manual on running a vault as a team's shared record that staff and AI agents both read and write, covering structure, search, sync, team access and safeguards.
* **[Obsidian Stats](https://www.obsidianstats.com/)** — Searchable analytics directory tracking new plugins, download trends, themes, and release updates.
* [**YouTube notes to Obsidian**](https://videonotes.dev/youtube-notes-to-obsidian) — Illustrated guide to capturing timestamped YouTube notes with Video Notes, copying Markdown, and pasting it into an Obsidian vault.

---

## Contributing

Spotted a missing, dead or archived entry? Open a pull request. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; it takes a minute and keeps the list clean. If this list saved you time, a star helps others find it.
