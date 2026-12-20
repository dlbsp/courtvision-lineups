# CourtVision Lineup & Rotation Manager

A lightweight, single-file basketball lineup, rotation, and sideline tracking app built for youth and school coaches. Designed with a dark-mode, mobile-friendly interface that works offline in gyms with no login, backend, or external dependencies.

> **Live App:** `https://dlbsp.github.io/<repo-name>/courtvision_lineups.html` *(update this link with your actual repository URL)*

---

## Features

### 1. Roster Management
* **Inline Player Cards:** Edit player **name**, **jersey #**, **position** (`PG`, `Wing`, `Post`), and **6 skill ratings** (`Ball Handling`, `Shooting`, `Passing`, `Defense`, `Rebounding`, `Awareness`) directly on each card.
* **Available Today Toggle:** Quickly mark players **Active** or **Out** for a game so the auto-balancer skips absent players without deleting them.
* **Sorting:** Sort by Jersey #, Name, Position, or Overall Rating (ascending/descending).
* **Fresh Start:** Launches with one sample player (`#10 Alex Sample`) that can be removed immediately to build your own roster.

### 2. Shift Matrix & Auto-Balancer
* **4 Rotation Philosophies:**
  * **Equal Time (Default):** Spreads playing time evenly across all active players.
  * **Balanced Units (`PG / Wing / Post`):** Prioritizes pairing a ball-handler, post player, and wings on every shift while keeping minutes fair.
  * **Starters + Close-Game Finish:** Puts your top-rated five on the floor to open and close the game while balancing middle shifts.
  * **Two-Platoon (Hockey Shifts):** Alternates two distinct 5-player units when 10+ players are active.
* **Shift Cards & Compact Grid Views:** Toggle between visual Shift Cards (with live **Lineup Chemistry** reports) and a compact checkbox grid.
* **Configurable Shifts:** Adjust shift count (`2–16`) and shift length (`1–12` minutes).
* **Summary Report Bar:** Shows total shifts/minutes, average team balance score, fairness spread, and per-player shift/minute pills.

### 3. Live Sideline Tracker
* **Team Fouls, Bonus & Timeouts:** Tracks team and opponent fouls with automatic **Bonus (`5+`)** and **Double Bonus (`10+`)** badges, plus 5 clickable timeout dots.
* **Shift Clock & Navigation:** Start/pause/reset the game clock and step through shifts on the fly.
* **On-Court / Bench Swaps & Foul Alerts:** Sub players in/out with one tap and get visual alerts at 3+ fouls and 5 fouls.

### 4. Assistant Coach Checklist
* Persistent pre-game and bench/in-game reminders with a quick **Uncheck All** reset.

### 5. Print Sheets
* **Self-Assessment Sheet:** Clean black-on-white printable player cards with `1–5` rating circles and notes lines (`4×3 Landscape` or `3×4 Portrait`).
* **Game-Day Rotation Sheet:** Printable black-on-white shift cards showing times, jersey numbers, positions, and sub checkboxes.

### 6. Settings & Data Backup
* Accessible from the top-right gear (`⚙️`) button:
  * Custom **Team Name** (updates header and print sheets)
  * **Install App** prompt support (when available)
  * **Export / Import JSON** backup to move data between devices
  * Two-step **Reset All Data** for starting a new season

---

## Privacy & Storage

* **100% Local:** All roster data, shifts, fouls, checklists, and settings are stored locally in your browser via `localStorage`.
* **No Account Required:** No server, database, analytics, or external CDNs.
* **Single File:** Everything runs inside `courtvision_lineups.html`.

---

## Running Locally or on GitHub Pages

1. Download or clone the repository.
2. Open `courtvision_lineups.html` in any modern browser, or host it directly with **GitHub Pages** (`Settings → Pages → Deploy from branch`).
3. On mobile, use **Add to Home Screen** from your browser menu for quick sideline access.