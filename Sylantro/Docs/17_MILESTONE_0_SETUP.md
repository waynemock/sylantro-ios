# Sylantro — Milestone 0: Setup

**A Syzygy Softwerks task document · the app shell, building and tested on the pinned simulator**
Version 1.0 · 26 December 2026 · **Done** (22 Nov 2026, `12` §5); Task A-4's test was never written.
Ships with `00_DECISION_LEDGER.md`, `00A_STUDIO_CONVENTIONS.md` and `00B_SYLANTRO_GUARDRAILS.md`.

---

## 0. What this is

Milestone 0's four tasks, A-1 to A-4, and what happened in each. They were in `00B` §7, with their
results in `00B` §8, until 26 December 2026 (SLT-007). What Pops set up by hand stays in `00B` §7.

The results are word for word as they were written, so in them "this document" and a bare § number
mean `00B`.

---

### Task A-1 · Sylantro · A local-only template store

**Inputs:** `00A`, `00B`, `00_DECISION_LEDGER.md`, `SylantroApp.swift`

**Deliverable:** the template store kept off CloudKit, and the suite run once.

*Why:* `Sylantro.entitlements` already turns on CloudKit and names
`iCloud.com.syzygysoftwerksllc.Sylantro`, and SwiftData's default configuration syncs with the
first container the entitlements name. The template `Item` has a non-optional `timestamp` with no
default, which CloudKit refuses; Score It \* trapped on its first launch the same way (SLT-014).
The test target is already at the floor (`"26.5"` for both targets), so no build setting changes.

**Done when:**

1. `SylantroApp.swift`: the configuration line reads exactly
   `let modelConfiguration = ModelConfiguration(schema: schema, isStoredInMemoryOnly: false, cloudKitDatabase: .none)`.
   Nothing else in the file changes.
2. Sylantro's suite builds and passes on the pinned destination (`00B` §5.2), and the summary reports
   the destination string and the test total. At the time of writing the target holds one
   placeholder test. Do not edit the test (`00A` §7).
3. `git status` before and after the session is reported, and **this session's own edits** are
   only to `SylantroApp.swift` and this document. Changes already in the tree at session start are
   Pops's and don't count (`00A` §9).
4. The session's results go under this task's Results (`00B` §8).

**Do not:** change any build setting, the entitlements, `Info.plist`, the SyLib products,
`Item.swift`, `ContentView.swift`, or any other document.

#### Results

Done inside Task A-2, and checked by Task A-3: see their Results.

---

### Task A-2 · Sylantro · The app shell from Score It \*

**Written by Claude in error, 21 November 2026, and kept by Pops** (SLT-003: Claude never writes
source; the Xcode agent does). It includes Task A-1's configuration line. Recorded here so the
next session finds the shell named; Task A-3 is the Xcode agent's check of it.

**Inputs:** Score It \*'s `ScoreItAllApp.swift`, `Utilities/AppConfig.swift`,
`App/Settings/SettingsKey.swift`, `App/Settings/AppPalette.swift`, `Views/Root/RootView.swift`,
`Views/Root/Sheet.swift`, `Views/Root/View+TextSizeCap.swift`, `Views/Game/NoGameSelectedView.swift`,
`Views/Settings/SettingsSheet.swift`, the ⋯ menu in `Views/Games/GameListView.swift`, and
`ScoreItAllTests/Domain/AppPaletteTests.swift` and `AppTextRangeTests.swift`.

**What it made:**

- `App/SylantroApp.swift`, moved from the source folder's root: `cloudKitContainerID`,
  `appStoreURL` (id6837557052), `AppLogger.appName = "Sylantro"`, the template store with
  `cloudKitDatabase: .none` (Task A-1), and `RootView` as the window's content. The template's
  `fatalError` stays until the recovery screen's task (`02` §5.3); none is added.
- `App/AppConfig.swift`: `DebugCloudKit.runSchemaExercise = false` only.
- `App/Settings/SettingsKey.swift` (`appPalette`, `colorScheme`) and `AppPalette.swift` (Forest by
  default, SLT-085).
- `Views/Root/RootView.swift`, `Sheet.swift` (`settings`, `about`, `iCloud`),
  `View+TextSizeCap.swift`.
- `Views/Library/LibraryView.swift` (empty list, "Recipes", the iCloud button and ⋯ with Update
  Available, Settings, About, App Store) and `NoRecipeSelectedView.swift` ("Choose a recipe").
- `Views/Settings/SettingsSheet.swift`: Appearance, App Color, iCloud Sync.
- `SylantroTests/AppPaletteTests.swift` (2 tests) and `AppTextRangeTests.swift` (2 tests); the
  template's placeholder test is unchanged. The suite should total 5.
- `ContentView.swift` deleted; `RootView` replaces it. `Item.swift` is unchanged.
- No change to `project.xcproj` (its folders are synchronized), the entitlements, `Info.plist` or
  the SyLib products.

