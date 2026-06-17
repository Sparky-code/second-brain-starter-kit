---
type: area
responsibility: ""
created: <% tp.date.now("YYYY-MM-DD") %>
tags: [area]
---

# <% tp.file.title %>

> **Responsibility:** <!-- the ongoing standard you maintain here -->

## Projects
```dataview
LIST
FROM "01 Projects"
WHERE type = "project" AND contains(area, this.file.link)
```

## Notes & Resources
