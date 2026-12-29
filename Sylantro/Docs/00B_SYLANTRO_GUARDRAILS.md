# Sylantro — Project Guard Rails

**Project-level. Sylantro only.** Companion to `00A_STUDIO_CONVENTIONS.md`.
Version 0.23 · 26 December 2026 · Ships in every agent prompt, alongside `00A`,
`00_DECISION_LEDGER.md` and the task's own documents.

---

## 0. What this is

`00A` holds the studio's conventions. It is identical in every project and is canonical: this
document does not restate it. `00B` holds what only Sylantro has: its stop conditions and
prohibitions, its build and test commands and its pre-archive checklist. It
holds rules only: tasks and their results are in the milestone documents (SLT-007).

**What Sylantro is.** A recipe app that turns a binder of printed recipes into structured
recipes, one camera page at a time, for Pops's partner on iPhone (SLT-020). Reading and
structuring happen on the device (SLT-040). **Her data outlives the app** (SLT-030): no page
photo is thrown away on its own (a recipe she deletes goes entirely, SLT-157), an open-format copy of every recipe lives in Files, and the store is
never wiped (SLT-031). Nutrition, protein and phenylalanine per serving, comes later (SLT-022).

**Authority, in order:**

1. `00_DECISION_LEDGER.md` is HEAD for every design ruling (SLT-001).
2. `00A` governs how any agent session runs.
3. `00B` governs what is specific to Sylantro.
4. The task's design document governs the task.

Where two of them seem to disagree, that is a stop condition (`00A` §4). Do not prefer either.

**`02_ARCHITECTURE.md` is the architecture contract once Pops accepts it.** Until then it is a
draft, and no app code is written from it except Task A-1 (`17`).

**How `00B` grows.** As `00A` §0 says: a lesson from Sylantro goes into its ledger first, and into
`00B` once it is a standing rule for Sylantro's sessions. When another project needs the same
rule, it is promoted to `00A` in project-neutral terms, and this document cites it instead.

**Paths.** A path with no prefix (`SylantroApp.swift`) is in the source folder,
`sylantro-ios/Sylantro/Sylantro/`. `PROJ/` is `sylantro-ios/Sylantro/`, which holds
`Sylantro.xcodeproj`, `Sylantro.xcworkspace` and `Docs/`. `REPO/` is the repository root,
`sylantro-ios/`. `LIB/` is the SyLib package root, `sylib-swift/`, reached as `../../sylib-swift`
from `PROJ/`.

**The project file is Xcode 27's JSON format**, `PROJ/Sylantro.xcodeproj/project.xcproj`, not the
older `project.pbxproj`. Build settings are keys in each target's `"build-settings"` object. A
task that names a build setting names it there.

---

## 1. Exceptions to `00A`

**Results under each task** (SLT-007). `00A` §6 (v1.15) has the session add a row to the document's
Results log. In Sylantro the results go under the task's own Results heading instead, as §8 says.
This is not a conflict to stop on: §8 wins. The exception goes once Sylantro carries `00A` v1.16,
which says the same.

Otherwise Sylantro's documents follow `00A` as written. *(SyJong and Score It \* may change SyLib's
public signatures under their E-1; Sylantro has no such exception until Pops grants one.)*

---

## 2. Stop conditions (Sylantro)

These are in addition to `00A` §4. Halt and ask; do not resolve inline.

