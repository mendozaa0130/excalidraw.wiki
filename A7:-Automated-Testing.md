# A7: Automated Testing

Automated testing of Excalidraw for Assignment A7: a coverage baseline, characterization tests for three untested components, a red-green-refactor fix for a real open bug, and what the testing revealed about the design. All line numbers and figures are as of commit [`687d6d41d`](https://github.com/mendozaa0130/excalidraw/commit/687d6d41d21a0f46033f3d36042bb8b2e8e0be68).

## Commits

| Step | Commit |
| --- | --- |
| **A7-Tests** (encryption) | [`942915b34`](https://github.com/mendozaa0130/excalidraw/commit/942915b3449df3b592459235f292f83df55220eb) A7-Tests: Characterize share-link encryption (data/encryption.ts) |
| **A7-Tests** (eraser) | [`07e8bcc93`](https://github.com/mendozaa0130/excalidraw/commit/07e8bcc938938a6c32dcc2d593c3fe74708e828f) A7-Tests: Characterize eraser hit-testing (eraser/index.ts EraserTrail) |
| **A7-Tests** (snapping) | [`e91ebefb7`](https://github.com/mendozaa0130/excalidraw/commit/e91ebefb78dda87fb36a9043ce0e314b12d0f803) A7-Tests: Characterize object snapping (snapping.ts) |
| **A7-Red** | [`8ef92ce6d`](https://github.com/mendozaa0130/excalidraw/commit/8ef92ce6d221d1a30c58d7d414abc0c1cb818b6d) A7-Red: Failing test for eraser unable to delete tiny thin freedraw strokes |
| **A7-Green** | [`983f8dd8a`](https://github.com/mendozaa0130/excalidraw/commit/983f8dd8ab2ec2b9200d970a49345b578ab894cc) A7-Green: Fix eraser unable to delete tiny thin freedraw strokes |
| **A7-Refactor** | [`699c83413`](https://github.com/mendozaa0130/excalidraw/commit/699c83413d8353bc556d32069a631c1f2ad3cda3) A7-Refactor: Clean up eraser hit-testing (eraser/index.ts) |

## Coverage reports

Tool: Vitest 3.0.6 with `@vitest/coverage-v8`, measuring **line, branch, function and statement** coverage. Both runs use [`vitest.coverage.config.mts`](https://github.com/mendozaa0130/excalidraw/blob/master/vitest.coverage.config.mts), which measures first-party source only. The project's default command also counts `node_modules`, which made up 64% of the lines it measured and gave a misleading 67.93%.

| | Lines | Branches | Functions | Report |
| --- | --- | --- | --- | --- |
| **Before** | **77.77%** | 85.40% | 73.52% | [`docs/coverage-baseline/`](https://github.com/mendozaa0130/excalidraw/tree/master/docs/coverage-baseline) · [analysis](https://github.com/mendozaa0130/excalidraw/blob/master/docs/coverage-baseline.md) |
| **After** | **78.24%** | 85.51% | 74.00% | [`docs/coverage-after/`](https://github.com/mendozaa0130/excalidraw/tree/master/docs/coverage-after) |

| File | Lines before → after | Branches before → after |
| --- | --- | --- |
| `data/encryption.ts` | 34.0% → **100%** | 50% → 100% |
| `eraser/index.ts` | 20.7% → **88.4%** | **100% → 87.3%** |
| `snapping.ts` | 42.9% → **70.1%** | 57.7% → 79.3% |

**Do I believe the number?** Only as a map of code that never runs. V8 counts a function that never ran as a single branch, which is why branch coverage is *higher* than line coverage here. It is also why the eraser's branch coverage *fell* once tests reached its real branches. Rendering is "covered" against a mocked canvas that nothing inspects, 33 tests assert only through snapshots, and one test ([`history.test.tsx:5105`](https://github.com/mendozaa0130/excalidraw/blob/master/packages/excalidraw/tests/history.test.tsx#L5105)) has an empty body.

## Testing Evolution

How the suite changed at each step. All counts are from full-suite runs.

| Stage | Commit | Test files | Tests passing | Failing | Line coverage |
| --- | --- | --- | --- | --- | --- |
| Baseline (after syncing upstream) | `227959b72` | 150 | 2,660 | 0 | 77.77% |
| + Characterization tests (encryption 21, eraser 24, snapping 30) | `e91ebefb7` | 153 | 2,735 | 0 | — |
| **Red:** 3 regression tests for #11945 | `8ef92ce6d` | 153 | 2,735 | **3** | — |
| **Green:** fix in `eraser/index.ts` | `983f8dd8a` | 153 | 2,738 | 0 | — |
| **Refactor:** tests unchanged | `699c83413` | 153 | 2,738 | 0 | **78.24%** |

Every count also includes 47 skipped tests and 1 todo, unchanged throughout. The after-coverage run was repeated once: the first attempt hit a pre-existing **flaky test** (`cropElement.test.tsx` "Preserve aspect ratio", which uses `Math.random()` and then exact float equality). It is unrelated to A7 and passed 6 reruns in a row; see [Part 4 notes](https://github.com/mendozaa0130/excalidraw/blob/master/docs/a7-what-the-code-told-me.md#coverage-before-and-after).

What changed in *how* the code is tested, not just how much:

1. **From "it runs" to "it is checked."** Every new test was mutation-checked: I broke the production code on purpose (non-random IVs, erasing locked elements, `<=` changed to `<` in snapping) and confirmed the tests failed, then restored it.
2. **From guessing to pinning.** Four first expectations were wrong, for example that ending a swipe on a stroke erases it, or that `round()` rounds to whole numbers. Characterization means correcting the test to the code's real behavior, and two of those corrections exposed likely bugs.
3. **From characterization to a fix.** The eraser tests from Part 2 gave Part 3 a ready harness. The regression tests for #11945 went straight into the same file, and the 24 characterization tests guarded the Green and Refactor steps.

## Part 3: The defect (issue #11945)

**Issue:** [excalidraw/excalidraw#11945](https://github.com/excalidraw/excalidraw/issues/11945), "Can't delete unlocked freedraw elements from the scene with the eraser", open since 2026-08-23.

**Found by:** decrypting the drawing linked in the issue with the project's own `decompressData`, then running the real `EraserTrail` against each of its 7 strokes. Two are 3-point, constant-width strokes at `strokeWidth` 0.25. For those the outline generator returns **zero points**, and the eraser's hit test passes that empty outline to `getFreedrawOutlineAsSegments()`, whose `invariant` throws. The exception aborts the eraser on every pointer move.

**Red** ([output](https://github.com/mendozaa0130/excalidraw/blob/master/docs/a7-tdd/red-output.txt)): three tests built from the issue's exact stroke data failed with the issue's error, `Error: Freepath outline must have at least 2 points`. My first attempt *passed*, because I had used default stroke options. With the default `variable` style the bug does not occur, so the test had not reproduced the defect.

**Green** ([output](https://github.com/mendozaa0130/excalidraw/blob/master/docs/a7-tdd/green-output.txt)): one `if` in `eraser/index.ts`. When the outline has fewer than 2 points, measure distance to the stroke's own points with the existing tolerance. Whole suite: **153 files, 2,738 passed, 0 failed**, and the type check is clean. All 7 strokes in the issue's drawing now erase.

**Refactor** ([output](https://github.com/mendozaa0130/excalidraw/blob/master/docs/a7-tdd/refactor-output.txt)): split the 120-line `eraserTest` into per-type functions, and extracted `isAnySegmentWithinTolerance` (it had 3 copies) and `toScenePoints` (2 copies). No test file changed, and the suite still passes with the same counts.

Full write-up: [`docs/a7-tdd/README.md`](https://github.com/mendozaa0130/excalidraw/blob/master/docs/a7-tdd/README.md).

## Part 4: Testability findings

Source: [`docs/a7-what-the-code-told-me.md`](https://github.com/mendozaa0130/excalidraw/blob/master/docs/a7-what-the-code-told-me.md)

| # | What fought me | Principle violated | What I would introduce |
| --- | --- | --- | --- |
| 1 | `new EraserTrail(app)` needs the whole 11,501-line `App` but reads 5 members. The tests use a stand-in cast with `as unknown as App`, which the type checker can't verify. | **Low Coupling**, Interface Segregation | A narrow `EraserContext` interface, the same fix A8 applied to `Store` |
| 2 | Hit-testing starts an SVG animation loop (`requestAnimationFrame`), so every test must call `trail.stop()` or leak timers | **High Cohesion**, Single Responsibility | Separate a pure `EraserHitTester` from the visual trail |
| 3 | The real geometry, `eraserTest`, is module-private and only reachable through a trail and the `LaserPointer` smoothing library | Low Coupling (over-hidden) | Export it, or move it beside the collision code in `@excalidraw/element` |
| 4 | `SnapCache` is static global state. If it isn't primed, snapping silently returns "no snap", and tests must prime and destroy it | **Protected Variations**, Low Coupling | Pass reference points as parameters, or make the cache an instance owned by `App` |
| 5 | Snapping takes `AppClassProperties` but reads only `state` and one prop, and secretly depends on the viewport size | **Low Coupling** | Accept only the fields it uses, and filter by visibility outside |
| 6 | `snapDraggedElements` rounds the caller's `dragOffset` object in place | Command–Query Separation | Return the rounded offset, and never write to inputs |
| 7 | `createIV()` reads `window.crypto`, and the trail reads `performance.now()`, so outputs can't be made deterministic | **Protected Variations** | Inject a random-bytes source and a clock |
| 8 | Two freedraw outline generators are chosen by a data field. Nothing in the types says an outline can be empty, and the test helper defaults to the generator without the bug | **Protected Variations**, **Polymorphism** | An explicit outline strategy, with a return type that admits "empty" |
| 9 | Reproducing the bug required fetching and decrypting a share link. `importFromBackend` mixes network I/O with decoding | Low Coupling | Separate "fetch bytes" from "decode bytes" |

For contrast, `encryption.ts` was the easiest to test (100% coverage, 21 tests) because its functions take plain arguments and return results.

**Worth reporting upstream?** Yes, as a **comment on #11945** rather than a new issue or a third PR. The thread has no confirmed root cause: a commenter decrypted the same scene but could not reproduce the bug, probably because it only appears with `constant`-width strokes. Of the two open PRs, [#11972](https://github.com/excalidraw/excalidraw/pull/11972) returns `false` for these strokes, which stops the crash but leaves them un-erasable. [#12031](https://github.com/excalidraw/excalidraw/pull/12031) takes the same approach as my fix. A comment with the root cause and the regression tests would help the maintainers choose. I have not posted one yet.

## Part 5: Write-Up

### What did testing this code tell me about how the project is built?

Excalidraw is built around one very large `App` class (11,501 lines), and much of the editor's logic takes a reference to all of it. The eraser needs 5 of its members and snapping reads only `app.state` and one prop, yet both demand the whole object. To test them without mounting the editor I had to hand-build stand-ins and cast them. The code that was easy to test, `encryption.ts`, takes plain arguments and returns plain results. It went from 34% to 100% coverage with 21 tests, while the eraser needed a fake app, an animation loop shut down after every test, and its real logic sat in a private function.

The suite looks strong (2,700+ tests, 78% line coverage), but much of it mounts the whole editor and asserts through large snapshots, so code like the renderer is "covered" without anything checking its output. The coverage number describes how much code *runs*, not how much is *checked*.

### What was the defect, how did I find it, and what was the smallest fix?

Upstream issue #11945: the eraser cannot delete some freehand strokes. I downloaded the drawing linked in the issue, decrypted it with the project's own decoder, and ran the real eraser against each stroke. The two failing strokes are 3-point, constant-width strokes at the thinnest width. Their outline is empty, and the eraser passes it to a helper whose `invariant` throws, which aborts the eraser on every pointer move. The smallest fix was one `if`: when the outline has fewer than 2 points, measure distance to the stroke's own points with the tolerance the eraser already uses.

### Where did the AI assistant help, and where did it mislead me?

**It helped** by decrypting the issue's drawing and probing each stroke, which led straight to an exception the upstream thread had not found in two months. It also mutation-checked every new test, and noticed that the default coverage command counted `node_modules`.

**It misled me, or would have:**

- **A Red test that passed.** Its first reproduction test used default stroke options and passed immediately. Taken at face value, it would have "confirmed" there was no bug.
- **Tests of what the code *should* do.** Four of its first characterization expectations were wrong, for example assuming `round()` rounds to whole numbers when it rounds to 6 decimals.
- **Tests that assert nothing.** To explore, it wrote "probe" tests that only `console.log` results. They pass no matter what and raise coverage, which is exactly the assignment's `divide(10, 2)` example. They were deleted.
- **Overconfident claims.** Its first draft said an upstream commenter had already found the root cause. The comment says the opposite.

### Which component would I least like to change without tests?

**`excalidraw-app/collab/` and the share-link code.** It is the least tested area (`Collab.tsx` 49% lines, `excalidraw-app/` 46% overall). It depends on the network, Firebase and WebSockets, which makes it the hardest to test. And it handles the encryption keys in room and share links, so a silent regression could send a drawing unencrypted or to the wrong room, and no test would notice.

## AI Use Log

See [`docs/ai-use-log-a7-testing.md`](https://github.com/mendozaa0130/excalidraw/blob/master/docs/ai-use-log-a7-testing.md) for what Claude Code did versus what I did on this assignment.
