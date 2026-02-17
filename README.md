# DevOps Demo — Flutter Android + GitHub Actions

> A minimal, beginner-friendly **Mobile CI** example.
> Push code → pipeline runs → download a ready-to-install Android debug APK.

---

## 1 · What this repo demonstrates

This repository contains a **default Flutter counter app** wired to a
**GitHub Actions CI pipeline**.  Every push or pull request automatically:

1. Checks code formatting
2. Runs static analysis (linting)
3. Runs unit tests
4. Builds an Android debug APK
5. Uploads the APK as a downloadable **artifact**

The goal is educational: a new engineer can read the workflow file, watch the
pipeline run, and understand how **Continuous Integration** works for mobile
apps — without signing keys, app stores, or paid services.

---

## 2 · DevOps & CI/CD for Mobile (in plain English)

### What is DevOps?

DevOps is the practice of combining **development** and **operations** so that
building, testing, and delivering software is repeatable and automated.  For
mobile teams this means:

- Every developer gets the **same build result** regardless of their local
  machine (no more "works on my laptop" surprises).
- Feedback on bugs, formatting, and test failures arrives in **minutes**, not
  days.
- Releases follow a predictable, auditable process instead of manual steps.

### CI vs CD

| Term | Stands for | What it does |
|------|-----------|--------------|
| **CI** — Continuous Integration | Developers merge code frequently; every merge triggers automated checks (format, lint, test) and a build. | Catches problems early, keeps the codebase healthy. |
| **CD** — Continuous Delivery / Deployment | After CI passes, the build artifact is automatically delivered to testers or published to an app store. | Shortens the path from "code committed" to "users can install it." |

**This repo focuses on CI and basic artifact delivery** (you can download the
APK from the Actions page).  Publishing to the Google Play Store is
intentionally out of scope.

---

## 3 · How the pipeline works (mental model)

A **pipeline** is an automated sequence of steps that runs every time code
changes.  Think of it as an assembly line in a factory:

```
Trigger  →  Job  →  Step 1  →  Step 2  →  …  →  Artifact
```

| Concept | What it means | Where you see it |
|---------|--------------|------------------|
| **Trigger** | The event that starts the pipeline (push, PR, manual button). | `on:` section in `ci.yml`. |
| **Job** | A virtual machine (runner) that executes the steps. | `jobs: build:` block — runs on `ubuntu-latest`. |
| **Step** | A single command or action inside the job (install deps, run tests …). | Each `- name:` entry under `steps:`. |
| **Gate** | A step that **must pass** before the next step runs. If it fails, the pipeline stops immediately and shows a red ✗. | Format, analyze, test, build — all are gates. |
| **Artifact** | A file produced by the pipeline that you can download afterward. | The debug APK uploaded in the last step. |
| **Logs** | Real-time output of every step, visible on the Actions tab. | Click any step to expand its log. |
| **Pass / Fail** | Green check ✓ = all gates passed. Red ✗ = a gate failed; read the log to find out why. | Shown next to each commit and PR. |

---

## 4 · What the CI pipeline does (step-by-step)

The workflow file lives at `.github/workflows/ci.yml`.  Here is what each
gate does, why it matters, and what a failure looks like.

### Gate 1 — Install dependencies

```
flutter pub get
```

- **What it checks:** Downloads every package listed in `pubspec.yaml`.
- **Why it matters:** Ensures the project can resolve all its dependencies in a
  clean environment (not just on your laptop).
- **Typical failure:** A typo in a package name, a version constraint that
  cannot be satisfied, or a missing `pubspec.yaml`.

### Gate 2 — Formatting check

```
dart format --output=none --set-exit-if-changed .
```

- **What it checks:** Every `.dart` file matches the official Dart style.
- **Why it matters:** Consistent formatting makes code reviews easier and
  avoids noisy diffs that are just whitespace changes.
- **Typical failure:** A developer forgot to run `dart format .` before
  committing.  The log lists the files that need formatting.

### Gate 3 — Static analysis

```
flutter analyze --no-pub
```

- **What it checks:** Dart analyzer scans for type errors, unused imports,
  deprecated APIs, and lint rules defined in `analysis_options.yaml`.
- **Why it matters:** Catches bugs and code smells before any human reviews the
  code.
- **Typical failure:** An unused variable, a missing return type, or a
  deprecated method call.  The log shows the file, line number, and rule name.

### Gate 4 — Unit tests

```
flutter test
```

- **What it checks:** Runs every `*_test.dart` file under `test/`.  This repo
  ships with the default widget test that taps the "+" button and verifies the
  counter increments.
