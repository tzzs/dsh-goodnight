# Goodnight

**English** · [简体中文](./README.zh-CN.md)

Say goodnight to Windows once **every** task in your DeepSeek Harness Host has finished. A 60-second countdown fills the whole window, then the plugin hibernates or powers off. Cancel it any time before zero.

Long agent runs usually end when you have walked away. This plugin lets you say *"put the machine to bed when everything is actually done"*, then keeps its promise safe: it waits for all agents, subagents and background jobs in this Host, shows a full-window countdown, and **voids itself the moment new work appears**.

There is also a display-only mode for the nights when you do not want the machine to power off. It takes the screen and shows a live status board: what is still running, what has finished, how long it has been showing, and when the Host last confirmed idle. That path never runs a power command.

![The countdown dialog](docs/countdown.png)

The background is switchable from the page: **solid** (default, above), **frosted glass**, and **gaussian blur**:

![Frosted glass and gaussian blur](docs/backgrounds.png)

The entry sits in the left rail, right under **Plugins** and **Automation tasks**, and reads **Goodnight**:

![The scheduling page](docs/page.png)

The page carries the action, the overlay background, the live task counts, the flow and the notes. The action bar at the bottom names what the button will do (**Goodnight · shut down** / **Goodnight · hibernate** / **Goodnight · show progress**), becomes **Cancel schedule** while a reservation is live, and the rail glyph grows a small dot.

---

## Why it is safe

Turning off a machine in the middle of an agent run is the interesting problem here, so the plugin is built around not doing that.

It treats the whole Harness as busy if **any** of these is true:

| Checked | Why |
|---|---|
| `agent.status === 'running'` | an agent is taking a turn |
| `agent.inbox.nextTurn` / `.nextStep` non-empty | work has been queued but not started — the hand-off gap |
| a job is `running` or `stopping` | a shell/background job is alive, including ones owned by a session |
| subagents and workflow children | they are ordinary live agents, so one status check covers them |

Then:

1. **Quiet period — 20 s.** All of the above must stay empty continuously. A single tick with work resets the clock. A missing agent registry counts as unknown activity, never as idle.
2. **Countdown — 60 s.** The screen becomes one countdown screen: it first asks the engine for real fullscreen (covering the taskbar), then paints a rail draining across the top edge, digits and a progress ring that scale with the display, status and warnings spread to the corners, and a high-contrast `Cancel` button (`Esc` works too). When the engine refuses the automatic request for lack of a user gesture, a `Full screen` button in the corner repeats it from a click.
3. **Any new task voids the countdown** and drops back to waiting. You never have to race it.
4. Only when the countdown genuinely reaches zero does it run the power command. **Once the command is committed, cancel and mode changes are refused with `409`**, so the UI can never imply a cancellation that did not happen.
5. **Waking from sleep never fires immediately.** If one tick arrives far past the deadline — the Host was frozen or the machine was suspended — the plugin re-arms and replays the whole quiet window instead of powering off the moment you sit back down.

**The countdown is the only undo you get.** `shutdown /s /t 0` runs immediately and `shutdown /h` has no `shutdown /a` counterpart, so the plugin does not rely on a Windows-provided reversal window — it provides its own.

Arming is always an explicit, human action. There is no model-facing tool, so the assistant can never decide to power off your machine.

## Modes

| Mode | Command | What you get |
|---|---|---|
| `shutdown` **(default)** | `shutdown /s /t 0 /f` | Powers off. DSH conversations are still on disk. |
| `hibernate` | `shutdown /h /f` | Writes the memory image to disk. Next boot restores every open window and unsaved edit. |
| `display` | none | Takes the screen and shows live task progress. Nothing is powered off. |

Switch modes on the page; the Host remembers the choice, so it survives a reload.

> **Fast Startup note.** If Windows Fast Startup is enabled, `shutdown /s` is a *hybrid* shutdown: the kernel state is saved and the next boot resumes it. The browser half cannot reliably detect that system setting, so the page does not claim it is on; it warns instead that apps will be forced closed and unsaved work may be lost. A true cold boot needs `powercfg /h off` (admin, permanent) — this plugin deliberately does not touch your system settings.

## Status board mode

Display mode is for leaving or going to sleep while the machine stays on. It opens the board as soon as you schedule it, so you can see progress while you are away, and it keeps the board up until you end it.

![The running status board](docs/status-board.png)

The board shows the current task count, the per-kind breakdown (agents, queued messages, background jobs), how much work the Host has seen finish, how long the board has been up, when the Host last updated it, and when the counts last changed. When nothing is running it starts a quiet confirmation; after `quietSeconds` of continuous idle it stamps the completion time and keeps that record until new work appears.

