# Widgets, Live Activities and the Dynamic Island

Sources: [HIG: Live Activities](https://developer.apple.com/design/human-interface-guidelines/live-activities), [HIG: Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets), ActivityKit and WidgetKit documentation, and Jason Lee's "Claude Opus 5.5 is INSANE for Mobile App Animations (Apple's Dynamic Island)" (https://www.youtube.com/watch?v=ncQUil5c2Gw). Summarized; check Apple's docs for current limits.

## When to use which

| Feature | Use for | Example |
|---|---|---|
| **Live Activity** (Lock Screen + Dynamic Island) | Something happening now that people want to track for minutes to hours | Ride arriving, delivery, workout timer, next drink reminder |
| **Widget** (Home Screen, Lock Screen, StandBy) | Glanceable information and quick actions any time | Today's water total with an "add drink" button |
| **Notification** | A single, timely event | "Your order is ready" |

Don't use a Live Activity for advertising or for content that isn't changing.

## Live Activity presentations

Design every one of these:

- **Compact** (leading + trailing around the TrueDepth camera): the single most important value.
- **Minimal** (when several activities are running): an icon or tiny value.
- **Expanded** (long press): more detail and up to a couple of buttons.
- **Lock Screen** banner: the full summary.

Follow the HIG for padding, corner radius and type sizes. Keep animations short and meaningful; the system limits how often and how long they can update.

## Building it (native)

1. Add a Widget Extension target (it hosts both widgets and Live Activities).
2. Define `ActivityAttributes` with static data and a `ContentState` with changing data.
3. Build the presentations with `ActivityConfiguration` and `DynamicIsland` regions.
4. Add `NSSupportsLiveActivities` = YES to the app's Info.plist.
5. Start, update and end the activity with ActivityKit from the app; use push notifications to update it when the app isn't running.
6. Let people turn it off in your app's settings, and end it when the task is over.
7. Use App Intents for interactive buttons in widgets and Live Activities (for example "Log drink").

## Building it (Expo)

Live Activities and widgets are native Swift targets. Use a development build (not Expo Go), add the Swift extension through a config plugin or a prebuilt module, and test on a real device. See `expo-path.md`.

## Workflow that works with agents

1. Collect references and give the agent the HIG pages for Live Activities or widgets; ask it to follow them.
2. Prototype 2–3 variations of compact, minimal and expanded views with a control to simulate updates.
3. Pick one, then build the real extension and test on device: leave the app, check the Dynamic Island, long-press for expanded, check the Lock Screen.
4. Add a settings toggle so people control it.
