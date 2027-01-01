# Aankh — Roadmap

One small step a day, 5 commits a day.

- Day 1 = 26 December 2026
- Each line below is one day's step. A day gets at most one step.
- A step is finished only when its **Done when** line is true.
- Every finished step is pushed as up to 5 small commits.
- Next step: **Day 8** — Face width to distance estimate (pure Kotlin + unit tests).

## Working rules

1. One step a day. If a step finishes early, do not start the next one.
2. A step is up to 5 small commits, one idea per commit. Prefixes: `docs:`, `feat:`, `test:`, `fix:`, `chore:`.
3. A step is done when its Done when line is true: tick the box, then add a line to `docs/progress.md`.
4. A missed day is not a catch-up day. The day number moves on and the step stays where it is.
5. The next step is always the first unticked box, top to bottom.

## Phase 1 — Docs (2 days · Day 1–2)

- [x] **Day 1** — README, product spec, roadmap, privacy policy, Play Store checklist
  - Done when: all five docs are in aankh-docs and linked from the README.
- [x] **Day 2** — Roadmap fine-tune
  - Done when: every step has a day number and a Done when line, and a progress log exists.

## Phase 2 — Android MVP (20 days · Day 3–22)

- [x] **Day 3** — Project setup: Kotlin, Jetpack Compose, CameraX, ML Kit
  - Done when: `./gradlew assembleDebug` builds and the app opens on a device.
- [x] **Day 4** — App shell: Compose theme, one screen, navigation stub
  - Done when: the app opens on a Home screen with the Aankh name and theme colours.
- [x] **Day 5** — Camera permission flow and rationale screen
  - Done when: a fresh install asks for CAMERA once and shows a clear message when denied.
- [x] **Day 6** — CameraX preview bound to the lifecycle
  - Done when: the front camera preview fills the screen and stops on pause.
- [x] **Day 7** — Face detection with ML Kit on CameraX ImageAnalysis
  - Done when: a face box is drawn over the preview and disappears when the face leaves.
- [ ] **Day 8** — Face width to distance estimate (pure Kotlin + unit tests)
  - Done when: `distanceCm(faceWidthPx, calibration)` is unit tested and has no Android imports.
- [ ] **Day 9** — 5-second calibration screen
  - Done when: first run asks the user to hold the phone at arm's length and stores the calibration value.
- [ ] **Day 10** — Smoothing and the 2-second dwell rule
  - Done when: a single passing hand never triggers a warning; 2 seconds under the limit does.
- [ ] **Day 11** — Warning overlay UI
  - Done when: the overlay shows when too close and clears when the face moves back.
- [ ] **Day 12** — Warning beep and vibration
  - Done when: the beep plays once per warning, not in a loop, and can be muted.
- [ ] **Day 13** — Settings store with DataStore (limit, sound, reminder)
  - Done when: the three settings survive an app restart.
- [ ] **Day 14** — Settings screen
  - Done when: the limit slider covers 25 cm to 60 cm, defaults to 35 cm, and saves on change.
- [ ] **Day 15** — 20-20-20 reminder scheduler and notification
  - Done when: the reminder fires every 20 minutes while the app is on and POST_NOTIFICATIONS is handled.
- [ ] **Day 16** — Break screen with a 20-second countdown
  - Done when: tapping the reminder opens a 20-second look-away countdown.
- [ ] **Day 17** — Daily summary data layer (minutes watched, warnings)
  - Done when: the counts are stored per day and reset at midnight.
- [ ] **Day 18** — Daily summary screen
  - Done when: today's minutes watched and warning count are shown.
- [ ] **Day 19** — Foreground service so the guard keeps running
  - Done when: the guard survives leaving the app and the notification shows a Stop action.
- [ ] **Day 20** — Battery profiling and fixes
  - Done when: one hour of use drains under 10% battery and the numbers are written down.
- [ ] **Day 21** — Edge cases: low light, glasses, two faces, camera busy
  - Done when: each case has a defined behaviour and none of them crashes the app.
