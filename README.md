# ExamTrack Pro — Native Android Companion & Homescreen Widget

A native Kotlin + Jetpack Compose + Jetpack Glance + `StackView` Android companion application and resizable homescreen widget for **ExamTrack Pro**.

This project sits independently in `/android-app/` and leaves the existing React/Vite website (`ExamTrack_Pro/`) completely untouched.

---

## Implemented Features

### 1. Shared Timetable & Scheduling Engine
- **Same JSON Schema & Logic as ExamTrack Pro**: Parses `students_practical.json` and `students_theory.json` using streaming `kotlinx.serialization` (`decodeToSequence`), supporting `Student Name`, `Register Number`, `Reference Number`, `Date` (`DD.MM.YYYY` and ISO `YYYY-MM-DD`), `Slot` (`FN`/`F.N.`/`AN`/`A.N.`), `Category` (`Theory`/`Practical`/`Project`), `Subject Code`, `Subject Name`, and `Room / Hall` (plus optional `rescheduled.json` mappings).
- **Chronological Sorting & Session Timings**:
  - Sorts by date ascending, then `FN` before `AN` on the same date.
  - Configurable `SessionTimingConfig`: `FN` (`09:00–12:00`) and `AN` (`13:00–16:00`) in device local timezone via `java.time`.
  - Automatically distinguishes **Upcoming**, **Ongoing**, and **Completed** exams, advancing past finished exams without keeping the app open.
- **Live Venue Overrides (Optional, Privacy-Preserving)**:
  - Queries Firebase Firestore REST API **only** for the active student's specific `theoryVenueOverrides/{regNo}_{DD.MM.YYYY}_{SESSION}` document IDs—never scanning or downloading the full collection.
- **Data Validation & Error Handling**:
  - Handles missing/TBA venues (`"Venue TBA"`), missing optional fields, invalid dates/sessions, duplicate records, malformed JSON, empty schedules, and all-completed schedules.

### 2. Resizable Vertical Card-Stack Homescreen Widget
- **3 Responsive Sizes (`SizeMode.Responsive`)**:
  - **Small (`~2x2`)**: Status badge (`TODAY`/`UPCOMING`/`ONGOING`), compact position (`1/5`), countdown, subject name, date, and `FN`/`AN` badge.
  - **Medium (`~4x2`, recommended)**: Status badge, position (`1 / 5`), countdown pill, subject name, category badge, subject code, date, exam time, and `FN`/`AN` badge.
  - **Large (`~4x3+`)**: Full card with `EXAMTRACK PRO` header, status & rescheduled indicator, countdown pill, full subject name, category & code, full date & time, `FN`/`AN` badge, and venue + seat number.
- **Zero Button Clutter**: Displays one dark ExamTrackPro exam card at a time in a native Android `StackView`—no Previous/Next/Reset buttons crowding the card.
- **Independent Multi-Instance State**: Per-`appWidgetId` DataStore persistence (`WidgetStateRepository`) keeps multiple widgets isolated and reconciles selected exams cleanly across resizes, device reboots, and schedule updates.
- **Background Updates & Auto-Advancement**:
  - `WorkManager` periodic 15-minute refresh (`WidgetRefreshWorker`).
  - `AlarmManager` boundary scheduling when the next exam starts, ends, or crosses local midnight.
  - `ScheduleLifecycleReceiver` reacting to `BOOT_COMPLETED`, `TIME_SET`, `TIMEZONE_CHANGED`, `DATE_CHANGED`, and `MY_PACKAGE_REPLACED`.

### 3. Companion Android App (Jetpack Compose + Material 3)
- **Onboarding**: Register number validation, local persistence, and timetable lookup.
- **Dashboard**: Interactive `VerticalPager` card stack supporting **Swipe UP** (next exam), **Swipe DOWN** (previous exam), and **Double-TAP** (reset to next upcoming exam), followed by the full chronological Upcoming & Finished exam list with gap-day indicators.
- **Widget Setup Guide**: Step-by-step instructions plus one-tap `requestPinAppWidget` button on supported launchers.
- **Settings**: Change register number, manual refresh & last sync time, live Firebase venue override toggle, seat number visibility toggle, and Clear Local Student Data.

---

## Android Widget Technical Notes & Known Limitations

1. **Why `GlanceAppWidget` + `AndroidRemoteViews(StackView)` Instead of Pure Glance `LazyColumn`**:
   - Jetpack Glance compiles to `android.widget.RemoteViews`. Glance's `LazyColumn` compiles to a continuously scrolling `ListView` rather than one-card-at-a-time vertical card browsing, and Glance `Box`/`Column` layouts do not intercept vertical swipe gestures on Android launchers.
   - Using `GlanceAppWidget` (`SizeMode.Responsive`) for responsive sizing and empty/completed state cards, paired with native `android.widget.StackView` (`RemoteViewsCompat.setRemoteAdapter`) for active schedules, enables genuine native vertical card-stack flicking directly on the homescreen without opening the app.
   - Note on AOSP `StackView` direction: Android's `StackView` uses the platform's built-in stack flick physics (vertical drag flips between stacked cards) and does not notify the app process on every local scroll gesture; tapping a card records the active position, and tapping the `UPCOMING` / `1 / N` badge or double-tapping resets `StackView` back to index `0`.
2. **Double-Tap Reset on Homescreen Widgets**:
   - Standard Android `AppWidgetHost` / `RemoteViews` only supports single-tap `PendingIntent` triggers and does **not** expose `GestureDetector.OnDoubleTapListener`.
   - To avoid accidentally opening the app while browsing, single-tapping a card does not launch `MainActivity`; instead, two taps within 600ms trigger `WidgetActionReceiver` to reset to the next upcoming exam, and single-tapping the status/position pill also resets immediately.
   - Inside the companion app's Compose Dashboard, `VerticalPager` + `detectTapGestures(onDoubleTap)` provides unrestricted native Swipe UP, Swipe DOWN, and Double-TAP reset.
3. **Widget Countdown Refresh Frequency**:
   - Android launchers and battery optimization (Doze) throttle periodic `WorkManager` jobs (minimum 15 minutes) and may defer background widget updates. Countdowns are recalculated dynamically at every render, interaction, boundary alarm, and date/time broadcast so displayed values remain accurate whenever refreshed.

---

## Setup & Build Instructions

### Prerequisites
- Android Studio Ladybug / Meerkat (or Android SDK Platform 35 + Build-Tools 35.0.0)
- JDK 17

### Build & Run Tests via CLI
From `android-app/`:

```bash
# Run unit & Robolectric/Glance widget tests
./gradlew test

# Run Android Lint
./gradlew lint

# Build Debug APK
./gradlew assembleDebug
```

On Windows PowerShell:
```powershell
.\gradlew.bat test
.\gradlew.bat lint
.\gradlew.bat assembleDebug
```

### Debug APK Output Location
After running `assembleDebug`, the debug APK is generated at:
`android-app/app/build/outputs/apk/debug/app-debug.apk`

### Installing the Debug APK
Via ADB (USB debugging or emulator):
```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
Or copy `app-debug.apk` onto your Android 8.0+ (API 26+) device and open it to install.

### Sample Register Numbers for Testing
From the bundled dataset (`students_practical.json` & `students_theory.json`):
- `212223020001` (ALAN ROHITH B — both Theory & Practical exams)
- `212223040085` (KANAGAVEL R — includes same-day `FN` and `AN` sessions)