- **Why it matters:** Automated tests prove that core logic works after every
  change — no manual clicking required.
- **Typical failure:** An `expect()` assertion does not match.  The log shows
  which test failed and the expected vs. actual values.

### Gate 5 — Build debug APK

```
flutter build apk --debug
```

- **What it checks:** Compiles the Flutter app + Android native code into a
  runnable `.apk` file at `build/app/outputs/flutter-apk/app-debug.apk`.
- **Why it matters:** Proves the entire Android toolchain (Gradle, SDK, NDK)
  can produce a working binary from the current source.
- **Typical failure:** A Gradle version mismatch, a missing Android SDK
  component, or a compile error in platform-specific code.

### Gate 6 — Upload artifact

```yaml
uses: actions/upload-artifact@v4
  with:
    name: app-debug-apk
    path: build/app/outputs/flutter-apk/app-debug.apk
```

- **What it does:** Attaches the APK to the workflow run so anyone with repo
  access can download it.
- **Why it matters:** Testers and reviewers get a fresh build without setting
  up a local dev environment.

---

## 5 · Local run

### Prerequisites

- Flutter SDK (stable channel) installed and on your PATH
- Android SDK configured (run `flutter doctor` to check)
- An Android emulator running, or a physical device connected via USB

### Run the app

```bash
flutter pub get
flutter run
```

The counter app appears on your device or emulator.  Press the **+** button to
increment the counter.

---

## 6 · Run the same checks locally (match CI)

You can reproduce exactly what the pipeline does on your own machine:

```bash
# 1. Fetch dependencies
flutter pub get

# 2. Check formatting (fails if anything needs reformatting)
dart format --output=none --set-exit-if-changed .

# 3. Static analysis (fails on lint errors)
flutter analyze --no-pub

# 4. Run unit tests (fails on test failures)
flutter test

# 5. Build debug APK (requires Android SDK)
flutter build apk --debug
```

If every command exits with code `0`, your code will pass CI.

> **Tip:** If the formatting check fails, run `dart format .` (without flags)
> to auto-fix all files, then commit the changes.

---

## 7 · Where to find the APK artifact in GitHub Actions

1. Go to the **Actions** tab in your GitHub repository.
2. Click the latest workflow run (green ✓ or red ✗).
3. Scroll to the **Artifacts** section at the bottom of the run summary page.
4. Click **app-debug-apk** to download a `.zip` file containing the APK.
5. Unzip it and install `app-debug.apk` on any Android device or emulator.

An **artifact** is simply a file (or set of files) produced by a pipeline run
and stored by GitHub for a limited time (default: 90 days).  It lets anyone
download the exact build that came from a specific commit.

---

## 8 · Common failures & quick fixes

### Formatting failure

```
Changed lib/main.dart
```

**Fix:** Run `dart format .` locally, then commit the formatted files.

### Analysis warning or error

```
info • Unused import • lib/main.dart:3:8 • unused_import
```

**Fix:** Remove the unused import (or fix whatever the analyzer reports).
Warnings do not fail the default config, but errors do.

### Test failure

```
Expected: exactly one matching node in the widget tree
  Actual: _TextFinder:<zero widgets with text "1" ...>
```

**Fix:** The UI or logic changed but the test was not updated.  Read the
`expect()` line, understand what it checks, and update either the code or the
test.

### Android / Gradle build issues in CI

```
Could not determine the dependencies of task ':app:compileDebugJavaWithJavac'.
```

**Fix (common causes):**
- **Java version mismatch:** The workflow uses Java 17 via `setup-java`. Make
  sure your `android/app/build.gradle` targets a compatible Java version.
- **Android SDK version:** The `compileSdk` in `build.gradle` must be
  available on the runner.  GitHub-hosted runners include recent SDK versions.
- **Gradle wrapper:** Ensure `android/gradle/wrapper/gradle-wrapper.properties`
  is committed and points to a valid Gradle distribution.

---

## 9 · Next steps (optional — not implemented here)

Once comfortable with this basic pipeline, teams typically add:

- **UI / integration smoke tests:** Run an Android emulator inside CI, launch
  the app, and use a UI testing tool to tap buttons and verify screens.  This
  catches visual regressions that unit tests miss.
- **Signed release builds:** Use a keystore and signing config to produce a
  release APK or App Bundle suitable for the Google Play Store.  Secrets
  (keystore password, key alias) are stored in GitHub encrypted secrets.
- **Automated distribution:** After a successful release build, upload the
  artifact to a distribution service so testers receive it automatically.

These are intentionally out of scope for this demo to keep the learning curve
gentle.
