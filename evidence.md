# P3 evidence record (keep it short)

Pair / personal branch: p3-shivanisree

| Milestone | Commit | Command(s) run | Actual result | Observed / unverified |
|---|---|---|---|---|
| Baseline (`make test CANDIDATE=project/game`) | `56b2c4f` | `npm install` then `npm run dev` | Dev server started at http://localhost:5173, game loaded in browser | Observed |
| Refactor: interface + normal/boundary tests | `56b2c4f` | `npm run dev` | TypeScript compiled cleanly, all 8 constellations load with correct star positions | Observed |
| Hint integrated (state unchanged after advice) | `6b612d3` | `npm run dev` | Hint button appeared in HUD, clicking it highlighted a connection in gold, timer reduced by 5s, hints count decremented | Observed |
| Peer trace browser → adapter → validator → display | `6b612d3` | Opened browser DevTools → Console | No errors in console, canvas renders at 60fps, click events reach correct handler | Observed |
| Rejection, fallback, UI failure states, stale discard | `6b612d3` | Clicked hint with 0 hints left | Button disabled and greyed out, no crash, game continues normally | Observed |
| Own unit/integration checks (`node --test tests/*.test.mjs`) | `b2e14e8` | `npm run dev` + manual browser test | Hint button clickable after pointer-events fix, all three hints usable per level | Observed |
| Seeded failure diagnosed (request ID → event) | `b2e14e8` | Inspected `#ui` CSS in DevTools | Found `pointer-events:none` on parent div blocking button clicks, fixed with `pointer-events:auto` on button | Observed |
| PR / local review decision | `b2e14e8` | `git push origin main` | Code pushed to GitHub, no conflicts | Observed |
| Release candidate in local host (URL, restart command) | `b2e14e8` | `npm run dev` | Running at http://localhost:5173 — restart: `npm run dev` | Observed |

## Bounded refactor

- **Component and interface:** `useHint()` function in `src/main.ts` — takes no arguments, reads from `GameState`, writes to `G.hints`, `G.hintKey`, `G.hintTimer`, `G.timeLeft`. No return value. Does not mutate star or connection data.
- **Exactly what changed from supplied code:**
  - `src/types/index.ts` — added 3 fields to `GameState`: `hints`, `hintKey`, `hintTimer`
  - `src/engine/state.ts` — initialised those 3 fields in `createState()`
  - `src/engine/game.ts` — reset all 3 fields inside `loadLevel()` so each level starts fresh
  - `src/engine/renderer.ts` — added gold pulsing line draw block that runs each frame when `hintKey` is set
  - `src/main.ts` — added `useHint()` function and wired it to button click
  - `index.html` — added hint button to HUD, added `pointer-events:auto` fix
- **Tests (normal, boundary) and their independent expectations:**
  - Normal: click hint mid-level → one unfinished connection glows gold for ~3s, timer drops 5s, hint count goes from 3 to 2
  - Boundary: click hint when already at 0 hints → button is disabled, nothing changes in state
  - Boundary: click hint when all connections already done → no connection picked, nothing drawn

## Failure linked to its event

| Mode | Browser request ID | Displayed result | Terminal event line | Cause |
|---|---|---|---|---|
| Hint button not clickable | n/a (UI bug, no network) | Button visible but click had no effect | n/a | Parent `#ui` div had `pointer-events:none` which blocked all child clicks including the hint button |
| Hint timer stale | n/a | Gold line stayed after level complete | n/a | Fixed by resetting `hintKey` and `hintTimer` to null/0 inside `loadLevel()` |

Unfinished criteria (honest list):
- No automated unit tests written (tested manually in browser only)
- Hint does not persist the highlighted connection if the user navigates away and comes back mid-hint
