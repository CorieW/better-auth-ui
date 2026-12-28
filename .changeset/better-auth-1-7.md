---
"@coriew/better-auth-ui": major
---

Require Better Auth 1.7. It changed how accounts are looked up, so older versions no longer work with this package.

- Show the address of a connected account, and unlink it. Both failed with "Account not found" on Better Auth 1.7.
- List each sign-in service once. A connected one also had a second row that offered to link it again.
- Sign in and link with generic OAuth through `signIn.social` and `linkSocial`, because Better Auth 1.7 removed `genericOAuthClient`. A custom `genericOAuth.signIn` now receives `provider` instead of `providerId`.
- Show a placeholder while an organization's pending invitations load, and pass `emptyState` on to that card.
