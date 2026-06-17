# PKM Framework Evaluation

**Status:** Complete  
**Scope:** Comparative analysis of principal personal knowledge management frameworks to inform a goals-driven second-brain architecture

---

## Frameworks Evaluated

1. PARA (Building a Second Brain — Tiago Forte)
2. Zettelkasten (Niklas Luhmann / Sönke Ahrens)
3. GTD — Getting Things Done (David Allen)
4. LYT — Linking Your Thinking (Nick Milo)
5. Johnny.Decimal (Johnny Noble)

---

## Framework Summaries

### PARA

**Philosophy:** Organize all digital information by *actionability*. Everything belongs in one of four buckets:
- **Projects** — active goals with a deadline
- **Areas** — ongoing responsibilities with no end date
- **Resources** — reference material that may be useful someday
- **Archives** — inactive items from the above three

The companion workflow (CODE: Capture, Organize, Distill, Express) describes how knowledge flows toward deliverables. PARA is output-oriented: notes exist to serve projects, not to be a library.

**Strengths:**
- Immediate clarity — 30-minute setup, delivers value in week one
- Directly maps to goals: Projects = goals with deadlines
- Universal scope — works for files, notes, emails, links, all in one hierarchy
- Low cognitive overhead per note (one question: which project does this serve?)

