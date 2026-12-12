# App Review red flags

Source: [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/). Summarized; the guidelines change, so check the current version before submitting. Section numbers are given for lookup.

These are common reasons apps get rejected that an agent can prevent while building.

## Before you submit

| Check | Why it gets rejected | Section |
|---|---|---|
| No placeholder text, broken links, crashes or "coming soon" features | Incomplete apps are rejected. | 2.1 |
| Demo account and notes provided if the app needs sign-in | Reviewers must reach every feature. | 2.1 |
| Screenshots and description match the real app | Misleading metadata. | 2.3 |
| App does more than wrap a website or show a list of links | Minimum functionality. | 4.2 |
| Digital goods and subscriptions sold with In-App Purchase (outside allowed exceptions) | Payments rules. | 3.1.1 |
| Subscriptions clearly show price, period and what is included before purchase | Misleading purchase flow. | 3.1.2 |
| Restore Purchases available for non-consumable purchases and subscriptions | Users must recover purchases. | 3.1.1 |
| Third-party or social sign-in also offers an equivalent privacy-focused option (such as Sign in with Apple) | Login services rule. | 4.8 |
| Apps with account creation let people delete their account inside the app | Account deletion rule. | 5.1.1(v) |
| Features that don't need an account work without one | Forced sign-up. | 5.1.1 |
| Privacy policy linked in App Store Connect and inside the app | Required for all apps. | 5.1.1(i) |
| Permission purpose strings are specific and accurate | Vague or missing purpose strings. | 5.1.1 |
| Tracking across apps only after App Tracking Transparency consent | Tracking rule. | 5.1.2 |
| Privacy manifest (`PrivacyInfo.xcprivacy`) declares data use and required-reason APIs, including for SDKs | Missing privacy manifest. | 5.1 |
| User-generated content has filtering, reporting, blocking and contact info | Objectionable content rule. | 1.2 |
| Health, medical or financial claims are accurate, with disclaimers where needed | Safety and accuracy. | 1.4 |
| Only public APIs used | Software requirements. | 2.5.1 |
| Generative AI output is moderated and the app follows content rules | Objectionable content and safety. | 1.1, 1.2 |

## While building

- Never gate the core experience behind sign-up, rating requests or notification permission.
- Ask for a rating with `requestReview` at a natural moment, never right after launch or in a loop.
- Do not mention other platforms or show non-Apple device images in the UI or screenshots.
- Keep the App Privacy "nutrition label" answers in App Store Connect in sync with what the code actually collects.
