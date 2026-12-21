# Manual Test Checklist

Run these by hand before a release. Check each box.

## Core loop

- [ ] Place an inn; passerbys arrive and income increases.
- [ ] Pause and speed controls work (1x, 2x, 4x); passers and spawning also speed up.
- [ ] Q/E turn the view in 45 degree steps.
- [ ] Save, reload, and see the inn still there.

## Economy

- [ ] Budget view (B) shows income, expenses, net.
- [ ] Market buy/sell moves stock and money.
- [ ] Caravan import/export works.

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
