---
name: fullstory-getting-started-ios
version: v1
description: iOS setup for Fullstory with agent-assisted integration. Prompts for Org ID and applies CocoaPods or Swift Package Manager edits, plus Info.plist configuration.
parent_skill: fullstory-getting-started
platforms:
  - ios
related_skills:
  - fullstory-getting-started
  - fullstory-privacy-controls
  - mobile-instrumentation-orchestrator
---

# Fullstory iOS — Agent-assisted setup

Use this skill when the user wants to **add Fullstory to an iOS project** and the AI companion should **prompt for Org ID** and **apply the edits** to their Podfile/Package dependencies, Build Phase, and Info.plist.

---

## Agent instructions

> ⚠️ **IMPORTANT**: These steps have dependencies and must be executed sequentially. Complete each step fully before proceeding to the next. Only ONE step should be active at a time.
>
> **AUTOMATION**: Steps 1-6 and 8 should be EXECUTED by the agent using the appropriate tools (AskUserQuestion, WebFetch, Glob, Read, Edit, Write, Bash). Step 7 provides manual instructions for the user (security-sensitive setting). Do NOT just explain what to do—actually perform the edits and actions.
>
> **🚨 CRITICAL - DO NOT BE AMBITIOUS**: Make ONLY the exact edits specified below. Do NOT add:
> - Extra Info.plist properties beyond what's required (OrgId, ServerUrl if EU/Custom, SwiftUI properties if detected)
> - Comments or documentation to files
> - Additional configuration or "improvements"
> - Extra initialization code
> - Anything not explicitly listed in the edits below

1. **Prompt the user for:**
   - **Fullstory Org ID** (required). Example: `ABCD1`. Tell them they can find it in Fullstory: Settings → Data Capture and Privacy → Fullstory Setup, or in the URL when logged in (`https://app.fullstory.com/ui/<OrgId>/home`).
   - **Server** — multi-choice: **US**, **EU**, or **Custom**. If **US**, use default (no `ServerUrl`). If **EU**, use `https://eu1.fullstory.com`. If **Custom**, ask for the server URL and use it.

2. **Locate the user's iOS project:**
   - Check if a **`Podfile`** exists in the project root (or near the `.xcodeproj`/`.xcworkspace`). If yes → use **CocoaPods** path.
   - If no Podfile → use **Swift Package Manager** path.
   - If unclear, ask: "Does your iOS project use CocoaPods (is there a Podfile)?"

