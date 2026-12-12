---
name: app-design
description: Phase 2 of building an Apple app, and the design reference for every later phase. Structure, navigation, prototyping with agents, HIG-based build rules and a review checklist for iOS, iPadOS, macOS, watchOS, tvOS and visionOS interfaces in SwiftUI, UIKit or Expo. Use when designing, prototyping, building or reviewing any screen, including information architecture, tab bars, toolbars, permissions, destructive actions, AI features, accessibility, Liquid Glass and UI polish.
---

# App design

Design rules for apps that feel at home on Apple platforms. Apply them while you prototype, build and review. It is guidance, not a formula: principles can pull against each other, and you choose the best trade-off for the person using the app.

## How to use this skill

1. **Before building a feature:** run the *Purpose check* below. For a new app or a new screen, prototype first (see *Prototype with intention*). If the feature has no clear purpose, say so and propose cutting or shrinking it.
2. **While building:** follow the build rules. Prefer system components, SF Symbols, Dynamic Type, semantic colors, and standard navigation over custom ones.
3. **Before calling a screen or feature done:** run the *Review checklist* and fix what fails.
4. For detail and code, read only the reference that fits the task:

| Read | When |
|---|---|
| `references/design-principles.md` | Deciding what to build, weighing trade-offs (WWDC26 "Principles of great design") |
| `references/prototyping.md` | Exploring directions, building clickable prototypes, references and mood boards, animation |
| `references/practical-design.md` | Everyday design judgment: one unique thing, one highlight per screen, testing with people |
| `references/design-foundations.md` | Structuring a new app or screen: information architecture, navigation, content, visual design (WWDC25 "Design foundations from idea to interface") |
| `references/navigation-and-layout.md` | Choosing tab bar, split view, stack, sheets, search; size classes |
| `references/accessibility.md` | Any UI work; VoiceOver, Dynamic Type, contrast, motion, testing |
| `references/liquid-glass.md` | Targeting iOS 26 / macOS 26 or later; bars, toolbars, custom floating controls |

For SwiftUI code patterns see the `app-build` skill; for App Review rules see `app-ship`.

## Purpose check (every new feature)

- What does this let a person do that matters to them?
- What does it cost them in time, attention, and trust?
- What can be left out? Choosing what to build is mostly choosing what not to build.

## Prototype with intention

Don't delegate the critical thinking. Use the agent as a fast collaborator:

1. **Gather references.** Competitor flows (screen libraries such as Mobbin, or a screen recording), and a few visual references (Dribbble, Pinterest, the HIG). Save them in the project folder.
2. **Go wide.** Ask for 10 clearly different directions for the key screen, not 1. The first few are obvious; the interesting ideas often appear in the last ones. Combine the best parts.
3. **Make it lived in.** Fill the prototype with realistic data: long names, empty states, many items, real images, several kinds of users. Fix what breaks.
4. **Tune the details.** For custom animation or interaction, ask for a temporary tuning panel with sliders (duration, spring, delay) so the person can adjust by feel.
5. **Pick and record.** Choose one direction, save screenshots and the decision in `docs/design.md`, then move to `app-build`.

Prototypes can be SwiftUI previews (best for native apps) or a quick HTML mockup in a phone frame. Explain to the person that an HTML mockup must be rebuilt in SwiftUI or React Native; it is not the app.

## Three questions (every screen)

From the top down, each screen must answer: **Where am I? What can I do? Where can I go from here?** A real title comes first (not a menu or logo), actions are visible, and next steps are obvious.

## Build rules

**Structure and navigation**
- Before building, list every feature, imagine real use, then cut, rename and group. Tabs come from that grouping.
- Tab bar: only essential sections, explicit labels, SF Symbols. Tabs navigate; they never trigger actions (put "Add" in the toolbar of the screen it belongs to).
- Every screen has a toolbar with its title, its few essential actions, and back navigation when pushed.
- Show a little, reveal more (progressive disclosure). Use lists for structured info, collections for visual items. Group large sets by time, progress or patterns.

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
- System text styles, semantic colors (`label`, `systemBackground`…) that adapt to light, dark and contrast, crisp icons, fluid animations. Brand color goes in imagery and accents only.
- Text over images gets a gradient or blur for legibility. The squint test: the most important element draws the eye first.
- Rely on well-maintained, secure SDKs.
- Keep evolving: adopt new OS features and hardware when they serve the app.

**Delight**
- Pick the feeling you want people to have (calm, confident, excited) and reinforce it everywhere.
- Delight comes from getting the other principles right, not from confetti added at the end.

## Review checklist

- [ ] Every feature on screen has a clear purpose; nothing is there "just because".
- [ ] Each screen answers where am I, what can I do, where can I go.
- [ ] Tabs only navigate; each screen has a real title and only essential toolbar actions.
- [ ] Large content sets are grouped and progressively disclosed.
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
- WWDC25, "Design foundations from idea to interface": https://www.youtube.com/watch?v=dGcqqA3Sl-o
- Apple Developer, "Prototype with intention | Agentic coding practice (Episode 2)": https://www.youtube.com/watch?v=4aj51KwATDw
- App Breakdown, "6 Years of Brutally Honest App Design Advice": https://www.youtube.com/watch?v=x68ZPO8lJ4E
