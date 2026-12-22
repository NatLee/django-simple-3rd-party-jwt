[Back to the README](../README.md)

# Upgrading

## From 0.4.0

Check these first if you use Microsoft sign-in:

- **Microsoft accounts are identified by their tenant and object IDs** (`tid` and `oid`), not by
  `preferred_username`, which the account's owner can change. Existing users keep their
  accounts: on their first sign-in after the upgrade, the app finds their record through the
  verified e-mail address (the old records were keyed by that address) and keys it by the IDs
  from then on. A user whose verified address differs from their old `preferred_username` gets
  a new account instead; move their `SocialAccount` row in the admin, or delete it and
  [link the sign-in by hand](troubleshooting.md#linking-a-sign-in-to-an-existing-account).
- **The allowed domain is checked on an e-mail address Microsoft vouches for.** Personal
  accounts work as they are. For work and school accounts, switch on the optional claims
  `email` and `xms_edov` (*Token configuration* in the app registration); without them those
  sign-ins are refused with "Sorry, Microsoft has not confirmed an e-mail address for this
  account.".
- **The sign-in asks for the `email` permission** as well, so users may see a consent prompt
  once.
- **There are no Microsoft demo credentials any more** (the demo app's secret was public). Set
  `SOCIAL_MICROSOFT_CLIENT_ID` and `SOCIAL_MICROSOFT_CLIENT_SECRET`; `manage.py check`
  warns (`W002`) until you do.

Also in this release:

- The Google endpoint answers `401` with the reason, instead of `500` "Something went wrong :(", when Google does not accept the credential. If your frontend looks for a 500, look for the 401 (or just `!response.ok`).
- Google accounts whose address Google has not verified (`email_verified`) are refused with `401` "Google has not verified this e-mail address.".
- `JWT_3RD_PREFIX` is optional now, with the default `"api"`. Nothing to change if you set it.
- Custom user models (`AUTH_USER_MODEL`) work. A new user's login name is the e-mail's local
  part, or the whole address if your model logs in with it. Projects on Django's built-in
  `User` see no change and get no new migration.
- The Microsoft callback no longer fetches the Microsoft Graph profile (nothing used it), and
  `django_simple_third_party_jwt.views.microsoft.utils` is gone:

  | 0.4.0 import | Now |
  |---|---|
  | `views.microsoft.utils.get_user`, `views.microsoft.utils.graph_url` | Removed. Call Microsoft Graph yourself with a token from `msal_helpers.get_token()`. |
  | `views.microsoft.utils.callback_url` | `views.microsoft.msal_helpers.callback_url` |

## From 0.3.2 or earlier

Only projects whose `JWT_3RD_PREFIX` starts or ends with a `/` (`"/api"`, `"api/"`,
`"/api/"`) or is `"/"` or `""` are affected. With `JWT_3RD_PREFIX = "api"` nothing changes.

0.3.2 and earlier kept that slash, so the routes and the Microsoft redirect URI ended up at
odd addresses. Now the slash is ignored and an empty prefix means "no prefix":

| `JWT_3RD_PREFIX` | Google token route, 0.3.2 | Now | Microsoft redirect URI, 0.3.2 | Now |
|---|---|---|---|---|
| `"api/"` | `/api//auth/google/token` | `/api/auth/google/token` | `<site>/api//auth/microsoft/callback` | `<site>/api/auth/microsoft/callback` |
| `"/api"` | `/%2Fapi/auth/google/token` | `/api/auth/google/token` | `<site>//api/auth/microsoft/callback` | `<site>/api/auth/microsoft/callback` |
| `""` | `/%2Fauth/google/token` | `/auth/google/token` | `<site>//auth/microsoft/callback` | `<site>/auth/microsoft/callback` |

If yours is one of them:

1. In Azure (*App registrations* → your app → *Authentication*), add the new redirect URI.
   Until you do, Microsoft answers `AADSTS50011` (redirect URI mismatch).
2. If your frontend has the old address typed in (with the `//` or `%2F`), change it.
   Links built with `{% url %}` or `reverse()` follow by themselves.
3. Google needs nothing: its *Authorized JavaScript origins* contain no path.
4. Optional: drop the slash from the setting. Until then, `manage.py check` shows the
   warning `django_simple_third_party_jwt.W001` with the new addresses.

The Microsoft callback page also has clearer messages now: "Sorry, this account is not
allowed to sign in here." and "Something went wrong while signing in with Microsoft.
Please try again." If your code or tests look for the old wording, update them.

## From 0.3.0: imports that moved

0.3.1 reorganised the modules and did not keep the old import paths. If you import from the
package (most projects only include its URLs, which did not change), use the new paths:

| 0.3.0 import | Now |
|---|---|
| `django_simple_third_party_jwt.views.google.token_login.GoogleLogin` | `django_simple_third_party_jwt.views.google.GoogleLogin` |
| `django_simple_third_party_jwt.views.google.session_login.GoogleLoginSession` | `django_simple_third_party_jwt.views.google.GoogleLoginSession` |
| `django_simple_third_party_jwt.serializers.GoogleLoginSerializer` | `django_simple_third_party_jwt.serilizers.GoogleLoginSerializer` |
| `django_simple_third_party_jwt.serializers.UserSerializer` | Removed. Write a `ModelSerializer` for your user model. |
| `get_msal_app`, `get_sign_in_flow`, `get_token_from_code`, `get_token`, `load_cache`, `save_cache`, `remove_user_and_token`, `settings` and `callback_url` from `django_simple_third_party_jwt.views.microsoft` | The same names in `django_simple_third_party_jwt.views.microsoft.msal_helpers` |
| `get_user` and `graph_url` from `django_simple_third_party_jwt.views.microsoft` | Removed (see [From 0.4.0](#from-040)). |
| `initialize_context` from `django_simple_third_party_jwt.views.microsoft` | Removed. |
| `sign_in`, `sign_out` and `callback` from `django_simple_third_party_jwt.views.microsoft` | Unchanged. |
