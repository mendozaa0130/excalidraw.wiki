# Build Demo and Applied Analysis

## Build Notes

### Prerequisites installed, with versions

- Node.js v22.20.0 — already present, not installed by me
- npm 10.9.3 — already present
- Yarn 1.22.22 — not pre-installed and not resolvable via Corepack (see Issue 1
  below); invoked instead through `npx --yes yarn@1.22.22 ...` for every command

### Exact commands run, in order

```
npx --yes yarn@1.22.22 test:typecheck
npx --yes yarn@1.22.22 test:update
npx --yes yarn@1.22.22 start
```

### Build time

Total hands-on setup-to-running time: roughly 6–7 minutes of actual command
execution.

### Everything that went wrong, and how it was solved

This section is worth more than the one where everything worked.

1. **`yarn: command not found`** — Node/npm were present but Yarn wasn't, despite
   `package.json` declaring `"packageManager": "yarn@1.22.22"` (a Corepack pin).
   Ran `corepack enable` to activate it — failed with `EACCES` trying to symlink
   `pnpm` into `/usr/local/bin`, because that directory isn't writable by the
   current user. Workaround: never installed Yarn globally at all — ran every
   Yarn command as `npx --yes yarn@1.22.22 <command>` instead, which sidesteps
   global install entirely.
2. **`tsc: command not found`** on the first typecheck attempt — turned out
   `node_modules` didn't exist at all; this was effectively a fresh checkout that
   had never had dependencies installed. Solved by running `yarn install` before
   anything else. This is a real gap: nothing in the repo's own docs told me to do
   this first.
3. Dozens of "unmet peer dependency" warnings from Radix UI packages during
   `yarn install` (react/react-dom peer range mismatches). Cosmetic — install
   still completed cleanly, nothing broke because of them.
4. A false-positive TypeScript error in VS Code (`Cannot find module
   '@excalidraw/common'` in `setupTests.ts`) that the command-line `tsc` did not
   reproduce. Root cause: VS Code's TypeScript server had indexed the project
   before `node_modules` existed (issue 2 above), cached "module not found," and
   never rechecked after the install finished. Fixed with "TypeScript: Restart TS
   Server" in VS Code — no code change needed. This one cost real time because it
   looked like a real bug until the plain `tsc` run proved it wasn't.
5. The same root permissions issue (issue 1) also broke Claude Code's own
   auto-updater (`claude doctor` reported `Last update attempt: failed
   (no_permissions)`), since it too was installed under
   `/usr/local/lib/node_modules`. Migrated to the native installer
   (`claude install`), which put a working copy at `~/.local/bin/claude` — no
   sudo required going forward.
6. The migration left two copies of Claude Code installed. Removing the old one
   (`npm -g uninstall @anthropic-ai/claude-code`) needed sudo, and this session's
   shell has no real TTY — `sudo -n` failed outright, and even piping the command
   through the session's `!`-prefixed shell still failed with "a terminal is
   required to read the password." Had to hand this off entirely: the user ran
   `sudo npm -g uninstall @anthropic-ai/claude-code` in an actual Terminal.app
   window, which is the only environment here that can prompt for a password.
7. Also had to manually append `export PATH="$HOME/.local/bin:$PATH"` to
   `~/.bash_profile`, since the native installer detected and warned about this
   but doesn't do it automatically.

### How accurate the project's own documentation turned out to be

- `CONTRIBUTING.md` is a one-line stub that just points to docs.excalidraw.com —
  there is no local dev setup guidance in the repo itself at all. No mention of
  running `yarn install` first, no Node/Yarn version prerequisites stated
  in-repo, nothing about Corepack potentially failing on a locked-down machine.
- `README.md`'s "install" section is exclusively about consuming the published
  npm package (`npm install @excalidraw/excalidraw`) for someone building their
  own app with the library — it says nothing about cloning and running this
  monorepo itself.

## Analysis and Design Discussion

