# Backend, data and secrets

## Choose the simplest storage that works

| Need | Use |
|---|---|
| Data on one device | SwiftData (or Core Data) |
| Same person's data on all their Apple devices | SwiftData with CloudKit sync (iCloud) |
| Small settings | `@AppStorage` / `UserDefaults` (never secrets) |
| Secrets on device (tokens) | Keychain |
| Accounts, data shared between users, web dashboard, Android | Hosted backend, for example Supabase (Postgres + auth + storage) or Firebase |
| Calling paid APIs (AI models, market data) | Your backend function calls the API; the app calls your function |

Start local-only when you can. A backend adds accounts, privacy duties, costs and App Review requirements (account deletion, privacy policy).

## Secrets

- Never put secret keys in the app bundle, `Info.plist`, or source code. Apps can be decompiled.
- Locally, keep keys in `.env` files listed in `.gitignore`. Never paste keys into chat.
- In production, store keys in the backend's secret settings or your host's environment variables.
- If a key leaks, revoke it and create a new one.

## Supabase-style backend checklist

- Turn on Row Level Security so each user can only read and write their own rows. Test it with two accounts.
- Use the anon/public key in the app only together with Row Level Security; keep the service role key on the server.
- Put AI or third-party API calls in server functions (for example Supabase Edge Functions).
- Offer in-app account deletion if people can create accounts.

## AI features

- Call models from the server, not the app, unless you use on-device models (Apple's Foundation Models framework) that need no key.
- Assume output can be wrong. Validate structure, add guardrails for health, allergy, money and legal topics, and let people review before anything is saved or sent.
- Tell people what data is sent to which provider, in the UI and in the privacy policy.

## Sync between iPhone app and web dashboard

Share one database; both clients read and write through the same API and authentication. Test that a change on one appears on the other.
