---
name: app-grow
description: Phase 6 of building an Apple app, after launch. Measure with App Store Connect Analytics, learn from real users and reviews, market the app, and plan and ship updates - including adopting new iOS versions and new hardware such as iPhone Duo. Use when an app is live and someone asks how to get users, improve conversion or retention, read analytics, respond to reviews, plan the next version, or update for a new OS or device.
---

# Grow and update

Goal: every version is better than the last because of evidence, not guesses.

## The update loop

Repeat for every version:

1. **Measure.** Check the one metric from `docs/plan.md`, plus App Store Connect Analytics: impressions → product page views → downloads (conversion), download-to-paid, retention, proceeds, crashes. Compare to peer benchmarks. See `references/measure-and-market.md`.
2. **Listen.** Read every review and support email; group complaints. Watch 3–5 real people use the app without helping them.
3. **Decide.** Pick the one or two changes most likely to move the metric. Run the `app-idea` purpose check on each new feature. Fixing crashes and confusing flows usually beats adding features.
4. **Build** with `app-build`, in small committed steps; update `docs/`.
5. **Ship** with `app-ship`: TestFlight first, release notes that say what improved for the person, phased release for big changes.
6. **Record** what changed and what happened to the metric in `docs/changelog.md`.

## Keep up with Apple

Each year (June: WWDC; September: new iPhones and iOS), check:

- New design changes (for example Liquid Glass) and whether standard components already adopt them when you rebuild with the new SDK.
- New hardware and screen shapes (for example iPhone Duo): run the app in the simulator in every pose and size, and follow `references/updates-and-new-platforms.md`.
- New APIs that serve your core action (widgets, Live Activities, App Intents and Siri, on-device intelligence).
- Updated App Review Guidelines and privacy requirements.
- Apple's own agent skills shipped with Xcode (for example App Resizability), which automate parts of these updates.

Adopt what makes the app better for its people; skip what doesn't.

## Getting users

- **Product page first:** screenshots and the first line of the description decide most downloads. Test with Product Page Optimization.
- **Short-form video:** simple, authentic formats (a text hook over a relatable moment, then the app in action) work for consumer apps. Research what works in your niche on TikTok and in public ad libraries before making your own.
- **Custom product pages** for each audience or ad, measured separately.
- **Organic channels:** communities where your audience already is, a landing page with good SEO, press for genuinely new ideas.
- **Paid ads** only after organic content shows which message works, and once download-to-paid data says how much you can afford per install.

## Done when (per version)

- [ ] Metric and reviews checked; change chosen with a reason.
- [ ] Update tested in TestFlight on current and new devices/OS.
- [ ] Release notes explain the improvement.
- [ ] Result recorded after release.