Analysis means looking at what the system already does and understanding why it
works that way without changing anything. For example, when looking into
self-hosting fonts, I did not just rely on the README. I looked at
`scripts/woff2/woff2-vite-plugins.js` and followed the code to see how Excalidraw
handles fonts in different build modes. I found that during development, the fonts
are served directly from `packages/excalidraw/fonts`, while production builds use a
hardcoded `OSS_FONTS_CDN` and only fall back to the app's own domain if the CDN
request fails. This is analysis because I am figuring out the system's current
behavior, where that behavior is implemented, and what conditions cause it to
change instead of making assumptions based on the README. Design comes after
analysis and focuses on deciding how the system should be changed to meet a
specific goal. For example, if the goal was to deploy the app on a class server
that could not connect to Excalidraw's CDN, a design decision could be to change
`woff2-vite-plugins.js` so the CDN URL can be controlled with a build-time
environment variable, such as `SELF_HOST_FONTS=true`. This would let the
production build use fonts from the same server without having to manually change
the build script each time. Basically, analysis is figuring out how the system
works now, while design is deciding what specific changes should be made to get
the system to work the way we want.

## Domain Model

This is a conceptual **domain model** of Excalidraw's problem domain — collaborative
whiteboard drawing — not a class diagram of the codebase. It shows the real-world
concepts a user or product owner would recognize, the associations between them
(with multiplicities and role names), and attributes only where they matter. It
deliberately has **no methods, no visibility markers, and no types**, since those
belong to a class diagram, a different artifact used later in design.