![The confirmed idle record](docs/status-board-done.png)

A few rules keep the display honest:

| Situation | What the board does |
|---|---|
| A task was seen and is no longer active | Counts it as finished. Finished means the Host no longer sees the task as active, not that the task succeeded. |
| No work has appeared since arming | Shows zero running and confirms idle after the quiet window. It does not invent a finished count. |
| A task restarts with the same id | Starts a new episode, so a later finish counts again. |
| The agent registry disappears | Shows an explicit unknown state and hides the numbers. When the registry returns, the full quiet window must happen again. |
| The optional jobs service is missing | Says jobs are not monitored instead of showing a misleading zero, and does not count a job it could not observe as finished. |
| The page loses its connection | Keeps the last numbers and marks them stale with the last update time. |

Display mode never resolves or runs `shutdownCommand`, never updates `lastExecution`, and never enters the countdown or execution phase. The existing **Stay awake** switch still applies, because a sleeping display cannot show the board. Turn it off if you would rather let the screen sleep; the board is still there when the display wakes.

Keyboard: `Esc` hides the board and leaves fullscreen, but the Host display session continues and the page offers **Return to board**. **End board** ends the session. Closing the tab does not end it. While the board is live the mode cards are locked, so one click cannot turn an overnight display into a power countdown; end the display session before choosing a power mode.

## The countdown screen and multiple monitors

The countdown is no longer a small centred card: the window — or the whole display once it is fullscreen — becomes one countdown screen, with information spread to its corners so it stays readable from across the room.

- A **rail pinned to the top edge** drains continuously and turns red for the last 10 seconds, so time is visible even in peripheral vision.
- **Giant digits** scale with `vmin` (readable on 4K, high-DPI and 200% zoom), wrapped by a ring driven by the fractional remainder so it sweeps instead of stepping once a second.
- **Information has a hierarchy**: why it started (N seconds of continuous idle) top-left, the window length top-right, the absolute "Scheduled for HH:MM:SS (local time)" and the action in the middle, and what voids the countdown / what is monitored / the unsaved-work warning along the bottom.
- **Cancel** is the highest-contrast control on screen and `Esc` works from anywhere. The tab title also carries the remaining seconds — the taskbar is often visible on every monitor, which makes this the one cross-screen cue that needs no permission.

### Multiple monitors

A web overlay can only paint inside the Harness window's own screen; it cannot draw on another display. The desktop Harness also denies every `window.open` and exposes no display-enumeration or always-on-top API to plugins, so the plugin never opens a window without an explicit click. Three layers of handling:

| Case | Behaviour |
|---|---|
| Any screen size / DPI / zoom, ultrawide, high magnification | `dvh` + `vmin` + `clamp` + wrapping flex, no fixed card width: no horizontal scroll or clipping. Short windows shrink the dial automatically and Cancel always stays above the fold. |
| Window spanning two screens (dead centre may land on the bezel) | The top rail spans the whole window; when multiple screens are detected, "Timer position" appears top-right and can pin the hero to the left or right half. |
| Multiple screens detected (`screen.isExtended`) | A "Show on other screens" button appears. Clicking it tries the Window Management API for per-screen geometry and opens one lightweight mirror window per other screen; cancelling in any window stops the power action. |

Mirrors are **best-effort**: they work in the browser-hosted Harness; the desktop build denies the pop-ups, in which case the overlay states the limitation plainly (move the Harness window to the screen you are watching, or span both screens and use "Timer position") and keeps the full-window countdown. Mirrors are driven from the main window through DOM APIs — no scripts loaded, no new Host routes, no change to the authentication boundary — and are closed when the countdown ends.

> The countdown is still owned by the Host. Closing the page or a mirror window does not cancel the reservation.

### Background styles

Three presets, switched from the page (applied immediately, remembered by the Host across reloads), with `backgroundStyle` in `cordis.patch.yml` deciding the default after a Host restart.

| Preset | Look | How contrast is kept |
|---|---|---|
| `solid` (default) | Opaque surface; the Harness window behind is fully hidden | Surface and label tokens are the host's own pair, so both themes get maximum contrast |
| `glass` | Translucent + blur + saturation; the window behind shows through faintly | A 66%-opaque surface over a dimmed, blurred layer keeps body contrast above 6:1 in both themes |
| `blur` | 34 px gaussian blur over a dark scrim with light text; an immersive dark warning | Host tokens are replaced inside this subtree with a fixed light-on-dark pair, independent of the current theme |

