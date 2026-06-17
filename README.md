# 🧠 Second Brain Starter Kit

A ready-to-use **PARA + GTD** system for [Obsidian](https://obsidian.md), with a lightweight **memory overlay** that makes it easy to put work down and pick it back up. Copy the `vault/` folder, install three plugins, and you're running in ~15 minutes.

> **What it is, in one breath:** PARA decides *where things live* (by how actionable they are), GTD decides *what you do next* (one inbox, a next action per project, a weekly review), and the memory layer keeps a running "where I left off" so nothing falls through the cracks.

---

## What you get

```
Dashboard.md          ← your home screen (live queries)
00 Inbox/             ← capture everything here, sort later
01 Projects/          ← things with a finish line (have a next action)
02 Areas/             ← ongoing responsibilities (no finish line)
03 Resources/         ← reference knowledge
04 Archive/           ← finished / dormant stuff
05 Daily/             ← daily notes (auto-created)
06 Reviews/           ← weekly reviews (auto-created)
07 Memory/            ← the overlay: Memory Map, Working Memory, Episodic Log, Procedural/
_templates/           ← Project, Area, Daily Note, Weekly Review, Session Log Entry
```

The numbers just force a sensible sort order in the sidebar.

> The repo also ships a **`research/`** folder — the comparative framework analysis (PARA, Zettelkasten, GTD, LYT, Johnny.Decimal) and an Anytype automation reference that informed why this kit is built the way it is. Optional reading; not part of the vault.

### The three frameworks, plainly
- **PARA** (Tiago Forte) — every note is a **P**roject, **A**rea, **R**esource, or **A**rchive. Sort by *actionability*, not topic.
- **GTD** (David Allen) — one **Inbox**, every project has a **next action**, and a **Weekly Review** keeps it honest.
- **Memory overlay** — five "facets" (Working / Episodic / Semantic / Procedural / Organizational) so you always know what's hot and what happened. See `07 Memory/Memory Map.md`.

---

## Setup (≈15 min)

### 1. Install Obsidian
Download from [obsidian.md](https://obsidian.md) (free, local-first, your notes are plain Markdown files on disk).

### 2. Create the vault
Copy the **`vault/`** folder somewhere you like (e.g. `~/SecondBrain`), then in Obsidian: **Open another vault → Open folder as vault →** pick that folder.

### 3. Install the three community plugins
Settings → **Community plugins** → *Turn on community plugins* → **Browse**, then install **and enable** each:

| Plugin | What it does here |
|---|---|
| **Dataview** | Powers the live tables on the Dashboard, Areas, and Weekly Review |
| **Templater** | Auto-fills templates (dates, titles) and auto-scaffolds new Project/Area notes |
| **Periodic Notes** | Creates Daily notes and Weekly Reviews from templates |

> Until these are enabled, the ` ```dataview ` blocks show as code and `<% … %>` shows as literal text. That's expected — enable the plugins and they come alive.

### 4. Configure the plugins
Set these in **Settings** (or, for the fast path, paste the JSON in the *Appendix* into the matching files under `.obsidian/`):

**Templates (core, optional)** → Template folder location: `_templates`

**Templater** — *this is the single renderer for every `<% %>` template.*
- Template folder location: `_templates`
- *Trigger Templater on new file creation:* **ON**
- **Folder Templates:** ON → add all four:
  - `01 Projects` → `_templates/Project.md`
  - `02 Areas` → `_templates/Area.md`
  - `05 Daily` → `_templates/Daily Note.md`
  - `06 Reviews` → `_templates/Weekly Review.md`
  *(now a new note in any of these folders auto-renders its template)*

**Periodic Notes** — creates the dated files; **leave the Template field BLANK** so Templater (above) renders them.
- **Daily Notes:** ON → Format `YYYY-MM-DD`, Folder `05 Daily`, Template *(blank)*
- **Weekly Notes:** ON → Format `gggg-[W]ww`, Folder `06 Reviews`, Template *(blank)*

> [!warning] The #1 setup gotcha
> If you set a template in **Periodic Notes** *and* Templater, Periodic Notes pastes the raw `<% %>` text and Templater never executes it — your daily note shows literal `<% tp.date... %>`. Fix: let **Templater own rendering** via the four folder-templates above, and leave Periodic Notes' template field blank.

**Files & Links (core)**
- Default location for new notes: **In the folder specified below** → `00 Inbox`
  *(so quick-capture always lands in the inbox)*

### 5. Open the Dashboard
Open `Dashboard.md`. If the tables render, you're done. Pin it (or set it as the start page).

### 6. Make it yours
- Delete `Example Project`, `Example Area`, and the `About …` / `_keep` placeholders.
- Add your real **Areas** first (Health, Finances, Career…), then **Projects** under them.
- Set a weekly recurring calendar block for the **Weekly Review**.

---

## How to use it (the daily/weekly loop)

**All day — capture.** Anything that shows up (idea, task, link) → a new note (it lands in `00 Inbox`). Don't organize now.

**Each day — a daily note.** Run *Periodic Notes: Open today's daily note*. Set today's focus; capture as you go.

**Each project — a next action.** Every project always has one concrete next step in its `next-action`. If it doesn't, it's stalled.

**Each week — the Weekly Review.** Open this week's review (Periodic Notes). Process the inbox to zero, confirm every project has a next action, reflect, look ahead. This is the keystone habit — protect the slot.

**Whenever you stop — save state.** Update `07 Memory/Working Memory.md` ("where I left off") and append to `07 Memory/Episodic Log.md` (what happened). Next time, read Working Memory and resume. See `07 Memory/Procedural/`.

---

## Folder reference

| Folder | Put here | Leaves when |
|---|---|---|
| `00 Inbox` | Anything, instantly | Processed in the Weekly Review |
| `01 Projects` | Outcomes with a finish line | Done → `04 Archive` |
| `02 Areas` | Ongoing responsibilities | Rarely — they're permanent |
| `03 Resources` | Reference material | When no longer useful |
| `04 Archive` | Finished / dormant | Stays (history) |
| `07 Memory` | Your "what's hot / what happened" overlay | Working Memory is overwritten freely |

---

## Optional power-ups
- **Faster capture:** a launcher like [Raycast](https://raycast.com) (free) with its Obsidian extension can create a note straight into `00 Inbox` from anywhere.
- **Graph view:** turn it on to see how projects/areas/resources interlink as you add `[[links]]`.
- **AI assistant:** the `07 Memory` overlay is designed to also work with an AI coding assistant — point it at the vault, have it read **Working Memory** to resume and append to **Episodic Log** to remember. Fully optional; the system works 100% manually.

---

## Philosophy (why it's built this way)
1. **Capture fast, organize later** — friction kills the habit.
2. **One next action per project** — momentum beats planning.
3. **The Weekly Review is the keystone** — everything else degrades without it.
4. **Start with PARA + GTD; earn the rest** — don't build the perfect system, *use* a simple one.
5. **Archive, never delete** — keep history; keep active views clean.

---

## Appendix — fast-path plugin config (paste into `.obsidian/`)
Advanced users can skip the UI and drop these in (create files if missing). Then open Obsidian's `/hooks`-style reload — usually just toggling the plugin or restarting.

`.obsidian/community-plugins.json`
```json
["dataview", "templater-obsidian", "periodic-notes"]
```

`.obsidian/app.json`
```json
{ "newFileLocation": "folder", "newFileFolderPath": "00 Inbox", "attachmentFolderPath": "_attachments" }
```

`.obsidian/plugins/templater-obsidian/data.json` (key parts)
```json
{
  "templates_folder": "_templates",
  "trigger_on_file_creation": true,
  "enable_folder_templates": true,
  "folder_templates": [
    { "folder": "01 Projects", "template": "_templates/Project.md" },
    { "folder": "02 Areas", "template": "_templates/Area.md" },
    { "folder": "05 Daily", "template": "_templates/Daily Note.md" },
    { "folder": "06 Reviews", "template": "_templates/Weekly Review.md" }
  ]
}
```

`.obsidian/plugins/periodic-notes/data.json` — **template fields left blank on purpose** (Templater renders; see the gotcha above)
```json
{
  "daily":  { "format": "YYYY-MM-DD", "folder": "05 Daily",   "template": "", "enabled": true },
  "weekly": { "format": "gggg-[W]ww", "folder": "06 Reviews", "template": "", "enabled": true }
}
```

---

*Built from a working PARA + GTD + memory system. Share freely — copy `vault/`, follow the guide, make it yours.*
