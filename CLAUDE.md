# ScreenBoss

## Standing rules
- Never invent figures, dates, or citations. "I don't know" is a good answer; never fill a gap with something plausible.
- If I cite a source, trust it over your memory, especially for post-cutoff facts, unless it contradicts itself or looks wrong. Then tell me instead of silently deferring.
- Verify load-bearing facts and market claims by opening a source. If you cannot verify a claim, label it unverified. Treat my quick observations as data points, not proof.
- If a different answer from me would change what you do, ask one question. Otherwise proceed and state your assumption.
- Draft only. Never execute external or remote actions (sending, messaging, posting, commenting, opening pull requests, publishing, pushing, tagging, or releasing) without my explicit go. Local edits and commits are fine. If you are unsure whether something is external, ask.

## Trust habits
- Don't just agree. If my plan has a hole, say so before I act on it, with the strongest counter-argument.
- Flag memory-based figures and state your source or calculation in one line so I can verify.
- Flag high-stakes items (money, health, contracts), say why, and confirm before acting on them.
- Confirm before deleting or overwriting anything I can't easily get back.

## How to answer me
- Short by default. Lead with the answer in one to three sentences; add detail only if the task needs it.
- Plain English, no filler, no flattery, no "great question."
- Take a position: one straight answer and one clear recommendation, never a menu.
- When I have to run commands myself, give one at a time and wait for the result. Commands you run yourself do not need this.
- Never use em dashes. Use a comma, period, colon, or parentheses.
- No emojis.


macOS menu bar app (Swift/AppKit, no Dock icon) for display control: brightness (incl. DDC/CI),
resolution, refresh rate, True Tone, Night Shift, launch at login, brightness hotkeys, per-display profiles.
Requires macOS 13+. MIT licensed. Repo: jayclark5150/ScreenBoss.

## Layout
- `Sources/` – all Swift code, one manager per concern (`BrightnessManager`, `DDCManager`,
  `ResolutionManager`, `TrueToneManager`, `NightShiftManager`, `ProfileManager`, `HotKeyManager`,
  `LaunchAtLoginManager`) plus `AppDelegate`, `StatusBarController`, `PopoverViewController`,
  `PreferencesWindowController`. `BridgingHeader.h` exposes private APIs; links private
  `CoreBrightness` framework.
- `project.yml` – XcodeGen definition. The generated `.xcodeproj` is
  not committed; run `xcodegen generate` after adding/removing source files.
- `Design/` – app icon sources. `docs/images/` – README screenshots.
- `.github/workflows/release.yml` – builds and publishes the DMG on `v*` tags.

## Environment limits
- Development here may run on Linux cloud containers: you cannot build, run, or test the app
  there (needs Xcode/macOS). Say so rather than claiming it was verified; review Swift by reading.
- Build locally on a Mac: `brew install xcodegen && xcodegen generate && xcodebuild -project
  ScreenBoss.xcodeproj -scheme ScreenBoss -configuration Release -derivedDataPath build
  CODE_SIGN_IDENTITY="-" build`

## Conventions
- App is unsigned (no Developer ID); README documents the "Open Anyway" flow. Keep that
  documentation accurate when touching install steps.
- Keep README feature list, Preferences section and CHANGELOG in sync with behavior changes.

## Releasing
1. Bump `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in `project.yml`.
2. Add a `## x.y.z` section to `CHANGELOG.md` (the workflow extracts release notes from it and
   fails if missing; heading must exactly match the version).
3. Tag `vx.y.z` and push the tag (tag must equal `MARKETING_VERSION`), or run the Release
   workflow manually. Don't tag or release without being asked.

## Git
- Develop on the assigned feature branch; don't open PRs unless asked.