All three change **only the overlay itself**: the `blur` token overrides are scoped to the `.ipa-scrim` subtree and never leak into the rest of Harness. Translucency uses `color-mix()` and falls back to the opaque surface when an engine does not support it, so there is never a half-transparent unreadable state.

## Install

The plugin is a regular DSH bundle: an npm package that ships a `cordis.patch.yml` and a `dsh.client` entry. The package is `dsh-goodnight`, and it shows itself in the app as **Goodnight**.

**Option A — Plugins page (recommended).** Open the Plugins page in Harness and install the bundle `dsh-goodnight` (or the spec `github:tzzs/dsh-goodnight`). It writes the dependency and adds the bundle to your profile for you.

**Option B — edit the profile by hand.** In your profile's `package.json`, list the package and add it to the bundle list:

```jsonc
{
  "dependencies": { "dsh-goodnight": "github:tzzs/dsh-goodnight" },
  "dsh": { "profile": { "bundles": ["dsh-goodnight"] } }
}
```

Then install dependencies in the profile directory and restart Harness.

Either way, **a restart or a plugin reload is required** — the Host half registers its routes when it loads.

## Use

The entry sits in the left rail, right under **Plugins** and **Automation tasks**, and reads **Goodnight**:

![The scheduling page](docs/page.png)

From top to bottom the page shows the current state (not scheduled / waiting · N tasks running / counting down / showing the board / executing / failed), the live load, the action, the overlay background, the flow and the notes.

- **Goodnight · shut down**, **Goodnight · hibernate**, or **Goodnight · show progress**, whichever action is selected, sits in the action bar at the bottom next to a one-line plan ("20 s idle → 60 s countdown → shutdown") that names the same action, so the commit button never leaves the choices behind. Display mode shows the board plan instead. While a reservation is live the same spot becomes **Cancel schedule**.
- **State on the rail** — while a reservation is live the power glyph grows a small dot; during the countdown that dot turns red and blinks. The dot survives the rail collapsing to icons.
- **Overlay background** — three preview tiles that draw the takeover each preset produces (solid / frosted glass / gaussian blur), applied immediately and persisted on the Host. The countdown, the waiting screen and the status board share it.
- **A solid surface can be recoloured** — with the solid preset selected, a colour row offers the theme, six presets (four dark, two light) and the system colour picker; the ink switches between black and white by luminance.
- **A reservation keeps the machine awake** — an idle desktop turns the display off, then locks, then sleeps, and a **suspended Host never reaches the end of its countdown**: that is exactly why "the shutdown stopped working after the lock screen". While a reservation is pending the plugin holds `SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED | ES_DISPLAY_REQUIRED)`, so it neither sleeps nor blanks the display (and therefore never auto-locks), and releases it the moment the reservation ends or the command is committed. The switch lives in the "Stay awake" section and is on by default.
- **The waiting phase can take the screen too** — with "Whole screen → Full screen while waiting" on, arming goes straight to a fullscreen waiting screen: what is still running, the quiet-window progress, and Cancel. When the quiet window passes it hands the screen to the countdown without ever leaving fullscreen. `Esc` takes the whole presentation away (fullscreen included) and keeps the reservation, and **Return to wait screen** in the page footer (or **Open wait screen** when fullscreen-on-wait is off) brings it right back; the countdown screen cannot be dismissed.
- **Display mode takes the screen on purpose** — **Show progress** opens the live status board immediately and always asks for fullscreen. `Esc` hides it and keeps the session; **Return to board** brings it back. **End board** ends the session. The board never runs a power command.

![The waiting screen](docs/wait.png)

After `Esc` the presentation is gone but the reservation is not, so the page offers **Return to wait screen** next to **Cancel schedule**:

![The page while the fullscreen wait is hidden](docs/page-armed.png)

- **Countdown preview** — the Preview button in that section runs the real countdown component for ten seconds with the current colour, background and mode. Nothing is armed, no route is called, and it closes itself at zero.

![Countdown preview](docs/preview.png)
- **How it runs** — `20 s continuously idle → 60 s cancellable countdown → run` for power modes, `status board → stays until cancelled` for display mode, plus "closing this page does not cancel; only this Host is monitored".
- **What is running** — running agents, queued messages and background jobs are listed separately, with a total.
- **Connection state** — "Loading status…" before the first answer, "Cannot reach the plugin Host" with controls disabled when the connection drops, "Submitting…" while a request is in flight so a button cannot be pressed twice.
- **Failure state** — if cancelling the countdown fails, the dialog stays and says cancellation is unconfirmed instead of pretending it worked.

