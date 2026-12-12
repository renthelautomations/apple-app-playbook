---
name: app-ship
description: Phase 5 of building an Apple app. Get an app from working build to the App Store - pre-flight checks, signing, archiving, TestFlight, App Store Connect listing, screenshots, keywords, privacy labels, pricing and In-App Purchase setup, App Review, and a landing page. Use when someone is ready to publish, submit, upload to TestFlight, prepare screenshots or a store listing, or got rejected by App Review.
---

# Ship to the App Store

Goal: a reviewed, live app with a listing that explains its value.

## Before you start

- Paid Apple Developer Program membership (approval can take a day or two).
- A Mac with the current Xcode.
- A unique app name (search the App Store first), a permanent bundle identifier (`com.yourbrand.appname`), an app icon, a privacy policy URL and a support URL (a simple landing page works).

## Steps

1. **Pre-flight** (fix before uploading):
   - Run the `app-design` review checklist and `references/app-review.md` red flags.
   - Version (for example `1.0.0`) and build number set; build number goes up with every upload.
   - Decide iPhone-only or iPad too. If you support iPad, you need iPad screenshots and must keep supporting it.
   - Export compliance: if you only use standard encryption (HTTPS), set `ITSAppUsesNonExemptEncryption` to NO.
   - Privacy manifest and purpose strings complete.
2. **Sign and upload.** In Xcode: Signing & Capabilities → automatic signing, choose your team (for every target, including widgets). Select "Any iOS Device", Product → Archive, then Distribute App → App Store Connect. Expo: `eas build --platform ios --profile production` then `eas submit`, or prebuild and archive in Xcode.
3. **TestFlight.** Create an internal testing group with automatic distribution, install with the TestFlight app, and test the real build: first launch, permissions, purchases (Sandbox), dark mode, large text, poor network. Invite a few external testers if you can.
4. **Listing** in App Store Connect (see `references/store-listing.md`): name, subtitle, promotional text, description, keywords, screenshots, category, age rating, content rights, privacy labels, privacy policy, support URL, copyright, pricing and availability.
5. **In-app purchases:** create products and subscriptions, attach them to the version, and test in Sandbox before submitting.
6. **App Review information:** a demo account if sign-in is required, and notes explaining anything non-obvious (hardware needed, how to reach paid features).
7. **Release choice:** automatic after approval, manual, or phased release (spreads an update over 7 days and can be paused).
8. **Submit,** then watch for messages in App Store Connect. If rejected, read the cited guideline, fix it or reply in Resolution Center with an explanation.

## Ship with a landing page

A simple page with the promise, screenshots or animations from the app, reviews, FAQ, App Store badge, privacy policy and support contact. Write benefit-first copy ("Never lose a receipt again"), not a feature list. Build it after the app's design is final so it matches.

## Done when

- [ ] TestFlight build tested on a real device.
- [ ] Listing complete with screenshots that sell the outcome.
- [ ] Privacy labels match what the code and SDKs collect.
- [ ] Purchases tested in Sandbox; Restore works.
- [ ] Submitted for review.

| Read | When |
|---|---|
| `references/app-review.md` | Avoiding rejection; fixing a rejection |
| `references/store-listing.md` | Screenshots, name, subtitle, keywords, description, pricing |
