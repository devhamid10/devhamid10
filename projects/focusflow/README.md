[← Hamid OURHANIM](https://github.com/devhamid10) · [Share feedback](https://github.com/devhamid10/devhamid10/issues)

# <img src="../../assets/focusflow/logo.png" width="42" height="42" alt=""> FocusFlow

**An offline study planner for Windows** · Release candidate `1.2.0-rc.2`

A calendar can tell you when an exam starts. The harder question is what to do with the evenings leading up to it. I created FocusFlow so students can plan revision, work through one session and use their own study history to plan the next week.

These five screens follow a fictional student preparing for physics, calculus and biology exams. I captured them in the desktop app using an isolated demo profile. FocusFlow calculated the figures shown here.

## 01 · Build a study programme

The student has eight days and three hours a day for revision. The planner uses exam dates, subject difficulty, study hours and breaks to suggest **36 tasks across 24 hours of study**. The student can edit the draft before anything goes onto the calendar.

![Draft programme for physics, calculus and biology with eight planned days, 24 study hours and editable session times](../../assets/focusflow/study-programme.png)

## 02 · Fit revision around existing plans

The weekly calendar puts the new sessions alongside classes, lunch and a study group. On Friday, a physics block starts at 7 a.m. and calculus follows at 9. The gaps make it easier to see where another commitment could fit.

![Week of 14 December with completed work and upcoming revision blocks arranged around lunch and a study group](../../assets/focusflow/calendar.png)

## 03 · Give one task the screen

For a calculus past paper, the student starts a 25-minute Pomodoro. Focus Mode keeps the timer and objective visible. A stray thought can go straight to the inbox. Notes and a study checkpoint help the student pick up where they left off.

![Focus Mode counting down a calculus session with a distraction inbox, study checkpoint and notes](../../assets/focusflow/focus-mode.png)

## 04 · Compare the plan with the work

The progress view shows **34 hours planned** and **29 hours 40 minutes recorded** for the period shown. That's a gap of 4 hours 20 minutes. Before adding extra sessions next week, the student can check which subjects took the most time and which days were already full.

![Progress dashboard comparing planned and recorded time, with daily focus bars and a breakdown by subject](../../assets/focusflow/statistics.png)

## 05 · Look for a pattern

The consistency heatmap lets the student switch between focus time, completed tasks and daily goals. A short study session can keep a routine going even on a day when a larger goal was out of reach.

![Annual focus heatmap with 31 active days in the demo history and controls for tasks and goals](../../assets/focusflow/heatmap.png)

## Engineering notes

I developed FocusFlow with AI assistance. The application source is private. This page documents the product and the checks behind the release candidate.

- **Desktop and interface.** Electron hosts a React interface written in TypeScript. Recharts displays the study history. The renderer runs in a sandbox with context isolation and without direct Node.js access.
- **Local data.** SQLite stores study records on the computer. JSON exports and SQLite backups support recovery. One challenge is preserving session history as the database schema changes.
- **Windows integration.** A window can show the correct logo while a taskbar button still shows the wrong one. I checked the icons embedded in the executables separately from the properties Windows uses to relaunch a window. The candidate sets the application identity and icon explicitly for the main window and mini timer.

### What has been tested

The RC.2 test suite passed **280 tests** with two workers. A separate layout check covered 72 combinations of language, theme, window size and scale. Reopening a small synthetic RC.1 profile in the extracted RC.2 app preserved all 18 rows across 15 tables.

### What comes next

This is a release candidate. The remaining Windows checks include a clean installation, an upgrade with data preservation, taskbar pinning at different display scales and uninstallation. The installer is unsigned.

I'd especially like feedback on missed sessions. If you lost an evening of study, would you want to move the missed work to tomorrow or spread it over the remaining days?

[**Give feedback on GitHub**](https://github.com/devhamid10/devhamid10/issues) · [Back to my profile](https://github.com/devhamid10)
