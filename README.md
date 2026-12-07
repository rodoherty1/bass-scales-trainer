# Bass Scales Trainer

An offline, single-file bass guitar scale practice app with spaced repetition scheduling.

## Features

- **Five universes of material:** Major scales, Natural Minor scales, Modes (Dorian–Locrian, key-derived), with Pentatonic and Arpeggios planned
- **12 keys** per universe — Major/Modes follow the circle of fifths (C, F, Bb…); Natural Minor uses its own key set (A, E, D, B, G, F#…)
- **8 playing variations** per scale (2 Octaves, Fretboard, 4-Note Seq, 3-Note Seq, Sequential Seconds, Lower/Upper Neighbour, 1231)
- **4 rhythmic variations** per slot (Quarter, Eighth, Triplet, 16th) — toggleable via the "RHYTHMS ON/OFF" pill; when off, only Quarter Note is shown/trained and the grid slot expands to fill the space of all 4. Other rhythms' data is preserved and reappears when re-enabled
- **SM-2 spaced repetition** — each slot is scheduled independently; due slots pulse in the grid; interval growth is capped at 30 days
- **Comfort ratings** — 1 (Hard), 2 (Getting there), 3 (Comfortable) — with undo and clear support
- **Built-in metronome** — BPM stored per slot, with mute and tap-to-play
- **Circle of 4ths mode** — click a column header to toggle it; one rating then applies to all 12 keys at once, for practising a variation as an unbroken run through the circle rather than key-by-key. Reversible at any time; the due-count badge counts a circle-mode variation once, not per key
- **Hall of Reps** — physics-inspired visualisation of practice history; balls drop and stack by colour (red/amber/green); circle-of-4ths reps land with a gold ring
- **Layout:** key/variation stage (`.stage`) and controls bar (`.controls`) sit side by side in `.top-bar`; the controls wrap beneath the stage via `flex-wrap` when the window is too narrow
- **Progress grid** — at-a-glance view of all keys × variations × rhythms; hover any cell to see when it was last reviewed
- **Notes** — per-slot freeform text notes
- **Speed Builder** — opened by the "Speed" button in the progress header (`#speed` overlay; JS in the "Speed Builder" section of `index.html`). Countdown timer (presets 1, 2, 5, 10, 15, 20, 30 min) with its own metronome (30–300 BPM) that is independent of the per-slot BPM. Completed sessions (date, length, start→end BPM) are stored in `localStorage` key `bass-trainer-speed-v1`; not included in Export/Import
- **Note Blitz** — "Note Blitz" button in the progress header (`#blitz` overlay; engine `createBlitz()` in the "Note Blitz engine" section of `index.html`, also used by the workout's Note Blitz block). Quick-fire note recognition: a note flashes for N seconds (default 8, ±1 s while running, 2–30 s) then auto-advances (**Timed**), or stays until Next (**Untimed**; Next ▶ / `→` / `Enter`, ◀ Back / `←` step through the session's note history; in the standalone overlay `Space` is also Next when untimed). Note order is **Random notes** or **Cycle of 4ths** (starts on C, each next note a perfect 4th up; interval questions still random); you find every position on the neck. Black keys show both spellings (C♯ / D♭). Modes: No interval (find the note itself), Interval above, Interval below (random pick from the selected intervals). No answer reveal. `s` flags the current note as tricky. At the end a "Which notes were tricky?" screen scores each note 0–3 (flagged +1, shown-but-unflagged −1) and the Random-order shuffled bag repeats each note (1 + score) times, so tricky notes come up more often (Cycle order ignores scores but still updates them). Timed/untimed, order, seconds, mode, intervals, scores and mute persist in `localStorage` key `bass-trainer-blitz-v1` (shared by overlay and workout; not in Export/Import)
- **Daily Workout** — "Workout" button in the progress header (`#workout` overlay; JS in the "Daily Workout" section of `index.html`, after "Practice engine" and "Speed Builder"). Five timed blocks: Warm-up (2 min), Focus (5), Speed (5), Note Blitz (5), Reading (5); durations are constants at the top of that section. 10 s auto-advancing "Next up" preview between blocks (`Enter` skips the wait, `Space` pauses). "◀◀ Prev" button / `p` restarts the previous block (or the current one on block 1; during the wait it replays the block just finished). "Skip" button / `n` abandons the current block without recording it as completed (streak needs all 4); on the last block it ends the workout.
  - While running, the overlay card takes the current block's colour (top border), with a numbered header and a 4-segment progress strip along the bottom (`.wk-strip`); during the wait it shows "Next up" in the next block's colour.
  - Warm-up/Focus show the slot's saved note (read-only, from `notes`, same key as the Notes tab) below the controls; during "Next up" it shows the next block's note.
  - Start and ended screens show the four blocks as numbered coloured tiles (`.wk-tile`; Warm-up amber, Focus blue, Speed green, Reading purple) with photo thumbnails for Warm-up/Focus; the ended screen marks each as done or skipped.
  - Pressing Start runs a 5 s "Get ready" countdown (a gap with `idx = -1`) before Warm-up. Rating buttons are coloured circles reusing the main `.light` styles, labelled Not Yet / Getting there / Comfortable.
  - **Warm-up:** 2 Octaves, Major on even days / Natural Minor on odd days; key steps round the circle of 4ths (day number ÷ 2 mod 12). Photo shown.
  - **Focus:** weighted random slot from Major + Natural Minor (rhythm 0, any of the 8 variations, excluding the warm-up slot); weight 2/4/2/1 by comfort 0/1/2/3, +3 if due, +30 more if rated 1 and due. Photo shown. Starts at the slot's stored BPM. The 1/2/3 rating buttons (keys `1`–`3`) are shown during the block and on the pause page after it; they call `setComfort()`, so it updates comfort, SM-2, stored BPM and the Hall of Reps, and moves the main view to that slot. Re-rating within the same run undoes the previous rating first (`undoComfort()`) so SM-2 and the Hall are not double-counted. If never rated, the slot is left unchanged. When Focus ends (or is skipped) unrated, the workout stays on the Focus screen (stage `rate`, "Time's up") with no countdown until you rate (moves on after 1.5 s, `RATE_ADVANCE_MS`; a second tap replaces the rating) or press Continue / `Enter`. If already rated during the block, it goes straight to the next-up wait.
  - **Speed:** metronome starting at the Speed Builder's last BPM; the end BPM and a log entry are written back to the Speed Builder's store (`bass-trainer-speed-v1`).
  - **Note Blitz:** the engine above, in the workout. When the block ends (or is skipped after notes were shown) the wait before it has no countdown (shows "Ready"; only Start now / `Enter` begins it) so the mode and intervals can be chosen first; when it ends the workout pauses on the tricky-notes screen until Continue / `Enter`; seconds are adjusted with `[` `]` / arrows. Runs record `total` blocks so older 4-block runs still count for the streak.
  - **Reading:** timer plus link to `../bass-sight-reader/index.html` (sibling folder; opens in a new tab, not integrated).
  - Workout overlay is near-fullscreen (`.wk-card`, 98vw × 96vh); for Warm-up/Focus (blocks with a photo) it is a two-column grid (`#wk-run.has-photo`): controls in the left column (`minmax(360px, 30%)`), photo (`#wk-img`, `object-fit: contain`) filling the right; stacks below 900px wide. Speed/Reading have no photo and show a single centred controls column.
  - Timer is adjustable while running, with −1m/−10s to the left of the clock and +10s/+1m to the right (floor 1 s) in both Workout and Speed Builder via `createCountdown().adjust()`.
  - Each block's BPM is adjustable (`[` `]` / arrows). History and streak (consecutive days with all 4 blocks done) are in `localStorage` key `bass-trainer-workout-v1`; not included in Export/Import. No skip/re-roll of the Focus pick.
  - Timer and metronome code is shared with the Speed Builder (`createCountdown`, `createMetronome`, `playChime`) and independent of the main trainer metronome.
- **Export / Import** — full JSON backup and restore

## Usage

Open `index.html` directly in any modern browser. No server, no build step, no dependencies.

All data is stored in `localStorage`. Use Export to create a backup JSON file.

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `↑` / `↓` | Previous / next key |
| `←` / `→` | Previous / next variation |
| `Space` | Cycle rhythm |
| `Enter` | Play / stop metronome |
| `M` | Mute / unmute audio |
| `1` / `2` / `3` | Rate comfort (re-click to re-affirm) |
| `0` | Clear (reset) current slot |
| `[` / `]` | BPM ±5 |
| `,` / `.` | BPM ±1 |

Click the scale photo to view it fullscreen. While fullscreen, `←` / `→` cycle to the previous/next key around the circle of 4ths (e.g. C major → F major → Bb major…; A minor → D minor → G minor…); `Esc` closes it.

## Photos

Scale fingering photos live under universe-specific subfolders:

- `major-scales/pngs/` (JPEG fallback: `major-scales/jpgs/`)
- `natural-minor/pngs/` (JPEG fallback: `natural-minor/jpgs/`)

Filename convention: `<key-slug>-<type>-<variation-slug>.png`, e.g. `c-major-2-octaves.png`, `a-natural-minor-fretboard.png`.

Sharp keys use spelled-out slugs: `f-sharp`, `c-sharp`, `g-sharp`, `d-sharp`.

## Screenshots

<a href="images/home-screen-with-scale-preview.png">
  <img src="images/home-screen-with-scale-preview.png" width="600" alt="Scale preview">
</a>

<a href="images/home-screen-info-panel.png">
  <img src="images/home-screen-info-panel.png" width="600" alt="Info panel">
</a>

<a href="images/home-screen-with-hall-of-reps.png">
  <img src="images/home-screen-with-hall-of-reps.png" width="600" alt="Hall of Reps">
</a>
