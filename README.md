# SWC MY Schedule Planner

A personal HTML teaching schedule & daily task planner built for **Christian Alliance S W Chan Memorial College** (`2026–2027` preloaded + **Multi-Academic-Year Generator** for `2027–2028` and future years), with automatic keyless **Firebase Realtime Database** cross-device sync (`sci-interactive-data`).

**Live App (GitHub Pages):** https://ylk2017.github.io/swc-my-schedule-planner/

---

## Features

- **Automatic Cloud Auto-Sync (Keyless Firebase Realtime Database)**
  - Connected keylessly to `sci-interactive-data` (`/lessons/swc_my_schedule_planner_ylk`) following the zero-key `sci-interactive-html-v3` architecture — **zero embedded API keys** in HTML.
  - Every change (adding/checking/reordering tasks, dragging "To Be Arranged" reminders, editing lesson Topics/HW, adding activities, or creating a new academic year) saves automatically to Firebase Realtime Database and syncs live across your laptop, tablet, and phone.
  - Click the live **`Cloud Sync ✓`** status pill in the top bar anytime to open **Firebase Cloud Sync Diagnostics** (multi-region auto-probe log, manual Push/Pull, custom RTDB URL override, and `/lessons` rules template).
  - Seamless offline resilience: changes also save instantly to `localStorage` with cross-tab sync, and any offline edits sync automatically once back online.
- **Ellie-Style Rolling 7-Day Daily Board + "To Be Arranged" Reminder Sidebar**
  - Left backlog sidebar (`To Be Arranged`) with category tags, time estimates, checkboxes, drag-and-drop onto any date, and quick **`→ Date`** scheduling.
  - **Rolling 7-Day Carousel Starting on Today** (plus **3 Days**, **Mon–Fri**, and **Focus Day**): Today always starts as column #1 with the upcoming 7 days laid out horizontally. Move smoothly **day by day** using the floating **`‹` / `›`** edge arrows (click, drag, or hover a dragged task card onto the arrows), grab-and-drag empty space to pan horizontally, use top `<` / `>` or keyboard `←` / `→` arrows, or jump by `±7d`.
  - **Automatic Next-Day Rollover (`↻ Auto-rollover: ON`)**: Any unchecked To-Do task from an earlier day automatically rolls forward to Today (tagged with `↳ <date>`) on load, tab return, and midnight — syncing automatically to Firebase RTDB so nothing gets left behind (toggleable anytime in the subbar or **Settings**).
  - Each day shows its **Cycle Day (`A1`–`B5`)**, **Half-Day (`35m`)** indicator, **Activities & Duties**, **Lesson Timetable** (click any lesson to add **Topics** and **Assessment / HW**, or click **`+ Extra`** to add makeup lessons), and **Personal To-Do List**.
- **Complete 2026–2027 Schedule (`Sep 1, 2026 – Jul 15, 2027`)**
  - Exact 140 teaching cycle days (14 each of `A1`–`B5`), all 12 cycle overrides, 13 shorter-time (`35m`) pre-exam/preparation days, alternating `A2` Period 6–7 (`F3 SPL` ↔ `3A PHY 614`), recurring cycle duties (`B1` G/F duty, `A4` 放學清場, `B4` 遲到留堂班), and post-Farewell `6S PHY` Study Leave display toggle.
- **SWC Sheet View & Interactive Month Calendar**
  - Digital 7-column schedule table matching `SWC MY Schedule` (`Date | Time | Class | Topics | Day | Assessment / HW | Activities at school | My To-Do`) with inline editing.
  - Visual monthly school calendar showing week cycles, underlined teaching days, `35m` shorter days, holidays, and exam periods.
- **New Academic Year Setup Wizard (`+ New Year` for Sep 2027 & Beyond)**
  - **Built-in Offline SWC Calendar PDF Parser**: Upload any new academic year's SWC School Calendar PDF to automatically extract A/B cycles, holidays, cycle-day overrides, shorter half-days (`35m`), F6 Farewell date, and Major Events directly in the browser.
  - **Personal Timetable Uploader (`aSc Timetables` PNG / JPG / PDF)**: Upload your new personal timetable to view side-by-side in the visual `A1`–`B5` grid editor (supports double periods and alternating split slots), copy & tweak the previous year's timetable, or use the **Zero-Key AI Timetable Extractor** (copy the ready-made prompt to Poe/ChatGPT/Gemini and paste the returned JSON).
  - **Custom Bell Times & Recurring Duties**: Configure Normal (`50m`) and Shorter (`35m`) bell schedules and recurring cycle-day duties per academic year.
  - **Instant Multi-Year Switcher & Shareable Year Config JSON**: Switch freely between `2026–2027`, `2027–2028`, etc. in the top bar without losing any tasks or reminders, and export/import academic year templates as `.json`.
- **Weekly A4 Printout (`Print Week`)**
  - **SWC Classic Sheet (A4 Portrait)**: Row-aligned per-lesson table with writing space for Topics & HW.
  - **Weekly Planner Grid (A4 Landscape)**: Side-by-side daily columns with lessons, activities, printable checkboxes, blank write-in lines, and optional `"To Be Arranged"` reminder footer.
- **Backup & Export**
  - Full **JSON Backup / Restore** and **Full-Year CSV Export** in **Settings**.

---

## Usage

Open the live GitHub Pages app at **https://ylk2017.github.io/swc-my-schedule-planner/** on any device (desktop, tablet, or phone), or open `index.html` directly in any modern browser.
