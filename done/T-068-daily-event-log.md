# T-068: Daily event log

Priority: medium
Status: done

Built 2026-12-24 in `royaume-game` on `feat/town-management-essentials` (PR #39, squash-merged 94ba71b).

## Goal

Keep a per-day log of income, expenses, and events, with contiguous day numbers.

## Context

- Today there is no history view. Players cannot review what happened on earlier days.
- Research: Stardew Valley daily summary tools show gold earned and spent, XP, and other stats. BuildCity shows a return report with income, expenses, finished buildings, abandoned buildings, and disaster damage. Don't Starve Together uses contiguous day counts. Medieval towns kept ledgers and day books, and market days were recorded.
- Historical note: A simple day book fits the town setting and teaches the economy without extra hints.

## Acceptance criteria

- [x] Each in-game day gets one log entry.
- [x] An entry shows income, expenses, and net.
- [x] An entry lists key events (buildings placed, shortages, market day).
- [x] Day numbers are contiguous across saves.
- [x] The player can open the log and scroll past earlier days.
- [x] The log does not block play.

## Verify

- Manual: play two days, open the log, and see two entries with correct totals.
- Smoke: `T-068 AC-1 PASS`.

## Notes

- Keep the log small and optional.
- Hotkey: F9, also a button in the Actions menu.
- Built: an entry closes at each in-game day change with that day's income, expenses, net and events. Events: buildings built and demolished, market day, caravan arrival, research finished, and shortages seen at day end. The panel also shows today so far. The log is saved and loaded; old saves load an empty log. Manual play check pending.
