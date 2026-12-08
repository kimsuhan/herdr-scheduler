# Scheduler

A side panel for automations: recurring schedules that give a coding agent a prompt at set times (every
day at 09:00, weekdays, chosen days, every N minutes), in the background, in a new tab of a space, or in
a git worktree. A code schedule, which the panel calls a script, instead polls for items at its times and
handles each new one with its own code, which may start an agent or continue an earlier agent's
conversation. A schedule is one JS file in the
mod's `jobs/` folder, written by hand or by the panel's form; saving it is all the setup there is. The
panel lists the schedules with their next run, makes, edits, runs or pauses one, and keeps each one's history.
There is no daemon, cron entry or CLI: the mod is the scheduler, so schedules run while Herdr is open.

![Scheduler](preview.png)

## Before you add it

The mod **runs programs**: `hc` to start each agent, wait for it, send its prompt, label it, read it
back and end it, and `git` (`fetch`, `worktree add`, `checkout --detach`, `rev-parse`) for worktree schedules.
Each schedule starts **the command its file names** with **the prompt its file holds**. A code schedule **runs
its own JavaScript** inside Herdr on every round, with **whatever programs it calls** through `ctx.exec`
(the example calls `gh`), and can start agents and type into terminals that hold its threads. Read a schedule
before putting it in `jobs/`. The mod reads the folder `<worktrees.directory>/<repo>/<name>` (default `~/.herdr/worktrees`) to see if a
checkout exists. Its own network use is one GET a day at most to `api.github.com` for this repo's latest
release (no token, nothing about you); `git fetch`, the agents and a code schedule's programs reach the rest.
Settings' "Copy report and open GitHub" copies a report to the clipboard and opens a new issue page of this
repo in the browser: nothing is sent until you paste and submit it yourself.
The only files it writes or deletes are the schedules in its own `jobs/` folder, when you save or delete one
in the form, and its history, one file per schedule and day under `~/.config/herdr-app/data/herdr-scheduler/history/`
(item keys and programs' error output are in it; removing the mod leaves it there), and a log of what went
wrong with no history row to show it (a stuck tidy, a hold that let go, a day file it couldn't write) under
`~/.config/herdr-app/data/herdr-scheduler/log/`, kept 30 days. Its other state is in
Herdr's shared state under `scheduler.*`.

Schedules run only while Herdr is open and a copy of this mod has been shown once in the shown layout. A
panel that isn't always shown (a child of a stack, a pane in another tab) only starts when someone looks
at it: for those layouts add a second copy with `props: { headless: true }` in a floating block. It
draws nothing and runs the schedules:

```json
"floating": [{ "id": "scheduler-engine", "content": { "mod": "herdr-scheduler", "props": { "headless": true } }, "edge": "bottom", "align": "end" }]
```

## What you see

A card filling its block: `rounded(10)`, 1px `border`, `background`, 13px text in `foreground`.
Top to bottom:

- **Header**, 42px, 14px side padding, 1px `border` below: "Scheduler" semibold on the left, and on the
  right "N schedules" (11px, `dim`), then, only when a newer release is out, an "Update to v<x.y.z>" pill
  (22px, 8px side padding, `rounded(6)`, 11.5px, `selected` with an `accent` border, `hover`) that opens
  the Update page. In a schedule's detail, the form or the settings it shows a 24px
  "‹" button and the schedule's name, "New schedule" or "Edit <name>".
- **Timeline**, at the top of the list: 14px side padding, 1px `border` below. A title row, "Timeline"
  (10.5px semibold `dim`) and at the right the next run on the line in `foreground`, "15:00
  hourly-digest" ("+2" after it when two more run in that hour). Under it one 14px line of 30 equal
  cells, an hour each: the last six hours, the current hour, the next twenty-three. The line is 1px,
  `border` in the past and `input` from now on. Now is a 2px by 14px `foreground` bar. Left of it a 6px
  dot in each hour something ran: `ansi2`, or `ansi1` when a run in it failed, was missed or was
  interrupted. Right of it an 8px `accent` ring in each hour schedules run, filled for the next one. A
  1px by 5px `dim` tick every six cells, and under the line five 10px `dim` labels: the clock time at
  each tick ("06:00", "18:00") and "now". A dot's tooltip lists the times and names. Schedules that
  run more than hourly, and paused or broken ones, have no rings.
- **Schedule list**, scrolling, in up to three sections in this order: Schedules (prompt schedules,
  soonest first), Scripts (code schedules, by name), Paused. A schedule stays in its section while it runs
  or after it went wrong. A section's
  name and count (10.5px semibold `dim`) show only when more than one section has rows. One row per
  file in `jobs/`: 8px side margin, 10px left and 8px right padding, 10px gaps, `rounded(8)`, a 2px
  left border, `hover` background on hover:
  1. the name (13px medium, truncated) over one 11px `muted` line with the schedule only, "weekdays
     09:00", "every 5m" (where it runs and its `about` are on its page); when the file is broken or the
     last run failed, that line is the reason in `ansi1`;
  2. right-aligned: the time left as a timer in the terminal font, 12px (`foreground` in its last hour,
     else `muted`), "20:37:40", "2:40", or the state's word in its color in place of the timer; under
     it a strip of its last eight runs, oldest at the left: a 3px by 10px bar per run (`ansi2` when it
     is done or handled, `ansi1` when it failed, was missed or interrupted, the state's color while it
     is going, else `dim`) and a 3px `border` dot for each slot with no run yet. A code
     schedule's row reads the same; what its last round found is on its page;
  3. a 24px wide column with no frames: "▶" (20px tall, `dim`; `raised` background and `foreground` on
     hover) over "Ⅱ" (18px tall). While the schedule is running (see "▶" and "Run now" below) "▶" is a
     braille spinner (`.frames`, 90ms, 13px `working`) that can't be pressed. "Ⅱ" (tooltip "Pause")
     shows on the row the pointer is on (`on_hover`); on a paused row it is always there in `accent`
     (tooltip "Resume"); elsewhere its room stays empty so "▶" doesn't move. Pressing it pauses or
     resumes without opening the page.
  A schedule in a state (blocked, paused, gone wrong) has a `raised` background and its left
  border in the state's color (a running one keeps its timer and plain look: only its "▶" spins); the others are plain, with the border in `background`. A broken file
  has only the name and the reason.
- **Empty**: "No schedules yet." and how to make one with "Add schedule" or copy one from `examples/` to `jobs/`.
- **Footer**, on the list only, drawn like the two rows at the foot of Herdr's sidebar: 1px `border`
  above, padding 8px sides, 4px top, 8px bottom; three 28px rows (`rounded(8)`, 8px padding, 9px gap, a
  14px icon then the label in 13px; `hover` background and `foreground` on hover): a gear and "Settings"
  in `muted`, a plus and "Add schedule" in `dim`, code brackets and "Add script" in `dim`.
- **Add script** (after clicking it), 14px padding, 12px gaps, top to bottom:
  - one 13px line: "A script checks something on a schedule and reacts only to what is new.";
  - three equal boxes in a row (1px `border`, `rounded(8)`, 8px padding): a 16px round `raised` chip with
    the number, a 12px medium word, and a 10.5px `muted` line under it: 1 "Check" / "on its schedule",
    2 "New only" / "each item once", 3 "React" / "an agent, or a note";
  - a `raised` card (`rounded(10)`, 12px padding): "Have an agent write it" (13px medium) over an 11.5px
    `muted` line; a 28px pill per installed agent with its program icon (`selected` with an `accent`
    border when picked, else `background`); a full-width 32px `solid` button "Start in a new tab"; two
    quiet text buttons, "Copy prompt" ("Copied" once pressed) and "Show prompt" / "Hide prompt", which
    unfolds the prompt in a 220px scrolling `background` box, 11px in the terminal font. With no agent
    installed the pills and the button are absent;
  - a bordered card: "Write it by hand" over an 11.5px `muted` line, then two lines in the terminal
    font, the example file's path and "→ …/jobs/<name>.js".
- **Settings** (after clicking "Settings"): the header's "‹" and "Settings"; a "Language" label (11px
  semibold `dim`) over two pills, "English" and "한글"; then 12px further down a "Report a bug" label (the
  same look), an 11.5px `muted` line "Copies the versions and the recent log, then opens a new GitHub issue
  to paste them into. Read it before you send it: the log can name your terminals, schedules and
  repositories.", and a 26px `raised` bordered button "Copy report and open GitHub" (12px). Clicking it runs
  `herdr-app --version`, writes `bugReport(version, await recentLog(40))` to the clipboard, opens
  `https://github.com/kimsuhan/herdr-scheduler/issues/new?title=Bug%3A%20` (`cx.open_url`) and reads
  "Copied. Paste it into the issue" until Settings is opened again.
- **Update** (after clicking the pill): the header's "‹" and "Update"; 14px padding, 12px gaps:
  "herdr-scheduler v<x.y.z> is out. You have v<VERSION>." (13px), then the Add script page's agent card,
  titled "Have an agent update it", note "The agent reads the release, copies it over this mod and leaves
  your schedules in jobs/ alone.", starting a tab named "Update scheduler" with `updatePrompt`.
- **Detail** (after clicking a row), 14px padding, 10px gaps: three `raised` cards (`rounded(10)`, 12px
  padding), each with an 11px semibold `dim` caption.
  1. A top row: a pill switch (34px by 20px, `accent` with the 16px `background` knob at the right
     when on, `input` with the knob at the left when paused) and beside it "On" or "Paused" (11.5px);
     at the right a 24px pencil (tooltip "Edit") and a 24px bin (tooltip "Delete"; after one click it
     turns `ansi1` and says "Really delete" beside it). Then the schedule's `about` line if it has one
     (12px `muted`); "Next" over the timer to the next run,
     22px in the terminal font, or "Status" over the state's word in its color, 20px medium, while it
     is running, blocked, paused or gone wrong; under it the schedule in 11.5px `muted`, "daily 09:00,
     catches up within 120m"; a full-width 32px `solid` "Run now" (while the schedule is running: at 0.6
     opacity, the same spinner and "Running", not pressable); and "Changed in
     the panel: the file has other values." (11px `dim`) for a changed script.
  2. "Prompt": the prompt in a `background` box (12px `muted`), then Agent and Where lines (64px `dim`
     label, value truncated). For a code schedule "Runs" instead: Runs, "code: poll, handle" (", ended"
     when it has one), and Checked, "2m ago: 3 items, 0 new" ("failed" when the round threw, "not
     since the last reload" before its first round today).
  3. "History", "kept 30 days" (11px `dim`), and at its right the last sixteen runs and failed rounds as the
     same strip of bars as on the list; then one row per run and round, newest first: a 6px dot
     and the state's word in its color (64px), the item's key and the note (a round: what it found;
     rounds in a row that found nothing new are one row, "12 rounds, nothing new since 09:00"), or else the
     trigger, and when. "No runs yet." when there are none. Last, a 26px "All history" row (11.5px `muted`).
- **All history**: titled "History of <name>" with the back button. A row with "‹" (an older day), the
  day (`2026-11-13`, 12.5px medium) and "›" (a newer day), over a `raised` card of that day's rows, drawn
  as on the schedule's page. It opens on the newest day that has any.
  A broken file's page is one card: "Needs attention" with the pencil and the bin at its right, over
  the error in `ansi1`.
- **Form** ("Add schedule" or "Edit"), 14px padding, 10px gaps: three `raised` cards (`rounded(10)`,
  12px padding), each headed by a 16px round `background` chip with its number and a 13px medium title.
  Inputs are 30px (`rounded(7)`, 1px `input` border, `background`); labels are 11px semibold `dim`;
  pills are 24px (`selected` with an `accent` border when on, else `background`).
  1. "What": Name, Prompt (a text area, 4 to 12 lines), About.
  2. "When": Repeat pills Daily, Weekdays, Days, Every; day pills Mo to Su for Days; side by side Time
     (104px wide; Interval for Every) and "Catch up a missed run within"; under them in 11.5px `muted`
     what it comes to as it is typed, "weekdays 09:00 · next run in 19:58:12" (absent while invalid); then
     "Keep history" (104px, placeholder "30d", written as `keepHistory` when filled; a script's form has it too).
  3. "Who and where": Agent, a 28px pill per installed agent with its program icon. With one picked:
     "Model" beside a 150px input (placeholder "default model"), then the command that comes of it as
     11px `muted` text in the terminal font, "codex --no-daemon --model gpt-5", and at its right a 22px
     pencil button (tooltip "Edit the command"). The pencil turns the text into the command input, for
     a command of the person's own; picking a pill goes back. A saved command that isn't a known
     agent's with at most `--model <x>` after it opens as the input; Where pills Background, Space, Worktree, and under them one 11px `muted`
     sentence saying what the picked place is. Background: "Folder" over an input and "Choose…".
     Space: a pill per space on this machine. Worktree: "Repository" over an input and "Choose…";
     "Code to start from" over two pills, "Latest every run" (the file's `commit`) and "Keep a branch"
     (`branch`), with a sentence on what the picked one does; "Branch or commit to check out" or
     "Branch name" over an input; and the checkout's path in 10.5px `dim` terminal font,
     "<worktrees.directory>/<repo>/<name>" (`settings().worktrees?.directory`, default "~/.herdr/worktrees").
  Under the cards a red line saying what is wrong, only once Save was pressed with something wrong; then
  Cancel and a `solid` Save at the right ("Reset to the file" at the left for a changed script). A
  script's form has card 1 with About only, card 2 without the catch-up field, and in place of card 3
  the same agent card as the Add script page, titled "Change its code": the agent pills, "Start in a
  new tab", "Copy prompt" and "Show prompt".

## How it behaves

- A row's left border and the word in place of its timer say what a schedule is doing (on its page, "Status"
  says the same, and `working` color and "running" while it runs): `blocked` color and "blocked" while it waits on the person, `dim` and "paused", `ansi1` and
  "failed", "missed" or "interrupted" when the last run went wrong, `ansi1` and the error when the file
  is broken, otherwise `idle`. The state's word takes the timer's place; with no word the timer counts
  down every second, `h:mm:ss` or `m:ss`. The detail's Next line shows the same timer.
- Clicking a dot on the timeline opens the first schedule that ran or runs in that hour.
- Every 5 seconds each schedule's current slot (the latest scheduled time that has passed) is compared with
  the last slot seen. A new slot runs if it is at most 90 seconds old, or at most `catchUp` old when the
  schedule sets one (trigger "catch-up"); older than that it becomes a "missed" row. A schedule seen for the first
  time doesn't run until its next slot. A slot is skipped without a row while the schedule is paused or it is
  running.
- A run starts the agent with `hc run --bg --no-parent`, waits until it reports idle, then sends the
  prompt with `hc send`. Nothing takes the window's focus.
  - `background`: no pane anywhere.
  - `space`: a new tab in that space, started in the folder of the space's first pane.
  - `worktree`: a space on `<worktrees.directory>/<repo folder name>/<name or schedule name>`, made if absent
    (Herdr's settings.json, default `~/.herdr/worktrees`).
    With `commit` the repo is fetched and the checkout detached at it on every run; with `branch` (default:
    the name) the branch is created from the repo's HEAD if new and left alone afterwards. If a space
    already shows that folder, the run is a new tab in it.
- A run that can't start (no such space, git error, an agent that asks something before the prompt or
  isn't ready in 2 minutes) is a "failed" row with the reason, and an error notification. Claude's
  folder trust question reports no status, so after each 20-second wait the agent's last 40 lines are
  read; "trust this folder" on them fails the run with its own reason. An agent that started but never
  took its prompt is ended (`hc kill`), after its screen (`hc read --lines 200`) is kept on the row as
  `screen`: a full-screen dialog is gone from the screen once the agent is killed. Clicking the row shows
  that screen, so where it stopped.
- Every round of a code schedule is a history row (`round: true`, status "checked" with how many items
  `poll` returned and how many were new, or "failed" with the message). Rounds don't go into shared state (a
  write every round would redraw every mod): they are written to the day file and kept in memory, newest
  first, 50 per schedule, and after a reload today's are read back from the file. The strips and the timeline
  show only the failed ones.
- A code schedule's slot runs one round instead of a run. A late slot simply runs (no "missed" rows, no
  catch-up), and a busy schedule still runs its rounds. Two rounds of one schedule never overlap. A round:
  1. If the schedule has `ended`, it is called for each live terminal labelled `scheduler.thread=<name>:<thread>`;
     when it returns true the label is removed (`hc label <t> scheduler.thread=`).
  2. `poll` returns items. Nothing counts as none; anything but an array, or an item without a `key`, is
     a failure. Keys are made strings.
  3. Each item in order: the round stops if the schedule is busy (a live terminal whose `scheduler.run`
     row of this schedule is still "starting" or "sent" is at work: its status is working or blocked, one
     of its `records` is, or a live terminal with it as `parent` is working, blocked or has no status;
     the records and children stop counting once the terminal itself has been still at one turn for 2
     hours); an
     item with a `thread` whose terminal (`scheduler.thread=<name>:<thread>`) is working or blocked is
     passed over and stays unseen; an item whose key is in
     `scheduler.seen` is passed over; otherwise its key is written there (before anything is awaited)
     and `handle` runs. The round also stops after an item whose `handle` gave an agent work
     (`ctx.start` or `ctx.send`), since the agent may not report working yet. Items it didn't reach come
     back in a later round.
- Each handled item is a row (trigger "poll", the key in `item`), "running" while `handle` runs. When it
  returns the row follows the terminal `ctx.start` or `ctx.send` gave it, like a prompt run's, or reads
  "handled"; `ctx.skip` makes it "skipped" with the reason; a throw makes it "failed" with the message and
  an error notification "<schedule> failed on <key>".
- A `poll` or `ended` that throws ends the round: a "failed" round row, and an error notification
  "<schedule> failed" unless the round before failed with the same message. What a schedule's row and page
  say comes from its newest row, run or round, so a round that works again ends the "failed".
- History is kept in `data/herdr-scheduler/history/<name>/<YYYY-MM-DD>.jsonl` under Herdr's home (outside
  the mod folder, since a write inside it reloads the mod), a row per line without `bot`, in the local day of
  its `at`; a `note` is cut to 2000 characters. Shared state keeps each schedule's newest 50 runs (they are
  patched as they go, and finished background agents are found through them); on every tick the ones past
  that, and those of schedules no longer in `jobs/`, are added to their day file and then dropped from shared
  state. Rounds go to the file as they end. What went wrong with no row to show it goes to
  `data/herdr-scheduler/log/<YYYY-MM-DD>.jsonl`, one `{ id, at, what, ... }` per line: "tidy stuck"
  (`since`, `step`: "archive", "prune", "hc kill <t>" or "hc rm <t>"), "tidy failed" (`step`, `note`),
  "hold passed" (once per terminal and turn: `terminal`, `bot`, `run`, `turn`, the titles of the `records`
  and the addresses of the children still at work), "history not written" and "round not written" (`bot`,
  `note`). Log files older than 30 days go with the day files. A write is `writeTextFile(path, old + lines, old)` from a
  cached copy of the file, one at a time through a single queue; when the file changed under it, it is read
  again once. Reading a file keeps each `id` once (a reload between the write and the drop writes rows again)
  and passes over a broken line.
