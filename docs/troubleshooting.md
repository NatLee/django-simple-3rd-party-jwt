[Back to the README](../README.md)

# Troubleshooting

| What you see | What to do |
|---|---|
| Warning `django_simple_third_party_jwt.W001` at start-up | `JWT_3RD_PREFIX` has a `/` at one end. It is ignored, so the routes are at `/api/auth/...`; write `"api"` to silence the warning. Coming from 0.3.2 or earlier? See [Upgrading](upgrading.md#from-032-or-earlier). |
| `KeyError: 'SOCIAL_MICROSOFT_CLIENT_SECRET'` at start-up | Export the variable before `runserver`, or leave the Microsoft block out. |
| 404 at `/api/api/auth/...` | You included the app under `path("api/", ...)`. Include it at the root, `path("", ...)`. |
| `no such table: django_session` (or `social_account`), or `NOT NULL constraint failed: auth_user.last_login` | The database is not fully migrated. Run the full `python manage.py migrate`, not just this app. |
| The Google button reports that the origin is not allowed | Add the page's exact origin (scheme, host and port) to the client's *Authorized JavaScript origins*, and open the page at that address. |
| The Google endpoint answers `401` "This email is invalid." | The address's domain is not in `VALID_REGISTER_DOMAINS`. |
| The Google endpoint answers `401` "Google did not accept the credential: …" | The reason follows the colon. Often `SOCIAL_GOOGLE_CLIENT_ID` is not the client ID in your page ("issued for another client ID"), or the credential expired. |
| The Google endpoint answers `401` "Google has not verified this e-mail address." | The Google account's address is not verified. The user has to verify it with Google first. |
| Microsoft shows an `AADSTS50011` redirect URI error | Register exactly the redirect URI the error shows (usually `http://localhost:8000/api/auth/microsoft/callback`), and browse the site at that host. |
| The callback page says "Something went wrong while signing in with Microsoft. Please try again." | The server log has Microsoft's reason. `invalid_client` with `AADSTS7000215` means `SOCIAL_MICROSOFT_CLIENT_SECRET` holds the secret's ID instead of its value, or an expired secret. (Up to 0.3.2 the log only says `'access_token'`.) |
| The callback page says "Sorry, this account is not allowed to sign in here." | The address's domain is not in `VALID_REGISTER_DOMAINS`. |
| The callback page says "Sorry, Microsoft has not confirmed an e-mail address for this account." | A work or school account: switch on the optional claims `email` and `xms_edov` (see [Getting credentials](setup.md#getting-credentials)). Or the account has no e-mail address, such as one that signs in with a phone number. |
| Warning `django_simple_third_party_jwt.W002` at start-up, or the page "Microsoft sign-in is not set up on this site." | Set `SOCIAL_MICROSOFT_CLIENT_ID` and `SOCIAL_MICROSOFT_CLIENT_SECRET`. Only using Google? Silence the warning with `SILENCED_SYSTEM_CHECKS`. |
| The Google endpoint answers `401` "Another account already uses this e-mail address. …" (or the Microsoft page says so) | Your user model logs in with the e-mail address, and a user who never signed in through Google or Microsoft already has it. The app does not merge accounts by address. If the sign-in really is that user's, [link it by hand](#linking-a-sign-in-to-an-existing-account). |

## Linking a sign-in to an existing account

When your user model logs in with the e-mail address, a Google or Microsoft sign-in whose
address another user already has is refused. The person sees "Another account already uses
this e-mail address. Sign in to that account the usual way, or ask the site's administrator to
link your Google or Microsoft sign-in to it." The server log says which sign-in collided with
which user, for example:

```text
[AUTH][GOOGLE] Not signing in google account [109876543210987654321]: its address `alice@example.com`
belongs to user pk=42 (alice@example.com), who is not linked to it. To link them, add a SocialAccount
for that user with provider 'google' and unique ID '109876543210987654321' ...
```

Make sure the sign-in belongs to that person (for example, they asked you), because linking it
gives them that account. Then:

1. In the Django admin, open the `SocialAccount` list (shown as *第三方登入（3rd party login）*)
   and choose **Add**.
2. **User**: the user from the log (`pk=42` above). **Provider**: `google` or `microsoft`.
   **Unique ID**: the ID in square brackets in the log. For Google that is the account's `sub`,
   for Microsoft `<tenant ID>/<object ID>`.
3. Save. The next time the person signs in with that Google or Microsoft account, they land in
   the existing user. The unique ID cannot be edited after saving; delete the row and add a new
   one to correct it.
