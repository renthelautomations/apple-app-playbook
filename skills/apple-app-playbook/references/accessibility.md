# Accessibility

Source: [HIG: Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility). Summarized; check the HIG for full detail.

Accessibility is part of the Flexibility principle: people use your app with a wide range of abilities, and many rely on system features. Build it in from the start; retrofitting is harder.

## Must-do for every screen

| Area | Rule | SwiftUI |
|---|---|---|
| VoiceOver | Every control has a short, meaningful label. Icons-only buttons always need one. | `Button("Delete", systemImage: "trash")`, `.accessibilityLabel(_:)` |
| VoiceOver | Hide decorative images. | `Image(decorative:)`, `.accessibilityHidden(true)` |
| VoiceOver | Group related elements so they read as one item. | `.accessibilityElement(children: .combine)` |
| VoiceOver | Describe state and hints only when not obvious. | `.accessibilityValue(_:)`, `.accessibilityHint(_:)` |
| Dynamic Type | Use text styles; layouts reflow at large sizes; text is never cut off. | `.font(.body)`, `dynamicTypeSize.isAccessibilitySize` |
| Contrast | At least 4.5:1 for body text, 3:1 for large text and key UI. Test with Increase Contrast. | Semantic colors; `colorSchemeContrast` |
| Color | Never use color as the only signal (add an icon, text or shape). | `accessibilityDifferentiateWithoutColor` |
| Touch targets | At least 44×44 pt on iOS/iPadOS (28×28 pt on macOS for pointer). | `.contentShape(Rectangle())`, padding |
| Motion | Respect Reduce Motion: replace large movement with fades or nothing. | `accessibilityReduceMotion` |
| Transparency | Respect Reduce Transparency: give blurred or glass surfaces a solid fallback. | `accessibilityReduceTransparency` |
| Input | Everything works with Full Keyboard Access, Switch Control and Voice Control. | Standard controls; `.focusable()`; visible labels match spoken names |
| Media | Captions for video, transcripts for audio. | `AVPlayerViewController` handles captions |

## Custom controls

- Give them a role: `.accessibilityAddTraits(.isButton)`.
- Adjustable values (sliders, steppers): `.accessibilityAdjustableAction`.
- Extra actions in a row (archive, flag): `.accessibilityAction(named:)` instead of hidden swipe-only gestures.
- Custom gestures must have a visible or accessible alternative.

## Test before shipping

1. Turn on VoiceOver and complete the core task without looking at the screen.
2. Set the largest accessibility text size; check every screen for cut-off text and overlaps.
3. Run Accessibility Inspector's audit in Xcode.
4. Try Increase Contrast, Reduce Motion, Reduce Transparency, dark mode, and Bold Text.
5. In UI tests, run `try app.performAccessibilityAudit()` (Xcode 15+).