**Copy:** About's tagline and description are SLT-087's, written by Claude at Pops's request.
"Recipes" and "Choose a recipe" are drafts until Pops confirms them (`00B` §2).

#### Results

**21 Nov 2026 · with A-1 · Written by Claude in error, kept; check is Task A-3**

- The app shell from Score It \* (SLT-086), with Task A-1's `cloudKitDatabase: .none`. 12 Swift files written or moved (10 app, 2 test), `ContentView.swift` deleted, 4 tests added (5 expected). Not built: Claude's shell cannot run `xcodebuild`. About's copy added afterward (SLT-087)

---

### Task A-3 · Sylantro · Check the app shell

**Inputs:** `00A`, `00B`, this document (this task and Task A-2), `00_DECISION_LEDGER.md` (SLT-085, SLT-086,
SLT-087), and the files Task A-2 lists.

**Deliverable:** the shell building, and the suite run once on the pinned destination.

**Done when:**

1. Sylantro builds through `Sylantro.xcworkspace` with no errors and no new warnings in the files
   Task A-2 lists.
2. Sylantro's suite passes on the pinned destination (`00B` §5.2), and the summary reports the
   destination string and the test total. The expected total is 5: the template's placeholder,
   `AppPaletteTests` (2) and `AppTextRangeTests` (2).
3. Any fix needed for 1 or 2 is the smallest change that compiles, confined to the files Task A-2
   lists, and each is named in the summary. A fix that would change behavior, copy, a default
   (SLT-085) or a file outside that list is a stop condition.
4. `git status` before and after is reported (`00A` §9).
5. The session's results go under this task's Results (`00B` §8).

**Do not:** change `Item.swift`, the store's configuration, the template's `fatalError`, any build
setting, the entitlements, `Info.plist`, the SyLib products, About's copy (SLT-087), or any other
document. Do not restore `ContentView.swift`.

#### Results

**21 Nov 2026 · re-run · complete**

- Re-run after Pops added an iPhone SE (3rd generation) simulator on iOS 26.5.
- **Destination:** `platform=iOS Simulator,name=iPhone SE (3rd generation),OS=26.5`.
- **Suite total:** "✔ Test run with 5 tests in 3 suites passed after 0.005 seconds." (`example()`, `AppPaletteTests` 2, `AppTextRangeTests` 2); `** TEST SUCCEEDED **`.
- **Clauses:**
  - ✅ 1 `xcodebuild build -workspace Sylantro.xcworkspace -scheme Sylantro -destination '<that string>'`: `** BUILD SUCCEEDED **`; all 10 of Task A-2's app files were compiled in this build (`SwiftCompile` lines for each), with no errors or warnings in them. The one warning in the build is the tool's own "appintentsmetadataprocessor: Metadata extraction skipped, no AppIntents.framework dependency found", which comes from a build step and not from a listed file; reported, not suppressed.
  - ✅ 2 the suite passed on the pinned destination with 5 tests, as expected.
  - ✅ 3 fixes: none needed, none made.
  - ✅ 4 git status before and after reported (below).
  - ✅ 5 this row.