| Condition | Why |
|---|---|
| **A task that uses the camera, photo library, microphone, location or another permission without naming its `Info.plist` usage-description key and Pops's approved string** | The app crashes on first use, and only on a device (M2-4 missed `NSCameraUsageDescription`, 23 Nov 2026). The key is Pops's or Claude's at his request, never the agent's |
| App code no task names, or structure `02_ARCHITECTURE.md` doesn't specify | The structure is designed upstream (§0) |
| **Any code path that deletes, truncates, overwrites or moves aside the store's files**, or deletes a `SourcePage`'s original photo, other than a task that names it (Delete Recipe, M2-4f, SLT-157) | Her data outlives the app (SLT-030, SLT-031) |
| **A store that fails to open handled by anything but `02` §5.3's recovery screen**: no `fatalError`, no wipe, no silent fresh store | SLT-031 |
| A network call of any kind in the reading or structuring path, or any page image, text or recipe sent off the device | Extraction is on-device only (SLT-040) |
| A structuring result saved without passing the schema check | Nothing is guessed silently (SLT-042) |
| An ingredient saved without its verbatim line | SLT-042 |
| Reading or structuring work on the capture path, so the camera waits on it. The one exception is Save's fast read of the last page's bottom lines to decide whether to ask "Is there a page 2?" (SLT-046); reading anything more at Save is a stop | Scanning never waits on processing (SLT-041) |
| A change to any SwiftData `@Model` that the task does not name | Once a CloudKit Production schema is deployed it is additive-only (SLT-015) |
| A synced model property that is non-optional with no default value, or a non-optional relationship | CloudKit refuses to load the store, and the app traps on launch (SLT-014) |
| Nested recipe data (ingredient groups, steps, OCR words) stored as its own `@Model` rather than as JSON `Data` | SLT-061 |
| **Image bytes in either store**: a photo, page scan, crop or thumbnail as `Data` or `[UInt8]` on any `@Model`, with or without `@Attribute(.externalStorage)`, or inside a JSON `Data` property. A photo's record holds only metadata and a file reference | No image data in the database (SLT-053) |
| Turning on CloudKit sync for the store (`cloudKitDatabase`), or a change to the container, entitlements or capabilities | Sync stays off until the real models exist (SLT-014); entitlements are Pops's |
| A change to the bundle ID, display name, team or signing | Each matches a registered record (SLT-011) |
| Anything under `Domain/` importing SwiftUI, SwiftData, UIKit, Vision, VisionKit or FoundationModels | SLT-081 |
| A write to the synced store from anywhere but the writer `02` §5.2 names | SLT-082 |
| A unit conversion, gram weight, nutrient value or phenylalanine estimate the task does not give | Nutrition values are specified upstream and checked with her clinic (SLT-022) |
| User-facing text the task does not give verbatim: UI copy, alerts, help, About, iCloud wording, App Store metadata | Copy is Pops's. The agent pastes it; it never writes it |
| A real binder page, its photo, its OCR text or a recipe made from it appearing anywhere git can see it, fixtures included | It is her personal data; test fixtures are made-up pages |
| A new dependency, SDK or network endpoint | None is planned beyond SyLib and Apple's frameworks |
| A SyLib edit the task does not name | `00A` §3 |
| Sylantro's or SyLib's suite total falls without a deletion the task names | A suite that silently shrinks has stopped testing something |
| The pinned test destination (§5) is unavailable, or the installed Xcode cannot build SyLib | `00A` §7. Never substitute another device, runtime or toolchain |

---

## 3. Standing prohibitions (Sylantro)

In addition to `00A`. These apply to every task, in perpetuity.

- **The rules live outside the UI.** The recipe types, the ingredient-line parser, unit
  normalization and the schema check live in `Domain/` and import none of the frameworks in §2,
  so they are tested with plain values (SLT-081).
- **The template stays until a task replaces it.** `Item.swift`, `ContentView.swift` and the store
  in `SylantroApp.swift` are left as they are until a task names their replacement, except for the
  change Task A-1 names.
- **Logging goes through SyLibCore's `AppLogger`, never `print()`.** Log no recipe text or OCR
  text above debug level.
- **Toolbar symbol buttons are SyLib's `IconButton`** (SLT-089), with `context: .toolbar`, both
  as a button and as a `Menu`'s label; never a bare `Button` or `Image(systemName:)`. Text buttons
  such as Done stay text.
- **Screens use SyLib's UI components wherever one fits** (SLT-161): `CapsuleButton`, `IconButton`,
  `MoreMenu`, `EmptyStateView`, `SettingRow` and the rest of `SyLibUI`, never a hand-rolled
  equivalent. When SyLib lacks one, or one needs a new size or style, stop and say so: the task
  that changes SyLib is Claude's to write. SyLib's `.md` docs never name an app; its code
  comments may, and are never edited for that.
