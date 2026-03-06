---
name: fullstory-getting-started-react-native
version: v1
description: React Native setup for Fullstory with agent-assisted integration. Guides through npm/yarn installation and native linking.
parent_skill: fullstory-getting-started
platforms: [react-native]
related_skills:
  - fullstory-getting-started
  - fullstory-privacy-controls
  - mobile-instrumentation-orchestrator
---

# Fullstory React Native — Agent-assisted setup

Use this skill when the user wants to **add Fullstory to a React Native project** and the AI companion should guide through installation and configuration.

---

## Agent instructions

1. **Prompt the user for:**
   - **Fullstory Org ID** (required). Example: `ABCD1`. Tell them they can find it in Fullstory: Settings → Data Capture and Privacy → Fullstory Setup.
   - **Server** — multi-choice: **US**, **EU**, or **Custom**. If **US**, use default. If **EU**, use `https://eu1.fullstory.com`. If **Custom**, ask for the server URL.

2. **Check the React Native version** — the setup varies slightly between versions.

3. **Apply the edits below** in order.

4. **After applying:** Tell the user to rebuild the app, then point them to `fullstory-privacy-controls/SKILL-REACT-NATIVE.md` and `fullstory-element-properties/SKILL-REACT-NATIVE.md` for next steps.

---

## Edits to apply

### 1. Install the package

```bash
npm install @fullstory/react-native
# or
yarn add @fullstory/react-native
```

### 2. iOS: Add to Podfile and install

In the `ios/` directory:

```bash
cd ios && pod install
```

### 3. iOS: Configure Info.plist

Add the Fullstory dictionary to `ios/<AppName>/Info.plist`:

```xml
<key>FullStory</key>
<dict>
    <key>OrgId</key>
    <string>YOUR_ORG_ID</string>
</dict>
```

If EU or Custom server:

```xml
<key>FullStory</key>
<dict>
    <key>OrgId</key>
    <string>YOUR_ORG_ID</string>
    <key>ServerUrl</key>
    <string>https://eu1.fullstory.com</string>
</dict>
```

### 4. iOS: Add Build Phase

In Xcode:
1. Select app Target → Build Phases
2. Add Run Script Build Phase named **"Run FullStory Asset Uploader"**
3. Script body:

```bash
"${PODS_ROOT}/FullStory/tools/FullStoryCommandLine" "${CONFIGURATION_BUILD_DIR}/${WRAPPER_NAME}"
```

> ⚠️ **REQUIRED:** Set **"User Script Sandboxing"** to **No** in Build Settings.

### 5. Android: Configure Gradle

Follow the Android setup in [SKILL-ANDROID.md](./SKILL-ANDROID.md) for:
- Adding Maven repository
- Adding Gradle plugin
- Configuring `fullstory { }` block with Org ID

---

## Summary

| Step | Platform | Action |
|------|----------|--------|
| 1 | Both | `npm install @fullstory/react-native` |
| 2 | iOS | `pod install` |
| 3 | iOS | Add `FullStory` dict to Info.plist with OrgId |
| 4 | iOS | Add Build Phase script, disable User Script Sandboxing |
| 5 | Android | Configure Gradle per SKILL-ANDROID.md |

---

## Reference

- **Official Guide**: [Getting Started with React Native Capture](https://help.fullstory.com/hc/en-us/articles/360052419133-Getting-Started-with-Fullstory-React-Native-Capture)
- **After setup:** Use `fullstory-element-properties/SKILL-REACT-NATIVE.md` and `fullstory-privacy-controls/SKILL-REACT-NATIVE.md` for API usage.
