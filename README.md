# SWC MY Schedule Planner

A personal, zero-backend HTML teaching schedule & daily task planner built for **Christian Alliance S W Chan Memorial College** (`2026–2027` preloaded + **Multi-Academic-Year Generator** for `2027–2028` and future years).

**Live App (GitHub Pages):** https://ylk2017.github.io/swc-my-schedule-planner/

---

## Features

- **Ellie-Style Daily Board + "To Be Arranged" Reminder Sidebar**
  - Left backlog sidebar (`To Be Arranged`) with category tags, time estimates, checkboxes, drag-and-drop onto any date, and quick **`→ Date`** scheduling.
  - Switch between **3 Days**, **Mon–Fri**, **Full Week**, and **Focus Day**.
  - Each day shows its **Cycle Day (`A1`–`B5`)**, **Half-Day (`35m`)** indicator, **Activities & Duties**, **Lesson Timetable** (click any lesson to add **Topics** and **Assessment / HW**, or click **`+ Extra`** to add makeup lessons), and **Personal To-Do List**.
- **Complete 2026–2027 Schedule (`Sep 1, 2026 – Jul 15, 2027`)**
  - Exact 140 teaching cycle days (14 each of `A1`–`B5`), all 12 cycle overrides, 13 shorter-time (`35m`) pre-exam/preparation days, alternating `A2` Period 6–7 (`F3 SPL` ↔ `3A PHY 614`), recurring cycle duties (`B1` G/F duty, `A4` 放學清場, `B4` 遲到留堂班), and post-Farewell `6S PHY` Study Leave display toggle.
- **SWC Sheet View & Interactive Month Calendar**
  - Digital 7-column schedule table matching `SWC MY Schedule` (`Date | Time | Class | Topics | Day | Assessment / HW | Activities at school | My To-Do`) with inline editing.
  - Visual monthly school calendar showing week cycles, underlined teaching days, `35m` shorter days, holidays, and exam periods.
- **New Academic Year Setup Wizard (`+ New Year` for Sep 2027 & Beyond)**
  - **Built-in Offline SWC Calendar PDF Parser**: Upload any new academic year's SWC School Calendar PDF to automatically extract A/B cycles, holidays, cycle-day overrides, shorter half-days (`35m`), F6 Farewell date, and Major Events directly in the browser — zero backend or API key required.
  - **Personal Timetable Uploader (`aSc Timetables` PNG / JPG / PDF)**: Upload your new personal timetable to view side-by-side in the visual `A1`–`B5` grid editor (supports double periods and alternating split slots), copy & tweak the previous year's timetable, or optionally use your own Google AI Studio Gemini API key to auto-extract the timetable image.
  - **Custom Bell Times & Recurring Duties**: Configure Normal (`50m`) and Shorter (`35m`) bell schedules and recurring cycle-day duties per academic year.
  - **Instant Multi-Year Switcher & Shareable Year Config JSON**: Switch freely between `2026–2027`, `2027–2028`, etc. in the top bar without losing any tasks or reminders, and export/import academic year templates as `.json`.
- **Weekly A4 Printout (`Print Week`)**
  - **SWC Classic Sheet (A4 Portrait)**: Row-aligned per-lesson table with writing space for Topics & HW.
  - **Weekly Planner Grid (A4 Landscape)**: Side-by-side daily columns with lessons, activities, printable checkboxes, blank write-in lines, and optional `"To Be Arranged"` reminder footer.
- **Offline Storage & Backup**
  - Everything saves locally in `localStorage` with full **JSON Backup / Restore** and **Full-Year CSV Export** in **Settings**.

---

## Local Usage

Open `index.html` directly in any modern browser (Chrome, Edge, Safari, Firefox), or access the live site on GitHub Pages.