- **Alerts are plain and centered** (SLT-088): every confirmation or message uses SwiftUI's
  `.alert`, never `.confirmationDialog`, an action sheet or a popover anchored to a button. *Why:*
  Pops, 22 Nov 2026: "all alerts should be normal alerts and not try to point to anything. swfitui still is furbar with this."
- **Unit tests use Swift Testing** (`@Test`, `#expect`), never XCTest. Sylantro has no UI test
  target (SLT-016).
- **Build through `Sylantro.xcworkspace`**, never the bare project.
- **Previews and simulators** (`00A` v1.19 §3; it wins over the `00A` §3 here until this project adopts
  v1.19). No agent adds a `#Preview`, Claude included, unless Pops asks for one, and no task or
  check asks for them; one that does is out of date there, so skip that part. Those already there stay:
  change one only when a change to its view would stop it compiling, with the smallest fix. Never
  render, refresh or inspect one, nor check a layout or behavior "by preview".
  (Pops, 26 Dec 2026.) No simulator or device sessions unless Pops asks in that message. Here that also means no
  view-hierarchy dumps and no Accessibility Inspector. The camera, Vision and Foundation Models are
  checked by Pops on a device; the build and the suite on the pinned simulator (§5) are the
  session's checks.
- **One project at a time:** `00A` §3. The shared package a task may touch is SyLib, and only where
  the task names the change.
- **Edit files with the editor's own file tools**, never `sed`, `awk`, `perl`, `tee` or shell
  redirection (`>`, `>>`); an edit too large for those tools is a short `python3` script (`00A` §9).
  The terminal is otherwise for building and testing (§5), read-only `git` (`00A` §9) and read-only
  searches (`grep`, `find`, `ls`, `cat`). *Why:* Pops, 16 Nov 2026: Xcode's permission check reads a
  `sed` script's own syntax as separate commands and stops to ask about each.
- **Read files with the editor's own file tools too**: to see part of a file, the editor's read with
  its line range, or `grep -n` to find the lines. **No `sed`, `awk`, `perl`, `head` or `tail` at all,
  not even to print.** *Why:* Pops, 16 Nov 2026.
- **No Release builds** (Pops, 26 Dec 2026). No agent makes one, Claude included, for a task, a check
  or a batch. Debug builds and the task's own tests are the check. A task or prompt that asks for a
  Release build is out of date there: skip that step and carry on. Whatever only Release shows is
  dealt with when Pops makes a TestFlight build. *Why:* Pops: they cost time and tokens, and more as a
  project grows. (`00A` v1.18 §8, carried until this project adopts it.)

---

## 4. Session start

1. Read `00_DECISION_LEDGER.md`. It comes first because it is the only place a reversed ruling is
   visibly current.
2. Read `00A` and this document.
3. Read the task, and only the documents it names as inputs. Sylantro's documents are in
   `PROJ/Docs/`. SyLib's usage docs are in `LIB/Docs/`.
4. Run `git status --short` and record it and the branch in the session summary. Work on that
   branch as found: Pops manages git, and an agent only reads it (`00A` §9). Changes already in the
   tree are Pops's and are never a reason to stop (`00A` §9).
5. Inspect the existing tree, and extend what is there.

---

## 5. Validation (Sylantro's commands)

`00A` §7 and §8 govern, and override any agent-side memory that says otherwise. These are
Sylantro's actual commands.

**Toolchain.** Xcode 27 (the iOS 27 SDK). The deployment floor is iOS 26.5 (SLT-013).

1. **Build** after any code change, incrementally across multi-file edits, through
   `Sylantro.xcworkspace`.
2. **Sylantro's suite** on the pinned destination, from `PROJ/`:

   ```
   xcodebuild test -workspace Sylantro.xcworkspace -scheme Sylantro -destination 'platform=iOS Simulator,name=iPhone SE (3rd generation),OS=26.5'
   ```

   The destination is the deployment floor on the smallest supported phone (SLT-004). Report the
   destination string and the run's own test total in the session summary. Redirect output to a file if it will be searched more than once,
   and do not re-run a suite just to read it differently.
