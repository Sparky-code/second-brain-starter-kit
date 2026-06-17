# Anytype: Tags, Relations, and Automation

## Core Concepts: The Building Blocks

### Types
Every object in Anytype has a **Type** (e.g., Task, Note, Project, Contact). Types define what an object *is* and which relations it carries by default.

### Relations (Properties)
Relations are typed fields attached to objects — think columns in a database. Key built-in relation types:
- **Status** — single-select with named states (e.g., Todo / In Progress / Done)
- **Tag** — multi-select labels you define
- **Date** — for deadlines, created date, etc.
- **Object** — a link to another object (e.g., a Task linked to a Project)
- **Number, Text, Checkbox, URL** — scalar types

You can create custom relations and attach them to any Type.

---

## Tags in Depth

Tags in Anytype are a **multi-select relation**, not a first-class concept. This matters:

- You can have multiple tag relations on one object (e.g., `#Topic` and `#Context`)
- Tags are scoped — a tag value created in one Set is available across your space
- To add tags: open any object → `+` in the sidebar or relation panel → search or create "Tag"
- You can **filter Sets by tag** to build views like "all Notes tagged `#Research`"

**Pro tip:** For richer categorization, use **Status** (single-select, ordered states) for things that progress, and **Tag** (multi-select) for cross-cutting labels.

---

## Sets: Live Filtered Views

A **Set** is a live query — it shows all objects matching a Type or a specific relation value.

**Creating a Set:**
1. New object → choose type **Set**
2. Pick the source: by Type (e.g., "all Tasks") or by Relation value
3. Add **filters**: Status = "In Progress", Tag contains "Work", Due Date is before today, etc.
4. Add **sorts**: by Priority, Date, Name
5. Switch **views**: Grid, Gallery, List, Kanban (grouped by Status or Tag)

**Grouping (Kanban):** Set view → Layout → Board → group by `Status` or any single-select relation. Drag cards between columns to change state.

**Filters are AND-only** — OR logic is not natively supported yet (it's a top feature request).

---

## Iterating / Acting on State & Tags — What's Actually Possible Today

### Native (in-app): None yet
Anytype does **not** have built-in automations triggered by state changes. If you set a Status to "Done", nothing fires automatically. This is the most-requested feature on their community forum.

### What you *can* do manually:
- Build **multiple Sets** — one per state — and switch between them to see what's in each bucket
- Use **Collections** (manually curated lists) alongside Sets for "action queues"
- **Templates** with pre-set relations to ensure new objects start with the right defaults

---

## Automation: The Developer Path

Anytype now has an **official API + CLI** that enables external automation:

### 1. Anytype CLI (official)
Runs Anytype headlessly, exposes an HTTP API at `localhost:31012`. Use it to:
- Query objects by type, tag, or relation value
- Update relation values (change Status, add Tags)
- Trigger from cron jobs, scripts, or CI

**Repo:** https://github.com/anyproto/anytype-cli

### 2. Anytype Automator (community)
An open-source Python/VS Code bridge using gRPC:
- Watch for state/relation changes
- Run scripts when conditions match

**Repo:** https://github.com/rakaarwaky/anytype-automator

### 3. MCP Server (AI integration)
An Anytype MCP server lets AI agents (including Claude) read and write your Anytype data locally. Good for: "find all Tasks tagged `#Urgent` with Status `Blocked` and summarize them."

**Docs:** https://skywork.ai/skypage/en/anytype-mcp-ai-engineer-toolkit/1977987622912856064

### 4. n8n / Make.com
Use the HTTP API exposed by the CLI as a webhook source/target in n8n or Make for no-code automation pipelines.

---

## Practical Workflow Pattern (Today)

```
Objects have:  Status (Todo / Active / Done)  +  Tag (#Urgent, #Waiting)

Sets:
  "Active Work"     → filter: Status = Active
  "Urgent Backlog"  → filter: Status = Todo, Tag contains #Urgent
  "Done this week"  → filter: Status = Done, Date modified = this week

Kanban view on "All Tasks" grouped by Status → drag to change state
```

For iteration/automation, the realistic path right now is the **CLI + a small script** that polls for objects in a given state and acts on them.

---

## Roadmap
Anytype has signaled Collections 2.0 and relation-based triggers as roadmap items.
- Community forum (Automation tag): https://community.anytype.io/tag/Automation
- Feature request (state triggers): https://community.anytype.io/t/feature-request-relation-based-status-automation-triggers/30622

---

## Sources
- [Properties | Anytype Docs](https://doc.anytype.io/anytype-docs/getting-started/types/relations)
- [Sets | Anytype Docs](https://doc.anytype.io/anytype-docs/basics/sets-and-collections/sets)
- [Relations | Anytype Docs](https://doc.anytype.io/anytype-docs/basics/relations)
- [Anytype CLI Docs](https://developers.anytype.io/docs/examples/featured/cli/)
- [Start building with Anytype's API](https://developers.anytype.io/)
- [anyproto/anytype-cli on GitHub](https://github.com/anyproto/anytype-cli)
- [rakaarwaky/anytype-automator on GitHub](https://github.com/rakaarwaky/anytype-automator)
- [Feature Request: Relation-based status automation / triggers](https://community.anytype.io/t/feature-request-relation-based-status-automation-triggers/30622)
