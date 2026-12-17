<div align="center">

# 📝 Notpad

**A retro sticky-note web app ("Not a Notes App") built with pure HTML, CSS, and Vanilla JavaScript.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Storage](https://img.shields.io/badge/Storage-localStorage-10B981?style=for-the-badge)

</div>

---

## Overview

**Notpad** is a lightweight, zero-dependency sticky-note board with a nostalgic skeuomorphic frame and colorful tilted Post-it cards. Notes are persisted locally in the browser via `localStorage`, so everything stays saved across reloads without a backend.

---

## Features

- **Sticky-Note Board**: Responsive grid of tilted, multi-colored Post-it cards (`yellow`, `pink`, `blue`, `green`, `orange`, `purple`).
- **Create & Edit Modal**: Click the **`+`** card to create a note or **Edit** on any card to update its title and content.
- **Delete Notes**: Remove individual notes with one click.
- **Keyboard Shortcuts**:
  - `Ctrl + Enter` (or `Cmd + Enter` on macOS) — Save/submit the note in the modal.
  - `Esc` — Close the modal.
- **Local Persistence**: Automatically loads and saves notes under `notes_app_items` in `localStorage`.

---

## Project Structure

```text
notpad/
├── index.html              # Layout, retro Post-it styling, modal UI, and event wiring
└── scripts/
    ├── createNote.js       # Creates new note objects
    ├── updateNote.js       # Updates existing note title/content
    ├── deleteNote.js       # Removes a note by ID
    └── storageNote.js      # localStorage read/write helpers
```

---

## Getting Started

1. Clone or download this repository.
2. Open [`index.html`](index.html) directly in any modern browser — no build step or server required.