3. **SyLib's suite**, when a task touches SyLib, from `LIB/`:

   ```
   xcodebuild test -scheme SyLib-Package -destination 'platform=iOS Simulator,name=iPhone SE (3rd generation),OS=26.5'
   ```

   Never `swift test`: on macOS every `#if os(iOS)` suite compiles away and the run reports success
   without running it. Check the total against the previous run's, plus additions, less named
   deletions.
4. **No other app is built or tested** (`00A` §3).

**What the simulator can't check.** The document camera needs a device, and Foundation Models runs
only where Apple Intelligence is available. Tests of the Domain layer use made-up OCR text and
recorded structuring output as fixtures; anything that touches the camera or the model is a
validation row for Pops on a device.

---

## 6. Pre-archive checklist

Before any archive, TestFlight or App Store build:

- `MARKETING_VERSION` is the release version in **both** of the app target's configurations.
- **`AppConfig.DebugCloudKit.runSchemaExercise` is `false`**: the CloudKit Development schema push
  (SLT-015).
- **The spike flag, on the way to RC0:** once App Store copy is being written, set
  `AppConfig.AccuracySpike.isEnabled` to `false` (SLT-093). Through the TestFlight beta it stays
  `true`.
- Every other debug flag is `false` in Release.
- No real binder page, photo or recipe is in the bundle.
- CloudKit Production matches Development for `iCloud.com.syzygysoftwerksllc.Sylantro`, once sync
  is on (SLT-015).

---

## 7. Adopting `00A` and `00B`

Sylantro starts with these documents; there is nothing to remove. Claude placed them in
`PROJ/Docs/` (SLT-005).

