# Contributing

1. Branch from `master`: `fix/…`, `feat/…` or `docs/…`.
2. Read [CLAUDE.md](CLAUDE.md) first. It holds the data model, the rules that must never break and the design system.
3. Keep a change small and give every fix a test that fails without it.
4. Run `bash tool/preflight.sh`. It runs the same checks as GitHub.
5. Open a pull request into `master`. Merge only when every check is green.

## Always

- No passwords, keys or signing files in the repository. Secrets live in Firebase Secret Manager and Cloudflare.
- No real people's names, phone numbers or places in tests, screenshots or issues.
- A change in what data is stored or shared also changes `lib/legal/legal_documents.dart`, `ios/Runner/PrivacyInfo.xcprivacy` and `docs/publishing/store-listing.md`.

## What goes live, and how

| Part | How it is published |
|---|---|
| `website/` | Cloudflare, after a push to `master` |
| `backend/`, `functions/`, `admin/` | By hand with the Firebase CLI, by the project owner |
| `edge/` | By hand with Wrangler, by the project owner |
| The app | By hand to Google Play: `docs/publishing/PLAY_STORE_STEP_BY_STEP.md` |
