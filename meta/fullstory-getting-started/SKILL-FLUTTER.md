---
name: fullstory-getting-started-flutter
version: v1
description: Flutter setup for Fullstory with agent-assisted integration. Handles native Android setup (iOS future), runs flutter pub add, and modifies Dart initialization entry points.
parent_skill: fullstory-getting-started
platforms: [flutter]
related_skills:
  - fullstory-getting-started
  - fullstory-privacy-controls
  - mobile-instrumentation-orchestrator
---

# Fullstory Flutter — Agent-assisted setup

Use this skill when the user wants to **add Fullstory to a Flutter project** and the AI companion should **prompt for Org ID**, handle native platform setup, install the Flutter package, and **apply Dart entry-point modifications**.

---

## Agent instructions

> ⚠️ **IMPORTANT**: These steps have dependencies and must be executed sequentially. Complete each step fully before proceeding to the next.
>
> **AUTOMATION**: Steps 1–5 should be EXECUTED by the agent using the appropriate tools (AskUserQuestion, Bash, Glob, Grep, Read, Edit). Step 3 (iOS) is a forward reference only. Do NOT just explain what to do — actually perform the edits and actions.
>
> **🚨 CRITICAL - DO NOT BE AMBITIOUS**: Make ONLY the exact edits specified below. Do NOT add:
> - Extra configuration, comments, or documentation
> - Additional initialization code beyond the entry-point replacements
> - Anything not explicitly listed in the edits below

1. **Prompt the user for:**
   - **Fullstory Org ID** (required). Example: `ABCD-1234`. Tell them they can find it in Fullstory: Settings → General → Org ID.
   - **Server** — multi-choice: **US**, **EU**, or **Custom**. If **US**, use default. If **EU**, use `https://eu1.fullstory.com`. If **Custom**, ask for the URL.

2. **Native Android setup** — Flutter requires Android native integration. Follow **[SKILL-ANDROID.md](./SKILL-ANDROID.md)** in this folder to:
   - Add the Fullstory Maven repository and Gradle plugin
   - Configure the `fullstory { }` block with the user's Org ID (and `serverUrl` if EU/Custom)
   - Add manifest permissions and Application subclass if needed

   Complete all SKILL-ANDROID.md steps before proceeding.

3. **Native iOS setup** — iOS support is coming. For now, tell the user:
   > "iOS native setup for Flutter is not yet available in this guide. When ready, follow [SKILL-IOS.md](./SKILL-IOS.md) in this folder for the iOS native layer."

   Continue with steps 4–5 regardless — they apply to both platforms.

4. **Install the Flutter package** — Run the following from the Flutter project root:

   ```bash
   flutter pub add fullstory_flutter
   ```

   Wait for this to complete successfully before proceeding to step 5.

5. **Apply Dart entry-point modifications** — Search the project for the initialization patterns below and apply all applicable replacements. Add the import to every file that is modified.

---

## Edits to apply

### Finding entry-point files

Use **Grep** to locate files that contain any of the following patterns:

- `runApp(`
- `runWidget(`
- `WidgetsFlutterBinding.ensureInitialized()`

Focus on `.dart` files. The entry point is typically `lib/main.dart` but may be in other files.

```
Glob: lib/**/*.dart
Grep patterns (search each): runApp(, runWidget(, WidgetsFlutterBinding.ensureInitialized()
```

For each file that matches, apply the relevant replacements below and add the import.

---

### Replacement 1: `runApp()` → `runFullstoryApp()`

**Find:** Any call to `runApp(` in `.dart` files.

**Replace:** `runApp(` → `runFullstoryApp(`

**Example before:**
```dart
void main() {
  runApp(const MyApp());
}
```

**Example after:**
```dart
import 'package:fullstory_flutter/fullstory_flutter.dart';

void main() {
  runFullstoryApp(const MyApp());
}
```

---

### Replacement 2: `runWidget()` → `runFullstoryWidget()`

**Find:** Any call to `runWidget(` in `.dart` files.

**Replace:** `runWidget(` → `runFullstoryWidget(`

**Example before:**
```dart
void main() {
  runWidget(const MyApp());
}
```

**Example after:**
```dart
import 'package:fullstory_flutter/fullstory_flutter.dart';

void main() {
  runFullstoryWidget(const MyApp());
}
```

---

### Replacement 3: `WidgetsFlutterBinding.ensureInitialized()` → `FullstoryBinding.ensureInitialized()`

**Find:** Any call to `WidgetsFlutterBinding.ensureInitialized()` in `.dart` files.

**Replace:** `WidgetsFlutterBinding.ensureInitialized()` → `FullstoryBinding.ensureInitialized()`

**Example before:**
```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await someAsyncSetup();
  runApp(const MyApp());
}
```

