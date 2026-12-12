<h1 align="center">Apple App Playbook</h1>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img alt="Apple App Playbook: an Agent Skills plugin with six phases (Idea, Design, Build, Engage, Ship, Grow), a review checklist, Live Activities, honest paywalls and growth analytics" src="assets/hero-light.png">
</picture>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0a84ff?style=flat-square"></a>
  <a href="https://agentskills.io"><img alt="Format: Agent Skills" src="https://img.shields.io/badge/format-Agent%20Skills-bf5af2?style=flat-square"></a>
  <a href="https://github.com/renthelautomations/apple-app-playbook/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/renthelautomations/apple-app-playbook?style=flat-square&color=30d158"></a>
  <img alt="Works with Claude Code, Codex and Cursor" src="https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor-ff9f0a?style=flat-square">
</p>

**Build an Apple app with your AI agent, from first idea to App Store to version 2.**

Apple App Playbook is a set of [Agent Skills](https://agentskills.io) for Claude Code, Codex, Cursor and other agents that support skills. It guides beginner and intermediate builders through every phase of making an iOS app: validating the idea, designing and prototyping, building, onboarding and paywalls, shipping, and growing with updates.

It's built from Apple's design guidance, WWDC sessions, Apple's agentic coding series, and lessons from builders who ship real apps. It works alongside Xcode's own agent tools.

```bash
npx skills add renthelautomations/apple-app-playbook
```

Using Claude Code or Codex? See [Quick start](#quick-start).

---

## Why

AI agents can produce an app that runs in an afternoon. Making one that people keep, pay for and recommend is harder:

- Ideas are too broad, so the app does many things poorly.
- Permission prompts fire at launch, deletes have no undo, and custom controls replace the ones people know.
- Secret API keys end up inside the app, and payments skip In-App Purchase.
- Onboarding lists features instead of reaching the "aha" moment, and paywalls rely on tricks.
- The first submission gets rejected, and nobody knows what to measure after launch.

The playbook gives your agent a step-by-step process and the checks for each phase, so these problems get caught before they cost you.

## The lifecycle

| Phase | Skill | What the agent helps you do |
|---|---|---|
| Start | [`apple-app-playbook`](skills/apple-app-playbook/SKILL.md) | Find where you are, and set the working rules: plan first, Git, small validated steps |
| 1. Idea | [`app-idea`](skills/app-idea/SKILL.md) | Niche down, study competitors' flows and reviews, define the core action and one metric |
| 2. Design | [`app-design`](skills/app-design/SKILL.md) | Structure and navigation, prototype 10 directions, HIG build rules, 15-item review checklist |
| 3. Build | [`app-build`](skills/app-build/SKILL.md) | SwiftUI or Expo, data and backend, secrets, widgets and Live Activities, device testing |
| 4. Engagement | [`app-engagement`](skills/app-engagement/SKILL.md) | Onboarding to the aha moment, honest paywalls, healthy retention |
| 5. Ship | [`app-ship`](skills/app-ship/SKILL.md) | TestFlight, store listing and screenshots, App Review red flags, submission |
| 6. Grow | [`app-grow`](skills/app-grow/SKILL.md) | App Store Connect Analytics, marketing, the update loop, new iOS versions and devices |

Each skill loads only when it's needed, and each one reads its detailed references only when the task calls for them.

## Quick start

### Claude Code (plugin)

```
/plugin marketplace add renthelautomations/apple-app-playbook
/plugin install apple-app-playbook@apple-app-playbook
```

### Codex

```bash
git clone https://github.com/renthelautomations/apple-app-playbook.git /tmp/apple-app-playbook
mkdir -p ~/.agents/skills && cp -R /tmp/apple-app-playbook/skills/* ~/.agents/skills/
```

Restart Codex after you install. Older Codex versions read `~/.codex/skills/` instead.

### Cursor, Windsurf, Gemini CLI and other agents ([skills CLI](https://github.com/vercel-labs/skills))

```bash
npx skills add renthelautomations/apple-app-playbook
```

### One project only

Copy the skills into the project and commit them to share with your team:

```bash
# Claude Code
mkdir -p .claude/skills && cp -R /path/to/apple-app-playbook/skills/* .claude/skills/
# Codex and other Agent Skills tools
mkdir -p .agents/skills && cp -R /path/to/apple-app-playbook/skills/* .agents/skills/
```

### Agents without skill support

Add this line to your `AGENTS.md`, `CLAUDE.md` or system prompt, and keep the `skills/` folder in your repo:

```
Before working on this app, read skills/apple-app-playbook/SKILL.md and follow the phase skill it points to.
```

## Works with Xcode

The playbook covers process and product decisions. Apple's tools do the platform work. Use both:

- **Xcode's MCP server** gives your agent live diagnostics, builds, tests, SwiftUI preview rendering and documentation search. Turn it on in Xcode's settings, then connect it, for example:

  ```bash
  claude mcp add --transport stdio xcode -- xcrun mcpbridge
  ```

- **Apple's agent skills** ship with Xcode (for example App Resizability for iPhone Duo and adaptive layout). Export them next to this playbook:

  ```bash
  xcrun agent skills export --output-dir ~/.claude/skills
  ```

Check Apple's documentation for the exact steps for your Xcode version and agent.

## Try it

```
I have an idea for an app that helps freelancers track receipts. Start the apple-app-playbook.
```

```
Use app-design to prototype 10 different home screens for my water tracker, with realistic data.
```

```
Use app-build to add a Live Activity that shows today's water progress.
```

```
Use app-engagement to redesign my onboarding and paywall. Conversion to trial is 2%.
```

```
Use app-ship to get my app into TestFlight and prepare the App Store listing.
```

```
My app has been live for a month. Use app-grow to decide what goes in version 1.1.
```

## Example: a weather app asks for location

**Without the playbook**, the prompt appears at launch, before people have seen anything:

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

**With the playbook**, the app explains what it gets from location access, and asks only when the person chooses to use it:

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

See a full screen review in [examples/review-records-screen.md](examples/review-records-screen.md).

## What changes

| Without the playbook | With the playbook |
|---|---|
| Builds a general app that does everything | Picks one painful problem and one core action, studies competitors first |
| Builds the first design it thinks of | Prototypes 10 directions with realistic data, then picks one |
| One huge change at the end | Small, tested, committed steps that you can review |
| Asks for every permission at launch | Asks in context, after explaining the benefit |
| Puts the AI API key in the app | Calls paid APIs from a backend; secrets never ship |
| Uses Stripe for in-app subscriptions | Uses In-App Purchase, with honest trial terms and Restore Purchases |
| Onboarding is a feature tour | Onboarding reaches the aha moment fast and personalizes with purpose |
| Submits and hopes | Checks App Review red flags, tests in TestFlight, completes the listing |
| Guesses what to build next | Reads analytics and reviews, watches real users, ships one focused update |

## What's inside

```
apple-app-playbook/
├── .claude-plugin/                  # Claude Code plugin + marketplace manifests
├── docs/sources.md                  # Every source, and where it is used
├── examples/                        # Sample outputs
└── skills/
    ├── apple-app-playbook/          # Start here: lifecycle router + agentic working rules
    ├── app-idea/                    # Niche, competitors, plan template
    ├── app-design/                  # Principles, foundations, prototyping, accessibility, Liquid Glass
    ├── app-build/                   # Agentic workflow, SwiftUI patterns, data, widgets, Expo
    ├── app-engagement/              # Onboarding, paywalls, retention
    ├── app-ship/                    # Submission, store listing, App Review red flags
    └── app-grow/                    # Analytics, marketing, updates, new devices
```

## Contributing

New guidance is added regularly: WWDC sessions, Apple tech talks, and builder lessons. Pull requests are welcome.

To add a source:

1. Pick the phase it helps and add a file to that skill's `references/` folder.
2. Write it in your own words and link the original. Don't paste transcripts or copy Apple's text.
3. Mark single-creator claims (revenue, one A/B test) as reported, and correct anything that conflicts with Apple's rules.
4. Link the file from that skill's `SKILL.md`, and add a row to [docs/sources.md](docs/sources.md).
5. Bump `version` in `.claude-plugin/plugin.json`.

## Sources

Built on Apple's [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/), [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), WWDC25 and WWDC26 sessions, Apple Developer's *Agentic coding practice* series, and videos from Jason Lee, App Breakdown, Mobbin and Code with Beto. Full list: [docs/sources.md](docs/sources.md).

## License

[MIT](LICENSE). This is a community project, not affiliated with or endorsed by Apple Inc. Apple, iOS, iPadOS, macOS, watchOS, tvOS, visionOS, Xcode, TestFlight and SF Symbols are trademarks of Apple Inc.
