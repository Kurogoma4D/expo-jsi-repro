# expo-modules-jsi xcframework build failure on Xcode 26.5 (SDK 56)

Minimal reproduction of `[CP-User] Build ExpoModulesJSI xcframework` failing during
`expo run:ios` on Xcode 26.5, from a zero-modification scaffold.

This repo is literally:

```bash
npx create-expo-app@latest expo-jsi-repro --template blank
```

plus this README. All relevant code lives in `node_modules/expo-modules-jsi/`.

## Steps to reproduce

```bash
npm install
npx expo prebuild --clean -p ios
npx expo run:ios            # simulator; also fails with --device
```

Build stops at:

```
› Executing expo-modules-jsi Pods/ExpoModulesJSI » [CP-User] Build ExpoModulesJSI xcframework
❌  Script '[CP-User] Build ExpoModulesJSI xcframework' failed
...
CommandError: Failed to build iOS project. "xcodebuild" exited with error code 65.
```

## Root cause (from raw `xcodebuild` output)

The build phase runs a nested `xcodebuild ... -scheme ExpoModulesJSI`. That nested
invocation resolves no platforms and produces no framework:

```
[ExpoModulesJSI] Building framework slice for iphonesimulator...
xcodebuild[...]: [MT] IDERunDestination: Supported platforms for the buildables in the current scheme is empty.
[ExpoModulesJSI] error: xcodebuild did not produce .../Release-iphonesimulator/PackageFrameworks/ExpoModulesJSI.framework
Command PhaseScriptExecution failed with a nonzero exit code
```

`node_modules/expo-modules-jsi/apple/Package.swift` declares `platforms: [.iOS("16.4")]`,
yet `xcodebuild -list` on that SPM package emits the same
`Supported platforms for the buildables in the current scheme is empty` while resolving.

## Environment

- Xcode 26.5 (Build 17F42), Swift 6.2.3
- Expo SDK 56.0.5, expo-modules-jsi 56.0.7, React Native 0.85.3
- macOS 26.5, Node 24.14.1, CocoaPods 1.16.2
- `npx expo-doctor@latest`: 21/21 checks passed

## Related

- expo/expo#46242 — expo-modules-jsi build fails on Xcode 26.0.1 (Swift `weak let`/`Sendable`).
  Distinct symptom: on Xcode 26.5 the Swift compile errors are not reached; the nested
  xcframework build short-circuits earlier on empty supported platforms.
- expo/expo#46121 — other Xcode 26.5-specific regression (works on 26.4.1).
