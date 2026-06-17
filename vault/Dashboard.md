---
type: dashboard
tags: [dashboard]
---

# 🧠 Second Brain — Home

The home view. PARA outer structure, GTD execution layer, a memory overlay. Start here.

> [!tip] Daily loop
> Capture into **[[Inbox]]** all day → run the **Weekly Review** once a week to process it and confirm every project's next action.

## 🧠 Memory — start here to resume
- **[[Working Memory]]** — where you left off (read first) · **[[Episodic Log]]** — session history
- **[[Memory Map]]** — the 5-facet system + conventions

## ▶️ Active projects
```dataview
TABLE status, area, next-action AS "Next Action", deadline
FROM "01 Projects"
WHERE type = "project" AND status = "active"
SORT deadline ASC, file.name ASC
```

## ⚠️ Projects missing a next action
```dataview
TABLE area, status
FROM "01 Projects"
WHERE type = "project" AND status = "active" AND (next-action = "" OR !next-action)
```

## 🗂 Areas
```dataview
LIST responsibility
FROM "02 Areas"
WHERE type = "area"
SORT file.name ASC
```

## 📥 Inbox to process
```dataview
LIST
FROM "00 Inbox"
WHERE file.name != "Inbox"
SORT file.ctime DESC
```

## 📌 Open tasks across all projects
```dataview
TASK
FROM "01 Projects"
WHERE !completed
GROUP BY file.link
```
