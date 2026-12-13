<div align="center">

<img src="icon.svg" width="104" alt="Calendar logo">

# Calendar — events, categories & statistics

**A private, offline-first event calendar that installs like a native app.**
Categories with emoji or custom images, per-category time ranges, reminders, live statistics with pie / bar charts, and a fully themeable interface.

![No dependencies](https://img.shields.io/badge/dependencies-0-2FA36B)
![Vanilla JS](https://img.shields.io/badge/stack-vanilla%20JS-F2A33C)
![PWA](https://img.shields.io/badge/install-PWA-3B6FE0)
![Offline](https://img.shields.io/badge/works-offline-7C5CFF)
![License](https://img.shields.io/badge/license-MIT-E83B42)

</div>

---

## Table of contents

- [Why this calendar](#why-this-calendar)
- [Quick start](#quick-start)
- [Install it as a real app](#install-it-as-a-real-app)
- [Features](#features)
  - [Calendar](#calendar)
  - [Categories](#categories)
  - [Events & time](#events--time)
  - [Statistics](#statistics)
  - [Appearance](#appearance)
  - [Reminders](#reminders)
  - [Data & privacy](#data--privacy)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Project structure](#project-structure)
- [Data model](#data-model)
- [Deployment](#deployment)
- [Browser support](#browser-support)
- [Technical notes](#technical-notes)
- [Roadmap](#roadmap)
- [License](#license)

---

## Why this calendar

Most planners either drown you in accounts and sync, or give you a bare grid with no insight.
This project is a **single HTML file** with zero dependencies that:

- opens instantly and works without a network connection,
- keeps every record on your device — no server, no account, no telemetry,
- treats a *category* as a first-class object (icon, colour, own time slot, own deletion),
- turns your history into readable statistics instead of a wall of text,
- lets you repaint the entire interface in one click and install it on your phone.

---

## Quick start

```bash
# 1 — clone
git clone https://github.com/<your-name>/calendar.git
cd calendar

# 2 — serve (any static server works)
npx serve .
# or
python3 -m http.server 8080