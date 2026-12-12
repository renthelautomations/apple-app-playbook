# Prototyping with agents

Sources, summarized: Apple Developer, "Prototype with intention | Agentic coding practice (Episode 2)" (https://www.youtube.com/watch?v=4aj51KwATDw), which builds on the WWDC session "Create UI prototypes with agents in Xcode"; Jason Lee's build videos (https://www.youtube.com/watch?v=Rk6t9Uq1y9M, https://www.youtube.com/watch?v=ncQUil5c2Gw, https://www.youtube.com/watch?v=UMjeSU6C4qU).

## Why prototype first

Agents make it cheap to see an idea on screen, and just as cheap to throw a bad one away. A prototype answers "is this concept any good?" before you invest in a backend, payments or polish.

## Apple's three techniques

**1. Go wide.** Ask for 10 versions of a screen and insist they are different from each other. The first three or four are the obvious answers. Versions 8–10 are a stretch, and often hold one great idea worth combining with others. Agents drift toward average, familiar output unless pushed. Rejected versions teach you what not to build.

**2. Make it lived in.** A first prototype looks like a showroom: perfect titles, a few tidy items. Ask the agent to imagine many kinds of users and fill the UI with realistic content: very long titles, empty states, new users, power users, real images. This reveals layouts that break with long strings and design opportunities (for example, using colors from real cover art).

**3. Refine the delight.** Custom transitions and interactions are the hardest part to get right. Ask the agent to add a temporary tuning panel (sliders and toggles bound to animation parameters) so you can adjust timing and springs by feel. Remove it before shipping.

**Vocabulary matters.** Learn the HIG names (tab bar, toolbar, navigation bar, sheet, list, collection, sidebar) and name your own screens consistently. Precise names make feedback to an agent unambiguous.

## A practical prototype workflow

1. **Collect references** in the project folder:
   - Competitor screen flows (a screen library or your own screen recording; recordings show animation and flow that screenshots can't).
   - 1–3 visual references (Dribbble, Pinterest) for style, color and type.
   - The relevant HIG pages (ask the agent to read Apple's guidelines for the component, for example Live Activities or widgets).
2. **Prompt with structure**: the promise, the core action, the screens, the references, and "show it in a phone mockup with controls to simulate the key interaction".
3. **Review and iterate.** Fast feedback options:
   - Screen-record yourself using the prototype while describing changes out loud, then give the recording to the agent.
   - Annotate a screenshot.
   - Point at elements in an in-app browser preview.
4. **Pick one direction** and write it down in `docs/design.md` with screenshots.

## Choosing how to make animation

| Kind of motion | Best tool | Why |
|---|---|---|
| UI motion: buttons, sliders, progress, liquid fill, transitions | Code (SwiftUI animations, `PhaseAnimator`, `KeyframeAnimator`, springs) | Interactive, tiny, sharp at any size |
| Small decorative or status animations (loading, success, delete) | Lottie JSON files (for example from LottieFiles), with `lottie-ios` or `lottie-react-native` | Designer-made, small, recolorable |
| Character or complex organic motion | Short video (HEVC with alpha, or green screen removed), generated or animated by hand | Code-drawn characters look stiff |
| Static illustration that must scale | SVG or PDF vector asset | Sharp at any size, small file |
| Motion that reacts to the device | Code with Core Motion (tilt) or gestures | Feels physical and playful |

Respect Reduce Motion for all of these.

## Moving from prototype to app

- A SwiftUI prototype can grow into the real app.
- An HTML or web mockup must be rebuilt in SwiftUI or React Native. Tell the person this up front, and keep the mockup as the visual spec.
- Export design tokens (colors, fonts, spacing) and the chosen screens into the project before building.
