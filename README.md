# Usage Tracker

A tiny Windows widget that shows the 5-hour and weekly usage limits for your AI
agents. One 170 KB exe, about 10 MB of RAM, no installs. It can float on the
desktop (wide or narrow) or sit inside the taskbar of any display.

```text
▌Claude    5h ██░░░░░░░░│░░░   7%  3h 21m
▌Max 5x    wk ██░░░░░░│░░░░░  12%  2d 15h
 ─────────────────────────────────────────
▌Codex     5h ███████████│░░  76%  41m
▌Plus      wk ██████████████  93%  1d 5h
```

## Get it

Download `UsageTracker.exe` from the
[latest release](https://github.com/cameronriggs/usage-tracker/releases/latest)
and put it in its own folder (it keeps its settings next to itself). Windows 10
or 11; it uses the .NET Framework 4.8 that Windows already has.

The exe isn't code-signed, so Windows SmartScreen may warn the first time. Click
**More info**, then **Run anyway**. Or build it yourself from source (see Build).

## Run it

Double-click `UsageTracker.exe`. It appears at the bottom right of your main
screen. Running it again just brings the open one to the front.

You need the agents' own tools signed in on the same PC: Claude Code for
Claude, and the Codex CLI or VS Code extension for Codex.

## Using it

- **Drag** anywhere on it to move it. Position is remembered.
- **Right-click** (the widget or the tray icon) for:
  - Hide / Show
  - Refresh now
  - Layout: Wide, Narrow (vertical), or In the taskbar (one entry per display)
  - Always on top
  - Show reset times
  - Size: Small, Normal, Large, Extra large
  - Opacity: 50 to 100%
  - Start with Windows
  - Edit providers (`config.json`)
  - Exit
- **Left-click the tray icon** to bring the widget back if it's hidden or covered.
- **Hover** a provider for details: exact reset time, how much of the window has
  passed, when it last updated, and any error.

### Layouts

| Layout | Shape | Good for |
| --- | --- | --- |
| Wide | One row per limit, providers stacked (about 290 x 95) | A corner of the desktop |
| Narrow | Providers side by side as columns of upright bars that fill from the bottom, two providers per row (about 110 x 152) | The gap beside a browser or the desktop icons |
| In the taskbar | Providers side by side, two rows high, transparent background | A taskbar with spare room, like a second monitor's |

Wide and Narrow remember their own positions, so switching back and forth
doesn't lose either one.

In the taskbar:

- It sits just left of the tray or clock on the display you pick. **Drag it to
  slide it along the taskbar**; that spot is remembered.
- Text is dark or light to match the taskbar (follows Windows' light/dark mode).
- It stays above the taskbar after you click the taskbar, and hides while a
  full-screen app or video is on that display.
- If that display has no taskbar (unplugged, or the taskbar auto-hides), it
  floats as a Wide window until the taskbar is back.

### How to read a bar

- Fill is the share of the limit used. Blue under 70%, amber 70 to 89%, red 90%+.
- The thin tick is how much of the window's *time* has passed. Fill past the
  tick means you're burning faster than the limit allows on average. (In
  Narrow the bars stand up, so the tick is a short horizontal line.)
- The countdown shows time to the reset. Narrow rounds it down to fit under a
  bar ("3h", "39h", "5d"); hover for the exact time.
- An amber dot after a name means the last check failed and you're seeing the
  previous numbers (hover to see why and when it retries). After 15 minutes
  without fresh numbers, that provider is dimmed. A blue dot means it's checking.

### Refreshing

Every 3 minutes (`refreshMinutes`), once right after a window resets, and
shortly after the PC wakes. Claude is checked at most every 5 minutes, because
Anthropic limits how often the usage endpoint can be called per account, and
Claude Code's own usage display uses the same allowance. If Anthropic says
"too many requests", the widget waits 5, 10, 20, then 30 minutes between tries
(or longer if Anthropic asks). Running the widget on two PCs with the same
Claude account doubles the calls.

## Providers (`config.json`)

`config.json` sits next to the exe and is created on first run. Edits apply as
soon as you save. Add as many providers as you like, in display order.

```json
{
  "refreshMinutes": 3,
  "providers": [
    { "type": "claude", "name": "Claude" },
    { "type": "codex",  "name": "Codex" }
  ]
}
```

Every provider takes `name`, optional `color` (`"#RRGGBB"` for the side stripe)
and optional `"enabled": false` to hide it without deleting it.

| type | Where the numbers come from | Extra options |
| --- | --- | --- |
| `claude` | Claude Code's login (`~/.claude/.credentials.json`) and Anthropic's usage endpoint, the same data `/usage` shows. Covers claude.ai and Claude Code, since they share limits. A weekly limit on one model (such as Fable) gets its own row, labeled with the model's name. | `credentials`: path to another account's `.credentials.json`. `renewLogin`: `false` to never renew an expired login (see Privacy). `usageFile`: also save the numbers to this JSON file (see below) |
| `codex` | Runs `codex app-server` and asks it for `account/rateLimits/read`. These are your ChatGPT plan's Codex limits. Finds Codex in the VS Code extension, or on PATH. | `codexPath`: a specific `codex.exe`. `codexHome`: a different `CODEX_HOME` (second account) |
| `command` | Any command that prints JSON. Use it for agents without built-in support. | `command`: run with `cmd /c`, from this folder |

A `command` must print:

```json
{
  "plan": "Pro",
  "limits": [
    { "percent": 42, "windowMinutes": 300,   "resetsAt": "2026-11-10T17:40:00Z" },
    { "percent": 18, "windowMinutes": 10080, "resetsAt": 1794700000 }
  ]
}
```

`resetsAt` is ISO 8601 or unix seconds. `windowMinutes` sets the label (300 is
`5h`, 10080 is `wk`) and the pace tick; `"label": "mo"` overrides the label.
Print `{"error": "message"}` to show a message instead.

### Sharing Claude's numbers with other tools (`usageFile`)

Set `"usageFile": "~/.claude/usage.json"` on a `claude` provider and the widget
saves the numbers there after every good check, with no extra calls to
Anthropic. Scripts and Claude Code hooks can read it, for example to stop
starting agents when the 5-hour limit is nearly used. The fields match Claude
Code's status line `rate_limits`:

```json
{
  "updated_at": "2026-11-16T18:10:56.677Z",
  "updated_at_epoch": 1794852656,
  "updated_at_local": "2026-11-16 12:10",
  "source": "usage-tracker",
  "five_hour": { "used_percentage": 42, "resets_at": 1794856956, "resets_at_local": "2026-11-16 13:22" },
  "seven_day": { "used_percentage": 18, "resets_at": 1795152656, "resets_at_local": "2026-11-19 23:30" }
}
```

`resets_at` is unix seconds and the `_local` fields are your PC's time. A window
Anthropic didn't report is `null`. Failed checks leave the file alone, so
`updated_at` tells you how fresh it is.

## Privacy and safety

- The Claude login is read from Claude Code's `.credentials.json`. The access
  token goes only to `api.anthropic.com`, and is never logged.
- Claude Code renews that login while you use it, and each renewal lasts 8
  hours. If no Claude Code session runs for that long (the Claude desktop app's
  chat doesn't count, it has its own login), the widget renews it the same way
  Claude Code does, at `platform.claude.com`, and saves it back to the file. It
  takes the same lock Claude Code takes while renewing, so the two never clash.
  Set `"renewLogin": false` on the provider to keep the widget read-only; then an
  expired login shows as an error until a Claude Code session runs.
- Codex handles its own login. The widget never sees the token.
- Anthropic's usage endpoint isn't a public API. If it changes, the Claude row
  will show an error until the code is updated.

## Files

| File | What it is |
| --- | --- |
| `UsageTracker.exe` | The app |
| `config.json` | Your providers (hand-edited) |
| `state.json` | Layout, positions, size, opacity, on-top (written by the app) |
| `error.log` | Only appears if something unexpected breaks |
| `src/UsageTracker.cs` | All the source |
| `build.ps1` | Rebuilds the exe with the C# compiler built into Windows |
| `app.ico` | Icon, drawn by `build.ps1` if missing |

## Build

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

Exit the widget first. Uses `csc.exe` from .NET Framework 4.8, so the source is
C# 5. A hidden switch draws the widget to an image, for checking layout changes
without opening a window:

```text
UsageTracker.exe --render out.png [--demo] [--scale 2] [--layout wide|narrow|strip]
                 [--taskbar light|dark] [--height 48] [--no-resets]
```

Use `--demo` for repeated checks: without it, every render calls the providers,
and a handful of Claude calls in a few minutes trips Anthropic's rate limit.
