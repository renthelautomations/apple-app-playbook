# Store listing and App Store Optimization (ASO)

Sources: [App Store Connect Help](https://developer.apple.com/help/app-store-connect/), [Product page guidance](https://developer.apple.com/app-store/product-page/), Code with Beto, "How to Publish Your App to the App Store (Step by Step, 2026)" (https://www.youtube.com/watch?v=VN4IfPpj-JU). Summarized; check Apple's current character limits and screenshot sizes.

## Name and subtitle

- **Name:** short, memorable and unique in your category. Search the App Store before committing; avoid names already used by similar apps. Optionally add a short keyword ("Kojon: Habit Tracker").
- **Subtitle:** the promise in a few words ("Drink more water, effortlessly").
- Both are searchable; don't repeat words between name, subtitle and keywords.

## Keywords

- Comma-separated, no spaces after commas, no repeats of words already in name or subtitle, singular forms.
- Think like the searcher: the problem ("receipt", "expense", "tax"), not your brand.
- Revisit after launch using App Store Connect's search terms data.

## Screenshots

The most time-consuming part, and the most important for conversion.

- First 2–3 screenshots carry most of the weight: each shows one benefit with a short headline ("Snap a receipt. Done.").
- Use real app screens in a device frame, consistent style, readable text at thumbnail size.
- Show the core action and the aha result, not settings.
- Provide the sizes Apple requires for the devices you support (iPad only if you support iPad).
- Templates (Figma, or tools that frame screenshots) save a lot of time.
- Optional app preview video: 15–30 seconds of the core action, no long intro.

## Description and promotional text

- Promotional text (above the description) can change without a new version: use it for news and offers.
- Description: open with the benefit, then 3–5 short feature bullets phrased as outcomes, then privacy stance and subscription terms.

## Other fields

- **Category:** primary and secondary; choose where your audience browses.
- **Age rating:** answer honestly; user-generated content and AI chat can change the rating.
- **Privacy labels:** declare every data type the app and its SDKs collect, and whether it's linked to the user or used for tracking.
- **Pricing:** free, paid upfront (simplest, no In-App Purchase setup), or free with In-App Purchase / subscriptions. Apple suggests local prices per country from your base price.
- **Custom product pages and in-app events:** later, to match ads or seasonal moments (see `app-grow`).

## Ratings

Ask for a review with `requestReview` after a success moment (goal reached, task done), never on first launch or after an error. Reply to reviews, especially negative ones.