Keyboard: on the **waiting screen** `Esc` closes the whole presentation (fullscreen and overlay together) and keeps the reservation; on the **status board** `Esc` hides it and keeps the display session, and the page offers **Return to board**; on the **countdown screen** `Esc` leaves fullscreen and cancels the reservation in one step (windowed or fullscreen); modes, backgrounds and colours are native radio groups (a radio inside a `<label>` card), so the arrow keys move and select; `Tab` cycles through every button inside the dialog instead of escaping it.

## Configuration

Set these on the plugin row in your profile's `cordis.patch.yml`:

| Option | Default | Meaning |
|---|---|---|
| `countdownSeconds` | `60` | Countdown length for power modes, clamped to 5–3600 |
| `quietSeconds` | `20` | Required quiet period, also used to confirm idle on the status board; clamped to 3–3600 |
| `defaultMode` | `'shutdown'` | `'shutdown'`, `'hibernate'`, or `'display'`; an unknown value falls back to `'shutdown'` |
| `backgroundStyle` | `'solid'` | Overlay background shared by the countdown, the waiting screen, and the status board: `'solid'` / `'glass'` / `'blur'`; an unknown value falls back to `'solid'` |
| `countdownColor` | `null` | Custom solid colour as `#rrggbb`; `null` follows the Host theme, and an invalid value falls back to `null` |
| `fullscreenOnWait` | `false` | Whether a **power** reservation takes the whole screen from the waiting phase; the "Whole screen → Full screen while waiting" switch writes it back. The status board always asks for fullscreen and offers a button when the engine denies the automatic request |
| `stayAwake` | `true` | Whether a pending reservation blocks sleep and the lock screen; the "Stay awake" switch writes it back. In display mode this keeps the board visible |
| `shutdownCommand` | `'shutdown'` | Power command; resolved via PATH when the plugin loads. Display mode never uses it |

A mode or background you pick in the UI is remembered by the Host (it survives a page reload) and resets to `defaultMode` / `backgroundStyle` when the Host restarts.

## HTTP routes