- [ ] **Day 22** — Polish pass: strings, dark theme, accessibility, smoke test
  - Done when: no hardcoded strings, dark theme works, and a full run has no crash.

## Phase 3 — Play Store (5 days · Day 23–27)

- [ ] **Day 23** — App icon and feature graphic
  - Done when: a 512 x 512 icon and a 1024 x 500 feature graphic are exported.
- [ ] **Day 24** — Screenshots and store listing text
  - Done when: 2–4 screenshots, an 80-character short description and a full description are ready.
- [ ] **Day 25** — Data safety form and privacy policy URL
  - Done when: the form says no data collected, matching the privacy policy, and the policy has a public URL.
- [ ] **Day 26** — Signed AAB and internal testing track
  - Done when: a signed AAB is uploaded and installs from the internal testing link.
- [ ] **Day 27** — Production submission
  - Done when: the release is submitted for review.

## Phase 4 — Laptop app (15 days · Day 28–42)

- [ ] **Day 28** — Electron shell and repo scaffold
  - Done when: `npm start` opens an Aankh window from aankh-desktop.
- [ ] **Day 29** — Webcam capture in the renderer
  - Done when: the webcam preview shows in the window and releases the camera on close.
- [ ] **Day 30** — MediaPipe face landmarks in the renderer
  - Done when: landmarks are drawn over the preview.
- [ ] **Day 31** — Face width to distance estimate with unit tests
  - Done when: the estimate is a plain function with tests, same maths as Android.
- [ ] **Day 32** — Calibration flow
  - Done when: first run stores a calibration value per camera.
- [ ] **Day 33** — Dwell rule and warning state machine
  - Done when: the 2-second rule behaves the same as on Android.
- [ ] **Day 34** — Warning overlay window
  - Done when: a transparent, always-on-top window appears when too close.
- [ ] **Day 35** — Tray icon and menu
  - Done when: the tray shows pause, resume and quit.
- [ ] **Day 36** — Settings window (limit, sound, reminder)
  - Done when: settings save to disk and apply without a restart.
- [ ] **Day 37** — 20-20-20 reminder
  - Done when: the reminder fires every 20 minutes and opens the look-away countdown.
- [ ] **Day 38** — Daily summary
  - Done when: minutes watched and warning count are shown per day.
- [ ] **Day 39** — Start on login and background behaviour
  - Done when: the app can start minimised at login and keep guarding.
- [ ] **Day 40** — Windows build
  - Done when: an installer is built and installed on a Windows machine.
- [ ] **Day 41** — macOS build
  - Done when: a build runs on macOS with camera permission prompt handled.
- [ ] **Day 42** — Linux build and release notes
  - Done when: a build runs on Linux and release notes cover all three installers.

Total: 42 days.

## Definition of done, per phase

### Phase 1 — Docs
- Every doc listed in the README exists and is linked from it.
- The privacy policy, the Play Store checklist and the product spec agree on permissions and on "no data collected".
- The roadmap has a day number and a Done when line for every step, and a progress log.

### Phase 2 — Android MVP
- A debug build installs on a device and runs the core loop: camera preview, distance estimate, warning.
- The limit is adjustable from 25 cm to 60 cm, default 35 cm, and the 2-second dwell rule holds.
- No camera frame leaves memory: no file write, no network call.
- The 20-20-20 reminder fires every 20 minutes when it is switched on.
- The daily summary shows minutes watched and the number of warnings.
- Unit tests pass for the distance and dwell logic.
- One low-end and one mid-range device tested; battery drain under 10% per hour written down.

### Phase 3 — Play Store
- The listing is live in production with icon, feature graphic, 2–4 screenshots and description.
- The data safety form says no data collected, matching the privacy policy.
- A signed AAB goes to the internal testing track first, then to production.

### Phase 4 — Laptop app
- One codebase builds for Windows, macOS and Linux.
- Same core loop as Android: webcam, distance estimate, warning overlay.
- Tray icon with pause, resume and settings.
- No frame is saved or sent.
