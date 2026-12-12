# Principles of great design (WWDC26)

Summary notes from Apple's WWDC26 session "Principles of great design" (https://www.youtube.com/watch?v=Xa9L2yx_QH8). Paraphrased, not a transcript. See the Human Interface Guidelines design principles page for Apple's own wording.

**Core idea:** design means making something with intention. Focus on what matters most to people. Each feature costs people time, attention, and trust, so deciding what to leave out is part of the job. There is no formula for combining the principles; use judgment when they conflict.

## 1. Purpose
Before sketching or coding, ask whether the thing you are making has a purpose. Experiences should serve people, respect and adapt to their lives, be clear, and ideally be a joy to use.

## 2. Agency — put people in control
- **Choices:** do not force people down a set path. Let them jump in and explore at their own pace. People engage more when they control the experience.
- **Forgiveness:** people mis-send, mis-edit, and mis-delete all the time. Make actions easy to undo. Before something destructive, check it is intended. Use interruptions sparingly, only before a big mistake.
- Forgiveness feeds agency: knowing they can recover makes people feel capable and free to explore.

## 3. Responsibility — act in people's best interest
- **Privacy is a human right.** Do not demand data up front with no context (like asking a stranger for their phone number without saying why). Ask at the right moment, ask only for what is needed, and be clear about what it is for.
- **Safety:** ask how a feature could be misused, who could be harmed, and how to prevent it.
- **AI features:** models can produce unexpected or wrong output. Example: a recipe app where a user logged an allergy must never leave to chance that the model suggests that allergen. Add previews, confirmations, and disclaimers. Remove the feature if the safety risk outweighs its value.
- Taking responsibility seriously produces a product people can trust.

## 4. Familiarity — build on what people know
- **Metaphor:** reuse real-world and software knowledge (trash holds deleted items and can be restored). A metaphor that is too literal or too abstract fails; a good one lets people predict what happens.
- Do not repurpose well-known symbols (trash icon for something other than delete) or restyle common icons so they lose instant recognition. Do not reinvent the wheel for common actions.
- **Consistency:** things that look the same must behave the same. Keep controls in the same place across screens and devices (like the Mac window close button, always top-left).
- Familiarity does not mean reusing one solution everywhere.

## 5. Flexibility — fit people's real lives
- **Context:** the same task changes by situation (music at home on speakers, on a run with AirPods and Watch, hands-free while driving). Support those contexts.
- **Device:** iPhone wants quick touch interactions; Mac wants deep workflows and precise pointer control. Use what makes each device unique.
- **Abilities:** learn who your audience is: age, languages, pro or novice, accessibility needs. You will not cover everyone on day one, but keep making the experience more inclusive.
- **Personalization:** when one layout cannot please everyone, let people rearrange or hide controls.

## 6. Simplicity — exactly enough
- Simple is not minimal. Burying everything in one place looks minimal but is not simple. Simple means frictionless and intuitive.
- **Concise:** plain language, no jargon, no redundancy, fewer steps.
- **Clear:** use hierarchy (order, spacing, contrast) so the most important item is the most obvious. Answer: what do I look at, what can I interact with, and how?
- Every element earns its place. Turn complex data into graphics; summarize where it helps.
- Sometimes simpler means adding: a play/pause control gains a timeline with elapsed and remaining time, so people regain context.

## 7. Craft — attention to detail
- Rushed software shows: laggy taps, jittery scrolling, misaligned icons, layouts that break on rotation. It makes people doubt the results.
- Quality materials: good fonts across devices, colors that adapt to light and dark, clear icons, responsive animations with natural feedback, reliable and secure SDKs.
- Craft takes iteration and continues after launch. Revisit the design as new features and hardware arrive.

## 8. Delight — emotional connection
- Delight is not confetti added at the end. Decide the emotion you want (relaxed, confident, excited) and reinforce it throughout.
- Delight is the sum of the care you put in: the natural result of getting the other principles right.

## Further reading
- Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
