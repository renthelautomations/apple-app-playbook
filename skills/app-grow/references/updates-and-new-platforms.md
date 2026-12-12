# Updates, new OS versions and new hardware

Sources: Apple Developer, "Prepare your app for iPhone Duo" (https://www.youtube.com/watch?v=qsd-VwqmZvI), WWDC26 "Principles of great design" (Craft: keep evolving). Summarized; check Apple's documentation for current SDK versions and APIs.

## Versioning

- Semantic versions: `1.0.0` → `1.0.1` (fixes) → `1.1.0` (features) → `2.0.0` (big changes). Build numbers go up with every upload.
- One version in review at a time.
- Keep `docs/changelog.md` with what changed and why.
- Release notes: what's better for the person, in plain language.
- Use phased release for big updates and watch crashes during rollout.

## Each new iOS SDK

1. Build with the new Xcode and SDK; fix warnings and deprecations.
2. Check standard components adopted the new design automatically; remove custom styling that fights it.
3. Test on the new OS in the simulator and on a device in TestFlight before September.
4. Adopt new APIs only where they serve the core action.

## Adaptive layout (prepares you for any new device)

New screen shapes keep arriving (Dynamic Island, iPhone mirroring at large sizes on Mac, iPhone Duo). Apps that follow adaptive layout rules need little work:

- Use **size classes**, not device idiom or interface orientation, for layout decisions.
- Don't reference the main screen (`UIScreen.main`); it's ambiguous on devices with two displays and is being deprecated. Use the environment, trait collection, or the window scene.
- Use **standard navigation**: `NavigationSplitView` / `UISplitViewController`, `TabView` / `UITabBarController` (optionally sidebar placement on large displays), sheets, popovers and menus. They adapt automatically.
- Keep interactive content inside the **safe area**; let backgrounds extend past it. Don't assume safe areas or margins are symmetric.
- Use concentric corner APIs (`ConcentricRectangle` in SwiftUI, `UICornerConfiguration` in UIKit) so UI fits rounded screen corners.

## iPhone Duo checklist

iPhone Duo has an outer display that behaves like an iPhone and an inner display with regular width and height size classes.

- Install the Xcode version that includes the iPhone Duo simulator and test every pose: closed, open, rotated, folded, and Split View on the inner display.
- Outer display: compact width; supports landscape (people may stand the phone like a tent).
- Inner display: regular size classes; ignores your supported orientations; show more, such as a sidebar.
- With the newest SDK, the app extends edge to edge and standard bars may lay out vertically beside the status bar. Check custom bars.
- For custom UI near system areas, use the reserved region APIs (`ReservedRegion` in SwiftUI, `UIViewReservedRegion` in UIKit).
- `UIRequiresFullScreen` is still honored, but the app will still resize when the device opens or closes. Remove it if you can support resizing.
- Run Apple's **App Resizability** agent skill (exported from Xcode with `xcrun agent skills export`) to check adaptive layout automatically.
