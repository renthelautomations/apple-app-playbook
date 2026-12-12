# Liquid Glass (iOS 26, iPadOS 26, macOS Tahoe 26 and later)

Sources: [HIG: Materials](https://developer.apple.com/design/human-interface-guidelines/materials), [Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass), WWDC25 "Meet Liquid Glass" and "Build a SwiftUI app with the new design". Summarized.

Liquid Glass is the system material for the controls and navigation layer that floats above content. It refracts and reflects what is behind it, and adapts to light, dark and the content underneath.

## Rules

- **Start with the system.** Build with the latest SDK first. Standard tab bars, toolbars, sidebars, sheets and controls adopt Liquid Glass automatically. Check the result before writing custom code.
- **Remove custom bar backgrounds.** Custom colors or blurs on navigation bars, toolbars and tab bars fight the system material. Remove `toolbarBackground` overrides unless there is a strong reason.
- **Glass is for controls, not content.** Do not put glass on list rows, cards or the main content layer. Content sits underneath; glass floats on top.
- **Do not stack glass on glass.** Group nearby glass elements in one `GlassEffectContainer` so they blend and morph instead of overlapping.
- **Use tint sparingly.** Tint only the primary action, to show what matters most. Tinting everything removes the hierarchy.
- **Let content reach the edges.** Content can scroll under bars. Use `.backgroundExtensionEffect()` for hero images that should extend under the sidebar or toolbar.
- **Respect accessibility.** The system handles Reduce Transparency, Increase Contrast and Reduce Motion for standard glass. Test custom glass with each.
- **Keep fallbacks.** Gate new APIs with `if #available(iOS 26, *)` when the app supports earlier versions.

## SwiftUI

```swift
// Custom floating control
Button("Locate", systemImage: "location") { locate() }
    .padding()
    .glassEffect()                                   // .regular by default

// Interactive, tinted primary action
.glassEffect(.regular.tint(.accentColor).interactive())

// System glass button styles
Button("Save") { save() }.buttonStyle(.glassProminent)
Button("Cancel") { cancel() }.buttonStyle(.glass)

// Several glass elements that blend and morph together
@Namespace private var glass
GlassEffectContainer(spacing: 20) {
    HStack(spacing: 20) {
        ForEach(tools) { tool in
            ToolButton(tool)
                .glassEffect()
                .glassEffectID(tool.id, in: glass)
        }
    }
}

// Tab bar that shrinks while scrolling, with a persistent accessory
TabView { /* tabs */ }
    .tabBarMinimizeBehavior(.onScrollDown)
    .tabViewBottomAccessory { NowPlayingBar() }
```

## Review

- [ ] Standard components used before custom glass.
- [ ] No custom backgrounds left on system bars.
- [ ] Glass only on the controls layer; no glass on content.
- [ ] Nearby glass grouped in a `GlassEffectContainer`.
- [ ] Only the primary action is tinted.
- [ ] Checked with Reduce Transparency, Increase Contrast, light and dark, and over busy content.