**Weaknesses:**
- Single-location problem — a note about "sleep optimization" could be a Project, an Area, or a Resource; PARA practitioners constantly agonize over placement
- Resource graveyard — notes not tied to an active project accumulate and are never revisited
- Restlessness — materials must migrate as projects complete and start; slow-burn intellectual work spanning years is disruptive
- Progressive Summarization (Forte's highlighting technique) doesn't scale to large note volumes

**Ideal for:** Project-driven generalists — consultants, product managers, students, anyone executing parallel projects on a timeline.

**Failure mode:** The Projects list bloats and stops meaning anything when the weekly review is skipped.

---

### Zettelkasten

**Philosophy:** A *thinking partner*, not a filing cabinet. Knowledge lives in connections, not hierarchies. Each note is an atomic, self-contained idea — one concept, written as a standalone claim — linked to related notes. Structure emerges bottom-up from the link network over time.

Three note types:
- **Fleeting notes** — quick captures, temporary, processed and discarded
- **Literature notes** — what you took from a source, in your own words
- **Permanent notes** — atomic, evergreen claims, fully integrated into the network

The system is anti-hierarchical by design: no folders, no taxonomy. You find notes by following links or searching, not navigating folders.

**Strengths:**
- Knowledge compounds: notes written years ago surface unexpectedly and enrich current work
- Idea generation: serendipitous cross-domain connections emerge from a dense network
- Permanent: a well-written note from 2022 is as relevant in 2030; it never needs to move
- Natural pipeline for long-form writing: thinking is done at note-creation time, drafts emerge from assembled notes

**Weaknesses:**
- Slow: the three-stage pipeline (fleeting → literature → permanent) requires real intellectual work per note
- No execution layer: Zettelkasten is pure knowledge; tasks, deadlines, and projects require a separate system
- Collector's trap: beginners copy-paste highlights instead of writing original claims; the system degrades into a searchable dump
- Orphan notes: without diligent linking, notes sit invisible and the network never becomes useful
- No early return: value compounds over months to years; most abandonments happen in weeks 1–4

**Ideal for:** Writers, researchers, academics — people who read and write prolifically across a long time horizon and are willing to invest before seeing returns.

**Failure mode:** A neglected Zettelkasten where notes were never properly linked becomes an unsearchable pile.

---

### GTD — Getting Things Done

**Philosophy:** Your brain is a terrible place to store open loops. Radical capture + weekly review = stress-free productivity. The five steps: Capture → Clarify (is it actionable? what's the next action?) → Organize → Reflect (Weekly Review) → Engage.

GTD's core insight: separate the decision about what to do from the act of doing it. This is why it works — the Weekly Review closes open loops and keeps the system trustworthy.

**Strengths:**
- Best execution framework of any PKM system
- "Next action" thinking eliminates vague tasks ("work on project" → "draft intro paragraph")
- Weekly Review is highly effective when actually done
- Psychological relief from clearing the mental RAM

**Weaknesses:**
- Context lists are obsolete: GTD was designed for 2001 ("@phone", "@desk") — modern workers do everything from a laptop
- No framework for deep vs. shallow work (Cal Newport's critique): optimizing GTD throughput means executing the wrong things perfectly
- Poor fit for knowledge development — GTD was never designed to grow ideas over time
- High maintenance if done rigorously; most practitioners run a simplified version

**Ideal for:** Anyone overwhelmed by commitments or running many parallel projects. Best as the *execution layer* that sits on top of a knowledge system — not a knowledge system itself.

**Failure mode:** Skipping the Weekly Review. The system degrades in two weeks without it.

---

### LYT — Linking Your Thinking

**Philosophy:** Fluid, non-hierarchical knowledge organization centered on **Maps of Content (MOCs)** — notes that contain links to other notes, organized by your own logic. A MOC is not a folder; it is a navigational note you write when a cluster of linked notes becomes too large to hold in your head.

Key insight: links keep notes from being trapped in folders; MOCs keep you from getting lost in links.

Note types: evergreen notes (permanent ideas), MOCs (navigational hubs), fleeting/journal notes (temporary).

In 2025, Milo introduced **ACE** (Atlas / Calendar / Efforts) as an organizational wrapper — Atlas for long-term knowledge, Calendar for time-bound notes, Efforts for active projects.

**Strengths:**
- Best of both worlds: the emergence of Zettelkasten plus the navigability of a folder hierarchy
- MOCs are AI-navigable: explicit topic indexes that an LLM can use as entry points
- Low friction: you build MOCs organically when you feel "mental squeeze," not on a schedule
- Compatible with Zettelkasten atomic notes — LYT can be thought of as ZK with better navigation

**Weaknesses:**
- MOC bloat: if you make MOCs for everything, you recreate the folder structure you escaped
- Obsidian-centric: the full LYT ecosystem (templates, community, workshops) is built around Obsidian
- Weak execution layer: Efforts is less battle-tested than GTD or PARA for project management
- Slow to show value like Zettelkasten; rewards long-term practitioners

**Ideal for:** Generalist thinkers, writers, and knowledge explorers who find Zettelkasten too rigid but PARA too action-obsessed.

---

### Johnny.Decimal

**Philosophy:** A strict numerical filing hierarchy for all digital files. Everything has a permanent address: Area (10–19, 20–29...), Category (11, 12, 13...), ID (11.01, 11.02...). The same numbering applies everywhere — files, notes, email folders, bookmarks.

**Strengths:**
- Fixed addresses: a document never moves; you can memorize the address space
- Cross-tool consistency: the same number means the same thing in Finder, Obsidian, and email
- Zero ambiguity about where something lives (given you've designed the taxonomy correctly)

**Weaknesses:**
- Upfront taxonomy required: you must design Area/Category before you start; redesigning requires renaming everything
- 100-item ceiling per category is a real constraint for prolific creators
- Cross-category ideas have no home
- Not a knowledge development system — it is a filing system that can sit *underneath* a PKM

**Ideal for:** Structured thinkers who primarily need to locate files reliably. Best as a navigation layer beneath PARA or Obsidian, not a standalone PKM.

---

## Head-to-Head: PARA vs. Zettelkasten

The most important framing from this research:

> **PARA speaks the language of action. Zettelkasten speaks the language of knowledge.**

These are not competing systems for the same job. They operate at different layers of the knowledge stack.

| Dimension | PARA | Zettelkasten |
|---|---|---|
| Primary purpose | Organize information for project delivery | Develop knowledge and generate insights |
| Unit of value | The completed project | The permanent, linked note |
| Structure | Hierarchy imposed top-down | Network emerging bottom-up |
| Time horizon | Current projects (weeks–months) | Lifetime of ideas (months–decades) |
| Review rhythm | Scheduled weekly review | Organic — notes resurface when writing |
| Entry barrier | Low | Medium setup, high sustained discipline |
| Failure mode | Resource graveyard, restless migrations | Orphan notes, abandoned for no early return |
| Ideal for | Generalist project-driven worker | Researcher, writer, academic |

**Where PARA wins:** Immediate actionability; maps directly to goals with deadlines; handles files and notes together; works for teams.

**Where Zettelkasten wins:** Knowledge compounds over years; cross-domain idea generation; permanent and never needs migration; natural pipeline from note to long-form writing.

**The honest conclusion:** Most practitioners who use both end up combining them — PARA as the outer organizing shell, Zettelkasten for the inner knowledge-development layer. They are complementary, not alternatives.

---

## Recommended Layering

The mature practitioner consensus for 2025 is a stack:

```
EXECUTION LAYER      GTD — next actions, weekly review
        ↕
ORGANIZATION LAYER   PARA — Projects / Areas / Resources / Archives
        ↕
KNOWLEDGE LAYER      Zettelkasten / LYT — atomic notes, links, MOCs
        ↕
NAVIGATION LAYER     Johnny.Decimal (optional) — numbering scheme for files
```

**The practical hybrid for a goals-driven second brain:**

1. **PARA** for the outer structure — four folders (Projects/Areas/Resources/Archives), one task manager with GTD-style next actions, weekly review
2. **LYT Maps of Content** for the knowledge navigation layer — create a MOC when a cluster of 10+ notes on a topic emerges; this gives Zettelkasten-style emergence without atomic-note discipline upfront
3. **Zettelkasten-quality permanence** applied selectively — promote only notes that have been referenced repeatedly to proper atomic permanent notes; don't retroactively convert your whole vault

**Why this order:** Starting with Zettelkasten before building a note habit is the most common failure path. Start with PARA (delivers value in week one), add MOCs once clusters appear, earn Zettelkasten discipline for ideas that prove their value.

---

## Tooling Recommendation

**Obsidian** is the strongest fit for a PARA + LYT/ZK hybrid with automation goals:
- Local-first plain Markdown (`.md` files on disk — no vendor lock-in, portable, scriptable)
- Native bidirectional links and graph view
- Plugins that matter: Dataview (query notes like a database), Templater (automated note creation), Periodic Notes (daily/weekly/monthly review notes), Tasks (GTD task management inside notes)
- Better AI integration than Anytype: plain text files are trivially parseable by any LLM or local agent

**Anytype** is local-first and privacy-respecting, but has a more limited automation/plugin ecosystem — worth evaluating against Obsidian directly.

---

## Decision Questions

Before choosing a primary framework, answer these:

1. **What is your primary output?** Deliverables and projects → start with PARA. Long-form writing and research → invest in Zettelkasten earlier.
2. **How long is your time horizon?** Results this quarter → PARA + GTD. Willing to invest 6–12 months for compounding returns → add Zettelkasten.
3. **How much friction per note can you tolerate?** Fast capture, file later → PARA. Willing to write a standalone claim and identify link targets → Zettelkasten.
4. **Do you read and write extensively?** 5+ books/year, regular long-form writing → Zettelkasten ROI is high. Primarily operational and project-driven → Zettelkasten is likely overkill to start.
5. **Have you tried a PKM before and abandoned it?** Start with PARA (lowest friction) and add linking later.

---

## Common Failure Modes (All Systems)

1. **Collector's Fallacy** — saving things feels like knowing things. Implement an input tax: for every external item saved, write one original thought about it.
2. **System-building as procrastination** — perfecting templates is not output. The system serves the output; the output is not the system.
3. **Abandonment for no early return** — commit to 90 days minimum before evaluating. Zettelkasten and LYT take months to become valuable.
4. **No execution layer** — even the best knowledge system needs a task manager and a weekly review or it never connects to action.
5. **Tool-hopping** — every migration resets compounding. Commit 3–6 months before switching.

---

## Sources

- [PARA vs. Zettelkasten — mattgiaro.com](https://mattgiaro.com/para-method-and-zettelkasten/)
- [Two Approaches to PKM — crystaljjlee.com](https://crystaljjlee.com/blog/two-approaches-to-pkm/)
- [How to Increase Knowledge Productivity — zettelkasten.de](https://zettelkasten.de/posts/building-a-second-brain-and-zettelkasten/)
- [GTD × PKM — Forte Labs](https://fortelabs.com/blog/gtd-x-pkm/)
- [Getting (Unremarkable) Things Done — Cal Newport](https://calnewport.com/getting-unremarkable-things-done-the-problem-with-david-allens-universalism/)
- [The Second Brain Delusion — turbulencegains.com](https://turbulencegains.com/second-brain/)
- [6th Attempt: A Second Brain That I Actually Use — DEV Community](https://dev.to/huy_tieu/i-finally-built-a-second-brain-that-i-actually-use-6th-attempt-4075)
- [Agentic Knowledge Management — dsebastien.net](https://www.dsebastien.net/agentic-knowledge-management-the-next-evolution-of-pkm/)
- [Obsidian PKM: PARA + GTD + Zettelkasten — techedubyte.com](https://www.techedubyte.com/obsidian-pkm-para-gtd-zettelkasten-guide/)
- [MOCs vs Zettelkasten — Obsidian Forum](https://forum.obsidian.md/t/mocs-vs-zettelkasten-an-80-20-approach-for-those-of-us-who-arent-luhmann/106518)
- [Johnny.Decimal Official Site](https://johnnydecimal.com/)
- [Linking Your Thinking — linkingyourthinking.com](https://www.linkingyourthinking.com/)
