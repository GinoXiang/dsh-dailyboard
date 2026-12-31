<p align="center">
  <a href="README.md">简体中文</a> ｜ <b>English</b>
</p>

# DailyBoard

DailyBoard — a daily work task board for the DSH Web GUI: a calendar showing one complete month, a daily checklist, week and day work views with a draggable 24-hour timeline, recurring and long-term task progress, **a daily email reminder that can be pushed to WeChat and used to remind other people such as partners or relatives**, and AI extraction of tasks from natural language.

<p align="center">
  <img src="https://raw.githubusercontent.com/GinoXiang/dsh-dailyboard/main/assets/screenshots/overview.png" width="760" alt="Overview: KPI cards and AI task extraction" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/GinoXiang/dsh-dailyboard/main/assets/screenshots/calendar.png" width="520" alt="Calendar and daily habits" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/GinoXiang/dsh-dailyboard/main/assets/screenshots/week-view.png" width="400" alt="Task list (week view)" />
  <img src="https://raw.githubusercontent.com/GinoXiang/dsh-dailyboard/main/assets/screenshots/day-view.png" width="400" alt="Specific day (24-hour timeline)" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/GinoXiang/dsh-dailyboard/main/assets/screenshots/calendar-detail.png" width="400" alt="Calendar detail" />
  <img src="https://raw.githubusercontent.com/GinoXiang/dsh-dailyboard/main/assets/screenshots/progress.png" width="400" alt="Long-term progress" />
</p>

> Task details, dates and personal information in the screenshots is covered with white blocks; feature names and interface labels remain visible.

## Features

