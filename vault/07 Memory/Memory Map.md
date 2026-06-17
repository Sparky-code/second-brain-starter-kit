---
type: memory-map
facet: organizational
tags: [memory, governance, moc]
---

# 🧠 Memory Map

A lightweight cognitive layer over the PARA vault. Five memory facets so you can track what you're doing and **pick work back up without losing context**. This note is the governance layer — the index and the rules.

## The five facets

| Facet | Lives in | Holds | Read/write it when… |
|---|---|---|---|
| **Working** (short-term) | [[Working Memory]] | Active focus, in-flight threads, where you left off | **Start** of a work session (to resume) and **end** (to save state) |
| **Episodic** (history) | [[Episodic Log]] | Dated entries — what you did, decided, next steps | After any session; when asking "when did I decide X?" |
| **Semantic** (knowledge) | `03 Resources/` | Reference knowledge — research, facts, how-things-are | Capturing durable knowledge not tied to one project |
| **Procedural** (workflows) | `07 Memory/Procedural/` | Playbooks — repeatable workflows and how-tos | Doing a recurring process (review, capture) |
| **Organizational** (governance) | **this note** | Conventions, the map, what-goes-where | Setting up or changing how the system works |

PARA folders hold the substance; Memory is the *overlay* that tells you what's hot, what happened, and how you work across all of them.

## How to pick work back up
1. **Resume:** open [[Working Memory]] → see active threads → pick one up where it was parked.
2. **Switch:** before leaving a thread, jot its state into [[Working Memory]] so it's cheap to return.
3. **Recall:** need history? [[Episodic Log]]. Need a fact? `03 Resources`. Need a workflow? `07 Memory/Procedural/`.
4. **Close:** at session end, update [[Working Memory]] and append an [[Episodic Log]] entry (use the **Session Log Entry** template).

## Conventions
- Every note has `type:` and `created:`; projects/areas carry `status:` / `area:`.
- Project status vocab: `active · someday · done · archived`.
- Link liberally with `[[ ]]`.
- New notes capture into `00 Inbox` → processed in the Weekly Review.

> **Optional:** this memory overlay was designed to also work with an AI assistant (e.g., Claude Code) — read **Working Memory** to resume, append to **Episodic Log** to remember. Works fine fully manual, too.
