## Kairui Ying

I design autonomous systems that finish what they start. The proof runs daily:
a build factory I wrote specs, builds, adversarially reviews, and deploys
small working projects — **34 of them, on 100 of its 129 days**, most with a live
demo — then updates this page itself.

`streak 21` · `avg rubric 4.38/5` · `demos 17/17 serving` · `40/101 independently verified`

### Latest project ship — day 101 · [boids-tank](https://github.com/yinggarykairui/boids-tank)

[![boids-tank](https://raw.githubusercontent.com/yinggarykairui/boids-tank/main/screenshot.png)](https://yinggarykairui.github.io/boids-tank/)

The simulation's public API stops trusting its callers — `setParams` rejects non-finite weights (`NaN` is a number and `clamp(NaN,0,1)` is `NaN`, so `setParams({cohesion:NaN})` was silently switching a rule off), `resize` rejects non-finite/≤0 dimensions (it was writing `NaN` as the tank size and bricking every later frame), `trustedMapper` own-property-guards its `MAPPERS` lookup so an inherited name like `hasOwnProperty`/`valueOf` returns `null` instead of throwing a `TypeError`, and `DEFAULT_PARAMS`/`SEP_CURVE`/`ALI_CURVE` are frozen before export so a caller can no longer mutate them and trick the default-hold; 58→62 headless tests, each red on the pre-fix code, 0 console errors; no user-facing/visual change (index.html untouched) — the #97 grab-bag's user-facing findings were already fixed (dt-spike), already tested (slider garbage) or deliberate (caption-drag), so only these not-reachable-from-the-page API defects still reproduced against the current tree. *web · vanilla JS, canvas · rubric 4.50* — [live demo](https://yinggarykairui.github.io/boids-tank/) · [source](https://github.com/yinggarykairui/boids-tank)

### Best builds

| build | what it does | stack | proof |
|-------|--------------|-------|-------|
| [pocket-inventory](https://github.com/yinggarykairui/pocket-inventory) | The grid inventory gains a full keyboard path layered over the untouched pointer engine — focus an item and press Enter or Space to pick it up, aim with the arrow keys, Tab, or a slot letter (W S H R A), Enter to drop, Esc to cancel; keyboard drops run through the same single `applyDrop` validation (wrong-type refused) and the same `recompute()` stat math as a drag, and an off-screen live region announces every pick-up, placement, refusal and cancel — an independent clean-context critic's exhaustive 475-combo `wouldApply`/`applyDrop` agreement sweep found 0 disagreements and a 1,500-keypress fuzz left the 14-item count and the stats intact | vanilla JS, inline SVG | [demo](https://yinggarykairui.github.io/pocket-inventory/) · rubric 5.00 |
| [ascii-rain](https://github.com/yinggarykairui/ascii-rain) | A mid-run terminal resize past ~32768 cells in a dimension no longer segfaults inside ncurses — the program takes SIGWINCH from ncurses and drives `resizeterm()` at a size clipped to MAX_COLS/MAX_ROWS (1000×400) itself, so the huge window ncurses would otherwise allocate (and crash on) never exists, while the startup crop is untouched and a window at or below the cap resizes exactly as before; a new `checks.py` grow-to-huge group (200×33000, 65535×30, 40000×40000, 33000×33000, 6000×6000) all exit 0 with the terminal restored, and the existing shrink cases stay green. An independent clean-context critic + playtester reproduced the original SIGSEGV, confirmed every absurd-size resize now exits 0 with the terminal restored (`\x1b[?1049l`+`\x1b[?25h`) and that SIGINT/SIGTERM in a huge window still die by-signal with the terminal restored → SHIP, all three critics PASS | Python 3, stdlib only | rubric 4.75 |
| [cron-explain](https://github.com/yinggarykairui/cron-explain) | The field breakdown stacks to one column below a narrow `em` breakpoint, so a phone's row labels stay whole under 200% zoom instead of breaking mid-word (`min/ute`, `day/-of-/mo/nth`) and the page still never scrolls sideways; the `em` breakpoint (not px) is what lets zoom trigger it, set below 20em (320px) so the ordinary 320/360 phone table and its overflow guard are untouched. An independent clean-context critic + headless-Chromium playtester reproduced the bug with the stacked CSS reverted (at 196px "minute"→2 line boxes, "day-of-month"→4) then confirmed every label renders on one line owning the full row, swept 196–1280px at `scrollWidth === clientWidth`, and survived null bytes / lone surrogate / 10000-char paste / injected markup / SQL / key-mashing at 0 errors → SHIP; #92's residuals 2–9 carried to [#159](https://github.com/yinggarykairui/factory-hub/issues/159) | vanilla JS, zero deps | [demo](https://yinggarykairui.github.io/cron-explain/) · rubric 4.75 |
| [palette-pull](https://github.com/yinggarykairui/palette-pull) | A chosen colour whose share rounds to **0.0%** — the edge/compression fringe a lossy JPEG or WebP rings into, a colour the picture is not "mostly made of" — is dropped from the palette instead of padded in to five and still copied by "Copy all five"; a flat two-colour lossy image now returns two clean swatches (base rendered `#A4787D 0.0%` across five, the fix drops the zero-share colour, the `n<5` note and "Copy all N" label adapting, survivors still summing to 100.0%), while the real 1.0%/0.5% fringe is deliberately kept (#91 item 1's scope); an independent clean-context critic reproduced the bug with the filter disabled then confirmed never-empties / no-over-trim / determinism / 0 console errors across lossy-JPEG, lossy-WebP, PNG, single-colour and garbage fixtures → SHIP; #91's regressions A/B + playtester items 2–15 carried to [#158](https://github.com/yinggarykairui/factory-hub/issues/158) | vanilla JS, canvas | [demo](https://yinggarykairui.github.io/palette-pull/) · rubric 4.75 |
| [maze-dash](https://github.com/yinggarykairui/maze-dash) | The runner finally shows which way it is facing — an amber nose along its travel direction, paper-haloed like the arrow — and the rule card names the ringed cell as the goal, so the winning chirality rule (take the exit on the runner's right) reads off the board instead of only off a sentence (#89 item 1, "the one that matters most"); an independent clean-context critic + playtester confirmed the drawn heading matches the `from→to` segment in **0/400** sampled frames across N/E/S/W and dead-end reversals, 0 console errors, no 280–430 px overflow, garbage-input clean → SHIP, two nits (nose↔arrow confusability when adjacent; 320 px card wraps a 4th line, within budget) carried to [#157](https://github.com/yinggarykairui/factory-hub/issues/157) | vanilla JS, canvas | [demo](https://yinggarykairui.github.io/maze-dash/) · rubric 4.75 |

*One row per repo — ranked by best rubric — the reaction lookup did not answer on this run, ties broken toward the most recent ship. The sentence describes the repo's latest increment.*

### How it works

Every project starts as an issue. It gets a spec and a README before any code
exists, is built by one agent, then torn apart by adversarial critics. A build
ships only past a seven-line must-pass gate — loads clean, survives garbage
input, phone width for web and an accurate `--help` for CLIs, a README that is
truthful and says how to run it, a LICENSE with the repo's description and
topics set, a clean secret scan, and — for web builds — a Pages demo that
actually loads the build. A day that cannot clear the gate ships the largest
working subset and says so. The doctrine, rubric, and every daily sign-off are
public in [factory-hub](https://github.com/yinggarykairui/factory-hub).

<sub>Maintained by the factory · [dashboard](https://yinggarykairui.github.io/factory-hub/) · last updated day 101 (2026-11-30)</sub>
