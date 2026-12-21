# T-068: Daily event log

Priority: medium
Status: backlog

## Goal

Keep a per-day log of income, expenses, and events, with contiguous day numbers.

## Context

- Today there is no history view. Players cannot review what happened on earlier days.
- Research: Stardew Valley daily summary tools show gold earned and spent, XP, and other stats. BuildCity shows a return report with income, expenses, finished buildings, abandoned buildings, and disaster damage. Don't Starve Together uses contiguous day counts. Medieval towns kept ledgers and day books, and market days were recorded.
- Historical note: A simple day book fits the town setting and teaches the economy without extra hints.

## Acceptance criteria

- [ ] Each in-game day gets one log entry.
- [ ] An entry shows income, expenses, and net.
- [ ] An entry lists key events (buildings placed, shortages, market day).
- [ ] Day numbers are contiguous across saves.
- [ ] The player can open the log and scroll past earlier days.
- [ ] The log does not block play.

## Verify

- Manual: play two days, open the log, and see two entries with correct totals.

## Notes

- Keep the log small and optional.
- Could use a hotkey such as F9.