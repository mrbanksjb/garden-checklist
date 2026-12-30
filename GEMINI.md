# GEMINI.md - Garden Checklist Project Guidance

## Project Overview
This repository contains the PNW Garden & Orchard Seasonal Checklist (GitHub Pages static web app `index.html`) and the single source of truth database `garden.json`.

## Hard rules
- Checkmarks are history entries in garden.json, written by the web page through the GitHub contents API. There is no Gist sync. Do not add Gist code back.
- The web page commits to main on its own, so always git pull before editing.

## Core Conventions for `garden.json`
- **Single Source of Truth**: `garden.json` tracks all garden tasks, inventory, sensors, and history log.
- **Task Structure**:
  - `id`: Unique task identifier (e.g. `t51`).
  - `title`: Clear descriptive title.
  - `group`: Set to `"spring"` (or `fall`, `winter`, `summer`, `projects`).
  - `recurrence`: Set to `"once"` (or `annual`, `check`).
  - `window`: Optional scheduling window.
  - `trigger`: Optional seasonal trigger condition.
  - `note`: Detailed guidance / instructions.
  - `focus`: Boolean (`false` / `true`).
  - `tags`: Array of strings (`[]`).
  - `status`: Set to `"active"`.
  - `history`: Array of completion/action logs.
- **Log Entries**: When adding or modifying tasks, append an entry to the top-level `log` array with `"by": "gemini"`.
- **Formatting**: Valid 2-space indented JSON. Never delete existing tasks or history.

## Styling & Dark Mode
- Dark mode by default (`#111613` background, `#e5ece8` text, `#1b241f` card surfaces).
- Maintain consistent Tailwind CSS styling and responsive layout matching `index.html`.

## Git Workflow
- Stage modified files explicitly (`git add garden.json GEMINI.md`).
- Commit messages should follow project convention, e.g., `garden: add task t51 (gemini)`.
- Never push without explicit user request.