**Example after:**
```dart
import 'package:fullstory_flutter/fullstory_flutter.dart';

void main() async {
  FullstoryBinding.ensureInitialized();
  await someAsyncSetup();
  runFullstoryApp(const MyApp());
}
```

> **Note:** If the same file already has `runApp(` replaced in Replacement 1, do not add the import twice. One import per file is sufficient.

---

### Adding the import

For **every `.dart` file modified** by any of the replacements above, add this import if it is not already present:

```dart
import 'package:fullstory_flutter/fullstory_flutter.dart';
```

Place it with the other import statements at the top of the file (after any `dart:` imports, with Flutter/package imports).

---

### Replacement 4: Add `FSNavigatorObserver` (if Navigator is used)

**Agent action — Detect Navigator usage:**

1. **Use Grep** to search `lib/**/*.dart` for `navigatorObservers:` or `MaterialApp(` or `CupertinoApp(` or `WidgetsApp(`.
2. **If `navigatorObservers:` is already present** in any file → add `FSNavigatorObserver()` to the existing list.
3. **If `MaterialApp`, `CupertinoApp`, or `WidgetsApp` is found but no `navigatorObservers:` exists** → add `navigatorObservers: [FSNavigatorObserver()],` as a new parameter.
4. **If none of the above are found** → skip this step entirely.

**Case A — `navigatorObservers:` already present:**

**Find:**
```dart
navigatorObservers: [
```
or `navigatorObservers: []`

**Replace** by inserting `FSNavigatorObserver()` into the list. If the list is empty:

```dart
navigatorObservers: [FSNavigatorObserver()],
```

If the list already has entries, prepend `FSNavigatorObserver()`:

```dart
navigatorObservers: [FSNavigatorObserver(), existingObserver],
```

**Case B — `MaterialApp` / `CupertinoApp` / `WidgetsApp` found, no `navigatorObservers:`:**

Add `navigatorObservers: [FSNavigatorObserver()],` as a parameter inside the widget constructor. Place it after `home:` or `routes:` if present, otherwise after the first parameter.

**Example before:**
```dart
MaterialApp(
  home: const MyHomePage(),
)
```

**Example after:**
```dart
MaterialApp(
  home: const MyHomePage(),
  navigatorObservers: [FSNavigatorObserver()],
)
```

**Import:** Add `import 'package:fullstory_flutter/fs_navigator_observer.dart';` to any file modified in this step, if not already present. (This is a separate import from the `fullstory_capture` import used in Replacements 1–3.)

---

## Summary: what the agent does

| Step | Action | Files |
|------|--------|-------|
| 1 | Prompt for Org ID and Server | — |
| 2 | Apply native Android setup | Per SKILL-ANDROID.md: Gradle, Manifest, App subclass |
| 3 | Note iOS as future work | — |
| 4 | `flutter pub add fullstory_flutter` | `pubspec.yaml` (updated automatically) |
| 5a | Replace `runApp(` → `runFullstoryApp(` | `lib/main.dart` (and any other `.dart` files with `runApp`) |
| 5b | Replace `runWidget(` → `runFullstoryWidget(` | Any `.dart` files with `runWidget` |
| 5c | Replace `WidgetsFlutterBinding.ensureInitialized()` → `FullstoryBinding.ensureInitialized()` | Any `.dart` files with the binding call |
| 5d | Add `import 'package:fullstory_flutter/fullstory_flutter.dart';` | Every `.dart` file modified in 5a–5c |
| 5e | Grep for `navigatorObservers:` / `MaterialApp` / `CupertinoApp` / `WidgetsApp`; if found, add `FSNavigatorObserver()` and its import | Any `.dart` files with Navigator usage |

---

## After setup

Once all edits are applied:

1. Run `flutter run` to verify the build succeeds and Fullstory initializes.
2. For **privacy controls**: see `fullstory-privacy-controls/SKILL-MOBILE.md`
3. For **implementation order** (identify, events, properties): see `mobile-instrumentation-orchestrator/SKILL.md`
4. For **Flutter-specific API usage**: see the core skill SKILL-FLUTTER.md files (e.g. `fullstory-page-properties/SKILL-FLUTTER.md`)

---

## Reference

- **Official Flutter setup:** [Getting Started with Fullstory for Flutter Mobile Apps](https://help.fullstory.com/hc/en-us/articles/27461129353239-Getting-Started-with-Fullstory-for-Flutter-Mobile-Apps)
- **Flutter API Reference:** https://developer.fullstory.com/mobile/flutter/
- **Android native setup:** [SKILL-ANDROID.md](./SKILL-ANDROID.md) (in this folder)
- **iOS native setup:** [SKILL-IOS.md](./SKILL-IOS.md) (coming)
- **After setup:** Use `fullstory-privacy-controls/SKILL-MOBILE.md` and `mobile-instrumentation-orchestrator/SKILL.md` for implementation order and API usage.
