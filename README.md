<div align="center">

<img src="icon.svg" width="112" alt="Calendar app icon">

# Calendar

**A quiet, private place for your events — with statistics that actually explain your time.**

Runs in the browser. Installs like a native app. Works offline. Keeps everything on your device.

[**Open the app →**](https://varff.github.io/calendar_app/)

![No dependencies](https://img.shields.io/badge/dependencies-0-2FA36B?style=flat-square)
![Single file](https://img.shields.io/badge/build-none%20required-F2A33C?style=flat-square)
![Installable](https://img.shields.io/badge/install-PWA-3B6FE0?style=flat-square)
![Offline ready](https://img.shields.io/badge/works-offline-7C5CFF?style=flat-square)
![Private](https://img.shields.io/badge/telemetry-none-E83B42?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-454C5C?style=flat-square)

</div>

---

## What this is

Calendar is a personal event planner for people who want to remember things without handing their life to a cloud service.

You create your own categories — *Water the plants* 🌷, *Doctor* 💊, *Gym* 🏃, *Rent* 💰 — each with its own icon and colour. You add events to days. The month grid shows them at a glance. When the time comes, a reminder finds you. And when you're curious where your time actually went, the statistics page turns your history into a pie chart, a ranked list, and a month-by-month breakdown.

There is no account. No sign-up screen. No sync server. No analytics. The whole application is one HTML file that you can read top to bottom, host anywhere, and keep forever.

**It opens empty on purpose.** No sample events, no pre-made categories, nothing to delete before you start. The first two minutes are yours: create a category, add an event, and the calendar is already yours.

### Why people keep using it

- **It's fast.** No framework, no bundle, no network round-trip. The app is a single file and opens instantly, even on a slow phone.
- **It's honest about your data.** Everything lives in your browser's local storage. You can export it to a JSON file at any moment and take it somewhere else. Nothing is locked in.
- **It respects your attention.** Reminders have a real off switch. Animations can be disabled. There are no badges, streaks, upsells, or notifications you didn't ask for.
- **It grows with you.** The same tool that reminds you to water plants on Tuesday can later tell you that you spent 34 % of last year on health and only 6 % on rest.
- **It looks like yours.** Eight accent colours plus a custom picker, light / auto / dark mode, three density levels, and a text-size slider. Changes apply live, no reload.

---

## Open it and start

**Live app:** <https://varff.github.io/calendar_app/>

On first launch you'll see an empty month and a two-step guide at the bottom. That's the whole onboarding.

### Step 1 — Create your first category

A category is what gives an event its icon, its colour, and its identity in statistics.

1. Tap the **tag icon** in the header (labelled *Categories* on desktop).
2. Type a name — for example `Water the plants`.
3. Choose an icon:
   - **Emoji** — pick from the quick row or type your own.
   - **Image** — upload any picture. It is automatically resized to 96 px before saving, so storage stays small.
4. Pick one of eight colours. This colour follows the category everywhere: day tiles, event cards, chart slices, legends.
5. Press **Add category**.

You can rename, recolour, re-icon, or delete a category at any time from the same dialog. Deleting a category removes only its own events — other events on those days stay exactly where they were — and the whole action can be undone from the toast that appears.

### Step 2 — Add your first event

1. Tap any day in the month grid. On desktop a small **+** appears when you hover a day; on mobile just tap the day and use **Add** in the side panel.
2. Optionally type a title and a note. If you leave the title empty, the category name is used.
3. Tick one or more categories. **Each ticked category becomes its own separate event**, with its own time and its own reminder. This is deliberate: it means you can delete *Water the plants* without touching *Gym* on the same day.
4. For each ticked category, set the time (see the rules below).
5. Press **Add**.

If you ticked several categories and filled the time for one of them, use **Apply time to all** to copy that time block across every ticked category in one click.

### How time is interpreted

| What you fill in | What it means | Example |
| --- | --- | --- |
| **Start only** | An exact point in time | `18:00` → “at 18:00” |
| **Start + End** | A time interval | `14:00` – `15:30` → “14:00–15:30” |
| **Neither** | An all-day event | shown as *All day* |

End time must be later than start time; the form tells you if it isn't. Reminders are only available when a start time exists.

### Editing and deleting

- Tap an event card to edit it. Editing changes only that one event.
- The trash icon deletes only that event — the day is never wiped.
- Every destructive action shows a toast with **Undo**: deleting an event, deleting a category, adding several events at once, importing a file, and switching reminders off.

### About “completed” events

There is no checkbox to tick. **Any event whose date is before today is automatically treated as past.** Today and later are upcoming. This keeps the calendar free of busywork while still giving statistics a meaningful past / upcoming split.

---

## Reminders — including how to turn them off

Reminders are controlled by a single master switch that you can reach in two places:

- **The bell icon in the header** — one tap toggles reminders on or off.
- **Settings → Reminders** — a labelled switch plus a status panel that explains exactly what will happen.

When you switch reminders off, a toast appears with **Undo**, and the reminder pills on your event cards become muted and struck through, so you can still see what *would* remind you if you turned them back on.

### Choosing when to be reminded

Each event with a start time can remind you:

- at the moment the event starts,
- 5 minutes before,
- 15 minutes before,
- 30 minutes before,
- 1 hour before.

### The four states, explained plainly

| State | What you'll see | What actually happens |
| --- | --- | --- |
| **On + permission granted** | Filled bell, green tint | System notifications appear at the reminder time, plus an in-app toast with an **Open** button. |
| **On + not yet requested** | Outlined bell | In-app toasts work. A **Allow in browser** button in Settings requests system permission. |
| **On + blocked by browser** | Bell with a warning tint | System notifications are blocked by the browser, so reminders arrive as in-app toasts. Settings explains how to unblock them. |
| **Off** | Crossed bell, muted | Nothing fires. Events, times and reminder settings are all preserved. |

Use **Test** in Settings to send yourself a sample notification and confirm it works.

**What to expect in practice:** notifications are delivered while the app is running — open in a tab, or installed and backgrounded. Duplicate reminders are suppressed and remembered across sessions, so you won't get the same alert twice. Past events never fire. On iPhone and iPad, system notifications require the app to be installed to the Home Screen (iOS 16.4 or newer). Browser policies evolve, so exact behaviour can change over time.

---

## Understanding your statistics

Open the **Statistics** tab (or press `S`). It always opens on the same, predictable view: **a pie chart of the last 365 days**, showing every category's share of all events in that window.

### Choosing a period

| Preset | What it covers |
| --- | --- |
| **Month** | Any single month, chosen with month and year selectors |
| **Year** | Any calendar year that appears in your data |
| **365 days** | A rolling window ending today — the default |
| **Period** | Any custom `from → to` range, with one-tap shortcuts for *this month*, *this year*, *last 30 days*, *last 90 days* |
| **All time** | Everything you have ever recorded |

On phones these five presets are laid out as a balanced three-plus-two grid, so nothing wraps awkwardly and nothing hides behind a scroll.

### Two ways to read the same numbers

**Chart view** — an animated donut where each slice is a category's share:

```
share of a category = events in that category ÷ all events in the selected period
```

Larger slices carry their percentage directly on the arc. Hovering (or focusing with the keyboard) pulls a slice out and rewrites the centre readout with that category's name, count and share. Clicking a slice drills into that category. Below the donut, a **100 % stacked strip** shows the same proportions as a single bar — useful when you want to compare at a glance rather than read angles.

**List view** — the same data as a ranked table, **sorted from largest to smallest**, with position, icon, category name, event count, past / upcoming split, a share bar, and the exact percentage.

Both views are always available; the switch sits in the toolbar and again inside the chart card, so you never have to hunt for it.

### Focusing on one category

Pick a category from the dropdown, or click a slice, a legend row, or a list row. The chart keeps showing all shares (so context isn't lost) but highlights your choice, the KPI cards retarget to it, and the dynamics panel below switches to that category alone. **Clear focus** returns you to the full picture.

### The six headline numbers

| Card | What it tells you |
| --- | --- |
| **Total events** | How many events fall in the current selection, with a 12-month sparkline |
| **Past** | How many of those are already behind you (by date, automatically) |
| **Upcoming** | Today and later |
| **Average per month** | Total ÷ number of months spanned by the period |
| **Average per year** | The monthly average annualised over 12 months |
| **Peak month** | The busiest month in the selection, and how many events it held |

### Dynamics over time

The second panel draws your selection as a column chart, either **by month** or **by year**. Each column is split into a solid past portion and a lighter upcoming portion. Beneath it you get the average per month, the average per year, the peak period, and a **top-5 ranking** of the busiest months or years, sorted descending.

On phones the columns fit the screen width without sideways scrolling for typical ranges; very long ranges scroll inside their own panel with a visible hint, never breaking the page layout.

### Taking the numbers with you

- **CSV** — semicolon-delimited with a byte-order mark so Excel opens it correctly. Includes category totals, past / upcoming counts, shares, averages, and full monthly and yearly tables.
- **SVG** — a standalone vector chart with legend and caption, ready to drop into a document or a slide.

---

## Making it look like yours

### On desktop

A theme rail sits permanently under the header: eight accent colours, a custom colour picker, and light / auto / dark mode. Every change applies instantly — including the app icon and the browser theme colour.

### On mobile

A **gear button** in the header opens a settings sheet from the bottom. Drag the handle down to dismiss it, or tap **Done**. Inside:

- **Theme colour** — the same eight accents plus a full colour picker.
- **Mode** — Light, Auto (follows your system), Dark.
- **Density** — Compact, Normal, Spacious.
- **Text size** — 13 to 19 px, applied across the interface.
- **Animations** — a single switch to turn all motion off.
- **Reminders** — the master switch, permission management, and a test button.
- **Install** — add the app to your device.
- **Data** — export and import.
- **Reset appearance** — back to defaults in one tap.

Contrast is handled automatically: text placed on an accent surface flips between light and dark based on that colour's measured luminance, so a pale yellow accent stays readable.

The header stays fixed while you scroll on both desktop and mobile, so navigation, the bell, categories, settings and the add button are always within reach.

---

## Installing it on your phone or desktop

The app is installable straight from the browser — no app store, no download page.

### iPhone and iPad

1. Open <https://varff.github.io/calendar_app/> in **Safari**.
2. Tap the **Share** button.
3. Choose **Add to Home Screen**, then **Add**.

The calendar icon appears among your apps and opens full-screen, without browser chrome. This is also the step that enables system notifications on iOS.

### Android

1. Open the link in **Chrome**.
2. Tap **Install** in the app header, or use the menu **⋮ → Install app**.

It lands in your app drawer and keeps working without a connection.

### Desktop (Chrome or Edge)

Click the install icon in the address bar, or the **Install** button in the header. The app runs in its own window.

### What installation actually does

The manifest and every icon size — 192 px, 512 px, a maskable variant, the Apple touch icon and the favicon — are **generated at runtime on a canvas** and tinted to match your chosen accent. There are no binary icon assets to maintain, and your home-screen icon matches your theme.

A service worker caches the app shell, so once loaded it opens offline: on a plane, in the metro, or when the host is unreachable.

---

## Your data

### Where it lives

Everything is stored in your browser's `localStorage` on the device you're using. There are no network requests, no accounts, no analytics, and no third-party scripts.

| Storage key | Contents |
| --- | --- |
| `calendar.v5` | Categories, events, and preferences |
| `calendar.v5.theme` | Accent, mode, density, text size, animation setting |
| `calendar.v5.notified` | Which reminders have already fired, to avoid duplicates |

### Moving between devices

1. On the source device: **Settings → Data → Export**. A dated JSON file is downloaded, containing your categories, events, preferences and theme.
2. On the destination device: **Settings → Data → Import**, and choose that file.
3. You'll be asked to confirm, because importing replaces the current data. Immediately afterwards, the toast offers **Undo** to restore what you had.

### Other things worth knowing

- **Undo** is available for event creation, event deletion, category deletion, import, and turning reminders off.
- **Open tabs stay in sync** — a change in one tab appears in the others.
- **Older versions are migrated automatically.** Data from previous releases of this app is read and converted on first launch; sample records from early demos are dropped rather than carried forward.
- If storage ever fills up (usually from many large category images), the app tells you plainly instead of failing silently.

---

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `N` | New event on the selected day |
| `/` | Jump to the calendar and focus search |
| `T` | Go to today |
| `S` | Open statistics |
| `C` | Return to the calendar |
| `←` `→` `↑` `↓` | Move the day selection by one day or one week |
| `PageUp` / `PageDown` | Previous / next month |
| `Enter` or `Space` | Create an event on the focused day |
| `Esc` | Close a dialog or sheet, dismiss a panel, or clear the search |

Dialogs keep keyboard focus inside while open and return it to the element you came from when they close. Chart slices are focusable and announce their category, count and share to screen readers.

---

## Finding things

- **Search** matches event titles, notes and category names as you type. While a search is active, the side panel switches to a result list across all dates; tapping a result jumps to that day.
- **Category filter** — on desktop, a row of chips with per-month counts, supporting multiple selections. On mobile, a native dropdown, so nothing scrolls sideways or hides.
- **Sorting** — the day panel can be ordered by time, by category, or by title. Your choice is remembered.
- **Day tiles** keep a fixed height that fits exactly two events plus a small “+N more” line. Adding a tenth event to a day never stretches the week or breaks the grid — on desktop or mobile.

---

## What's in the repository

```
.
├── index.html      The entire application: markup, styles, logic, charts
├── sw.js           Service worker: offline cache, network-first navigation
├── icon.svg        Source logo, also used at the top of this README
└── README.md       This file
```

`index.html` has **no build step and no dependencies**. Fonts fall back to the system UI stack, interface icons are inline SVG, charts are hand-built SVG and DOM, and app icons are drawn on a canvas at runtime.
---

## Browser support

| Browser | Calendar & statistics | Installation | System notifications |
| --- | --- | --- | --- |
| Chrome / Edge, desktop and Android | Full | Yes | Yes |
| Safari 16.4+, iOS and macOS | Full | Yes, via Add to Home Screen | Yes, in the installed app |
| Firefox | Full | Not offered | Yes |
| Older browsers | Core features work | No | In-app toasts instead |

Container queries are used to hide chip text on very narrow day tiles; where they aren't supported the text is truncated instead, so the layout still holds. `color-mix()` drives the theme; where it's unavailable the interface falls back to neutral surfaces rather than breaking.

---

## Privacy and permissions

- **No data leaves your device.** There is no backend, no telemetry, no font CDN, no analytics script.
- **Notification permission** is requested only when you ask for it, and only used to show reminders you configured.
- **File access** is used only when you choose an image for a category or import a JSON file. Images are resized locally and never uploaded.
- **You can leave at any time.** Export your JSON, delete the site's storage, and nothing of yours remains anywhere.

---

## How it's built

- **Charts are hand-written SVG and DOM.** The donut animates through a single `requestAnimationFrame` sweep that is cancelled and restarted safely on every re-render, so repeated interaction never stacks up duplicate loops.
- **Signature-based rendering.** Changing only the selected category updates highlights and readouts without replaying entrance animations.
- **Day tiles use CSS `calc()`** with font-size-dependent variables, so the two-events-plus-overflow layout holds at every text size and density.
- **Layout overflow is engineered out.** Grid tracks use `minmax(0, 1fr)`, flex and grid children carry `min-width: 0`, and the root clips horizontal overflow. Statistics sections fit the viewport rather than pushing the page sideways.
- **The theme engine** derives soft fills, borders, ink colours and focus rings from a single accent using `color-mix()`, and chooses accessible on-accent text via WCAG relative luminance.
- **Notification handling** supports both the promise and callback forms of `requestPermission()`, and re-checks state when the tab regains focus, so the bell icon never gets stuck.
- **All user text is escaped** before it reaches the DOM.
- **Motion is optional.** `prefers-reduced-motion` is respected, and there's a manual switch on top of it.
- **Scrollbars** are tinted from the active palette in every scrollable region.

---

## Honest limitations

Worth knowing before you commit:

- Reminders fire while the app is running. There is no background scheduler waking a closed app; that would require a server or platform-level push infrastructure this project deliberately avoids.
- Data is per-browser and per-device. Two devices don't sync automatically — use export and import, or host your own sync layer.
- Clearing your browser's site data clears the calendar. Export occasionally if the history matters to you.
- Events don't recur yet. Each occurrence is its own record.
- Very long month ranges in the dynamics chart scroll horizontally inside their panel, by design, rather than shrinking labels into illegibility.

---

## Roadmap

- Optional file-based or WebDAV sync between devices
- Recurring events with weekly, monthly and custom rules
- Background notifications through Periodic Background Sync where the platform allows it
- Drag-and-drop rescheduling between days
- A year heatmap in statistics

---

## License

MIT.

<div align="center">
<sub>One file, no accounts, no noise — just a calendar that remembers to water the plants. 🌷</sub>
</div>