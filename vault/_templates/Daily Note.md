---
type: daily
created: <% tp.date.now("YYYY-MM-DD") %>
tags: [daily]
---

# <% tp.date.now("dddd, MMMM Do YYYY") %>

<< [[<% tp.date.now("YYYY-MM-DD", -1) %>|Yesterday]] | [[<% tp.date.now("YYYY-MM-DD", 1) %>|Tomorrow]] >>

## Today's focus
- [ ] 

## Captured (process in inbox)
- 

## Log


## Done today
```dataview
TASK
WHERE completed AND completion = this.file.day
```
