# Twilight (repo NightShift)

macOS 14+ menu bar app, Swift 5.0, no external dependencies. Read `ASC.md` before touching App Store Connect work (listing, builds, rejections); `ROADMAP.md` is the release checklist.

The marketing, privacy, support, and terms site lives in `website/` (Astro static site deployed as the `twilight-site` Cloudflare Worker at twilight.nandan.fyi).

## Build & test

No shared scheme is checked in; use Xcode, or:

```sh
xcodebuild -project Twilight.xcodeproj -scheme Twilight -destination 'platform=macOS' build
xcodebuild -project Twilight.xcodeproj -scheme Twilight -destination 'platform=macOS' test
```

Single test: add `-only-testing:TwilightTests/ScheduleEngineTests` (or `/ScheduleEngineTests/testMethodName`). Release packaging lives in `scripts/` (`notarize-and-package.sh`, `ExportOptions*.plist`); `.github/workflows/release.yml` runs on `v*.*.*` tags.

## Architecture rules

- `AppDelegate` owns `SettingsStore`, `DisplayGammaController` and `ScheduleEngine`. `ScheduleEngine` ticks every 30s and pushes Kelvin to the controller; `AppDelegate` calls `reapplyCurrentState()` on display reconfiguration (0.4s debounce via a cancellable `Task`) and wake, because macOS resets transfer functions on both.
- `Services/` wrap exactly one system API each and are the only place that touches it. `SettingsStore` is the single `@Observable`, `UserDefaults`-backed source of truth and persists on `didSet`.
- `ScheduleEngine`'s computation functions (`interpolatedKelvin`, `phase`, `nextTransition`, tapers, `nearestBedtime`, `nearestWakeTime`, `fadedKelvin`, `scheduledKelvin`, `CustomSchedule`) are `static` with all inputs as parameters so they are unit-testable. Keep new schedule logic in that style; don't pull live system state into it.
- `App/TwilightIntents.swift` (App Intents) can launch the app in the background, so it must not depend on `AppDelegate` state being ready.
- Sunrise/sunset transition is centered on the event (`transitionDurationMinutes / 2` each side), smoothstep-eased, not a linear ramp from the event.
- Bedtime wind-down (`bedtimeRampEnabled`, opt-in) tapers further from night Kelvin to `bedtimeColorTemperatureKelvin` over the `bedtimeRampMinutes` (60) before bedtime, holds until sunrise. `nearestBedtime` picks the closest of yesterday/today/tomorrow. Only `.auto` mode, only warmer. `applyWakeTaper` mirrors it before `wakeHour:wakeMinute`; `applyingTapers` chains bedtime then wake, wake wins on overlap.
- `.custom` mode is a fixed-clock warm window that can wrap past midnight and replaces solar times. With `transitionDurationMinutes == 0` it hard-cuts via `isInsideWarmWindow`; never run the multi-day-anchor scan through the zero-width `normalizedProgress` (it treats past boundaries as fully transitioned).
- Mode switch and suspend start/end fade via `fadeState`/`lastStateKey`, keyed on a state string (mode + suspended), not Kelvin deltas, so sunrise ramp drift never triggers it. `reapplyCurrentState` uses the same `effectiveKelvin` path.
- Suspension (`SettingsStore.suspendUntil`): display stays neutral like `.off`, resumes on expiry; changing `scheduleMode` cancels it.
- Per-display offsets (`displayOffsets`) are keyed by the `CGDisplayCreateUUIDFromDisplayID` UUID string. That function is in the **ColorSync** headers and returns `Unmanaged` (needs `takeRetainedValue()`). Negative = warmer.
- `DisplayGammaController.restoreNeutral()` must run on quit, SIGINT/SIGTERM and `.off` so displays never stay warm. Signal handlers use a static reference to the shared controller. Both quit paths (`QuitButtonView` and the status-item "Quit Twilight" menu item) must call it before `NSApp.terminate(nil)`. The persisted `terminatedCleanly` flag tells launch whether the last session crashed.
- Location is manual entry only (`GeocodingService`/`CLGeocoder`); once resolved it is persisted and the app runs offline.
- Onboarding (`OnboardingView`) gates on `hasCompletedOnboarding`, needs a resolved city, and opens in a separate `NSWindow`. Keep it a 3-step path (welcome, location, finish); don't surface new settings there beyond a one-line mention.
- `MenuBarExtra` has no secondary-click API. `MenuBarContextMenuCatcher` (an `NSViewRepresentable`) installs a local right-mouse-down monitor on the status item's window and pops an `NSMenu` of `ClosureMenuItem`s, leaving left-click untouched.
