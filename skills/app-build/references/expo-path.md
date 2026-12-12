# Building with Expo (React Native)

Sources: Expo documentation (https://docs.expo.dev), Jason Lee's build videos (https://www.youtube.com/watch?v=ncQUil5c2Gw, https://www.youtube.com/watch?v=UMjeSU6C4qU), Code with Beto, "How to Publish Your App to the App Store (Step by Step, 2026)" (https://www.youtube.com/watch?v=VN4IfPpj-JU). Summarized.

## Expo Go vs development build

| | Expo Go | Development build (EAS) |
|---|---|---|
| Setup | Install Expo Go, scan a QR code | Build your own app binary with EAS Build and install it |
| Good for | Quick UI previews, early prototypes | Real testing |
| Supports | Only modules bundled in Expo Go | Notifications, widgets, Live Activities, in-app purchases, custom native code, your app icon |
| Needs | Nothing | An Expo account and the paid Apple Developer Program; register the device once |

Move to a development build as soon as you need anything native.

## Typical flow

1. `npx create-expo-app` and commit.
2. Build screens; preview with Expo Go or the development build. Shake the device to reload if changes don't appear.
3. For native features, create a development build: `eas build --profile development --platform ios`. The first time, EAS signs in to your Apple account, registers your device (install the provisioning profile it gives you), and creates certificates.
4. Native extensions (widgets, Live Activities) are Swift targets added through config plugins; test them on a device.
5. For the App Store, build with a production profile and submit with `eas submit`, or run `npx expo prebuild --platform ios --clean`, open the `ios` folder in Xcode and archive (see `app-ship`).

## Settings to get right early (`app.json` / `app.config`)

- `name`, `ios.bundleIdentifier` (permanent once published, for example `com.yourbrand.appname`), `version`, `ios.buildNumber`.
- `ios.supportsTablet`: start with `false` unless you will design and screenshot for iPad. Once you ship iPad support, you need to keep it.
- `ios.infoPlist.ITSAppUsesNonExemptEncryption: false` if you only use standard encryption (HTTPS), to skip the export compliance question.
- Purpose strings for every permission under `ios.infoPlist`.

## Rules

- Same secrets rule as native: keys stay on your server, never in the JavaScript bundle.
- Use native-feeling components (native tabs, native stack, SF Symbols via a symbols library) so the app follows platform conventions.
- Follow the same `app-design` checklist; React Native apps are judged by the same standard.
