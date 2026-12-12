# Onboarding and paywalls: what the data shows

Summarized from Mobbin, "I Studied 1,460 Onboarding Flows. Here's What I Found." (https://www.youtube.com/watch?v=Qsq-Sj_rojU) and "We Studied 2,995 Paywalls. Here's What Actually Converts." (https://www.youtube.com/watch?v=9ypqs_2fAl8). Percentages are as reported in the videos; results vary by app, so test your own.

## Onboarding findings

- The average app in the study had about 25 onboarding screens; finance, health and education were longest. Some of the most successful apps have long onboarding. Length isn't the problem; wasted screens are.
- The pattern that works: sign up → set up → **aha moment**, the first time people feel the value.
- Strong welcome screens **sell the outcome**: the product in action, an animation, or a chance to try the core experience before signing up.
- **Human touches** help: a founder's note, acknowledging a birthday, a thank-you at the first milestone.
- **Personalization:** letting people choose more than one goal raised trial conversion by about 10% in one reported case. More conversational quiz copy raised subscriptions in another.
- **Show what answers unlocked:** a personal plan, a date when they'll reach their goal, a home screen already filled with what they chose.
- **Long flows that feel short** do so through constant feedback, small wins (Duolingo-style "first lesson before sign-up"), and delightful loading states.
- **Guide without popups:** inline tips, live password requirement checks, progress indicators, and checklists (one team reported ~10% better week-1 retention after replacing popups with a checklist).
- **Permission priming:** a custom screen explaining the benefit before the system notification prompt improves opt-in.
- Splitting a long sign-up form into several screens increased conversion in one case. Test it.
- Culture matters: denser screens may feel efficient to some audiences and cluttered to others.
- Some products need no onboarding at all; the first action is the value.

## Paywall findings

- **The decision often happens before the paywall.** Every touchpoint (onboarding, the moment someone hits a premium feature, settings, win-back) matters.
- **Multi-page paywalls** that unfold the value step by step often beat single screens. Selling the outcome before the price (for example, "get 8 years of your life back") raised trial sign-ups sharply in one case.
- **Timing matters** as much as design.
- **Reduce perceived risk:** a trial timeline showing when the reminder and charge happen produced more trial sign-ups and fewer complaints for one app, and more notification opt-ins.
- **Clearer presentation of the same offer** (emphasized trial, discount badge, simpler copy) tripled direct conversion in one case.
- **"No commitment, cancel anytime"** under the button tends to help.
- **Action-oriented buttons** ("Start my free week") can beat "Continue"; test it.
- **Two plans** on the main paywall, yearly as the default for higher lifetime value; others behind "View all plans".
- **Friction can help quality:** requiring payment details for a trial cut sign-ups but raised paid conversion several times in one case. Decide what you're optimizing.
- **Pricing presentation:** social proof (ratings, reviews), value framing (what it gives them), and price anchoring (per week, compared to everyday purchases).
- **Trial length:** one large app found a 14-day trial on the yearly plan won over 7 and 30 days.
- **Polish matters more now** that anyone can ship an app: custom animation, haptics and character can be the reason someone picks you.
- **Design tests move the needle most:** try radically different paywalls, not small tweaks.
- **Long-term metrics** (retention and lifetime value) matter more than first conversion.

## Patterns to avoid

Fake urgency, spin-the-wheel discounts, repeated "last chance" offers, and confusing free-trial toggles. The video reports Apple began rejecting paywalls built on free-trial toggles in early 2026. These tactics also train users to close paywalls and wait for discounts. Make cancelling as easy as subscribing.

## Implementation notes

- Use StoreKit 2 (`SubscriptionStoreView` gives an App Store-compliant paywall quickly) or RevenueCat for cross-platform subscriptions and paywall experiments.
- Configure products, prices, trials and offers in App Store Connect; test with StoreKit configuration files and Sandbox accounts.
- Show the full price, billing period and trial terms near the purchase button. Include Restore Purchases, Terms of Use and Privacy Policy links.
