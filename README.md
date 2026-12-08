# ⏳ Simple Calendar

A lightweight edition of [World Calendar](https://github.com/wertyqazx/ai-dungeon-world-calendar) for AI Dungeon. Keep track of your adventure's date and season, skip time, and keep the AI aware of the passage of time.

## Features

- Persistent date and automatic seasonal tracking (Northern Hemisphere calendar seasons).
- Time skips in days, weeks, months, and years, including combined durations.
- Overnight transitions, confirmation for long skips, and undo.
- Manual date and era editing, plus configurable start date and auto-skip limit.

Unlike World Calendar, Simple Calendar does not track weather, locations, travel, holidays, or scheduled events. Ordinary story actions do not advance the calendar automatically.

## Installation

Open your scenario's scripting editor in AI Dungeon. Choose one edition and paste its four files into the corresponding tabs.

| Script tab | Simple Calendar only | Simple Calendar with Inner Self and Auto-Cards |
| --- | --- | --- |
| Library | [`library.js`](standalone/library.js) | [`library.js`](scripts/library.js) |
| Input | [`input.js`](standalone/input.js) | [`input.js`](scripts/input.js) |
| Context | [`context.js`](standalone/context.js) | [`context.js`](scripts/context.js) |
| Output | [`output.js`](standalone/output.js) | [`output.js`](scripts/output.js) |

Save the scripts and start a new adventure. The [standalone edition](standalone/) only creates the calendar Story Card. The [bundled edition](scripts/) includes Inner Self v1.0.2 and Auto-Cards v1.1.3, both disabled by default.

## Commands

Enter commands in **Story**, **Do**, or **Say**. Type the command directly, for example `:skip 3 days`.

| Command | Description |
| --- | --- |
| `:date` | Display the current date and the season when enabled. |
| `:skip night` | Advance to the next morning. |
| `:skip 5 days` | Advance five days. |
| `:skip 2 weeks` | Advance two weeks. |
| `:skip 3 months` | Advance three months. |
| `:skip 1 year` | Advance one year. |
| `:skip 1 year 2 months 3 days` | Combine units. |
| `:yes` / `:no` | Confirm or cancel a pending skip. |
| `:undo` | Revert the latest skip within three actions. |
| `:calendar help` | Show command help. |

Skips of seven days or fewer execute immediately by default. Longer skips require confirmation.

## Configuration

Before starting a new adventure, edit the `WorldCalendarSettings` object at the top of your edition's Library script.

```js
globalThis.WorldCalendarSettings = {
  START_DATE: { year: 2000, month: 1, day: 1 },
  ERA: "AD",
  CALENDAR_CARD_TITLE: "Simple Calendar",
  MAX_SKIP_YEARS: 1000,
  AUTO_SKIP_LIMIT_DAYS: 7,
  SEASONS_ENABLED: true
};
```

Set `SEASONS_ENABLED: false` to disable seasons by default in new adventures and on cards that lack a valid `Seasons` setting. An explicit `Seasons: true` or `Seasons: false` in the card's Description overrides this default.

In an adventure, open the `Simple Calendar` Story Card in the `Calendar` category and edit the `Date:` line in its Entry to change the date or era. For example, `Date: 25 November 2026 AE` or `Date: 25 November 2026 Age of Stars`. To change just the era, keep the day, month and year unchanged and replace the era name. If you omit the era (e.g. `Date: 2026-11-25`), the current era is preserved. Era names are labels and do not change calendar arithmetic. The season is calculated automatically.

Edit the card's Description to change `Enabled` or `Auto-Skip Limit`.

Set `Hemisphere: South` in the Description to use Southern Hemisphere seasons. The default is `Hemisphere: North`. Set `Seasons: false` to omit the season from the card Entry, `:date`, and the calendar context sent to the AI. Set `Seasons: true` to restore seasons for the selected hemisphere.

Existing `World Calendar` cards move to `Calendar` and become `Simple Calendar` on the next turn, with their dates and settings preserved.

### Optional scripts in the bundled edition

- **Inner Self:** open the `Configure Inner Self` Story Card and set `Enable Inner Self` to `true`.
- **Auto-Cards:** open the `Edit to enable Auto-Cards` Story Card and set `Enable Auto-Cards` to `true`.

## Credits and licenses

Simple Calendar is derived from World Calendar by wertyqazx (Jubami). Inner Self and Auto-Cards are by LewdLeah.

- [World Calendar license](LICENSE-World-Calendar.txt)
- [Inner Self and Auto-Cards license](LICENSE-Inner-Self-and-Auto-Cards.txt)

The bundled scripts are distributed under their respective MIT licenses.