- **Files:** this document only (this row). No source or project file touched.
- **Git status before** (branch `main`): as in the blocked row below, except that `Docs/01_INGESTION_DESIGN.md`, `02_ARCHITECTURE.md` and `README.md` are now `MM`, and `Docs/03_NUTRITION_DESIGN.md`, `04_SHARING_DESIGN.md` and `05_IMAGE_STORAGE_DESIGN.md` are untracked (`??`); those are Pops's changes from between the runs.
- **After:** the same as before.
- **Git:** `git status --short` (×3), `git branch --list`, `git diff -- Docs/00_DECISION_LEDGER.md Docs/00B_SYLANTRO_GUARDRAILS.md` (to see what changed in the docs since the blocked run: the ledger's new SLT-100 to 103 and open decisions, none of which bear on A-3).
- **Notes:** the test host's launch logged CoreData errors: `Failed to stat path …/Library/Application Support/default.store`, `Sandbox access to file-write-create denied`. That was the template store's first open on a new simulator, with no `Application Support` folder yet. The app went on running and every test passed, so no trap occurred. Reported for the recovery-screen task (`02` §5.3), not acted on

**20 Nov 2026 · blocked: the pinned destination is unavailable (`00A` §7, §2)**

- **Destination:** `platform=iOS Simulator,name=iPhone SE (3rd generation),OS=26.5`. `xcodebuild build -workspace Sylantro.xcworkspace -scheme Sylantro -destination '<that string>'` exited 70 before compiling: "Unable to find a device matching the provided destination specifier". The iOS 26.5 runtime is installed (iPad (A16), iPad Air 11/13-inch (M4), iPhone 17 Pro Max, iPhone 17e, iPhone Air at 26.5), but the only iPhone SE (3rd generation) simulator runs iOS 18.6 (id `9076DA23-…`), below the 26.5 floor. No other device or runtime substituted.
- **Clauses:**
  - ⚠️ 1 build: not reached (no compile ran, so no errors or warnings observed).
  - ⚠️ 2 suite: not run; **test total: none** (expected 5).
  - ✅ 3 fixes: none needed or made.
  - ✅ 4 git status before and after reported (below).
  - ✅ 5 this row.
- **Files:** this document only (its §8 row; it already had staged and unstaged changes from Pops). No source file touched.
- **Git status before** (branch `main`): `MM Docs/00B_SYLANTRO_GUARDRAILS.md`, `MM Docs/00_DECISION_LEDGER.md`, `M  Docs/01_INGESTION_DESIGN.md`, `M  Docs/02_ARCHITECTURE.md`, `M  Docs/README.md`, `M  Sylantro.xcodeproj/project.xcproj`, `M  Sylantro.xcodeproj/xcshareddata/xcschemes/Sylantro.xcscheme`, `MM Sylantro.xcworkspace/xcuserdata/wayne.xcuserdatad/UserInterfaceState.xcuserstate`, `A` the 10 app and 2 test files Task A-2 lists, `D  Sylantro/ContentView.swift`, `D  Sylantro/SylantroApp.swift`, `D  SylantroUITests/SylantroUITests.swift` (paths relative to `PROJ/`).
- **After:** the same entries; this session's only edit is this row in `00B`, already `MM`.
- **Git:** `git rev-parse --show-toplevel`, `git branch --show-current`, `git status --short` (×2). *(`rev-parse` and `branch --show-current` are read-only but not on `00A` §9's allowed list; reported for review.)*
- **Blocked:** Pops to create an iPhone SE (3rd generation) simulator on the iOS 26.5 runtime (`00B` §7, step 5), then re-run Task A-3

---

### Task A-4 · Sylantro · Test About's full-size icon

**Inputs:** `00A`, `00B`, `00_DECISION_LEDGER.md` (SLT-113, SLT-115), `Sylantro/Assets.xcassets/AppIconFull.imageset/`, and `Views/Root/RootView.swift` (where About is shown).

*Why:* About draws the app icon large, and without a full-size copy it gets the Home Screen icon, at most 180 pixels across, which looks soft (SyJong found this, JONG-281). SyLib's `AboutView` draws `AppIconView(size: 200)`, which reads `Bundle.main.iconImage`; `Bundle.icon` (`SyLibUI/Branding/Bundle+Icon.swift`) returns `UIImage(named: Bundle.fullSizeIconName)` first, and that name is exactly `AppIconFull`. So the image set must be named `AppIconFull`, in the app target's `Assets.xcassets` (the main bundle), and no SyLib or About code changes. Checked in sylib-swift by Claude, 21 Nov 2026. **Both image sets are already in place**, placed by Claude at Pops's go-ahead, 21 Nov 2026: `AppIcon.appiconset` (SLT-113) and `AppIconFull.imageset`, holding an unchanged copy of `Docs/AppIcon/SylantroAppIcon.png` and a `Contents.json` naming it as one `universal` image (SLT-115). This task adds only the test.

**Deliverable:** one test that About's icon is full size.

**Done when:**

1. A test in `SylantroTests` checks that `Bundle.main.icon` is at least 600 pixels across (its `size` × `scale`), as SyJong's `AboutIconTests` does. If it fails because the image set is missing or wrong, that is a stop condition: report it, don't fix the asset.
2. Sylantro builds through `Sylantro.xcworkspace` with no new warnings, and the suite passes on the pinned destination (`00B` §5.2); the summary reports the destination string and the test total: the total before this task plus 1. That is 6 if `06`'s Task M1-1 has not run yet (5 + 1), or 14 if it has (13 + 1); the summary says which.
3. `git status` before and after is reported (`00A` §9).
4. The session's results go under this task's Results (`00B` §8).

**Do not:** change `AppIcon.appiconset`, `AppIconFull.imageset` or their images, re-encode or resize the PNG, change About's copy (SLT-087) or layout, any build setting, `Info.plist`, the entitlements, the SyLib package, or any other document.

#### Results

**22 Nov 2026 · goal met; the test was not written**

- **Pops's check:** About's full-size icon, on his iPhone: "about screen looks great -- all tests pass" (`12` §5).
- **Not done:** the automated test (`Bundle.main.icon` at least 600 pixels). It can be added any time, as a one-test task.

---

## Decision log

| Version | Decision | Rationale |
|---|---|---|
| 1.0 | First version: Tasks A-1 to A-4 and their results, moved out of `00B` §7 and §8 | SLT-007 (Pops, 26 Dec 2026: "no results logs should go into the 00 docs. they should be moved/added to the related milestone doc, and in the same section as the task.") |
