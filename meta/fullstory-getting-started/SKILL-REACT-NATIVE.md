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

## Prerequisites

- **React Native ≥ 0.66.0** (minimum supported since plugin v1.7.0)
- **Fullstory for Mobile Apps SDK ≥ 1.44.0** on the native side
- **The React Native Plugin works alongside the native SDK — it does not replace it.** Unless the project uses Expo Managed Workflow, the Android and/or iOS native SDKs must be configured first:
  - Android: follow [SKILL-ANDROID.md](./SKILL-ANDROID.md)
  - iOS: follow [SKILL-IOS.md](./SKILL-IOS.md)

> ⚠️ **New Architecture patch required** for React Native `>=0.74.1 <0.77.0`, or `0.78.x` with the New Architecture active — patch the React Native library due to a bug with native view commands on iOS. See the [Fullstory help article](https://help.fullstory.com/hc/en-us/articles/360052419133) for details.

---

## Agent instructions

1. **Prompt the user for:**
   - **Fullstory Org ID** (required). Example: `ABCD1`. Tell them they can find it in Fullstory: Settings → Data Capture and Privacy → Fullstory Setup.
   - **Server** — multi-choice: **US**, **EU**, or **Custom**. If **US**, use default. If **EU**, use `https://eu1.fullstory.com`. If **Custom**, ask for the server URL.
   - **Expo?** — Ask whether the project uses **Expo Managed Workflow** (`app.json`/`app.config.json`) or a standard React Native project.

2. **Look up the latest plugin version** before applying edits. Do **not** hardcode a version. Fetch `https://registry.npmjs.org/@fullstory/react-native/latest` and extract the `version` field. Use that value wherever the edits below reference the plugin version.

3. **Check the React Native version** — warn if between 0.74.1 and 0.77.0 (or 0.78.x with New Architecture) that a patch is required.

4. **If standard RN (non-Expo):** Confirm native Android/iOS SDKs are already configured, then apply steps 1–5 below.

5. **If Expo Managed Workflow:** Skip native SDK steps; apply the Expo config plugin step instead.

6. **After applying:** Tell the user to rebuild the app (`npx react-native run-android` / `run-ios`), then point them to `fullstory-privacy-controls/SKILL-REACT-NATIVE.md` and `fullstory-element-properties/SKILL-REACT-NATIVE.md` for next steps.

---

## Edits to apply — Standard React Native

### 1. Add the package dependency

In `package.json`, add to `dependencies`:

```json
"@fullstory/react-native": "^<VERSION_FROM_NPM>"
```

Then install:

```bash
yarn install
# or
npm install
```

### 2. iOS: Legacy projects only — add to Podfile

> Skip this step if the project uses auto-linking (React Native ≥ 0.60).

Add to `ios/Podfile`:

```ruby
pod 'fullstory_react-native', :path => '../node_modules/@fullstory/react-native'
```

### 3. iOS: Run pod install

```bash
cd ios && pod install
```

### 4. iOS: Configure Info.plist

Add the Fullstory dictionary to `ios/<AppName>/Info.plist`:

```xml
<key>FullStory</key>
<dict>
    <key>OrgId</key>
    <string>YOUR_ORG_ID</string>
</dict>
```

If EU or Custom server, add `ServerUrl`:

```xml
<key>FullStory</key>
<dict>
    <key>OrgId</key>
    <string>YOUR_ORG_ID</string>
    <key>ServerUrl</key>
    <string>https://eu1.fullstory.com</string>
</dict>
```

### 5. iOS: Add Build Phase

In Xcode:
1. Select app Target → Build Phases
2. Add Run Script Build Phase named **"Run FullStory Asset Uploader"**
3. Script body:

```bash
"${PODS_ROOT}/FullStory/tools/FullStoryCommandLine" "${CONFIGURATION_BUILD_DIR}/${WRAPPER_NAME}"
```

> ⚠️ **REQUIRED:** Set **"User Script Sandboxing"** to **No** in Build Settings.

### 6. Android: Configure Gradle

Follow [SKILL-ANDROID.md](./SKILL-ANDROID.md) for:
- Adding the Fullstory Maven repository
- Adding the Gradle plugin classpath
- Configuring the `fullstory { }` block with Org ID

### 7. Configure babel.config.js

Modify `babel.config.js` to add the Fullstory plugins. `@fullstory/react-native` is **required**; `@fullstory/babel-plugin-annotate-react` is optional (enables automatic element annotation):

```js
module.exports = {
  /* ... */
  plugins: [
    /* ... */
    "@fullstory/react-native",
    ["@fullstory/babel-plugin-annotate-react", {
      native: true
    }]
  ]
};
```

---

## Edits to apply — Expo Managed Workflow

> Fullstory does **not** support Expo Go. Users on Expo Go should migrate to [development builds](https://docs.expo.dev/develop/development-builds/introduction/).

Add the config plugin to the `plugins` array in `app.json` or `app.config.json`:

```json
{
  "expo": {
    "plugins": [
      [
        "@fullstory/react-native",
        {
          "version": "<MOBILE_SDK_VERSION>",
          "org": "<YOUR_ORG_ID>"
        }
      ]
    ]
  }
}
```

Replace `<MOBILE_SDK_VERSION>` with the latest Fullstory for Mobile Apps SDK version (fetch `https://ios-releases.fullstory.com/VERSION`) and `<YOUR_ORG_ID>` with the user's Org ID.

### Expo plugin properties

| Property | Platform | Required | Default | Description |
|----------|----------|----------|---------|-------------|
| `version` | Android & iOS | ✅ | — | Fullstory for Mobile Apps SDK version |
| `org` | Android & iOS | ✅ | — | Your Org ID |
| `host` | Android & iOS | Optional | `fullstory.com` | Server URL for session data |
| `recordOnStart` | Android & iOS | Optional | `true` | Set `false` to delay capture until `FS.restart()` |
| `enabledVariants` | Android | Optional | `release` | Build variants to instrument |
| `logcatLevel` | Android | Optional | `off` | Logcat capture level |

After editing, run `expo prebuild` to verify native file changes are applied correctly in `/ios` and `/android`.

---

## Summary

| Step | Workflow | Action |
|------|----------|--------|
| 1 | Standard | Add `@fullstory/react-native: ^1.7.0` to `package.json`, then install |
| 2 | Standard / iOS legacy | Add pod to `ios/Podfile` (auto-link projects skip) |
| 3 | Standard / iOS | `pod install` |
| 4 | Standard / iOS | Add `FullStory` dict to `Info.plist` with OrgId (+ ServerUrl if EU/Custom) |
| 5 | Standard / iOS | Add Build Phase script; disable User Script Sandboxing |
| 6 | Standard / Android | Configure Gradle per SKILL-ANDROID.md |
| 7 | Standard | Configure `babel.config.js` with `@fullstory/react-native` plugin |
| — | Expo | Add config plugin to `app.json` with `version` + `org`; run `expo prebuild` |

---

## Reference

- **Official Guide**: [Getting Started with Fullstory React Native Capture](https://help.fullstory.com/hc/en-us/articles/360052419133-Getting-Started-with-Fullstory-React-Native-Capture)
- **After setup:** Use `fullstory-element-properties/SKILL-REACT-NATIVE.md` and `fullstory-privacy-controls/SKILL-REACT-NATIVE.md` for API usage.
