# Design foundations: from idea to interface (WWDC25)

Summary notes from Apple's WWDC25 session "Design foundations from idea to interface" (https://www.youtube.com/watch?v=dGcqqA3Sl-o). Paraphrased, not a transcript.

The session redesigns a sample vinyl-collection app in four passes: **structure → navigation → content → visual design**. Each pass builds on the one before. The first design is rarely right; iteration is the process.

## The three questions every screen must answer

1. **Where am I?** Context appears first, at the top. Not a menu, not branding.
2. **What can I do?** Actions are visible and clear without guessing.
3. **Where can I go from here?** Next steps are obvious, so people move without hesitation.

If a screen looks polished but people have to piece these answers together, the structure is weak. People feel it as hesitation, confusion, or giving up.

## 1. Structure: information architecture

Information architecture (IA) is organizing and prioritizing information so people find what they need, when they need it.

1. **List everything** the app does: features, workflows, nice-to-haves. Do not cut anything yet.
2. **Imagine real use:** when and where people use it, how it fits their routine, what helps, and what gets in the way. Add the answers to the list.
3. **Clean up:** remove non-essential features, rename unclear ones, group what belongs together.

If you are not clear on what is essential, the app cannot communicate it. Simplifying sharpens the app's purpose.

## 2. Navigation

**Tab bar (iOS)**
- Holds the main sections from the IA. Always visible.
- Every tab is one more decision and makes the app look more complex. Ask what truly deserves a tab; merge screens that are just subsets of another (for example, a "Crates" screen that only groups records belongs inside "Records").
- **Tabs are for navigation, not actions.** Move an "Add" tab into the screen where people add things (usually its toolbar).
- Use direct, explicit labels and SF Symbols so people know what a tab holds without tapping it.

**Toolbar**
- Title = the screen's name, not a menu or a logo. It orients people and stays as they scroll.
- Holds the screen-specific actions people most likely want. Space is limited: include only essentials, as SF Symbols.
- Every pushed screen keeps a toolbar with a back button, so people know how they got there.

When unsure how to use a component, check the Human Interface Guidelines.

## 3. Content

**Separate content types.** Mixing different kinds of content (groups and items) on one surface is confusing. Give each its own titled section.

**Progressive disclosure.** Show just enough to get started, reveal more on interaction. For example, show a few items with a disclosure control next to the section title that opens the full set. The detail screen keeps the same arrangement so it feels like an expansion of the previous one.

**Pick the right container**
- **List:** structured information, quick scanning, long text, many items in little space. Start from system list components, not custom grids.
- **Collection (grid / carousel):** many visual items (photos, videos, products). Consistent spacing, little text per item.
- A grid that holds two items or truncates long text is the wrong choice.

**Organize large sets before displaying them.** Showing everything up front causes choice overload. Group content by:
- **Time:** recents, continue watching, seasonal or current events.
- **Progress:** pick up where you left off (drafts, ongoing courses, incomplete sets).
- **Patterns:** relationships people didn't know to look for (related items, same style or genre).

These work for any app, even with non-visual or rarely changing content, and make the app feel one step ahead.

**Remove decoration without purpose.** It hides the features that matter.

## 4. Visual design

Visual design (hierarchy, typography, imagery, color) sets personality and tone while supporting function.

**Hierarchy**
- **Squint test:** blur your eyes. What draws attention first should be what matters most. Heavy, colorful elements can steal focus from the sense of place.
- Make the most important element larger or higher in contrast so it becomes the visual anchor.

**Typography**
- Use **system text styles** (Large Title, Title, Headline, Body, Caption…) for hierarchy instead of eyeballed sizes. They support Dynamic Type, longer strings and other languages.
- Test with longer text, other languages and large text sizes.

**Text over images**
- Legibility comes first. Add a subtle gradient or blur behind the text over busy or high-contrast images.

**Color and imagery**
- Give images a **cohesive style**: a small palette (for example, four colors) with simple rules for using it. A distinct display font can set titles apart from list text.
- For backgrounds, text and icons, use **semantic system colors** (`label`, `secondaryLabel`, `systemBackground`, `secondarySystemBackground`…). They are named for purpose, not appearance, and adapt to light/dark, contrast settings and environments.
- Use an accent color sparingly (buttons, controls, selection) and never at the cost of legibility or dynamic adaptation.
- Rule of thumb: lean on the system for anything dynamic; add personality in imagery and brand moments.

The elements matter most when they work together. Design is never finished, and there is no single right answer.

## Review checklist

- [ ] Each screen answers where am I, what can I do, where can I go, from the top down.
- [ ] Features were listed, imagined in real use, and pruned, renamed and grouped.
- [ ] Tab bar has only essential sections, no action tabs, explicit labels and SF Symbols.
- [ ] Every screen has a toolbar with a real title, essential actions and back navigation.
- [ ] Content types are separated; progressive disclosure is used for long sets.
- [ ] Lists for structured info, collections for visual items.
- [ ] Large sets are grouped by time, progress or patterns.
- [ ] Squint test passes: the most important element draws the eye first.
- [ ] System text styles and Dynamic Type used throughout.
- [ ] Text over images has a gradient or blur for legibility.
- [ ] Semantic colors for UI; brand palette only for imagery and accents.
