# Manual Test Checklist

Run these by hand before a release. Check each box.

## Core loop

- [ ] Place an inn; passerbys arrive and income increases.
- [ ] Pause and speed controls work (1x, 2x, 4x); passers and spawning also speed up.
- [ ] While paused, the top bar reads PAUSED, placing a building still works, and no money or stock changes until unpause.
- [ ] Q/E turn the view in 45 degree steps.
- [ ] Save, reload, and see the inn still there.
- [ ] Demolish a building from its info panel (hover, Demolish, confirm); coins go up by half the build cost, the tile is free, and the building is gone after save and load.

## Economy

- [ ] Budget view (B) shows income, expenses, net.
- [ ] Market buy/sell moves stock and money.
- [ ] Caravan import/export works.
- [ ] Trade panel (F6): buy and sell ale and food, import and export with a caravan, and read the refusal reason when a caravan is away or stock is short.
- [ ] Daily log (F9) shows one scrollable entry per finished day with income, expenses, net and events; the log stays after save and load.

## Population

- [ ] Housing adds residents; residents consume goods.
- [ ] Low food or money shows an alert.

## Tech and UI

- [ ] Tech tree (T) researches one tech.
- [ ] Build menu places buildings and runs actions; no zoning.
- [ ] Help panel (F10) lists the controls.
- [ ] Hover a building shows its name and info.
- [ ] Sound toggle (K) mutes and unmutes.

## Developer tools

- [ ] F1 debug overlay, F2 dashboard, F3 god mode, F4 grant money.

## Performance

- [ ] Smoke test prints SMOKE PASS.
- [ ] Perf benchmark prints PERF PASS below 5.0 ms.