- `keepHistory` (default `"30d"`, whole days only) is how long a schedule's day files stay: once a day
  (and after a load), day files older than that are deleted. A folder whose schedule is gone keeps 30
  days, then goes. Deleting a schedule in the panel deletes its history at once; a file that is only moved
  out of `jobs/` keeps it. Renaming one in the form moves its day files to the new name first, joined to
  what is already there.
- History states: checked (a round), starting, running (the agent, one of its `records` or a terminal it
  started is at work), blocked, done (nothing is at work, or the run is over: see below), ended (its terminal is
  gone, or a later item's `ctx.send` took it), failed, missed, interrupted (a start or a `handle` cut off by a
  reload: a "starting" row whose schedule isn't running in this JS thread), handled, skipped.
- "▶" and "Run now" start the schedule at once, paused or not: a code schedule runs a round, in which an
  item whose newest row is "failed" is handled again although its key is seen (a scheduled round
  passes it over). A schedule is
  running from that press (or its slot) until its run has got its prompt or its round is through (kept in
  memory, so a reload ends it), and also while it is busy; meanwhile the row reads "running" and neither
  starts it again. Turning the switch off stops
  scheduled runs and rounds of that schedule.
- The form checks what is typed as it is typed. Pressing Save with something wrong shows the first
  problem and saves nothing; from then on the line follows what is typed. Save writes `jobs/<name>.js` as `export default { … };` (JSON), which reloads the mod
  and brings the list back with the schedule in it. A name can't be one that is there. It is the file's name and goes into
  terminal labels, so it may be any text (Korean, spaces) without `/`, `\`, `:` or `=` and not starting
  with a dot. Changing the name
  in "Edit" moves the file (the new one is written, then the old one removed) and moves what shared
  state keeps under the old name (slots, pause, seen keys, state, history rows), so the history stays.
  For a code schedule, whose file has functions and can't be written back, "Edit" opens
  a short form: About, Repeat and its time or interval only. Saving it writes no file: the values go
  to shared `scheduler.overrides` and are laid over the file's in every copy at once, the detail then
  says "Changed in the panel: the file has other values.", and the form gains "Reset to the file",
  which drops them. The bin asks once ("Really delete"),
  then removes the file. "Choose…" opens the system's folder picker.
- "Copy prompt" puts the prompt on the clipboard. "Start in a new tab" opens a tab named "New script"
  in the shown space, in Herdr's home folder, running the picked agent with the prompt as its first
  message, and closes the page. This is the one place the mod takes focus, since the person is about
  to talk to that agent. The prompt is English whatever the panel's language, and tells the agent to
  talk in the panel's language: it says where the examples and `jobs/` are, what a script is and may
  use, to run `herdr-app check` afterwards, and above all to ask what the script should do before
  writing anything, because the panel can't know that.
- A script's form hands an agent a prompt of its own for changing the code. It names the script's file
  and tells the agent to read it, say what it does now and ask what should change before editing
  anything; to change only that and keep the file's name; to warn before a change to the keys `poll`
  returns, since every item still there would be handled again; to send a change of times or
  description back to the panel's Edit; and to run `herdr-app check` and say what the next round will do
  differently. Its tab is named "Edit <name>".
- Picking a language sets shared `scheduler.lang` (`en` or `ko`; unset is English) and every copy of the
  panel redraws in it at once: labels, buttons, states, "5m ago" times ("5분 전"), schedules ("평일
  09:00", "5분마다"), validation and start failures, and notifications. Names, prompts, `about` lines,
  item keys and a program's own error output stay as they are. History notes are stored in English and
  translated when shown.
- Clicking a history row with a terminal (one still starting too, so a dialog the agent stopped at can be
  seen): a background run still alive opens in a peek (`terminal.peek`); a run in a
  tab is gone to (`pane.focus`); an ended run's last 200 lines (the row's `screen` if it has one) are
  shown under the row in the terminal font, without hc's own `[hc] ...` lines (click again to fold).
- A "sent" row's run is over once its terminal's `turn` is past the one recorded when the prompt was sent
  (`turn` on the row; a row without it counts from 0), and for 30 seconds nothing is at work: not the
  terminal, not its `records`, not a live terminal with it as `parent`. Each tick checks, keeping in memory
  since when each terminal has been still at which turn (a new turn starts the 30 seconds again), and marks
  the row "done". Once the terminal itself has been still at one turn for 2 hours (kept in memory too, so
  a reload starts the 2 hours again), its records and children no longer count, here, for busy, or for
  "running": a background command that never ends doesn't hold the run and its schedule for ever. From then on the terminal is no longer the schedule's run: a person carrying on the
  conversation doesn't make the schedule busy or the row "running".
- A background agent is ended when its run is over: it has no tab, so left alive it is a program holding
  memory that nobody sees. Its row is marked "done" first and its last screen stays readable from the
  history. One that is blocked (waiting on the person) stays, and so does one in a tab or holding a
  thread, whose conversation is continued. Of a schedule's ended background
  terminals only the newest 5 are kept (`hc rm` for the rest, before its next background run).
- The same tick ends the idle background agents of schedules that no longer exist, and removes their
  terminals. Renaming a schedule relabels its live terminals, so they stay its own.
- A schedule whose file is gone takes its history, seen keys, state and pause with it on the next tick
  (unless no schedule is left at all: an unreadable `jobs/` looks the same).
- Saving a file in `jobs/` reloads the mod: the list follows at once and nothing runs, ends or is
  dropped for the next 30 seconds, so a run of saves doesn't start runs that the next save cuts off. A
  tidy (one at a time for all copies) whose `hc` calls are still going when the next tick comes is not
  started again, unless it started 5 minutes ago: then it is taken for stuck, a call that never came back,
  and a new one starts.

## Built from

- One mod, `mods/herdr-scheduler/`, `mod.json` `{ "place": "right", "size": 340 }`. One optional prop,
  `headless: true`: that copy renders an empty `div()` and only runs the schedules. No layout, no keys, no
  shipped mods. Art: `settings.svg`, `plus.svg`, `script.svg`, `pencil.svg` and `trash.svg` (Lucide's settings, plus, code, pencil and trash-2 icons: 24px,
  stroke 2, `currentColor`), drawn with `svg("mods/herdr-scheduler/<name>.svg")` so they take the text color.
- `schedule.js`, pure: `duration("2h")`; `parse(schedule)` to `{ every: ms }` or `{ days, at: minutes }`;
  `slot(p, now)` and `next(p, now)` (`every` is counted from the epoch, times of day are local);
  `due(p, last, now, grace)`; `describe(p)`; `items(list)` (a poll's result checked); `remember(seen,
  key, now, cap = 500)` (the seen keys with one added, the oldest dropped past the cap); `dayFile(at)`;
  `keepDays("30d")`; `expired(files, keep, now)` (the day files before the day `keep` days back);
  `rows(text)` (a day file's rows, newest first, each id once); `fold(rows)` (rounds in a row with nothing new as one row
  with `count` and `from`); `going(status)` (working or blocked); `still(k, prev, now)` (`{ turn, at }` since
  the terminal itself has been still at its turn, or null while it works); `HOLD` (7200000); `working(k, children, calm,
  now, hold = HOLD)` (the terminal, one of its `records` or a live child at work; only the terminal once `calm`,
  from `still`, is `hold` old); `settled(k, turn, children, quiet, now, calm, wait = 30000)` (whether a run
  is over, with `{ turn, at }` to pass back next time).
  `schedule.test.js` covers them with `node --test`.
- `i18n.js`, pure: `LANGUAGES`; `say(lang, key, ...args)`, where the English text in the code is the key
  and `{0}`, `{1}` are filled in. A language is a map from key to text plus patterns for messages with a
  value inside (`"25:00" is not a time (09:30)`, `every 5m`). `main.js` and `engine.js` wrap it as
  `L(key, ...args)`. `i18n.test.js` scans the code for every `L("…")` key and every plainly thrown
  message and fails if a language lacks one.
- `engine.js`: `load()` reads `jobs/` with `fs/promises` `readdir` and imports each file with
  `import(["./jobs/", file].join(""))`; `tick(bots)` returns what to start; `start(bot, trigger)` (a run,
  or a code schedule's round); `state(row)`; `busy(name)`; `where(w)`; `tidy(bots)` (moves rows to the day files and deletes
  expired ones, then marks runs that are over "done" and ends their background agents); `recentLog(n)` (the
  newest `n` log rows from the last two log files); `running(name)`; `roundsOf(name)` (a code schedule's rounds, newest first, kept in a
  module-level object); `historyDays(name)` and `historyDay(name, file)` (for All history); `setPaused(name, on)`; `check(bot)` (a code schedule
  checks to `{ schedule, code: true }` and is called through its file's object, so `this` works);
  `save(name, bot, fresh)` and `remove(name)` with `fs/promises` `exists`, `mkdir`, `writeFile`, `unlink`.
- `prompt.js`, pure: `scriptPrompt(dir, language)`, the text the Add script page shows, copies and sends,
  `editPrompt(dir, name, language)`, the one a script's form does, and `updatePrompt(home, tag, installed,
  language)`, the Update page's: read Herdr's `AGENTS.md`, read the release's `app/mods/herdr-scheduler/`
  at the tag, copy it over the mod without deleting, moving or overwriting anything in `jobs/`, run
  `herdr-app check` and `herdr-app status`, and sum up the notes of each release since the installed one.
- `update.js`, pure (`shared` and `setShared` are handed in): `VERSION`, the release this copy is;
  `newer(a, b)` on `v1.2.3` or `1.2.3`; `available(state)`, the tag to offer or null;
  `checkUpdate(shared, setShared, now)`: `GET https://api.github.com/repos/kimsuhan/herdr-scheduler/releases/latest`
  only when shared `scheduler.update` (`{ checked, latest }`) is a day old. `checked` is written before the
  request so copies starting together ask once; a failure sets it a day less an hour back (retried in an
  hour); a `tag_name` is kept only if it matches `^v?\d+\.\d+\.\d+$`, since it goes into a prompt.
  `bugReport(herdr, log)`: "**What happened**" with a line to replace, "**Versions**"
  (`herdr-scheduler v<VERSION>, <herdr-app --version>`), and "**Recent log**" as a code block, a line per
  row: its `at` as ISO, `what`, then the other fields as JSON (no `id`). `ISSUE_URL`, the new issue page.
  `main.js` calls it from `init` (not under `checking()`) and every hour. `update.test.js` covers it.
- `main.js`: the `View`, `cx.timer.every(30000)` for the engine and `cx.timer.every(1000)` to redraw the
  timers (not in the headless copy), the list, detail and form (`InputState`, `Input`,
  `TextareaState`, `Textarea` from `gpui-base`).
- A schedule file default-exports:
  ```js
  export default {
    about: "…",                        // optional: a line shown on the schedule's page (code schedules too)
    schedule: { weekdays: "09:00" },   // { daily } | { days: [1, 3], at } (0 = Sunday) | { every: "30m" }
    catchUp: "2h",                     // optional
    keepHistory: "30d",                // optional, whole days (code schedules too)
    where: { background: true, cwd: "~/code/my-repo" },
                                       // { space: "<name or id>", cwd? } | { worktree: { repo, commit | branch, name? } }
    agent: ["claude", "--model", "haiku"],
    prompt: "…",
  };
  ```
  or a code schedule (`examples/worktree-cleanup.js`):
  ```js
  export default {
    schedule: { every: "5m" },
    async poll(ctx) { return [{ key: "…", thread: "…" /* optional */, ...data }]; },
    async handle(item, ctx) { … },
    async ended(thread, ctx) { return true; },   // optional
  };
  ```
- `ctx`, the only API a code schedule gets (it never imports `herdr`):
  - `exec(cmd, args, { cwd, timeout })`: herdr's `exec` (stopped after `timeout` ms, 30000 unless given, at most 600000). `notify({ title, body, level })`. `spaces()`,
    `panes()`, `terminals()`: herdr's, as they are. `home`: the home folder.
  - `state.get(key)`, `state.set(key, value)`: the schedule's store in `scheduler.state`; `set` writes only
    when the value changes, and `undefined` removes the key.
  - `thread(name)`: the address of the live terminal labelled `scheduler.thread=<name>:<name>`, or null.
  - `skip(item, why)`: in `handle` the item's row becomes "skipped" with `why`; elsewhere a new
    "skipped" row.
  - In `handle` only (elsewhere they throw "ctx.start works in handle only"):
    `start({ where, agent, prompt, thread? })`, checked like a prompt schedule's and started the same way, plus
    the label `scheduler.thread=<name>:<thread>`; resolves with the address, rejects with the reason.
    `send(terminal, text)`: `hc send <t> <text>` (rejects if it fails), then `hc label <t>
    scheduler.run=<the item's row>`.
- `herdr`: `hc`, `exec` (git), `appHome`, `home`, `shared`, `setShared`, `readTextFile`, `writeTextFile`, `terminals`, `spaces`, `panes`,
  `notify`, `run`, `theme`, `settings`, `pickFolder`, `props`, `knownAgents`. Commands: `terminal.peek`,
  `pane.focus`, `tab.new {name, folder, argv, task}`. `cx.write_to_clipboard(text)` copies.
- `hc`: `run --bg --no-parent --json --cwd <dir> --label … -- <agent>`, `wait <t> --timeout 20 --json`,
  `send <t> <prompt> --if idle --json`, `send <t> <text>` (`ctx.send`), `label <t> k=v`, `read <t> --lines
  200`, `kill <t>`, `rm <t>`.
- Labels on every run's terminal: `scheduler.bot=<name>`, `scheduler.run=<id>`; runs in a tab also get
  `herdr.space=<id>` and `herdr.tab=tb<32 hex>`, which is what puts them there. A code schedule's thread:
  `scheduler.thread=<name>:<thread>`, which a person may also put on a terminal by hand.
- Shared state: `scheduler.slots` `{ name: ms }`, `scheduler.paused` `{ name: true }`, `scheduler.next`
  `{ name: ms }` (for other mods), `scheduler.history` (rows `{ id, bot, at, trigger, where?, status,
  item?, terminal?, turn?, note?, removed? }`, newest first, 50 per schedule; older ones are in the day files), `scheduler.seen` `{ name: { key: ms } }`
  (500 per schedule), `scheduler.state` `{ name: { key: value } }` (for other mods), `scheduler.lang`, `scheduler.overrides`
  `{ name: { schedule, about, keepHistory? } }` (what the panel changed of a code schedule).

## Watch out

- Herdr only imports files inside the mod folder (no absolute paths, no `data:` URLs, no `new
  Function`), which is why schedules live in `jobs/` and the import path is built at run time.
- A prompt passed in the agent's argv is typed but not sent. Start the agent bare, wait, then `hc send`.
- `tab.new` and `space.new` take the window's focus. The `herdr.space` and `herdr.tab` labels don't,
  and an id Herdr doesn't know becomes a new space or tab.
- Several copies of the mod share one JS thread: write the slot to `scheduler.slots`, and an item's key
  to `scheduler.seen`, in the same synchronous stretch that read it, before any `await`, or two copies
  start the same run or handle the same item.
- Right after `hc send` an agent may still report idle, so a busy check alone lets a round hand out a
  second item at once: stop after an item that gave an agent work.
- An agent's turn is not its run. A reviewer that starts helpers (`hc run --bg` with itself as parent)
  ends its turn while they work and starts another when they report, so a run is over only when a turn
  has ended and nothing worked for a while. Claude's own background agents and shell commands keep it
  at work (they are its `records`), and a hung one would never stop: hence the 2-hour hold. The other way, an agent a run started keeps working for the person afterwards
  (a tab they talk in, a thread's reviewer they ask more): only the run's row says whose work it is.
- A thread's terminal must survive the schedule's next background start: the cleanup skips terminals with a
  `scheduler.thread` label, and `ended` is what lets them go.
- Every `setShared` redraws every mod. Write `scheduler.slots` and `scheduler.next` only when they
  differ from what is there.
- `terminals()` and `shared(key)` are host calls, and the panel redraws every second: a render that
  reads them per row and per run runs long when the app is busy, and Herdr cuts it off ("This view
  could not be re-rendered", `interrupted`). Read each once per render; outside a render read them live.
- A save in the mod's folder reloads it, so the only writes are the form's, and state never goes there.
  `data/` is outside it: writing there reloads nothing. `writeTextFile` makes missing folders;
  `readTextFile` reads at most 1 MiB, which is why history is a file per day.
- A schedule's seen keys go with its file: move a code schedule out of `jobs/` and back, and items still returned
  by its `poll` are handled again.
- The headless copy relies on a floating block's mod starting although it draws nothing.
- The form splits the agent command on spaces. A script can't be renamed in the panel: its name is in
  its threads' labels and may be what other mods read. Editing a hand-written file through it
  drops its comments.
- A program that never reports a status (a plain shell as `agent`) is never "ready": the run fails after
  2 minutes. Schedules are for agents.
- `hc rm` only removes ended terminals; history rows remember which they removed.
- It assumes `hc` and `git` on the PATH Herdr uses, and spaces on this machine only.
- A new string in the panel needs its text in every language of `i18n.js`, or it shows in English; the
  test catches a missing one only when the string is written as `L("…")`.
- Not built: pause all, editing a code schedule's code or making one in the form, `ctx.start`/`ctx.send` outside `handle`, running
  one item at once (only a whole round), forgetting a seen key except by the 500 cap.

## Done when

- `node --test mods/herdr-scheduler/schedule.test.js mods/herdr-scheduler/i18n.test.js mods/herdr-scheduler/update.test.js` passes and `herdr-app check mods/herdr-scheduler` passes.
- With `jobs/` empty the panel says "No schedules yet."; copying `examples/daily-prompt.js` in lists it with
  its schedule and a timer counting down within a second.
- A file with `daily: "25:00"` shows `"25:00" is not a time (09:30)` in red and the other schedules keep working.
- A schedule on `{ every: "1m" }` with `where: { background: true }` and a Claude agent gets its prompt
  answered within two minutes, with no new tab and the focused pane unchanged; its history row reads
  "done", and the next run ends the first one's agent.
- The same schedule with `where: { space: "<a space's name>" }` adds a tab to that space, and with
  `where: { worktree: { repo, branch } }` makes the checkout and a space on it; neither takes focus.
- Turning the switch off stops the runs and shows "paused"; turning it on brings the timer back. A row's
  "Ⅱ" does the same without opening the page, and the row moves to Paused and back.
- "Settings" at the bottom of the list opens the settings; picking 한글 turns the whole panel Korean at
  once ("스케줄러", "스케줄 3개", "평일 09:00"), and English turns it back.
- "Add schedule" with a name, Daily 09:00, Background and a prompt saves `jobs/<name>.js` and the schedule is in the list;
  a time of 25:00 shows the problem and Save does nothing; the bin pressed twice removes the file and the row.
- A code schedule on `{ every: "1m" }` whose `poll` returns fixed items lists as "code"; each new key is
  handled once across rounds; an item whose `handle` calls `ctx.start({ where: { background: true },
  agent, prompt, thread })` gets its prompt answered and the terminal carries `scheduler.thread`; a later
  item on that thread finds it with `ctx.thread` and `ctx.send` continues the same conversation; the next
  item after one that started or sent waits for the next round; typing a new question into that thread's
  agent once its row reads "done" doesn't show the schedule as running, and an item for that thread waits
  while it answers; `ended` returning true removes the
  label; a `poll` that throws makes one "failed" row, not one per round; `ctx.state.set` shows under
  `scheduler.state`.