**Pops, before Task A-1** (1 to 4 done, 21 November 2026; the folder in step 2 deleted by Claude at Pops's request, with its line in `project.xcproj` and its entry in the shared scheme):

1. Add `PROJ/Docs/` to the Xcode project as a folder reference in no target (SLT-005).
2. Delete `PROJ/SylantroUITests/`. It has no target, but the template's folder is still on disk
   (SLT-016).
3. Share the `Sylantro` scheme (Manage Schemes › Shared), so the command in §5 finds it.
4. Create the git repository for `REPO/`, so session start's `git status` (§4) has something to
   read.
5. Install the iOS 26.5 simulator runtime with an iPhone SE (3rd generation), the pinned
   destination (§5).

**Pops, before the mirror task:** add the iCloud Documents service to the iCloud capability for
`iCloud.com.syzygysoftwerksllc.Sylantro`, and the `NSUbiquitousContainers` entry that makes the
Sylantro folder visible in iCloud Drive (`02` §5.4). An agent never changes the entitlements (§2).

**Already in the project** (Pops, 21 Nov 2026), so no task adds them: SyLib as a local package
(`../../sylib-swift`) with `SyLibCloud`, `SyLibCore` and `SyLibUI` on the app target; the CloudKit
and push entitlements, naming `iCloud.com.syzygysoftwerksllc.Sylantro`; the remote-notification
background mode; `SUPPORTS_MAC_DESIGNED_FOR_IPHONE_IPAD`; the studio's concurrency settings.

**Tasks A-1 to A-4** (Milestone 0) and their results are in `17_MILESTONE_0_SETUP.md`.

---

## 8. Where results go

**Never here, and never in any `00` document** (SLT-007). Each task's results go under a **Results**
heading at the end of that task, in its milestone's document. No document has a shared results log.
Claude writes each new task with an empty Results heading, and checks each entry against the code.

An entry is a dated line and short bullets, newest first, never a table:

```
**26 Dec 2026 · complete**

- **Tests:** the destination, the suite's own total line, and any warning
- **Clauses:** ✅ 1–5; then one bullet for each clause not met, or met differently, and why
- **For review:** each default the agent picked, and any note for Claude
- **Files:** the paths touched
- **Git status:** before and after
- **GIT:** every git command run, or "none"
```

A blocked task gets an entry too, saying `blocked` and why.

---

## 9. Decision log

| Version | Decision | Rationale |
|---|---|---|
| 0.23 | §3: no agent adds a preview unless Pops asks; those already there stay | Pops, 26 Dec 2026: "Probably best to only add previews when I ask. needs to be a studio wide guardrail." |
| 0.22 | §3: no agent makes a Release build, Claude included; what only Release shows waits for the TestFlight build | Pops, 26 Dec 2026: "there's no point in any agent running it", for every project |
| 0.21 | §8 is now where results go: under each task, never in a `00` document. The results log and Tasks A-1 to A-4 moved to `17`; §1 records the difference from `00A` v1.15 | SLT-007 (Pops, 26 Dec 2026: "no results logs should go into the 00 docs. they should be moved/added to the related milestone doc, and in the same section as the task.") |
| 0.19 | §0 and §2: a recipe she deletes goes entirely (SLT-157); M2-4f is the task that names photo deletion | Pops, 23 Nov 2026: "Delete should mean all gone." |
| 0.20 | §3: screens use SyLib's UI components wherever one fits; a missing or changed one is a SyLib task | SLT-161 (Pops, 25 Nov 2026) |
| 0.18 | §3: toolbar symbol buttons are SyLib's `IconButton` | SLT-089 (Pops, 23 Nov 2026: "always use the SyLib IconButton for ToolBar buttons") |
| 0.17 | §2: a permission without its usage-description key and approved string is a stop condition | M2-4 shipped the camera without `NSCameraUsageDescription`; Pops, 23 Nov 2026: "seems like we missed one" |
| 0.16 | §2: image bytes in either store are a stop condition | SLT-053 (Pops, 22 Nov 2026: "looks good. can you make sure we are storing no image data in the database") |
| 0.15 | §6: the spike flag goes off once App Store copy starts for RC0; on through the TestFlight beta | SLT-093 (Pops, 22 Nov 2026: "my partner will only be using testflight builds, and i want to keep this on during beta test. just need to be reinded to turn it off once we start writing app store copy headed to RC0.") |
| 0.14 | §6: the spike flag line removed; it stays on in every build | SLT-093 (Pops, 22 Nov 2026 (decision card, "Leave it on everywhere")) |
| 0.13 | §6: the spike flag is `false` for an App Store submission | SLT-093 (Pops, 22 Nov 2026: "I want to leave the accuracy spike in the app for now, so just put it behind a appconfig flag and no if DEBUG") |
| 0.12 | §3: alerts are plain centered `.alert`s | SLT-088 (Pops, 22 Nov 2026: "all alerts should be normal alerts and not try to point to anything. swfitui still is furbar with this.") |
| 0.11 | §2: the capture-path stop condition names its one exception, Save's bottom-lines read | SLT-046 (Pops, 21 Nov 2026 (decision card, "Only when the page looks unfinished")) |
| 0.10 | Task A-4 trimmed to the test: Claude placed `AppIconFull.imageset` | Pops, 21 Nov 2026: "you can do this one, these kinds of changes are ok for you to make, but do ask first." |
| 0.9 | Task A-4 added: `AppIconFull` for About's icon, with a test | SLT-115 (Pops, 21 Nov 2026) |
| 0.8 | Task A-2 marked as written in error (SLT-003); Task A-3 added, the Xcode agent's build and suite check of the shell | Pops, 21 Nov 2026 |
| 0.7 | Task A-2: About's copy is SLT-087's | Pops, 21 Nov 2026 |
| 0.6 | Task A-2 added (the app shell, done by Claude at Pops's request) and its results row | SLT-003, SLT-086 (Pops, 21 Nov 2026) |
| 0.5 | §5 and Task A-1: the floor and the pinned destination are iOS 26.5 | SLT-013 (Pops, 21 Nov 2026) |
| 0.4 | §7: steps 1 to 4 done; `SylantroUITests/` and its two project references removed | Pops, 21 Nov 2026 |
| 0.3 | §5: the pinned destination is the iPhone SE (3rd generation) at iOS 26.6 | SLT-004 (Pops, 21 Nov 2026) |
| 0.2 | §5 and Task A-1: the floor is iOS 26.6 | SLT-013 (Pops, 21 Nov 2026) |
| 0.1 | First version, from SyJong's `00B` v1.27 and Score It \*'s v1.9: the shared rails kept, the game rails left out, and Sylantro's own added (never wipe the store, on-device only, the verbatim line, the schema check, personal data out of git) | SLT-006 (Pops, 21 Nov 2026) |
