# iOS native integration (bare React Native)

Exact iOS edits for a bare React Native project. Pick the AppDelegate section
matching the file that exists in the project: **`AppDelegate.swift`** (current RN
template), **`SceneDelegate.swift`** (React Native 0.88+ template), or
**`AppDelegate.mm`** (older Objective-C template). Then pick the dependency
manager detected in `detection.md`: **CocoaPods** (§3, §5) or **Swift Package
Manager** (§6, React Native 0.88+). Apply edits one file at a time and show the
user each change.

## Table of contents
- [1. AppDelegate — Swift](#1-appdelegate--swift)
- [2. AppDelegate — Objective-C](#2-appdelegate--objective-c)
- [3. Podfile (CocoaPods)](#3-podfile-cocoapods)
- [4. Info.plist (server URL + deployment key)](#4-infoplist-server-url--deployment-key)
- [5. Reinstall pods (CocoaPods)](#5-reinstall-pods-cocoapods)
- [6. Swift Package Manager (React Native 0.88+)](#6-swift-package-manager-react-native-088)

The goal in every case: in **release** builds the JS bundle URL must come from
`CodePush` so OTA updates are picked up; in **debug** builds it must stay on the
Metro dev server so local development is unaffected.

## 1. AppDelegate — Swift

Edit `ios/<YourApp>/AppDelegate.swift` — or, on the **React Native 0.88+
template**, `ios/<YourApp>/SceneDelegate.swift`: there `AppDelegate.swift` is an
empty `UIApplicationDelegate`, and `SceneDelegate` (a
`RCTDefaultReactNativeFactoryDelegate`) starts React Native and owns
`bundleURL()`. The edit is the same either way.

```swift
import CodePush
```

In the function that returns the bundle URL, return `CodePush.bundleURL()` on the
release path:

```swift
override func bundleURL() -> URL? {
#if DEBUG
    RCTBundleURLProvider.sharedSettings().jsBundleURL(forBundleRoot: "index")
#else
    CodePush.bundleURL()
#endif
}
```

The method that returns the production bundle URL is the one to edit — its `#else`
branch should return `CodePush.bundleURL()`. **Where it lives varies by template:**
on some it's `bundleURL()` directly on `AppDelegate` (e.g. `class AppDelegate:
RCTAppDelegate`); on the newer `RCTReactNativeFactory` templates it's `bundleURL()`
on a nested `class ReactNativeDelegate: RCTDefaultReactNativeFactoryDelegate`, with
`sourceURL(for:)` just calling `self.bundleURL()`; on the React Native 0.88+
template it's `bundleURL()` on `SceneDelegate` in `SceneDelegate.swift`, whose
release branch is `Bundle.main.url(forResource: "main", withExtension:
"jsbundle")`. Edit whichever one returns the release bundle URL — don't add a
second `bundleURL()` on the wrong class.

## 2. AppDelegate — Objective-C

Edit `ios/<YourApp>/AppDelegate.mm` (or `.m`).

```objc
#import <CodePush/CodePush.h>
```

```objc
- (NSURL *)bundleURL
{
#if DEBUG
  return [[RCTBundleURLProvider sharedSettings] jsBundleURLForBundleRoot:@"index"];
#else
  return [CodePush bundleURL];
#endif
}
```

On older templates the release URL is returned from `sourceURLForBridge:` or
`getBundleURL`; put `[CodePush bundleURL]` on that release path.

## 3. Podfile (CocoaPods)

Skip this section for Swift Package Manager projects (§6).

Revopush requires a minimum iOS deployment target of **15.5**. In `ios/Podfile`:

```ruby
platform :ios, '15.5'
```

If the project already targets a higher version, leave it. Do not lower it. This
step is easy to forget and a too-low target makes the iOS release build fail —
always confirm the line is at least 15.5.

## 4. Info.plist (server URL + deployment key)

Add the server URL and the **iOS** deployment key to `ios/<YourApp>/Info.plist`:

```xml
<key>CodePushServerURL</key>
<string>https://api.revopush.org</string>
<key>CodePushDeploymentKey</key>
<string>YOUR_IOS_DEPLOYMENT_KEY</string>
```

> Casing matters: iOS uses `CodePushServerURL` (uppercase `URL`). Android uses
> `CodePushServerUrl` (lowercase `rl`) — see `android.md`. Match each exactly.
> Use the iOS key the user gives you, or keep the `YOUR_IOS_DEPLOYMENT_KEY`
> placeholder until they have one (see "Where the key values come from" in
> `cli-and-releases.md`). Never invent one or read one off the machine.

## 5. Reinstall pods (CocoaPods)

Skip this section for Swift Package Manager projects (§6). After the edits:

```bash
cd ios && pod install && cd ..
```

Then verify with a release build:

```bash
npx react-native run-ios --mode Release --no-packager
```

## 6. Swift Package Manager (React Native 0.88+)

React Native 0.88 deprecates CocoaPods and builds iOS apps with Swift Package
Manager (`npx react-native spm`). The SDK ships its own `Package.swift` from
**2.6.4**, so React Native's autolinking picks it up with no manual package
setup. Use this section instead of §3 and §5 when detection found an SPM
project, or when the user chose SPM for an app that isn't on CocoaPods yet.

**SDK version.** SPM needs `@revopush/react-native-code-push` **2.6.4 or
later**. If the SDK is already installed, check its version and that
`node_modules/@revopush/react-native-code-push/ios/Package.swift` exists;
otherwise check `npm view @revopush/react-native-code-push version`. If neither
gives you 2.6.4+, SPM isn't available yet — stay on CocoaPods (§3, §5) and tell
the user. If the user installed a prerelease tarball that npm doesn't have,
point out that a bare `"2.6.4"` in `package.json` won't install on CI or a fresh
clone until it's published (use a `file:` path or their registry meanwhile). Without the SDK's `Package.swift` the app build fails
with `Package.swift is missing for library …`.

**a. Deployment target 15.5.** With no Podfile, the minimum iOS version is the
app target's **iOS Deployment Target** (Xcode → target → General → Minimum
Deployments; `IPHONEOS_DEPLOYMENT_TARGET` in
`ios/<YourApp>.xcodeproj/project.pbxproj`). The React Native 0.88 template
starts at **15.1**: raise every app-target occurrence to **15.5** (leave higher
values alone). Otherwise Xcode fails with `The package product 'CodePush'
requires minimum platform version 15.5`.

**b. Integrate SPM** (only if the project isn't on SPM yet). From the app root:

```bash
npx react-native spm add --deintegrate
```

`--deintegrate` is needed even for a brand-new app: the 0.88 template's Xcode
project comes wired for CocoaPods before `pod install` ever ran, and plain
`spm add` refuses it (`<YourApp>.xcodeproj is CocoaPods-integrated`). It runs
`pod deintegrate`, removes React Native from the Podfile and rewrites the Xcode
project — confirm with the user before running it on an existing app, and don't
run it when they want to stay on CocoaPods.

**c. Pick up the SDK.** If the project already used SPM, run
`npx react-native spm update` after installing or upgrading the SDK (building
also works: the generated **Sync SPM Autolinking** build phase updates the
package). The autolinker should log `Self-managed: CodePush → … (using its own
Package.swift)`. Swift Package Manager downloads
[ZipArchive](https://github.com/ZipArchive/ZipArchive) from GitHub on the first
package resolution.

**d. Node for Xcode.** React Native 0.88 needs Node **22.13+** in the
**Bundle React Native code and images** build phase. If Xcode finds an older
`node` (version managers like `n`/`nvm`), the Release build fails in that
phase; point `NODE_BINARY` in `ios/.xcode.env.local` at a newer Node.

Notes:
- **Source map:** under CocoaPods the SDK sets `SOURCEMAP_FILE` on the app
  target; SPM can't. Only if the user's pipeline needs the Xcode-built source
  map (e.g. Sentry), add `SOURCEMAP_FILE = $(DERIVED_FILE_DIR)/main.jsbundle.map`
  to the app target's build settings. OTA releases with the Revopush CLI don't
  need it.
- React Native's experimental remote package mode (`RN_SPM_REMOTE_URL`) isn't
  supported yet.
- The rest is the same as CocoaPods: the `bundleURL()` edit (§1/§2),
  `import CodePush` / `#import <CodePush/CodePush.h>`, and `Info.plist` (§4).

Then verify with a release build:

```bash
npx react-native run-ios --mode Release --no-packager
```