3. **Look up the latest SDK version** before applying edits. Do **not** hardcode a version. Fetch the [Fullstory for Mobile Apps Release Notes](https://ios-releases.fullstory.com/VERSION) and use the **most recent release** version number (e.g. `1.67.0`) for the Fullstory iOS SDK. **Wait for this web fetch to complete and extract the version number before proceeding to step 4.** Use that value wherever the edits below reference the SDK version.

4. **Locate the existing Info.plist** — search for it in the project; if multiple exist, check `INFOPLIST_FILE` in Build Settings. **Never create a new Info.plist.** Confirm you have found the correct Info.plist file path before proceeding to step 5.

5. **Execute the edits below using Edit/Write tools** in order. Replace `YOUR_ORG_ID` and (if user chose EU or Custom) the `ServerUrl` with the user's values; use the version from step 3 for the SDK. **Actually modify the files—do not just show the user what to change.** Do not proceed to the next edit until the current edit is complete.

6. **Detect and configure SwiftUI** — Use Glob to find `.swift` files and Grep to check for `import SwiftUI`. If SwiftUI is detected, add `SwiftUIEnabled`, `SwiftUISelectorVersion`, and `SwiftUISelectorPreview` to the `FullStory` dictionary in Info.plist. If not detected, skip this step.

7. **Tell the user to disable User Script Sandboxing** — this is a manual step (Target → Build Settings → "User Script Sandboxing" → **No**). The FullStoryCommandLine will not run without this.

8. **Confirm completion:** After all automated edits are applied, inform the user: "Fullstory iOS integration is complete! Build and run your app to verify. For privacy controls see `fullstory-privacy-controls/SKILL-MOBILE.md`, and for custom events/user identification see `mobile-instrumentation-orchestrator`."
   - **DO NOT** add any example code, initialization code, or API usage examples
   - **DO NOT** add any additional Info.plist properties beyond what was required in the steps above
   - The setup is complete - additional implementation should be done via other SKILLs

---

## Edits to execute (use Edit/Write/Bash tools)

> **🚨 ONLY IMPLEMENT THESE EXACT EDITS**: Do not add extra code, comments, or configuration beyond what is explicitly shown below.

### 1. Add the Fullstory framework

**Agent action — Check first:** Use Glob to search for a **`Podfile`** in or near the project root. If found → **CocoaPods path**. If not found → **Swift Package Manager path (manual Xcode step)**.

---

**Path A — CocoaPods (Podfile exists):**

- **Agent action:** Read the `Podfile`, locate the app's target block
- **Agent action:** Use Edit tool to add ONLY the Fullstory pod line with the latest version from step 3
- **DO NOT** add comments, modify other pods, or change existing configuration

**Edit to make (insert under app target):**

```ruby
pod 'FullStory', :http => 'https://ios-releases.fullstory.com/fullstory-<VERSION>-xcframework.tar.gz'
```

Replace `<VERSION>` with the actual version number from step 3 (e.g. `1.67.0`). Add ONLY this single line.

**Agent action:** After editing Podfile, use Bash to run:

```bash
pod install
```

---

**Path B — Swift Package Manager (no Podfile):**

- **In Xcode:** File → Add Packages
- **Search/Enter URL:** `https://github.com/fullstorydev/fullstory-swift-package-ios`
- **Dependency Rule:** Up to Next Major Version, enter the latest version (e.g. `1.67.0`) from [Release Notes](https://ios-releases.fullstory.com/VERSION)
- **Add Package**, ensure `FullStory` is checked and the correct target is selected, then **Add Package** again.

---

### 2. Add the Build Phase (Run Script)

This step applies to **both** CocoaPods and Swift Package Manager.

- **In Xcode:** Select the app's **Project** in the navigator → select the app's **Target** → **Build Phases** tab.
- **Add Run Script:** Editor → Add Build Phase → Add Run Script Build Phase.
- **Rename** the new phase to **`Run FullStory Asset Uploader`**.
- **Replace the script body** with the appropriate script below.

**CocoaPods script:**

```bash
"${PODS_ROOT}/FullStory/tools/FullStoryCommandLine" "${CONFIGURATION_BUILD_DIR}/${WRAPPER_NAME}"
```

**Swift Package Manager script:**

```bash
"${BUILD_DIR%Build/*}/SourcePackages/artifacts/fullstory-swift-package-ios/fullstory/tools/FullStoryCommandLine" "${CONFIGURATION_BUILD_DIR}/${WRAPPER_NAME}"
```

> ⚠️ **REQUIRED: Disable User Script Sandboxing**
>
> The FullStoryCommandLine build script **will not run** if User Script Sandboxing is enabled.
>
> **Tell the user to do this manually** (do not automate):
> 1. In Xcode, select the app's **Target** → **Build Settings** tab
> 2. Search for **"User Script Sandboxing"**
> 3. Set it to **No**
>
> If this is not set to **No**, the build will fail or the Fullstory asset uploader will be skipped.

---

### 3. Add Info.plist configuration (Fullstory Dict + OrgId)

> ⚠️ **IMPORTANT: Only edit the EXISTING Info.plist — never create a new one.**

**Agent action — Locate the existing Info.plist first:**

1. **Use Glob** to search for `Info.plist` files. Common locations:
   - `<AppName>/Info.plist`
   - `<AppName>/Supporting Files/Info.plist`
   - `<ProjectRoot>/Info.plist`
2. **If multiple Info.plist files exist**, check which one is used by the app target:
   - In Xcode: Target → **Build Settings** → search for `INFOPLIST_FILE`
   - The value shows the path to the correct Info.plist (e.g., `MyApp/Info.plist`)
3. **If no Info.plist is found**, ask the user where their Info.plist is located. Do **not** create a new one — modern Xcode projects may use a generated Info.plist or have it in an unexpected location.

**Agent action — Once you've located the existing Info.plist:**

- **Use Read** to check the current contents
- **Use Edit** to add a new Dictionary key named `FullStory` with an `OrgId` String entry
- **DO NOT** add any other properties at this stage (ServerUrl, SwiftUI properties, RecordOnStart, etc.)

**Edit to make (XML/source format):**

```xml
<key>FullStory</key>
<dict>
    <key>OrgId</key>
    <string>YOUR_ORG_ID</string>
</dict>
```

**Agent action:** Replace `YOUR_ORG_ID` with the actual Org ID from step 1 when making the edit. Add ONLY this - nothing more.

---

### 4. Server (EU or Custom)

**Agent action — If the user chose **EU** or **Custom** in step 1:**

- **Use Edit** on the same `Info.plist` from step 3
- **Add** a `ServerUrl` String entry inside the `FullStory` dictionary

**XML:**

```xml
<key>FullStory</key>
<dict>
    <key>OrgId</key>
    <string>YOUR_ORG_ID</string>
    <key>ServerUrl</key>
    <string>https://eu1.fullstory.com</string>
</dict>
```

Use **EU** → `https://eu1.fullstory.com`. Use **Custom** → the URL the user provided.

Do **not** add `ServerUrl` if the user chose **US** (default).

---

### 5. SwiftUI Configuration (if SwiftUI files present)

**Agent action — Detect SwiftUI usage:**

1. **Use Glob** to find Swift files: `**/*.swift`
2. **Use Grep** to check if any files contain `import SwiftUI`
3. **If SwiftUI is detected** → Add SwiftUI configuration to the `FullStory` dictionary in Info.plist
4. **If NO SwiftUI detected** → SKIP this entire step - do NOT add SwiftUI properties

**Agent action — ONLY if SwiftUI files found, use Edit to add these properties:**

```xml
<key>FullStory</key>
<dict>
    <key>OrgId</key>
    <string>YOUR_ORG_ID</string>
    <!-- If EU/Custom, ServerUrl goes here -->
    <key>SwiftUIEnabled</key>
    <true/>
    <key>SwiftUISelectorVersion</key>
    <integer>3</integer>
    <key>SwiftUISelectorPreview</key>
    <integer>2</integer>
</dict>
```

**SwiftUI Properties:**

| Property | Type | Value | Description |
|----------|------|-------|-------------|
| `SwiftUIEnabled` | Boolean | `true` | Enable SwiftUI-specific element capture |
| `SwiftUISelectorVersion` | Number | `3` | SwiftUI selector algorithm version |
| `SwiftUISelectorPreview` | Number | `2` | Preview mode version for SwiftUI |

If **no** SwiftUI files are detected (no `import SwiftUI` found), skip this step entirely.

---

## Optional Info.plist properties

These can be added inside the `FullStory` dictionary as needed:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `OrgId` | String | (required) | Your Fullstory Org ID |
| `ServerUrl` | String | `https://fullstory.com` | Server URL for EU or custom relay |
| `SwiftUIEnabled` | Boolean | `false` | Enable SwiftUI-specific element capture (auto-set to `true` if SwiftUI detected) |
| `SwiftUISelectorVersion` | Number | `3` | SwiftUI selector algorithm version (set when SwiftUI detected) |
| `SwiftUISelectorPreview` | Number | `2` | Preview mode version for SwiftUI (set when SwiftUI detected) |
| `RecordOnStart` | Boolean | `true` | Set to `false` to delay capture until `FS.restart()` is called (consent-gated) |
| `LogLevel` | String | `debug` | Capture `FS.log()` messages at or above this level: `assert`, `error`, `warn`, `info`, `debug` |
| `ScanAsynchronously` | Boolean | `true` | Async view hierarchy scanning (1.63.0+) |
| `PreviewMode` | Boolean | `false` | Capture sessions in preview mode |

See [Getting Started with iOS Data Capture](https://help.fullstory.com/hc/en-us/articles/360042772333-Getting-Started-with-iOS-Data-Capture) for full documentation.

---

## Summary: what the agent does

| Step | File(s) | Action |
|------|---------|--------|
| 1 | `Podfile` (CocoaPods) or Xcode Package (SPM) | Add Fullstory pod/package with latest version from Release Notes |
| 2 | Xcode Build Phases + Build Settings | Add "Run FullStory Asset Uploader" Run Script phase; **tell user to set "User Script Sandboxing" to No** |
| 3 | `Info.plist` (existing only!) | Locate existing Info.plist, then add `FullStory` dictionary with `OrgId` (and `ServerUrl` if EU/Custom) |
| 4 | `Info.plist` | Detect SwiftUI files using Glob/Grep; if found, add `SwiftUIEnabled`, `SwiftUISelectorVersion`, and `SwiftUISelectorPreview` to `FullStory` dict |
| 5 | — | No Application init needed by default; for consent-gated capture set `RecordOnStart` to `false` and call `FS.restart()` after consent (see fullstory-user-consent) |

---

## Reference

- **Latest SDK version:** [Fullstory for Mobile Apps Release Notes](https://ios-releases.fullstory.com/VERSION) — use the most recent release version; do not hardcode.
- **Official iOS setup:** [Getting Started with iOS Data Capture](https://help.fullstory.com/hc/en-us/articles/360042772333-Getting-Started-with-iOS-Data-Capture)
- **SwiftUI specifics:** [Integrating Fullstory into a SwiftUI App](https://help.fullstory.com/hc/en-us/articles/8867138701719-Integrating-Fullstory-into-a-SwiftUI-App)
- **After setup:** Use `fullstory-privacy-controls/SKILL-MOBILE.md` and `mobile-instrumentation-orchestrator/SKILL.md` for implementation order and API usage.