The browser half talks to the Host over nine authenticated routes. Every one checks Host, Origin, `sec-fetch-site` and the auth cookie first, answering `403` or `401`; when the connection service is unavailable every route answers `503`.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/goodnight/state` | mode, phase, remaining seconds, background style, live task counts, `jobsAvailable`, and the display ledger (`display`) |
| `POST` | `/goodnight/arm` | reserve; body `{ "mode": "shutdown" \| "hibernate" \| "display" }` |
| `POST` | `/goodnight/cancel` | cancel a reservation, a running countdown, or a display session |
| `POST` | `/goodnight/mode` | change the mode when nothing is reserved; accepts all three modes |
| `POST` | `/goodnight/background` | change the background only; body `{ "backgroundStyle": "solid" \| "glass" \| "blur" }` |
| `POST` | `/goodnight/color` | change the solid colour only; body `{ "color": "#rrggbb" \| null }` |
| `POST` | `/goodnight/fullscreen` | change the waiting fullscreen only; body `{ "onWait": true \| false }` |
| `POST` | `/goodnight/awake` | change the stay-awake behaviour only; body `{ "on": true \| false }` |
| `POST` | `/goodnight/force` | skip a stuck blocker and start the countdown while still voiding on any new task |

A display session adds the `showing` phase and a `display` object to `/state`: `{ startedAt, updatedAt, finished, completedAt, lastChangeAt, quietRemainingSeconds }`. While the board runs, `/mode` answers `409 reservation-changed`, `/force` answers `409 not-waiting`, and the appearance routes stay available. Arming `display` again starts a new session; `/cancel` ends it.

Once the power command is committed, `/arm`, `/cancel`, `/mode`, `/background`, `/color`, `/fullscreen`, `/awake` and `/force` all answer `409 execution-in-progress`. A superseded arm, and any `/mode` sent while a power reservation is live, answers `409 reservation-changed`; to change the action of an existing reservation, arm again so the quiet window restarts.

`/background` is a pure appearance preference and **deliberately does not touch the reservation state machine**: it never bumps the internal revision, so changing the background can never make an in-flight arm look superseded.

Execution happens in the **Host**, not the browser. Closing the tab does not stop a countdown; that is deliberate — a browser-side timer would never fire if the browser crashed. The trade-off is that an armed reservation keeps running while Harness is open.

## Requirements

- **Windows.** `shutdown.exe` is the only power backend. On other platforms the plugin reports "unsupported" instead of pretending; display mode stays inside the same Windows scope.
- A DSH profile that mounts `agents` and `webServer`. `jobs` is optional: without it the plugin still runs, it just cannot see background jobs, and the status board says so.

## Tests

```powershell
npm test
```

Three dependency-free harnesses drive the real code with stand-ins, so the suite can run on any machine without powering anything off:

- `test/host.test.mjs` — the state machine against fake agents, fake jobs and a subprocess that records `argv` instead of executing. Covers the busy predicate, a missing registry, quiet behaviour, countdown voiding, both command lines, cancellation, failure reporting, the mode and background routes, background config fallback for unknown values, and the races: mutations refused once execution is committed, a background change that must not disturb a pending arm, a cancel beating a slow arm upload, a stale lookup unable to overwrite a cancellation, and a suspend that overshoots the deadline re-arming instead of firing. Display coverage adds the ledger, quiet-confirmed completion, anonymous inbox work, episode restarts, a frozen ledger on registry loss, the jobs caveat, re-arm and cancel, and the proof that display never resolves or spawns the power command.
- `test/client.test.cjs` — renders the real `client.js` components with a minimal React stand-in and asserts on the produced tree: the rail glyph and its pending dot, every page state (loading / offline / registry unavailable / executing / failed), the live load and per-kind task breakdown, mode and background selection with their disabled states, the flow and notes, the full-screen countdown's information hierarchy and progressbar semantics, the emitted `data-background` with fallback for unknown values, the progress ring's geometry and edge cases, multi-screen detection and mirror degradation, cancel-failure feedback, and `prefers-reduced-motion` coverage. Board coverage checks the running, quiet, done, and unknown states, the completion bar's real values, Escape hiding rather than cancelling, the page's three-mode layout and display flow, and the fullscreen takeover.
- `test/locale.test.cjs` — renders the rail entry, the page, the countdown, the waiting screen and both board states with the real dictionaries, and fails on a label that resolves to nothing, a placeholder that only one language has, or a retired product name coming back.

The host tests also cover a failed trust check, an unavailable connection service, mode changes during a reservation, waking up during the executable lookup, and force-skipping a stuck blocker with baseline shrinking; the client tests cover keyboard access to every countdown and wait-screen control, returning to the fullscreen wait screen, fullscreen requests, and one-step `Esc`.

### Cross-platform testing

The plugin **only takes effect on Windows**, but the state machine and the browser half are platform independent, so the suite runs on **Windows, Ubuntu and macOS** runners (`.github/workflows/ci.yml`, three operating systems × Node 20 and 24). Display mode is gated by the same rule. It needs no power backend, but it does use the existing keep-awake helper, so it stays inside the plugin's declared Windows scope. To make that possible the Host half takes the platform as an injectable parameter instead of reading the global:

- `apply(ctx, config, environment)` takes a third argument used only by the tests; passing `{ platform: 'linux' }` exercises the unsupported-platform branch on any machine.
- The user-facing configuration (`cordis.patch.yml`) **cannot reach that switch**: a `platform: linux` key in the config is ignored, so a mis-copied config cannot disable the plugin on Windows. That is pinned by an assertion.

The host suite used to carry an `if (process.platform !== 'win32')` skip, which meant the whole suite **only passed on Windows**. Linux and macOS runners now execute the same assertions for real instead of skipping them.

For an interactive motion preview, open `docs/preview.html?page=1&live=1` in a browser. It uses local mock state for mode/background selection, scheduling and cancellation, and offers a simulated countdown. Add `?show=1&live=1` to start on the status board instead. It sends no Host requests and never executes a power command.

The motion takes inspiration from [DesignBookmark Motion](https://designbookmark.com/motion): mode cards and background tiles mark the selection with an accent ring and a checkmark that draws in only after the Host confirms it. Countdown digits update in place on a fixed baseline, with no per-second displacement or flashing, and stay readable during the final red warning. The progress rail uses `transform` rather than changing layout width. All decorative motion respects `prefers-reduced-motion`, while time and cancellation keep working.

`docs/preview.html` without `live=1` is a dependency-free static preview: it renders the real `client.js` components and real stylesheet in a browser without triggering a power action. Query parameters switch states, e.g. `?s=6&mode=shutdown&multi=1` for the urgent state and the multi-screen controls, `?bg=glass` / `?bg=blur` for the backgrounds, `?page=1` for the page, `?page=1&mode=display` for the display mode on the page, `?show=1` for the running status board, `?show=1&done=1` for its confirmed-idle state, `?dark=1` for the dark theme, and `?windows=1` to reproduce the Desktop's Windows caption row (the 应用 / 编辑 menu) and check that a takeover covers it; `docs/backgrounds.html` puts frosted glass and gaussian blur side by side on one page.

Neither suite replaces looking at the page, and neither proves that `shutdown` really powers the machine off — that needs a human clicking the button.

## License

MIT
