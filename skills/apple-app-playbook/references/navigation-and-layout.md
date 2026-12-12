# Navigation and layout

Sources: [HIG: Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars), [Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars), [Modality](https://developer.apple.com/design/human-interface-guidelines/modality), [Layout](https://developer.apple.com/design/human-interface-guidelines/layout). Summarized.

## Pick the right structure

| App shape | iPhone | iPad / Mac | SwiftUI |
|---|---|---|---|
| A few top-level areas of equal weight | Tab bar (usually 3–5 tabs) | Tab bar that can become a sidebar | `TabView` with `.tabViewStyle(.sidebarAdaptable)` |
| Lists of content with drill-down | Navigation stack | Two or three column split view | `NavigationSplitView` |
| One linear task | Navigation stack | Same, centered with readable width | `NavigationStack` |

- Tabs switch between areas; never use a tab to trigger an action (like "Compose").
- Keep the tab bar visible during navigation inside a tab. Preserve each tab's state when switching.
- Back always returns to where the person came from. Do not reset the stack unexpectedly.
- Titles: large title at the top level of a list, inline title deeper in.

## Modality

Use a sheet or full-screen cover only for a focused, self-contained task (compose, edit, sign in), not for ordinary navigation.

- Every modal has an obvious way out (Cancel / Done, or swipe down).
- If dismissing would lose input, confirm: `.interactiveDismissDisabled(hasChanges)` plus a confirmation dialog.
- Prefer `.sheet` with `.presentationDetents([.medium, .large])` for supplementary content.
- Alerts are for important, rare information that needs a decision. Not for success messages.

## Layout

- Respect safe areas and readable width. Do not place controls under the Home indicator or Dynamic Island.
- Support every size class and orientation the target devices allow; test iPad split view and Stage Manager window sizes.
- Use system spacing (default `padding()`, `List`, `Form`) before custom values.
- Put primary actions where thumbs reach on iPhone (toolbar, bottom of the screen) and where people look first on Mac (toolbar, menu bar).
- On Mac, every command is also in the menu bar, with a keyboard shortcut for frequent actions (`.commands { }`).

## Search

- Use `.searchable` so search appears where people expect on each platform.
- Show recent searches or suggestions before the person types; show results as they type.
