---
type: weekly-review
created: <% tp.date.now("YYYY-MM-DD") %>
tags: [review]
---

# Weekly Review — <% tp.date.now("gggg [W]ww") %>

The one fixed slot. Run it top to bottom.

## 1. Clear the inbox
```dataview
LIST
FROM "00 Inbox"
WHERE file.name != "Inbox"
```
- [ ] Inbox processed to zero

## 2. Review every active project
Each one needs a defined **next action**, or it gets paused / archived.
```dataview
TABLE status, next-action AS "Next Action", deadline
FROM "01 Projects"
WHERE type = "project" AND status = "active"
SORT deadline ASC
```
- [ ] Every active project has a next action

## 3. Stalled / missing next actions
```dataview
TABLE status, deadline
FROM "01 Projects"
WHERE type = "project" AND status = "active" AND (next-action = "" OR !next-action)
```

## 4. Reflect
- **Wins this week:**
- **What slipped:**
- **Focus for next week:**

## 5. Calendar & deadlines
- [ ] Looked ahead at the next 2 weeks
