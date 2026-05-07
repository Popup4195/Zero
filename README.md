# Zero

> Capture tasks without friction.

Zero is a minimal task manager built around one idea: **the app adapts to you, not the other way around**. No extra taps, no mode switching, no interruptions.

---

## Motivation

Most todo apps fail not because they lack features, but because they create friction. Adding a task takes too many steps. Hierarchy is buried in menus. On mobile, you're constantly switching keyboard pages just to indent an item.

Zero is an attempt to fix that.

---

## Core Concept

One rule to remember:

```
Enter          →  same level, next item
Tab            →  indent (go deeper)
Shift + Tab    →  outdent (go back up)
```

Desktop uses keyboard shortcuts. Mobile uses gestures and a persistent toolbar above the keyboard — no page switching required.

---

## Planned Features

### Input

- **Type** — open and start typing immediately, Enter to save
- **Voice** — open and start speaking, auto-saves when done *(Stage 2)*
- **Handwriting** — stylus or finger, auto-recognized into text *(Stage 2)*

### Structure

- Nested tasks with unlimited depth
- Keyboard-driven hierarchy on desktop
- Gesture + toolbar-driven hierarchy on mobile

### Experience

- Clean, minimal UI — only what you need today
- Satisfying completion feedback, no gamification
- Dark / light mode follows system

---

## Tech Stack

| Layer    | Technology                       |
| -------- | -------------------------------- |
| Language | C# 12 / .NET 8                   |
| Backend  | ASP.NET Core Web API             |
| ORM      | Entity Framework Core            |
| Database | SQLite (dev) / SQL Server (prod) |
| Frontend | Blazor WebAssembly               |
| Auth     | JWT                              |
| IDE      | JetBrains Rider                  |

---

## Development Stages

**Stage 1 — Foundation**
Full-stack C# basics: auth, CRUD, nested tasks, keyboard navigation. Goal is a working, clean codebase.

**Stage 2 — Experience**
Voice input, handwriting recognition, mobile gestures, real-time sync, PWA support.

---

## Status

🚧 Stage 1 in progress
