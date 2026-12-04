# BOOTCAMP Gaming Center: Screen Inventory

A full list of every screen, dialog, and popup in the current Flutter web app (`gaming_center`), written as the baseline for the revamp. For each screen it records the layout, the components, the data shown, the actions available, and the empty or edge states.

> Source of truth: `lib/` at commit `445db10`. File links are relative to the repo root.

---

## Table of contents

1. [App overview](#1-app-overview)
2. [Global shell (sidebar + top bar)](#2-global-shell)
3. [Design tokens in use](#3-design-tokens-in-use)
4. [Screens](#4-screens)
   - 4.1 [Dashboard](#41-dashboard)
   - 4.2 [Devices](#42-devices)
   - 4.3 [Sessions (Playtime Management)](#43-sessions-playtime-management)
   - 4.4 [Reports & Analytics](#44-reports--analytics)
   - 4.5 [Expenses & Income](#45-expenses--income)
   - 4.6 [Settings](#46-settings)
   - 4.7 [Login (built, not wired)](#47-login-built-not-wired)
5. [Dialogs & popups](#5-dialogs--popups)
6. [Unused / orphaned widgets](#6-unused--orphaned-widgets)
7. [Data model reference](#7-data-model-reference)
8. [Business rules the UI depends on](#8-business-rules-the-ui-depends-on)
9. [Known issues & revamp notes](#9-known-issues--revamp-notes)

---

## 1. App overview

| Item | Value |
|---|---|
| Product | Point-of-sale and operations dashboard for a gaming café ("BOOTCAMP") |
| Platform | Flutter web (desktop-first; also builds for macOS/Windows/Linux) |
| State | `provider` (ChangeNotifier). `flutter_bloc` is in pubspec but unused |
| Backend | Firebase Firestore (+ Firebase Auth, not enforced) |
| Environments | `dev_` prefixed collections in debug, plain names in release ([environment.dart](lib/core/config/environment.dart)); a "DEV" corner banner shows in dev |
| Navigation | One `MainLayout` scaffold. Sections swap via `NavigationProvider` (no URL routes; `RouteGenerator` exists but is unused) |
| Roles | `admin` and `receptionist`. Receptionist cannot see Reports, Expenses, or Settings. There is **no UI to switch role** (`toggleRole()` is never called) |
| Libraries | `fl_chart` (charts), `pdf` + `printing` (PDF export), `audioplayers` + `flutter_tts` (alerts), `iconsax_flutter` (icons), `intl` |

### Screen map

```
MainLayout
├── SlimSidebar (72px, icon-only)
├── TopBar (64px, breadcrumb)
└── Body (switches on AppSection)
    ├── Dashboard          (all roles)
    ├── Devices            (all roles)
    ├── Sessions           (all roles)
    ├── Reports            (admin only)
    ├── Expenses           (admin only)
    └── Settings           (admin only)

LoginScreen ── exists but never shown
```

---

## 2. Global shell

Files: [app.dart](lib/app.dart), [billing/widget/widgets.dart](lib/features/billing/widget/widgets.dart)

### 2.1 SlimSidebar

- 72px wide, white background, 1px right border.
- **Top:** 40×40 logo tile (`assets/images/IMG_8532.PNG`, radius 12).
- **Nav items** (44×44 icon buttons, radius 14, tooltip on hover):

| Order | Icon (Iconsax) | Tooltip | Section | Visible to |
|---|---|---|---|---|
| 1 | `home` | Dashboard | dashboard | all |
| 2 | `monitor` | Devices | devices | all |
| 3 | `play` | Sessions | sessions | all |
| 4 | `chart` | Reports | reports | admin |
| 5 | `wallet` | Expenses | expenses | admin |
| bottom | `setting` | Settings | settings | admin |

- The active item is a near-black pill (`#1A1A2E`) with a white icon. Inactive items are gray icons with no background. The background change animates over 200ms.
- Active and inactive states use the same icon (no filled variant).

### 2.2 TopBar

- 64px tall, white, 1px bottom border, 28px horizontal padding.
- Content: `home icon › {Section Title}` breadcrumb only. The right side is empty (a `Spacer` with nothing after it).
- Has no user avatar, search, notifications, or logout.

---

## 3. Design tokens in use

From [colors.dart](lib/core/constants/colors.dart):

| Token | Hex | Use |
|---|---|---|
| primary | `#3B82F6` | Buttons, accents, table headers |
| primaryLight | `#DBEAFE` | Pills/badges |
| background | `#F0F1F3` | App background (screens override with `#F3F4F6`) |
| surface | `#FFFFFF` | Cards |
| surfaceHover | `#F5F6F8` | — |
| surfaceLight | `#F9FAFB` | Inputs |
| sidebarActive | `#1A1A2E` | Active nav pill |
| textPrimary | `#1A1A2E` | |
| textSecondary | `#6B7280` | |
| textMuted | `#9CA3AF` | |
| success / warning / error | `#22C55E` / `#F59E0B` / `#EF4444` | |
| border | `#E5E7EB` | |

Recurring patterns:
- **Card:** white, radius 20, shadow `black @ 2%`, blur 10–20, y-offset 4.
- **Page:** padding 32, title 28px bold with −0.5 letter spacing, subtitle 14px muted.
- **Font:** `Inter` (declared in the theme but not bundled in assets).
- **Hard-coded colors** outside the tokens: Material `Colors.green/orange/red/grey/blue`, chart colors `#00B894` and `#FF7675`, the expense pie palette, and the Login screen's dark palette.

### Shared component: `ReferenceStatCard`
White card, padding 24, radius 20.
- Row 1: title (13px, secondary) on the left, a decorative `crop_free` icon on the right.
- Row 2: a circled outline icon, then the value (28px bold, scales down to fit).

It is used on every screen's KPI row.

---

## 4. Screens

### 4.1 Dashboard

File: [billing/presentation/dashboard.dart](lib/features/billing/presentation/dashboard.dart)
Data: `ReportsProvider.loadReports(from: Jan 1 this year, to: now)`, `SessionProvider`, `SettingsProvider`.

**Layout (scrollable, padding 32, background `#F3F4F6`):**

```
┌───────────────────────────────────────────────────────────────┐
│ [🔔] Dear Manager                                [View Detail] │  AlertBanner
│      We have observed a total revenue of ₹X generated today…   │
└───────────────────────────────────────────────────────────────┘
┌──────────────┐┌──────────────┐┌──────────────┐┌──────────────┐
│Total Revenue ││Active Sessns ││Completed Sess││ Net Profit   │  4 × StatCard
└──────────────┘└──────────────┘└──────────────┘└──────────────┘
┌──────────────────────────────┐┌───────────────────────────────┐
│ On Going Task  (flex 12)     ││ Weekly Payments Overview (10) │
│  (recent sessions list)      │├───────────────────────────────┤
│                              ││ Screen Time Usage             │
└──────────────────────────────┘└───────────────────────────────┘
```

#### Components

**A. AlertBanner**
- Black circular bell icon, the title "Dear Manager", and the body text "We have observed a total revenue of **{todayRevenue}** generated today across all consoles."
- The "View Detail" button (primary, pill-shaped) does nothing (`onPressed: () {}`).

**B. KPI row** (4 `ReferenceStatCard`s)

| Title | Value source | Icon |
|---|---|---|
| Total Revenue | `reports.totalRevenue` (year to date) | `receipt_long` |
| Active Sessions | `sessionProvider.sessions.length` (live) | `people_outline` |
| Completed Sessions | `reports.completedSessionsToday` | `check_circle_outline` |
| Net Profit | `reports.netProfit` (revenue − expenses) | `account_balance_wallet_outlined` |

**C. "On Going Task" (`ReferenceRecentActivityWidget`)**
- Header: a play icon, the title "On Going Task", and decorative search and filter icons that do nothing.
- Subtitle: "Recent gaming sessions layout overview."
- Rows show all sessions in the report range, sorted by `endTime` descending, 5 per page. Each row has:
  - A black circle avatar showing the device's first letter.
  - The device name in bold, with the game below it.
  - Status: `Paid` or `Pending`.
  - Duration (e.g. `1h 30m`).
  - Price (`₹100`).
- Pagination: `← Previous | Page X of Y | Next →`, shown only when there is more than one page.
- Empty state: "No activity logged yet".

**D. "Weekly Payments Overview" (`PaymentsChart`)**
- This is a table, not a chart, despite the name.
- Blue header bar with the title and a pill showing "Total: ₹X".
- Columns: Day | Revenue. Rows read like `📅 Monday, Nov 3 → ₹1,200`. Rows alternate in color, 5 per page.
- Empty state: a receipt icon and "No payment data available".

**E. "Screen Time Usage" (`ScreenTimeChart`)**
- Also a table. Blue header with the title and "Total: Xh Ym".
- Columns: Console | Total Time. The data is today's play time per console.
- Empty state: a timer icon and "No screen time recorded today".

---

### 4.2 Devices

File: [device_management/presentation/device_management.dart](lib/features/device_management/presentation/device_management.dart)
Data: `DeviceProvider` (live Firestore stream).

**Layout:**

```
Device Management                         [🎮 Manage Games] [+ Add Device]
N devices • M active
┌──────────────┐┌──────────────┐┌──────────────┐
│Total Devices ││Active Devices││ Maintenance  │
└──────────────┘└──────────────┘└──────────────┘
┌─────────────────────────────────────────────────────────────┐
│ Device (2)      │ Available Games (5)            │ Actions (2)│
├─────────────────────────────────────────────────────────────┤
│ [icon] PS5-01   │ [FIFA 25] [GTA V] [COD]        │ [✏️]       │
└─────────────────────────────────────────────────────────────┘
```

#### Components
- **Header buttons**
  - "Manage Games" (outlined, primary) opens [ManageGamesDialog](#55-managegamesdialog--global-game-library).
  - "Add Device" (filled primary with a glow) opens [AddConsoleDialog](#51-addconsoledialog--add-device).
- **KPI row:** Total Devices (`devices_other`), Active Devices (`play_circle_outline`, status = running), Maintenance (`build_circle_outlined`).
- **Table**
  - Header row has a light primary tint and rounded top corners.
  - Device cell: a type icon tile plus the name. Icons by type:
    - PS5/PS4: `videogame_asset`
    - Xbox: `sports_esports`
    - PC: `computer`
    - Switch: `videogame_asset_outlined`
  - Available Games cell: a wrap of game chips (primary 10% fill, 6px radius). Shows "No games" when the list is empty.
  - Actions cell: one edit button that opens [EditConsoleDialog](#52-editconsoledialog).
  - Row hover: light tint and a bolder name.
- **Commented-out columns** (Timer, Payment, Status, Start/Stop) were moved to the Sessions screen.
- **Not on this screen:** delete, maintenance toggle, and status column. Those live in the Sessions action menu.
- No empty state when there are zero devices (the table is just blank).

---

### 4.3 Sessions (Playtime Management)

File: [device_management/presentation/session_management.dart](lib/features/device_management/presentation/session_management.dart)
Data: `SessionProvider` (running sessions stream, ticks every 1s), `DeviceProvider`, `SettingsProvider`.

This is the **main operational screen**. Staff spend most of their time here.

**Layout:**

```
Playtime Management                         [🔊 Sound On] [+ Add Device]
┌──────────────┐┌──────────────┐┌──────────────┐
│Active Sessns ││Open Sessions ││ Ending Soon  │
└──────────────┘└──────────────┘└──────────────┘
┌──────────────────────────────────────────────────────────────────────────┐
│Device(3)│Running Games(2)│Timer(2)│Price(2)│Payment(2)│Status(2)│Actions(2)│
├──────────────────────────────────────────────────────────────────────────┤
│[🎮] PS5-01│ [FIFA 25]   │●12:30 ▓▓░│ [₹100] │ GPay    │[✓ Paid] │ [⋮]      │
│  ⚠ Payment is not yet completed. Kindly confirm payment before ending…   │ ← only if unpaid
└──────────────────────────────────────────────────────────────────────────┘
```

#### Header
- **Sound toggle chip:** "Sound On" (green, `volume_up`) or "Sound Off" (grey, `volume_off`). Turns the end-of-session chime and voice on or off.
- **"Add Device"** opens [AddConsoleDialog](#51-addconsoledialog--add-device). It also unlocks web audio.

#### KPI row

| Title | Logic | Icon |
|---|---|---|
| Active Sessions | count of running sessions | `play_circle_outline` |
| Open Sessions | running sessions with no `endTime` (open-ended) | `timer_outlined` |
| Ending Soon | remaining time > 0 and ≤ `warningThreshold` minutes | `warning_amber_rounded` |

#### Table: one row per **device**, not per session

| Column | Content |
|---|---|
| Device | Controller icon tile + name |
| Running Games | Chip with the session's game. Shows `FREE` (green chip) when idle and `MAINTENANCE` when the device is in maintenance |
| Timer | A glowing dot (orange under 5 min, otherwise red), the remaining time in tabular figures, and a 4px progress bar (orange under 5 min, otherwise primary). Shows `-` when idle |
| Price | Green pill `₹100`, or `-` |
| Payment | `GPay` / `Cash` / `-` |
| Status | `✓ Paid` (green), `⏱ Pending` (orange), `🔧 Maintenance` (grey), or the red **`ALERT`** badge when the session has just ended. Empty when free |
| Actions | Red "clear alert" bell button (only during an alert) + the `⋮` popup menu |

**Row states**
- Hover: light primary tint.
- **Alert:** red 5% background and a red border. This lasts until the "Clear Alert" button is pressed or a new session starts.
- **Unpaid session:** an orange warning strip spans the full width under the row: "Payment is not yet completed. Kindly confirm payment before ending this session manually".

#### Actions popup menu (`⋮`)
White card, radius 16. Each item has a tinted icon square and a label.

| Item | Shown when | Effect |
|---|---|---|
| ▶ Start Session (green) | no session and not in maintenance | Opens [StartSessionDialog](#53-startsessiondialog). On web it also asks for notification permission and unlocks audio |
| ■ Stop Session (red) | session running | `stopSession` (no confirmation) |
| ⏱ Extend Time (blue) | session running | Opens [Extend Session dialog](#54-extend-session-dialog) |
| — divider — | | |
| ✏ Edit Console | always | [EditConsoleDialog](#52-editconsoledialog) |
| ✓ Available (green) | device in maintenance | set status to free |
| 🔧 Maintenance (orange) | device not in maintenance | set status to maintenance |
| 🗑 Delete Device (red) | always | **deletes immediately, with no confirmation** |

#### Background behaviour (no UI of its own, but it drives UI)
- When a timed session reaches 0:
  1. The device is added to the alert set (red row and ALERT badge).
  2. A notification is queued. On web this is a browser `Notification`; on desktop it is a native notification: "Session Ended — {device} • {game} time is over. Please confirm."
  3. The session is **auto-stopped** in Firestore.
  4. If the session was unpaid, the [Session Finished popup](#56-session-finished-popup) opens after the stop.
  5. Audio queue: a chime, a 1.5s pause, then TTS saying "{device} session is completed!" (en-GB). Alerts play one after another, 800ms apart.
- When the tab is hidden on web, a near-silent heartbeat sound plays every 25s to keep the audio context alive.

#### Missing states
- No empty state when there are no devices.
- No loading state.

---

### 4.4 Reports & Analytics

File: [reports/presentation/reports_screen.dart](lib/features/reports/presentation/reports_screen.dart)
Data: `ReportsProvider.loadReports(from: Jan 1 this year, to: now)`. **Admin only.**

**Layout (scrollable):**

```
Reports & Analytics                               [🧾 Transactions] [⬇ Export]
Financial overview and expense tracking
┌──────────────┐┌──────────────┐┌──────────────┐
│Total Revenue ││Total Expenses││  Net Profit  │
└──────────────┘└──────────────┘└──────────────┘
┌───────────────────────────────────────┐ ┌──────────────────┐
│ Daily Revenue & Expenses (Last 14 Days)│ │ Revenue by Console│  360px
│ [grouped bar chart]  ● Revenue ● Exp.  │ │  PS5-01    ₹4,200 │
│                              (h 380)  │ └──────────────────┘
├───────────────────────────────────────┤ ┌──────────────────┐
│ Expense Breakdown                      │ │ Revenue by Game   │
│ [pie chart] + legend list   (h 390)   │ │  FIFA 25   ₹3,100 │ (top 5)
└───────────────────────────────────────┘ └──────────────────┘
```

#### Components
- **Header buttons**
  - "Transactions" (primary tint) jumps to the Expenses section.
  - "Export" (green) generates a PDF and opens the browser print dialog. A "PDF generated successfully" snackbar follows.
- **KPI row:** Total Revenue, Total Expenses, Net Profit (all year to date).
- **Daily Revenue & Expenses (Last 14 Days):** `fl_chart` grouped `BarChart` with two bars per day. Revenue is `#00B894` and expenses `#FF7675`. Day labels on the x-axis. Legend below.
- **Expense Breakdown:** `PieChart` by category. Slices are labelled with percentages; next to the chart is a legend list of category and amount.
  - Colors: rent `#6C5CE7`, maintenance `#00B894`, electricity `#FF7675`, wifi `#FDCB6E`, otherwise blueGrey.
  - The currency is hard-coded to `₹` here.
- **Revenue by Console:** a scrollable list (max 300px) of device name and green amount. When empty it shows the plain text "No session data available" with no card around it.
- **Revenue by Game:** the top 5 games with dividers. Empty state: "No game data".

#### PDF export content ("Gaming Center - Financial Report")
1. Header: title and "Generated on: {date}" with a purple underline.
2. Financial Summary: Total Revenue, Total Expenses, Net Profit.
3. Monthly Revenue & Expenses table: Month | Revenue | Expenses | Profit.
4. Revenue by Console table.
5. Detailed Expenses table: Date | Category | Description | Amount.
6. Footer: "This report is system-generated and does not require a signature."

#### Dead code / gaps
- The `selectedPeriod` dropdown values (This Month / Last Month / Last 3 Months / Last 6 Months / This Year) are defined but **never rendered**. The date range is fixed to year to date.
- `_buildExpensesList` is commented out.

---

### 4.5 Expenses & Income

File: [expenses/presentation/expense_screen.dart](lib/features/expenses/presentation/expense_screen.dart)
Data: `ExpenseProvider` (Firestore). **Admin only.**

**Layout:**

```
Expenses & Income                                       [+ Add Transaction]
Track your shop's financial health (Rent, Electricity, etc.)
┌──────────────┐┌──────────────┐┌──────────────┐
│ Total Income ││Total Expenses││  Net Profit  │
└──────────────┘└──────────────┘└──────────────┘
[🔍 Search transactions...                    ] [All Types ▾]
┌─────────────────────────────────────────────────────────────┐
│ (↓) Month Rent                          - ₹15,000     [🗑]  │
│     Rent • Nov 1, 2026                   description         │
└─────────────────────────────────────────────────────────────┘
```

#### Components
- **"Add Transaction"** (primary) opens [AddTransactionDialog](#57-addtransactiondialog).
- **KPI row:** Total Income, Total Expenses, Net Profit. These are computed from this ledger only and do not include session revenue.
- **Filters**
  - Search box (matches title/category).
  - Type dropdown: All Types / Income / Expense.
- **List** (`ListTile` rows in a white card):
  - Leading circle: green `↑` for income, red `↓` for expense.
  - Title in bold, with `{category} • {MMM d, yyyy}` below it.
  - Trailing: a signed amount (`+ ₹X` green, `- ₹X` red) with the description underneath in 10px muted text.
  - Delete icon: **deletes immediately, with no confirmation**.
- Empty state: "No transactions found."
- **There is no edit**, although `updateExpense` exists in the service.

---

### 4.6 Settings

File: [settings/presentation/settings_screen.dart](lib/features/settings/presentation/settings_screen.dart)
Data: `SettingsProvider` (single doc `settings/global_config`). **Admin only.**

**Layout (two equal columns):**

```
Application Settings
Configure your gaming center rules, pricing, and preferences.
┌──────────────┐┌──────────────┐┌──────────────┐
│ Store Name   ││Pricing Pairs ││ Alarm Status │
└──────────────┘└──────────────┘└──────────────┘
┌──────────────────────────┐  ┌──────────────────────────────┐
│ Store Configuration      │  │ Custom Pricing Models        │
│  Shop Name   [_______]   │  │ [Standard][VR][Car Racing]   │
│  Currency    [_______]   │  │ Current Standard Pricing…    │
│  [Save Changes]          │  │  30 mins   ₹100   [🗑]       │
├──────────────────────────┤  │ Add New Standard Pricing Pair│
│ Notifications            │  │  [Duration(min)] [Amount] [+]│
│  End Session Alarm  (●)  │  ├──────────────────────────────┤
│  Warning Threshold: 5m   │  │ Expense Categories           │
│  [——●————————] slider    │  │  (Rent×)(Electricity×)…      │
├──────────────────────────┤  │  [New Category]  [+]         │
│ ⚠ Danger Zone            │  └──────────────────────────────┘
│  [Reset All Data]        │
└──────────────────────────┘
```

#### Components
- **KPI row:** Store Name (or "Not set"), Pricing Pairs (total count across categories), Alarm Status (On/Off).
- **Store Configuration card**
  - Shop Name (hint "e.g. Pro Gaming Center").
  - Currency Symbol (hint "e.g. ₹ or $").
  - "Save Changes" shows the snackbar "General settings saved".
- **Notifications card**
  - `SwitchListTile` "End Session Alarm": "Play a sound when a timer hits zero." This setting is stored, but the Sessions screen uses its own local Sound toggle instead.
  - "Warning Threshold: Nm": "Notify before session ends." Set with a slider.
- **Danger Zone card**
  - Red-styled card with the text "Reset the app to a fresh state by removing all backend data." and a "Reset All Data" button that opens the [Reset dialog](#58-reset-all-data-dialog).
- **Custom Pricing Models card**
  - Category tabs: Standard / VR / Car Racing (pill tabs).
  - "Current {cat} Pricing Pairs" list: `{N} mins` and `₹amount` (green), with a delete button. Empty state: "No pricing pairs for this category."
  - "Add New {cat} Pricing Pair": Duration (min) + Amount + add button.
  - A duration of 0 creates an **"Open Time"** option (billed per second).
- **Expense Categories card**
  - Deletable chips plus a "New Category" input and add button.
  - Defaults: Rent, Electricity, Maintenance, Staff, Other.

---

### 4.7 Login (built, not wired)

File: [auth/presentation/authentication.dart](lib/features/auth/presentation/authentication.dart)

**Not reachable.** `App.home` is `MainLayout`, so the app opens straight to the dashboard with no authentication.

```
        (dark bg #0F1220)
   ┌──────────────────────────┐   card #1B1E36, 420px, radius 16
   │          (logo)          │   80px circle
   │         BOOTCAMP         │
   │ Login to manage devices… │
   │ [Email               ]   │   fill #25284A
   │ [Password            ]   │
   │ [        Login        ]  │   #6C63FF
   │ ────────── OR ────────── │
   │ [G  Continue with Google]│
   └──────────────────────────┘
```

- Email/password sign-in via `AuthService.signInWithEmail`, plus Google Sign-In.
- Validation: the snackbar "Please enter email and password". Failures show "Login failed: …" or "Google Sign-In failed: …".
- On success it navigates to a bare `DashboardScreen`, **without** the `MainLayout` shell. This is a bug if the screen is ever enabled.
- Visual style is a dark theme that does not match the rest of the light app.
- Has no sign-up, forgot-password, role selection, or logout anywhere.

---

## 5. Dialogs & popups

### 5.1 AddConsoleDialog: Add Device
File: [device_management/widget/widgets.dart](lib/features/device_management/widget/widgets.dart). Opened from Devices and Sessions. Width 500, radius 24. **Two steps:**

**Step 1: "Select Platform".** A 3×2 grid of type cards: PS5, Xbox X, Gaming PC, Switch, PS4, Other. Tapping a card goes to step 2 and pre-fills a name prefix (PS5 / PS4 / XBX / XBS / NSW / DEV).

**Step 2: "Configure Device"** (back arrow in the header)
- "Device Name / ID" text field and a **Qty** dropdown (1, 2, 3, 4, 5, 10).
- "Games List" with a "+ New Global Game" link that opens a nested "Add New Global Game" mini-dialog (Game Name → Cancel / Add Game).
- "Select games" dropdown from the global library. Picking an entry toggles it.
- Selected games appear as deletable chips.
- Submit button: "Add Device" or "Add N Devices", with a spinner while saving.
- **Bulk naming:** `PS5-01` with Qty 3 creates PS5-01, PS5-02, PS5-03.

### 5.2 EditConsoleDialog
- Title "Edit Console". "Console Name" field.
- "Games List" section with "+ New Global Game", a games dropdown, and chips (same as Add).
- Button: "Update Console".
- Device type cannot be changed.

### 5.3 StartSessionDialog
Opened from the Sessions menu. Max width 500, radius 24.

- **Header:** blue gradient, play icon, "Start Gaming Session", device name, and a close button.
- **Pricing Mode:** three toggle cards (Standard 🎮, VR 👁, Car Racing 🚗). The mode is auto-set from the chosen game's category.
- **Select Duration & Pricing:** chips built from the category's pricing in Settings, sorted by duration.
  - Each chip shows a label (`30 min` / `1 hour` / `2 hours` / **`Open Time`** for 0) and its price.
  - If the category has no pricing: "No pricing rules found for {cat} in settings."
- **Choose Game:** dropdown limited to the device's `availableGames`. Defaults to the first one.
- **Payment Method:** two cards, GPay (blue, phone icon) and Cash (green, wallet icon).
- **Payment Status:** Paid / Pending radio cards (Pending by default).
- **Summary box:** "Total Amount ₹X" with a PAID/PENDING badge.
- **Footer:** Cancel | "Start Session" (with a spinner).
- Has no customer name or phone field.

### 5.4 Extend Session dialog
Inline in the Sessions screen. Max width 520.

- **Header:** blue gradient, timer icon, "Extend Session", "Add extra play time to {device}".
- **Current session card:** "CURRENT SESSION {device} - {game}" and "REMAINING mm:ss".
- "Select extension duration": three cards, **+30 min / +1 hour / +2 hours**.
- "New total time:" shows "+N minutes". This is misleading because it shows the added time, not the new total.
- Footer: Cancel | "Confirm Extension".
- ⚠ The extension price is **hard-coded** (30→₹100, 60→₹200, 120→₹400) in `SessionProvider.extendPricing`. It ignores Settings and is not shown in the dialog.
- ⚠ The barrier color is the opaque app background, so the screen behind disappears.

### 5.5 ManageGamesDialog: Global Game Library
- Title "Global Game Library", subtitle "Add or remove titles available to all devices."
- Add row: "Enter game name" field, category icon toggles (Standard / VR / Car Racing), and an "Add" button.
- "Global Games Collection" list: the name, a category badge (only when not Standard), and a delete icon (deletes **with no confirmation**).
- Empty state: "No games added yet."

### 5.6 Session Finished popup
Opens automatically when an **unpaid** timed session expires.

- 380px card with a red→orange gradient header, a `timer_off` icon, and "Session Finished".
- Body: the device name, "Game: {game}", and an orange pill "Time limit reached".
- One "OK, Got it" button. The popup cannot be dismissed by tapping outside it.
- Has no button for collecting payment or marking the session paid.

### 5.7 AddTransactionDialog
Standard `AlertDialog`, title "Add Transaction", radius 15.

- Type toggle: **Expense** (red) | **Income** (green).
- "Title (e.g. Month Rent)" is required.
- "Amount (₹)" must be greater than 0.
- "Category" dropdown from the Settings categories. The default is Maintenance, and the fallback list contains "Maintenance" twice.
- "Description (Optional)".
- Cancel | "Save Transaction".
- **There is no date picker**, so the date is always "now".

### 5.8 Reset All Data dialog
- Title "Reset All Data". Body: "This will permanently delete all devices, sessions, games, expenses, and settings." then "Type RESET to confirm."
- Text field (hint `RESET`). "Delete All Data" is enabled only when the field matches.
- Snackbars: "All data cleared. App reset complete." or "Reset failed. Please try again."

### 5.9 Snackbars (all)
| Text | Where |
|---|---|
| General settings saved | Settings |
| All data cleared. App reset complete. / Reset failed. Please try again. | Settings → Reset |
| PDF generated successfully | Reports → Export |
| Please enter email and password / Login failed: … / Google Sign-In failed: … | Login |

---

## 6. Unused / orphaned widgets

These exist in code but are never rendered. Drop them or bring them back during the revamp.

| Widget | File | Notes |
|---|---|---|
| `LoginScreen` | auth/presentation/authentication.dart | See §4.7 |
| `GamingFooter` | billing/widget/gaming_footer.dart | Dark footer: "BOOT CAMP / Console Management Dashboard"; CONTACT US (Mumbai, Maharashtra), BUSINESS HOURS (Mon–Fri 10AM–11PM, Sat–Sun 9AM–12AM), QUICK LINKS (About Us, Services, Privacy Policy, Terms & Conditions), social icons, a pulsing status dot |
| `PaymentStatusChip` | device_management/widget/widgets.dart | PAID/PENDING chip |
| `ActionButtons`, `IconBtn` | device_management/widget/widgets.dart | Stop / Maintenance / Delete icon buttons (old table design) |
| `RouteGenerator`, `AppRoutes` | app.dart | Named routes for login/dashboard/devices/reports/billing/settings, none used |
| `SessionProvider.migrateSession` | providers + service | "Move session to another device" is fully implemented in the backend with **no UI** |
| Reports period selector | reports_screen.dart | `periods` list defined, never shown |

---

## 7. Data model reference

Firestore collections (prefixed with `dev_` in debug):

| Collection | Model | Key fields |
|---|---|---|
| `devices` | `DeviceModel` | name, status (free/running/maintenance as int), type (ps5/ps4/xboxSeriesX/xboxSeriesS/pc/nintendoSwitch/other as int), availableGames[] |
| `sessions` | `SessionModel` | deviceId, deviceName, game, startTime (ms), endTime (ms, null = open), duration (s), paymentMethod, isPaid, price, status (running/completed) |
| `games` | `GameModel` | name, category (Standard / VR / Car Racing) |
| `expenses` | `ExpenseModel` | title, amount, category, date, description, type (income/expense) |
| `settings/global_config` | `SettingsModel` | pricing `{category: {seconds: amount}}`, currencySymbol (₹), shopName, expenseCategories[], enableAlarm, warningThreshold (min) |

Default pricing when none is saved:
- Standard: 30m ₹100, 1h ₹150, 2h ₹200
- VR: 30m ₹200, 1h ₹350
- Car Racing: 30m ₹250, 1h ₹450

---

## 8. Business rules the UI depends on

- **Fixed session** (duration > 0): the customer pays the full booked price even if they stop early.
- **Open session** (duration 0, "Open Time"): the price is calculated per second when the session stops, at a base of ₹100 per 30 min (`calculatePlayedPrice` defaults).
- **Extend:** adds minutes to `endTime` and adds the hard-coded extension price.
- **Auto-stop:** a timed session is stopped automatically at 0. Unpaid sessions also trigger the Session Finished popup.
- **Device status** is set by sessions: starting a session sets the device to running, and stopping sets it back to free.
- **Role gating:** `NavigationProvider.setSection` blocks receptionists from Reports, Expenses, and Settings.

---

## 9. Known issues & revamp notes

Things to fix or decide while redesigning:

**Navigation / auth**
- [ ] No authentication gate. Login exists but is unused, and there is no logout.
- [ ] No role switcher or user identity anywhere. The TopBar right side is empty.
- [ ] No URL routing, so browser back/forward and deep links don't work.

**Responsiveness**
- [ ] Every screen uses fixed `Row`s of 3–4 stat cards and wide tables, with no breakpoints. The app breaks on tablet and mobile widths.
- [ ] The Devices table uses `MediaQuery.width - 48` inside a horizontal scroll, which ignores the sidebar width.

**Consistency**
- [ ] Two "Add Device" entry points (Devices and Sessions).
- [ ] Device management actions are split: edit is on Devices; delete and maintenance are only in the Sessions menu.
- [ ] The Login screen is dark-themed; the rest of the app is light.
- [ ] Hard-coded `₹` in the expense breakdown chart and the `GPay`/`Cash` labels.
- [ ] Material colors (`Colors.green/orange/red`) are used instead of `AppColors.success/warning/error`.
- [ ] The `Inter` font is referenced but not bundled.

**Missing confirmations (destructive actions)**
- [ ] Delete Device, Stop Session, Delete Game, and Delete Transaction all fire immediately.

**Dead or misleading UI**
- [ ] Dashboard "View Detail" button does nothing.
- [ ] Dashboard search and filter icons on "On Going Task" do nothing.
- [ ] "Weekly Payments Overview" and "Screen Time Usage" are tables, not charts.
- [ ] "Completed Sessions" counts today only, but sits next to "Total Revenue", which is year to date.
- [ ] The Extend dialog's "New total time" shows only the added minutes, and the extension price is not shown.
- [ ] The Settings "End Session Alarm" toggle is separate from the Sessions "Sound On/Off" toggle.
- [ ] The Reports period filter is not rendered (the range is fixed to year to date).

**Missing features worth considering**
- [ ] Move session to another device (the backend exists: `migrateSession`).
- [ ] Mark a session as paid after it has started, e.g. from the Session Finished popup or the row.
- [ ] Edit a transaction, and pick a date when adding one.
- [ ] Customer name or phone on a session.
- [ ] Session history / logs screen (completed sessions are only visible on the Dashboard list).
- [ ] Empty and loading states for the Devices and Sessions tables.
- [ ] Configurable extension pricing in Settings.
