# Practical design judgment

Summarized from App Breakdown, "6 Years of Brutally Honest App Design Advice in 18 Minutes" (https://www.youtube.com/watch?v=x68ZPO8lJ4E). Paraphrased.

## 1. Useful over pretty

People keep apps that are useful, not apps that look good on social media. Most one-star reviews are about crashes, bugs, or the app not doing what people expected; very few are about looks.

- Build and test the core of the app before polishing any screen. If people won't use the plain version, they won't use the pretty one.
- For every custom illustration, animation or transition, ask what it does for the person. Keep what helps them understand what to do next. Anything else is for you, not for them.

## 2. Keep only one thing unique

People arrive with habits from every other app they use. Use those habits.

- Pick the one thing your app does that nobody else does (the camera screen in a camera app, the trade flow in a trading app). Design that from scratch and make it excellent.
- Use standard system components for everything else: tab bar, back button, settings, lists, sheets. A distinctive element only stands out when everything around it is familiar.

## 3. Highlight one thing at a time

Every extra highlighted element pulls attention away from the one you want people to see.

- For each screen and state, answer: what does this person need to do right now? Make that the loudest element (size, weight, color, motion). Tone everything else down.
- If you're trying to highlight more than two things, you don't yet know what matters on that screen.

## 4. Trust numbers over opinions

Teams pick their own favorite and assume users will agree. They are often wrong.

- Before designing, write down the one metric the screen or flow should move.
- When you're unsure between options, ship both as an A/B test and let results decide.

## 5. Watch real people use the app

Watching about five people reveals most usability problems. You can't find them yourself because you already know how everything works.

- Hand your phone to someone who hasn't seen the app. Give them a goal, then stay silent. Don't help or explain.
- Every hesitation is a design problem. Fix it and test again.
- Do this after a few design iterations, not on the first draft.

## 6. Make a lot of designs

Apple designers explore many complete mockups, narrow to a few, then choose one. Most design work gets thrown away, and that's how the good design is found. With agents, generating many options is cheap (see `prototyping.md`).
