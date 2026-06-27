# Travel Explorer Pro - Private Test Final

Private/local testing build. Not intended as a public commercial service.

## Included
- Dynamic country browsing from public country source when available.
- Dynamic place discovery from Wikipedia/MediaWiki public APIs when available.
- Manual country/place entry if live sources are slow.
- Trip planner with clearly labelled fields, including number of travellers.
- Up to 30 places in trip planner.
- No fake flight/hotel prices; only live search/provider links.
- Firebase Auth: signup, login, email verification, secure forgot password.
- Save, compare, swipe, HD background, dark/light mode.

## Required Firebase safety
- Keep Firebase on Spark/free plan for testing.
- Do not enable paid APIs or Blaze billing unless you intentionally want billing.
- Add authorized domains in Firebase Auth.
- Secure Firestore rules so each user can access only their own data.
