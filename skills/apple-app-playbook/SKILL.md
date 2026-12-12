---
name: apple-app-playbook
description: Design and build guidance for apps on Apple platforms (iOS, iPadOS, macOS, watchOS, tvOS, visionOS). Use when planning, building, reviewing, or polishing an Apple app or any SwiftUI/UIKit/AppKit interface, including features, onboarding, permissions, navigation, destructive actions, AI features, accessibility, and UI polish.
---

# Apple App Playbook

A playbook for building apps that feel at home on Apple platforms. Apply it while you plan, build, and review. It is guidance, not a formula: principles can pull against each other, and you choose the best trade-off for the person using the app.

## How to use this skill

1. **Before building a feature:** run the *Purpose check* below. If the feature has no clear purpose, say so and propose cutting or shrinking it.
2. **While building:** follow the build rules. Prefer system components, SF Symbols, Dynamic Type, semantic colors, and standard navigation over custom ones.
3. **Before calling a screen or feature done:** run the *Review checklist* and fix what fails.
4. For detail and examples, read the files in `references/`:
   - `references/design-principles.md`: the eight design principles (WWDC26, "Principles of great design").

## Purpose check (every new feature)

- What does this let a person do that matters to them?
- What does it cost them in time, attention, and trust?
- What can be left out? Choosing what to build is mostly choosing what not to build.

## Build rules

**Agency**
- Let people start using the app right away. No forced tours or locked paths.
- Make every change undoable where possible (`UndoManager`, undo toasts, Recently Deleted).
- Confirm only destructive or hard-to-reverse actions (`.confirmationDialog`, destructive role). Do not interrupt for routine actions.

**Responsibility**
- Ask for permissions (location, camera, contacts, notifications, tracking) at the moment the feature needs them, never at launch.
- Ask only for data the feature needs. Explain why in the purpose string and in the UI before the system prompt.
- For each feature, ask: how could this be misused, who could be harmed, and how do we prevent it?
- AI features: assume the model can be wrong. Add guardrails for safety-critical output (allergies, health, money, legal), plus previews, confirmations, and disclaimers. Cut the feature if the risk outweighs the value.

**Familiarity**
- Use standard metaphors and SF Symbols for their standard meaning (trash = delete, square.and.arrow.up = share). Never repurpose a well-known symbol.
- Things that look the same behave the same. Keep actions in consistent places across screens and devices.
- Use platform conventions: `NavigationStack`/`NavigationSplitView`, toolbars, tab bars, menus, swipe actions, keyboard shortcuts on Mac/iPad.

**Flexibility**
- Design per device: quick touch interactions on iPhone, deep workflows and precise pointer and menu control on Mac, glanceable on Watch.
- Support Dynamic Type, VoiceOver labels, Reduce Motion, Increase Contrast, dark mode, localization, and right-to-left layouts.
- Where one layout cannot fit everyone, let people customize (rearrange or hide controls, settings).

**Simplicity**
- Simple is not minimal. Do not hide core functions behind one menu to look clean.
- Plain language, no jargon, no redundancy. Fewer steps to finish a task.
- Strong hierarchy: the most important element on screen is the most obvious one (order, spacing, contrast).
- Add context when it helps a decision (for example, elapsed and remaining time on a player).

**Craft**
- Instant feedback on every tap. No jittery scrolling, misaligned icons, or layouts that break on rotation or size change.
- System fonts, semantic colors that adapt to light and dark, crisp icons, fluid animations.
- Rely on well-maintained, secure SDKs.
- Keep evolving: adopt new OS features and hardware when they serve the app.

**Delight**
- Pick the feeling you want people to have (calm, confident, excited) and reinforce it everywhere.
- Delight comes from getting the other principles right, not from confetti added at the end.

## Review checklist

- [ ] Every feature on screen has a clear purpose; nothing is there "just because".
- [ ] People can reach the core task without a forced flow.
- [ ] Destructive actions are confirmed or undoable; routine actions are not interrupted.
- [ ] Permissions are requested in context, with a clear reason, and only when needed.
- [ ] Misuse and harm cases considered; AI output has safeguards.
- [ ] Standard symbols and patterns used for standard actions.
- [ ] Same-looking elements behave the same; placement is consistent.
- [ ] Layout adapts to each target device, size class, and orientation.
- [ ] Dynamic Type, VoiceOver, dark mode, contrast, and localization checked.
- [ ] Copy is plain and short; the primary action is the most prominent.
- [ ] Feedback is immediate; animations are smooth; nothing misaligned.
- [ ] The intended feeling of the app comes through.

## Sources

- Apple Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
- WWDC26, "Principles of great design": https://www.youtube.com/watch?v=Xa9L2yx_QH8