- **Overview dashboard** — four KPI cards show today's progress, active days this month (completed days and streak), daily habits, and active long-term/recurring plans; switch between Overview and Progress; the Quick Add button in the AI extraction card opens a drawer to create a long-term task, daily habit, day task or recurring task.
- **Calendar (one month)** — a complete calendar month (with the padding days of the first and last weeks; prev/next buttons switch months). Every long-term task is drawn as a colored timeline bar across its date range, and a timed day task is drawn as a single-day bar on its date (long-term tasks pack first, five lanes per week row with an expand button to show every task; recurring daily tasks are not drawn on the calendar). Bars are split per week, double-clicking a long-term bar enters drag mode (move the body, drag either end to resize), and days before today are rendered as a hazy gray band with fine diagonal hatching and a white glass-like outline. Selecting any bar shows that task's subtasks.
- **Completion rewards on the calendar** — completed work leaves a visible trace: the completed day itself turns solid green on a project bar and shows a large check, a dimmed bar with a check for finished timed tasks; a green check appears in the corner of any date with completions, and a date whose day-scoped tasks (timed + recurring + daily) are all done gets a pale-green background and a star; the calendar header shows "N days done this month · X-day streak", and checking a task plays a small pop animation.
- **Daily tasks** — recurring daily habits in a rounded-square checkbox list (green filled with a white check when done); add, rename and delete.
- **Daily work, two views** — a seven-column week list (Monday to Sunday, page between weeks, past days tinted `#E5ECFD`, completion checkboxes for timed tasks and long-term projects; drag a task row onto another day of the week to reschedule it — timed day tasks and single-day tasks move, multi-day projects keep their range and are dragged on the calendar; click a task row to expand or collapse its subtasks inline; subtasks can be checked and added (＋) right there, and the ✎ button on each row edits the task; each day column has an **Add task** button at its bottom that opens the day-task editor preset to that date) and a specific-day view with the day's daily tasks, the day's tasks, and a 24-hour timeline whose blocks move by dragging and resize by dragging their edges (15-minute snapping, double-click empty space to add). Both left panels also have an **Add task** button at the bottom: the daily list adds a daily habit, the day-task list adds a timed task for that date. Above the timeline an **all-day strip lists every long-term task covering that date**, each with its color, date range and a per-day done checkbox that also feeds the green completion marks on the calendar.Drag a long-term task chip onto the timeline to create a 60-minute block at the drop position (15-minute snapping, dashed preview while dragging); after that drag it to move, drag its edges to resize, and use the x button to remove it. Completion is still recorded on the long-term task's date.
- **AI extraction** — paste a Chinese schedule into the top bar, click extract, review the editable task drafts, then confirm to write them into the calendar, the daily checklist or a day plan. When the default model is unavailable, times out, or returns malformed output, a local rule-based parser takes over with a notice. **Smart date parsing**: a single date (today / tomorrow / Monday / Oct 12) with no clock time becomes a **day task**; a clock time becomes a scheduled task; only an explicit date range becomes a long-term task — so “print it today” is never treated as long-term. **“This week / this month” only covers the remaining days**: “finish the paper this week” becomes today → Sunday, “this month” becomes today → end of month; only with “already did / continue / completed” cues does it cover the whole week/month. **Press Enter to extract** (Shift+Enter for a new line). **Subtasks**: a line that starts with spaces/Tab becomes a subtask of the previous task; the extraction preview lists those subtasks with “promote to a separate task” and delete actions, and the add/edit dialogs also show existing subtasks.
- **Per-day completion for long-term tasks** — when a long-term task appears in the week list or the day view, checking it only means “I worked on this task that day”: it records that single date in `doneDates` and never marks the whole project or its other dates complete, and unchecking only removes that date.
- **Subtasks** — long-term tasks and timed day tasks can carry ordered subtasks. Long-term task subtasks are **per-day**: a subtask added on a given day in the specific-day view appears only on that day, never on the other days of the project range (each subtask carries a `date` in the store); timed day task subtasks belong to their slot. Indented lines in an extracted outline become subtasks of the task above them (attached to the task's first day). Selecting a task on the calendar shows its subtasks and clicking a week-list task row expands or collapses that day's subtasks; subtasks are added, renamed, checked and deleted on the specific-day page, and can also be checked or added from the week view (a new subtask belongs to that column's date); they keep their stored order (no drag reordering).
- **Weekly recurring tasks** — the add-task menu has a new “Weekly task” entry with two modes: **by weekday** (start date, one or more weekdays such as Monday + Wednesday, and how many weeks 1–52) and **every N days** (start date, interval in days 1–365, and how many weeks 1–52). Occurrences show up in the week list and the specific-day view, can be checked off occurrence by occurrence, and clicking one lets you edit the whole series (mode, weekdays/interval, weeks, start date) or delete it. **Each occurrence can also carry results as subtasks** (e.g. a blood-pressure reading 120/80 or weight 65.2 kg), scoped to that day.
- **Long-term progress (entry in the weekly “Task list” header)** — click “Long-term progress” at the right of the “Task list” header to review recurring and long-term tasks: the left side lists tasks and the right side shows a date-descending history of completion marks and recorded results (blood pressure, weight, …); each task's detail header has an **Export CSV** button at the top right that exports that task's records (UTF-8 BOM, opens directly in Excel). Two side-by-side tabs, **Progress** and **Archived**, sit at the top; hovering any recurring/long-term task row reveals four buttons: **Pin** (moves it to the top with a pin mark), **Archive** (hides it from the calendar, week/day views and the daily email digest and moves it to the Archived tab; records kept and unarchive is available there), **Extend** (enter a new end date for a long-term task, or how many more weeks for a recurring task — all data stays on the same task), and **Delete** (removes the task and its records after confirmation).
- **Email reminder (WeChat & other recipients)** — sends a daily summary of today's tasks to a mailbox of your choice (QQ / 163 / 126 / Gmail / Outlook presets, or a custom SMTP host, port and SSL/STARTTLS; use the mailbox authorization code / app password, never the web password).
  - **To WeChat**: bind QQ Mail's “WeChat reminder” and each email shows up in WeChat, so you get the daily reminder right inside WeChat.
  - **For other people (partners, relatives, …)**: tasks can be marked “For others” — the dropdown is filled from the extra recipients you added (shown as “note (email)”), and those items are listed separately in the digest; add extra recipients in the reminder card with “+ Add recipient” — each one has an email, a note and its own send time, and receives the daily digest independently. For example, remind a partner to submit materials or a relative to take medicine and measure blood pressure.
  - A “Send test” button is included and the authorization code stays only on the local machine.
- **Persistence** — autosave to `<DSH_HOME>/task-board/data.json` with validation and atomic writes; autosave pauses if the file cannot be read, so a corrupt file is never overwritten.
- **CSV mirror** — every save also regenerates a read-only `<DSH_HOME>/task-board/records.csv` (one row per task-day completion/result, UTF-8 BOM, opens directly in Excel). JSON remains the only source of truth; editing the CSV does not write back.

## Example: email reminders for other people (partners / relatives)

1. In the email reminder card at the bottom of the page, click “+ Add recipient”, enter the other person's email, a note (such as “Mr. Wang” or “Mom”) and its own send time, then save.
2. When adding a task, **the “For others” dropdown automatically lists the recipients you just added** (shown as “note (email)”); pick the right person.
3. Save the task; back in the reminder card click “Test” on that row to confirm they receive it.
4. At the scheduled time the digest arrives with the “For others” items listed separately (with note and email).
5. For WeChat: have them bind QQ Mail's “WeChat reminder” so the mail is pushed to WeChat; email alone works too.

> Email itself is the reminder channel; WeChat is just an extra way to receive it. QQ Mail's WeChat reminder is bound at QQ Mail web → Settings → Reminder service.

## Install

```sh
dsh plugin --profile web add dsh-dailyboard
# or
dsh plugin --profile web add github:GinoXiang/dsh-dailyboard
```

Supports DSH `>= 0.2.3 < 0.5.0` (verified on `0.4.0-rc.2`). Restart DSH or refresh the Web GUI after installing; a "DailyBoard" icon appears in the sidebar.

## Data and permissions

- Reads and writes only `<DSH_HOME>/task-board/data.json` (default `~/.dsh/task-board/data.json`).
- The default model is called once per explicit AI-extract click; nothing is fetched in the background and no file content is sent.
- Local HTTP endpoints (task load/save, AI extract, reminder load/save/test) declare DSH route authentication (`auth: 'required'`) and accept only loopback, same-origin POST requests, with a 2 MB body cap.
- No third-party runtime dependencies; the client uses the React instance and theme tokens provided by the DSH Web GUI.

## License

MIT
---

<p align="center">
<img src="https://raw.githubusercontent.com/GinoXiang/dsh-dailyboard/main/assets/mascot-hungry.png" width="180" alt="Big fat fish that eats plain rice" />
<img src="https://raw.githubusercontent.com/GinoXiang/dsh-dailyboard/main/assets/mascot-punch.png" width="180" alt="Whale-slaying fist" />
</p>

> Just for fun — not related to the plugin itself. Thanks to the meme creator for the meme art and to the creator of the 大肥鱼 (big fat fish) character.
