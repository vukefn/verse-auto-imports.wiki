# Status Bar Menu

The status bar menu is the fastest way to change how the extension behaves without opening settings. It is the surface most of the [Toggle Settings](Commands#toggle-settings) commands also drive.

## Table of Contents

- [Opening the Menu](#opening-the-menu)
- [Quick Actions](#quick-actions)
- [General](#general)
- [Import Behavior](#import-behavior)
- [Path Conversion](#path-conversion)
- [Experimental](#experimental)
- [Utilities](#utilities)
- [Where Changes Are Saved](#where-changes-are-saved)

---

## Opening the Menu

Look for **Verse Auto Imports** in the VS Code status bar, at the bottom of the window, and click it. While a snooze is running the same item shows a countdown — **Verse Auto Imports (4:12)** — so the status bar tells you auto-import is paused without opening anything.

You can also run **Verse Auto Imports: Show Quick Menu** from the Command Palette.

If the item is missing entirely, the extension has not activated; see [Troubleshooting](Troubleshooting#extension-not-working).

---

## Quick Actions

| Item | What it does |
|------|--------------|
| **Optimize Imports** | Sorts and organizes the imports in the current file |

---

## General

| Item | What it does |
|------|--------------|
| **Auto Import** | Turns automatic importing on or off. The row's description reads `Enabled`, `Disabled`, or `Snoozed (M:SS)` |
| **Snooze** | Pauses auto-imports for 5 minutes. Shown only when no snooze is running |
| **Add 5 Minutes** | Extends a running snooze. Shown only while one is active |
| **Cancel Snooze** | Resumes auto-imports immediately. Shown only while one is active |

The Auto Import row distinguishes **Disabled** from **Snoozed** deliberately. A snooze does not switch the setting off, so a row reading `Enabled` while imports were suppressed would be misleading — see [Commands](Commands#auto-import-control) for how snoozes are held.

---

## Import Behavior

| Item | What it does |
|------|--------------|
| **Preserve Import Locations** | Keep imports where they are, or consolidate them at the top |
| **Sort Imports Alphabetically** | Rank-based sorting on or off. See [Import Order Is Semantic](Features#import-order-is-semantic) for why this is not plain alphabetical |
| **Import Grouping** | Opens a submenu: **No Grouping**, **Digest First**, or **Local First** |
| **Dot Syntax (using.)** | Switches between `using { /Path }` and `using. /Path` |

---

## Path Conversion

| Item | What it does |
|------|--------------|
| **Path Conversion Helper** | Shows or hides the CodeLens actions above import statements |
| **CodeLens Visibility** | Opens a submenu: **Hover Only** or **Always Visible** |

---

## Experimental

| Item | What it does |
|------|--------------|
| **Use Digest Files** | Enables digest-based suggestions for unknown identifiers |

Digest lookup is opt-in and may not always suggest accurately. The related `experimental.unknownIdentifierResolution` strategy is not in this menu; set it in [Configuration](Configuration#experimental-features).

---

## Utilities

| Item | What it does |
|------|--------------|
| **View Output Logs** | Opens the extension's output channel |
| **Export Debug Logs** | Writes the buffered debug log to a file. The row shows how many entries are buffered |
| **Open Extension Settings** | Opens Settings filtered to `verseAutoImports` |

---

## Where Changes Are Saved

Every toggle and submenu choice in this menu writes to your **user** settings, not workspace settings. A change made here follows you into every project.

To set something for one project only, edit that workspace's `.vscode/settings.json` directly, or use the Workspace tab in the Settings UI. See [Configuration](Configuration) for the full list of settings and their defaults.

The cache commands are not in this menu at all — **Rebuild**, **Clear** and **Show Cache Status** are Command Palette only, listed under [Cache Management](Commands#cache-management).