![Excalidraw domain model](https://raw.githubusercontent.com/mendozaa0130/excalidraw/master/docs/domain-model.png)

| Class | What it represents |
|---|---|
| **Drawing** | A whiteboard document a user creates, made up of elements. |
| **Element** | A single visual object placed on a drawing — a shape, text, image, or arrow. |
| **Group** | A set of elements bundled so they can be selected and manipulated together. |
| **Frame** | A named region that organizes a subset of elements, e.g. for export or presentation. |
| **Collaborator** | A person viewing or editing a drawing, live or asynchronously. |
| **CollaborationSession** | A live real-time session that lets multiple collaborators edit the same drawing together. |
| **Library** | A saved collection of reusable element templates a user can drop into any drawing. |

- **Drawing** *(1 owner)* contains *(0..\* elements)* **Element**
- **Drawing** *(1 hostedDrawing)* is hosted in *(0..1 session)* **CollaborationSession**
- **CollaborationSession** *(1 session)* includes *(2..\* participants)* **Collaborator**
- **Collaborator** *(1 author)* creates *(0..\* authoredElements)* **Element**
- **Element** *(0..\* members)* belongs to *(0..1 group)* **Group**
- **Element** *(0..\* placedElements)* is organized within *(0..1 frame)* **Frame**
- **Library** *(0..\* libraries)* supplies templates to *(0..\* drawings)* **Drawing**

The diagram source (Mermaid) is committed at
[`docs/domain-model.mmd`](https://github.com/mendozaa0130/excalidraw/blob/master/docs/domain-model.mmd),
alongside the rendered image at
[`docs/domain-model.png`](https://github.com/mendozaa0130/excalidraw/blob/master/docs/domain-model.png).

```mermaid
classDiagram
    class Drawing {
        title
        createdOn
        lastModifiedOn
    }
    class Element {
        category
        position
        rotation
        opacity
    }
    class Group {
        label
    }
    class Frame {
        name
    }
    class Collaborator {
        displayName
        cursorColor
    }
    class CollaborationSession {
        roomCode
        startedOn
    }
    class Library {
        title
        source
    }

    Drawing "1 owner" --> "0..* elements" Element : contains
    Drawing "1 hostedDrawing" --> "0..1 session" CollaborationSession : hosted in
    CollaborationSession "1 session" --> "2..* participants" Collaborator : includes
    Collaborator "1 author" --> "0..* authoredElements" Element : creates
    Element "0..* members" --> "0..1 group" Group : belongs to
    Element "0..* placedElements" --> "0..1 frame" Frame : organized within
    Library "0..* libraries" --> "0..* drawings" Drawing : supplies templates to
```

## Representational Gap Findings

Tracing three domain concepts into the actual code:

| Domain concept | Where it lives in the code | How close is the match? |
|---|---|---|
| **Element** | `packages/element/src/types.ts` — the `ExcalidrawElement` discriminated union (`ExcalidrawRectangleElement`, `ExcalidrawTextElement`, `ExcalidrawArrowElement`, etc., all built on a shared `_ExcalidrawElementBase`) | **Close.** Every domain notion of "a shape/text/arrow on the drawing" maps onto one variant of this union, and the base fields (`x`/`y`, `angle`, `opacity`) line up with what the domain model calls `position`, `rotation`, `opacity`. |
| **Collaborator** | `packages/excalidraw/types.ts:74` — the `Collaborator` type (`username`, `color`, `pointer`, `id`, `socketId`, …) | **Very close, almost 1:1.** The code even uses the same name. It carries a bit more than the domain model needs (`isSpeaking`, `isMuted`, `isInCall` for voice chat) but the core shape — "a person, their cursor, their color" — matches directly. |
| **Drawing** | No single class. Split across `Scene` (`packages/element/src/Scene.ts` — just an element array + lookup caches, no metadata), `AppState.name` (held as React component state inside `App`, `packages/excalidraw/components/App.tsx`), and two independent persistence keys, `LOCAL_STORAGE_ELEMENTS` and `LOCAL_STORAGE_APP_STATE` (`excalidraw-app/data/localStorage.ts`) | **Poor.** There is no object anywhere that represents "one drawing" as a single thing bundling its content and its metadata. |

**The gap that costs something:** `Drawing` is the poor match. `Scene` only ever
manages the elements array; the document's name lives in `AppState`, owned by the
`App` React component; and on save, those two pieces are written to two separate
`localStorage` keys that have to be read back and re-joined by convention rather
than through any interface that enforces they stay together. There's no field
anywhere for `createdOn`/`lastModifiedOn` at the drawing level — because there's no
"drawing" object to put it on, only a bag of elements and a separately-tracked name.
That absence is exactly why the domain model called for a `Drawing` class: without
one, a feature like "list my saved drawings with a last-modified date" or
"duplicate this whole drawing" has to be built by hand-stitching Scene + AppState +
storage each time, instead of operating on one entity — the representational gap
directly becomes implementation cost the moment the product needs to treat a
drawing as a first-class thing.

## Iteration

Which phase current development resembles, and why. Excalidraw's current
development mostly looks like the Construction phase because the team is mainly
adding features and fixing existing problems instead of making major changes to
the architecture. Recent PRs include things like sticky notes (#12064), bucket fill
(#11799), eyedropper improvements (#11859), and snapping element bitmaps to whole
device pixels (#12063). These changes are being added to the same element model,
canvas renderer, and package structure that have been around for a while. The major
architectural decisions, such as how elements are represented, how collaboration
works, and how rendering is handled, seem to already be established, so the team is
mostly building on what is already there. One thing that makes the phase a little
less clear is that excalidraw.com continuously deploys from master, meaning merged
PRs can quickly become available to real users. This could look like the Transition
phase, but I think it makes more sense to say that Construction and Transition are
happening at the same time. Since Excalidraw is an open source project that is
constantly shipping updates, building features and putting them in front of users
are basically happening together.

What a single iteration looks like. A single iteration for Excalidraw is basically
one pull request. Most PRs focus on one specific feature or fix and use labels such
as `feat(editor)`, `fix(app)`, or `perf(editor)`. They are usually squash-merged
with the PR number included, such as `fix(editor): dismiss dropdown menus on
outside clicks (#12053)`. There are also recurring commits, like translation
updates from Crowdin, that bring community translations back into the project. The
web app can have several of these changes happen in a single day, but the npm
library has a much slower release cycle. The `@excalidraw/excalidraw` package can
be hundreds of commits behind master because many PRs are grouped together before a
new version is released. This means Excalidraw basically has two iteration cycles
happening at once. The web app changes frequently as individual PRs are merged and
deployed, while the npm library collects many of those changes and releases them
together in larger updates.

## AI Use Log

See [`docs/ai-use-log.md`](https://github.com/mendozaa0130/excalidraw/blob/master/docs/ai-use-log.md)
in the main repo for a full account of what was AI-drafted versus student-written
for this assignment.
