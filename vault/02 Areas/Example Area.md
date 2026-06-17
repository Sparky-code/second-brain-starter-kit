---
type: area
responsibility: "An ongoing standard you maintain — no finish line"
created: 2026-01-01
tags: [area]
---

# Example Area

> **Responsibility:** Areas are ongoing (Health, Finances, Career…). Unlike projects, they never "finish" — you just maintain them. Projects often belong to an area.

## Projects
```dataview
LIST
FROM "01 Projects"
WHERE type = "project" AND contains(area, this.file.link)
```

## Notes & Resources
