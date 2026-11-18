# Final Project: Code Complete

**Feature:** a **partial eraser** for freehand strokes. It is a new, opt-in eraser mode that cuts away only the part of a pen stroke the eraser touches, instead of deleting the whole element. It addresses upstream issues [#9199](https://github.com/excalidraw/excalidraw/issues/9199) and [#4904](https://github.com/excalidraw/excalidraw/issues/4904).

**Branch:** [`feat/partial-eraser`](https://github.com/mendozaa0130/excalidraw/tree/feat/partial-eraser). All links below are pinned to commit [`89d5c84cd`](https://github.com/mendozaa0130/excalidraw/commit/89d5c84cdff5a8b01f889dd477ff9325cc4674f6).

| Deliverable | Link |
| --- | --- |
| Design note and rejected alternatives | [`docs/DESIGN.md`](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/DESIGN.md) |
| Pull request description (not submitted) | [`docs/PR.md`](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/PR.md) |
| Build notes (Part 2) | [`docs/final-project/BUILD.md`](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/BUILD.md) |
| Project rules (Part 3) | [`docs/final-project/PROJECT-RULES.md`](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/PROJECT-RULES.md) |
| Code complete (Part 4) | [`docs/final-project/CODE-COMPLETE.md`](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/CODE-COMPLETE.md) |
| Self-review (Part 5) | [`docs/final-project/SELF-REVIEW.md`](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/SELF-REVIEW.md) |
| AI use log | [`docs/ai-use-log-final-project.md`](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/ai-use-log-final-project.md) |

## Commits

The branch is off `master` and follows the project's `type(scope): subject` convention.

| Commit | What |
| --- | --- |
| [`048a2637c`](https://github.com/mendozaa0130/excalidraw/commit/048a2637ca86747f27f46a7fd98a70d9b8ff701a) `docs(repo): add design note for the partial eraser` | The design, as written before the code |
| [`f3aeba4c5`](https://github.com/mendozaa0130/excalidraw/commit/f3aeba4c53118dfaaa7a7a1716cb28613878ddee) `feat(editor): add a partial eraser mode that cuts freedraw strokes` | All source, tests, snapshots, strings and the CHANGELOG entry |
| [`f87256e04`](https://github.com/mendozaa0130/excalidraw/commit/f87256e0448a482977ec7d97746cf0565a3af287) `docs(repo): record the partial eraser build, project rules, demo and review` | Course write-ups, test output and the demo |
| [`3f2c0ea9a`](https://github.com/mendozaa0130/excalidraw/commit/3f2c0ea9a39352e09e4990b57da69da28e80d0ef) `docs(repo): add pull request description for the partial eraser` | `docs/PR.md` |
| [`89d5c84cd`](https://github.com/mendozaa0130/excalidraw/commit/89d5c84cdff5a8b01f889dd477ff9325cc4674f6) `docs(repo): add AI use log for the final project` | AI use log |

## It works

The demo was run against the real app (`excalidraw-app` dev server), driven by headless Chromium with real mouse events. The [script and output](https://github.com/mendozaa0130/excalidraw/tree/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/demo) are in the repo.

| Before: a stroke and a rectangle | After one partial-erase drag across both |
| --- | --- |
| ![before](https://raw.githubusercontent.com/mendozaa0130/excalidraw/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/demo/1-before.png) | ![after](https://raw.githubusercontent.com/mendozaa0130/excalidraw/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/demo/3-after-partial-erase.png) |

The stroke is cut where the eraser crossed it. The rectangle the eraser also crossed is untouched, and the hint bar shows the mode. One `Cmd+Z` restores the original stroke, with its original id.

```
before: [ 'freedraw:nHHI4a', 'rectangle:SjpETV' ]
eraserMode: partial | button label: Eraser (partial: cuts pen strokes) | hint: Erasing parts of pen strokes. Click the eraser again to erase whole elements
after: [ 'freedraw:O3Yhac', 'freedraw:vKDxzX', 'rectangle:SjpETV' ]
after undo: [ 'freedraw:nHHI4a', 'rectangle:SjpETV' ]
page errors: none
```

## Acceptance criteria

These come from `DESIGN.md` §1 and were written before any code. "Evidence" is the test that checks each one. Test files: `freedrawSplit.test.ts` (domain), `partialErase.test.ts` / `eraser.test.ts` (editor unit), `partialEraser.test.tsx` (mounts the whole editor), `restore.test.ts`.

| # | Criterion | Status | Evidence |
| --- | --- | --- | --- |
| 1 | With `eraserMode` at its default, existing eraser behavior is unchanged | ✅ | A7 `eraser.test.ts` (27 tests) unchanged and passing; system test _"still erases whole strokes in element mode"_ |
| 2 | Dragging across the middle of a stroke leaves two strokes, and the original is deleted | ✅ | _"splits a stroke erased across its middle…"_ (unit and system); _"keeps every surviving point outside the tolerance"_ |
| 3 | Erasing across one end leaves one shorter stroke | ✅ | _"shortens a stroke erased across one end"_ |
| 4 | Covering the whole stroke leaves nothing | ✅ | _"returns no fragments when the whole stroke is erased"_; _"deletes a fully covered stroke without adding fragments"_ |
| 5 | Fragments keep style, `groupIds`, `frameId`, `link`, `customData`, and pressures aligned with points | ✅ | _"copies style, groups, frame, link and customData to fragments"_; _"keeps pressures aligned and interpolates them at the cut"_ |
| 6 | Surviving ink renders where it was. Each fragment is rebased to `[0, 0]` with a matching size | ✅ | _"rebases fragments to start at [0, 0] with matching size"_; _"keeps the ink of a rotated stroke where it was drawn"_ |
| 7 | One drag is one undo step, and redo re-applies it | ✅ | System: undo stack +1, `Ctrl+Z` gives back the original id, `Ctrl+Shift+Z` gives 2 strokes again |
| 8 | Only freedraw is affected in partial mode | ✅ | _"doesn't touch non-freedraw elements"_; system _"doesn't erase non-freedraw elements in partial mode"_; demo |
| 9 | Locked strokes are not cut | ✅ | Unit _"doesn't touch locked strokes"_; system _"doesn't cut locked strokes"_ |
| 10 | Tiny fragments are dropped | ✅ | _"drops fragments shorter than the minimum length"_ |
| 11 | Clicking the active eraser toggles the mode. It is kept in the browser and never exported or sent to the server | ✅ partly | Toggle: system test, plus the command palette test. Never exported: _"should not serialize eraserMode"_. Kept locally: _"should keep the locally stored eraserMode"_. **A real page reload was not tested.** |
| 12 | Hosts can set it with `initialData` / `updateScene`, and invalid values fall back to the default | ✅ | _"uses the eraser mode a host sets through updateScene"_; _"should replace an invalid eraserMode with the default"_ (`initialData` goes through the same `restoreAppState`) |

**Added during the build**, beyond the criteria: a 250,000-point stroke doesn't crash; the hint bar describes partial mode; partial mode marks nothing for whole deletion, not even groups; and the erased ink is confirmed to remain in a saved file (a known risk, documented in `DESIGN.md` §6).

## Project rules I had to follow

Full detail with quotes: [PROJECT-RULES.md](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/PROJECT-RULES.md).

| Rule (source) | What it made me do |
| --- | --- |
| _"Make sure the title starts with a semantic prefix"_ (contributing guide). CI also has **`requireScope: true`**, with scopes limited to `app`, `editor`, `packages/excalidraw`, `packages/utils`, `docker`, `repo` (`semantic-pr-title.yml`) | `feat(editor): …` for the code and `docs(repo): …` for the docs. `element` isn't an allowed scope, so `editor` it is, following upstream usage (`fix(editor)` / `feat(editor)`: 143 of the last 300 subjects) |
| _"Where possible, prefer implementations without allocation"_ (`.github/copilot-instructions.md`) | Rewrote the hit test so it doesn't create a point for every sample. It now uses a `Float64Array` and scalar math |
| Test naming. There is no written rule, but 478 tests start with `it("should …`, and `given…` names appear only in my own files | Renamed all 39 new tests from `givenX_whenY` to plain sentences. **I'd have kept given/when/then**, but the project's style wins |
| ESLint `import/order` and `consistent-type-imports`, plus Prettier (`.eslintrc.json`, `@excalidraw/prettier-config`) | `eslint --max-warnings=0` and `tsc` are clean. My files pass Prettier. The repo's `test:other` fails only on 1,146 earlier course files under `docs/` |
| _"must contain PR link"_ (`CHANGELOG.md` guidelines) | Entry added under `## Unreleased`. **It links the issues instead**, because no PR exists. That fails the rule until a PR exists |
| _"For major changes, please open an issue first"_ | The issues already exist. A design comment on #9199 is the next step, and **it was not posted** |
| DCO / CLA | **Neither is required.** Nothing in the docs, the 12 workflows or `LICENSE` (MIT) mentions one. The sign-offs in history come almost entirely from one maintainer |
| Branch names. The guide only says `git checkout -b your-branch-name` | `feat/partial-eraser`, matching upstream's `feat/freedraw-ovoids` |
| `.husky/pre-commit` exists, but its only line is commented out | Ran the CI checks by hand |

## Test output

All four test levels were run, and each Red/Green step was saved with its output ([folder](https://github.com/mendozaa0130/excalidraw/tree/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project)).

| Step | Red | Green |
| --- | --- | --- |
| `splitFreedrawByPath` (unit, domain) | 13 of 15 failed. The 2 "returns null" tests passed against the stub, which proves nothing | 15/15 |
| `applyPartialErase` (unit, editor) | 6 of 11 failed. All 5 "doesn't touch" tests passed against a stub that touches nothing | 11/11 |
| System (whole editor) | **First red for the wrong reason**: the test editor's viewport was 0×0, so a dragged eraser hit nothing. After fixing the harness, 5 of 7 failed | 7/7 |
| Self-review: palette entry | Failed without the fix (`expected undefined to be defined`) | passes |
| Self-review: 250k-point stroke | `RangeError: Maximum call stack size exceeded` | passes |

**Full suite**, final run on the branch:

```
$ yarn test:app --watch=false        # vitest run
 Test Files  159 passed (159)
      Tests  2826 passed | 47 skipped | 1 todo (2874)
exit code 0

$ yarn test:typecheck                # tsc
exit code 0

$ yarn test:code                     # eslint --max-warnings=0 --ext .js,.ts,.tsx .
exit code 0
```

That is 2,783 tests before the feature plus 43 new ones.

**Along the way:**
- **Snapshots.** The first run had 132 failures. Every snapshot change was the one new line `"eraserMode": "element",`. A further 14 `contextmenu` failures were a cascade from a retried snapshot test: that file passes 17/17 on clean `master`, which I checked by stashing my changes.
- **One flaky run.** `duplicate.test.tsx` failed once with "still loading", a mount timeout under full-suite load. It passed 3/3 on its own and in the next full run. Both runs are saved.

## Self-review notes

I read `git diff master...feat/partial-eraser` top to bottom, as if someone else wrote it. Full notes: [SELF-REVIEW.md](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/final-project/SELF-REVIEW.md).

**Three things I changed after reading it:**

1. **The toggle Action was unreachable.** The command palette lists its actions explicitly, and this one wasn't listed, so nothing could trigger it. My own BUILD.md said it worked. I added it to the palette, with a test that fails without the fix.
2. **Strokes with about 200,000+ points crashed the eraser.** `Math.min(...points)` overflows the call stack, and it was inside the very bounds check the design added to protect against huge strokes. I had also re-implemented a helper that already existed. Fixed with a failing 250,000-point test first, then reusing `getBoundsFromPoints`.
3. **A test could never fail.** _"doesn't touch other members of a cut stroke's group"_ put the other stroke outside the eraser, so it passed regardless of the group logic. I replaced it with a test on `EraserTrail`, where group expansion happens. A mutation check (deleting the early return) makes it fail.

Smaller fixes: a misleading JSDoc, and an export nothing outside its file used.

**What a reviewer will most likely object to:** a cut stroke is **replaced by new elements with new ids**. That breaks `#element=` links, comment anchors and any host data keyed by id, and it leaves a tombstone holding the full original ink. I did it because the alternative, a mask or erased ranges stored on the element, changes the file format. Every older or third-party reader would then **draw the erased ink again**, which is worse for someone who erased something so it wouldn't be seen. To limit the cost, fragments keep `link`, `customData`, groups and frame, tiny pieces are dropped, and the mode is opt-in.

## AI Use Log

See [`docs/ai-use-log-final-project.md`](https://github.com/mendozaa0130/excalidraw/blob/89d5c84cdff5a8b01f889dd477ff9325cc4674f6/docs/ai-use-log-final-project.md) for what Claude Code did versus what I did on this project.
