# Apple App Playbook

![Apple App Playbook: teach your AI coding agent to build apps that feel like they belong on Apple platforms](assets/social-preview.png)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill-black.svg)](https://agentskills.io)
[![Release](https://img.shields.io/github/v/release/renthelautomations/apple-app-playbook)](https://github.com/renthelautomations/apple-app-playbook/releases)

Apple App Playbook is an [Agent Skill](https://agentskills.io) for Claude Code, Codex, Cursor and any other agent that supports skills. While the agent plans, builds and reviews your iOS, iPadOS, macOS, watchOS, tvOS or visionOS app, it applies Apple's design principles and Human Interface Guidelines (HIG).

Install it once. The agent uses it every time you work on an Apple app.

```bash
npx skills add renthelautomations/apple-app-playbook
```

Using Claude Code or Codex? See [Quick start](#quick-start) for other ways to install.

---

## Why

AI agents write Swift that compiles and runs. The result often still feels wrong on Apple platforms:

- Permission prompts fire at launch, before people know what the app does.
- Deletes happen with no undo and no confirmation.
- Custom icons and controls replace the system ones people already know.
- Layouts break with Dynamic Type, dark mode or rotation.
- Features get added because they're possible, not because people need them.

This skill gives the agent clear rules and a review checklist, so these problems get caught before you ship.

### Example: a weather app asks for location

**Without the skill**, the prompt appears at launch, before people have seen anything:

```swift
@main
struct WeatherApp: App {
    let locationManager = CLLocationManager()

    init() {
        locationManager.requestWhenInUseAuthorization()
    }

    var body: some Scene {
        WindowGroup { ContentView() }
    }
}
```

**With the skill**, the app explains what it gets from location access, and asks only when the person chooses to use it:

```swift
struct ForecastView: View {
    @State private var location = LocationModel() // wraps CLLocationManager

    var body: some View {
        if location.isAuthorized {
            LocalForecast()
        } else {
            ContentUnavailableView {
                Label("See Your Local Forecast", systemImage: "location")
            } description: {
                Text("Your location is used only to show the weather where you are.")
            } actions: {
                Button("Use My Location") { location.requestAccess() }
            }
        }
    }
}
```

## Quick start

Pick your tool. Each method takes under a minute.

### Claude Code

```
/plugin marketplace add renthelautomations/apple-app-playbook
/plugin install apple-app-playbook@apple-app-playbook
```

### Codex

```bash
git clone https://github.com/renthelautomations/apple-app-playbook.git /tmp/apple-app-playbook
mkdir -p ~/.agents/skills && cp -R /tmp/apple-app-playbook/skills/apple-app-playbook ~/.agents/skills/
```

Restart Codex after you install. Older Codex versions read `~/.codex/skills/` instead.

### Cursor, Windsurf, Gemini CLI and other agents ([skills CLI](https://github.com/vercel-labs/skills))

```bash
npx skills add renthelautomations/apple-app-playbook
```

### One project only

Copy the skill folder into the project. Commit it to share with your team.

```bash
# Claude Code
mkdir -p .claude/skills && cp -R /path/to/apple-app-playbook/skills/apple-app-playbook .claude/skills/
# Codex and other Agent Skills tools
mkdir -p .agents/skills && cp -R /path/to/apple-app-playbook/skills/apple-app-playbook .agents/skills/
```

### Agents without skill support

Add this line to your `AGENTS.md`, `CLAUDE.md` or system prompt, and keep the file in your repo:

```
Before designing or building UI, read and follow skills/apple-app-playbook/SKILL.md.
```

## Try it

The skill loads on its own when the agent works on an Apple-platform app. You can also ask for it by name:

```
Build a settings screen for my SwiftUI habit tracker. Follow the apple-app-playbook skill.
```

```
Use apple-app-playbook to review ContentView.swift and fix what fails the checklist.
```

```
I want to add AI meal suggestions. Run the apple-app-playbook purpose check first.
```

## What changes

| Without the skill | With the skill |
|---|---|
| Asks for location, notifications and contacts on first launch | Asks for each permission when the feature needs it, and says why |
| Deletes right away | Offers undo, and confirms only destructive actions |
| Uses a custom trash icon for "archive" | Uses SF Symbols for their standard meaning |
| Uses one layout for iPhone and Mac | Uses quick touch on iPhone, and menus, shortcuts and pointer precision on Mac |
| Hard-codes fonts and colors | Uses Dynamic Type, semantic colors, dark mode and VoiceOver labels |
| Shows AI output as fact | Adds previews, confirmations and guardrails for safety-critical output |
| Builds every requested feature | Asks what each feature is for, and proposes cutting what has no purpose |

## What's inside

The skill has three parts:

1. **Purpose check.** Run before building any feature: what it gives people, what it costs them, and what to leave out.
2. **Build rules.** Concrete, platform-specific rules for each principle.
3. **Review checklist.** 15 items to check before calling a screen or feature done.

The agent also reads focused references, only when the task needs them:

| Reference | Covers |
|---|---|
| [Design principles](skills/apple-app-playbook/references/design-principles.md) | The eight principles from WWDC26 "Principles of great design" |
| [Design foundations](skills/apple-app-playbook/references/design-foundations.md) | Information architecture, navigation, content and visual design, from WWDC25 |
| [Navigation and layout](skills/apple-app-playbook/references/navigation-and-layout.md) | Tab bars, split views, sheets, search, size classes |
| [SwiftUI patterns](skills/apple-app-playbook/references/swiftui-patterns.md) | Copyable code for undo, permissions, toolbars, adaptivity and feedback |
| [Accessibility](skills/apple-app-playbook/references/accessibility.md) | VoiceOver, Dynamic Type, contrast, motion, and how to test |
| [Liquid Glass](skills/apple-app-playbook/references/liquid-glass.md) | Adopting the iOS 26 / macOS 26 design system the right way |
| [App Review red flags](skills/apple-app-playbook/references/app-review.md) | Common App Store rejection reasons to prevent while building |

See a full sample review in [examples/review-records-screen.md](examples/review-records-screen.md).

Every rule ties back to Apple's eight design principles:

| Principle | In one line |
|---|---|
| **Purpose** | Build only what people truly value. |
| **Agency** | Put people in control. Let them explore, and make it easy to undo. |
| **Responsibility** | Protect privacy and safety, especially in AI features. |
| **Familiarity** | Use metaphors and patterns people already know, consistently. |
| **Flexibility** | Adapt to each device, context, ability and preference. |
| **Simplicity** | Exactly enough: concise, clear, with strong hierarchy. |
| **Craft** | Fast feedback, polished details, and keep improving over time. |
| **Delight** | Pick the feeling you want people to have, and reinforce it throughout. |

## How it works

Agent Skills load in stages to keep your context small:

1. The agent always sees the skill's short description, so it knows when the skill applies.
2. When you work on an Apple app, it loads `SKILL.md` with the rules and checklist.
3. It reads files in `references/` only when it needs more detail.

```
apple-app-playbook/
├── .claude-plugin/              # Claude Code plugin + marketplace manifests
├── examples/                    # Sample reviews produced with the skill
└── skills/apple-app-playbook/
    ├── SKILL.md                 # Three questions, purpose check, build rules, checklist
    └── references/              # Loaded on demand
        ├── design-principles.md
        ├── design-foundations.md
        ├── navigation-and-layout.md
        ├── swiftui-patterns.md
        ├── accessibility.md
        ├── liquid-glass.md
        └── app-review.md
```

## Contributing

More guidance is added over time: WWDC sessions, HIG topics, and platform-specific patterns. Pull requests are welcome.

To add a new source:

1. Add one file to `skills/apple-app-playbook/references/` for each session or topic.
2. Write it in your own words. Do not paste transcripts or copy Apple's text. Link the original source at the top.
3. Add the file to the reference table in `SKILL.md`, with when to read it.
4. If it adds a must-follow rule, add the rule to the build rules or the review checklist in `SKILL.md`. Keep `SKILL.md` short, and put detail in `references/`.
5. Bump `version` in `.claude-plugin/plugin.json`.

## Sources

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [WWDC26: Principles of great design](https://www.youtube.com/watch?v=Xa9L2yx_QH8)
- [WWDC25: Design foundations from idea to interface](https://www.youtube.com/watch?v=dGcqqA3Sl-o)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

## License

[MIT](LICENSE). This is a community project, not affiliated with or endorsed by Apple Inc. Apple, iOS, iPadOS, macOS, watchOS, tvOS, visionOS and SF Symbols are trademarks of Apple Inc.
