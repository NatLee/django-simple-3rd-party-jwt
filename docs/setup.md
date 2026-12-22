[Back to the README](../README.md)

# Setup guide

`pip install django-simple-third-party-jwt` also installs Django REST framework, Simple JWT, `google-auth` and `msal` (Microsoft's auth library).

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt/main/docs/images/login-flow-dark.png">
    <img src="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt/main/docs/images/login-flow-light.png" alt="Sequence diagram. Google: the browser opens Google's sign-in popup and gets an ID token (the credential), POSTs it to /api/auth/google/token, your site checks it with Google's keys and your client ID, checks the e-mail domain, finds or creates the user and answers 200 with access and refresh tokens. Microsoft: the browser opens /api/auth/microsoft/signin, is redirected to Microsoft, signs in, comes back to /api/auth/microsoft/callback with a code, your site swaps the code for tokens with MSAL, checks the e-mail domain, finds or creates the user, logs it into the session and answers with a page that saves the JWTs in localStorage and goes to LOGIN_REDIRECT_URL. Then the browser calls your API with Authorization: Bearer and the access token.">
  </picture>
</p>

- **Google** happens in the page: Google's popup hands the browser an ID token (the
  `credential`), the page POSTs it to `/api/auth/google/token`, and your site checks it
  with Google's public keys and your client ID before answering with JSON.
- **Microsoft** happens in redirects: `/api/auth/microsoft/signin` sends the browser to
  Microsoft, Microsoft sends it back to `/api/auth/microsoft/callback` with a code, and your
  site swaps that code for Microsoft tokens (with your client ID and secret). The callback
  answers with a small page that saves the JWTs in `localStorage` and goes on to `LOGIN_REDIRECT_URL`.
- **Both** let in only verified e-mail addresses on the domains listed in
  `VALID_REGISTER_DOMAINS`, find or create the Django user, and hand out a Simple JWT
  access/refresh pair.

Each Google or Microsoft account is linked to a Django user through a small
`SocialAccount` table (`social_account` in the database, also in the Django admin), keyed
by the account's fixed ID (Google's `sub`, Microsoft's tenant and object IDs), so a
returning user gets the same account even after changing their name or address. Any user
model works: the app uses your `AUTH_USER_MODEL`.

## Quick start

These steps take a Django project to a login page where both buttons work, on
`http://localhost:8000`. Only need one provider? Skip the other one's parts.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt/main/docs/images/setup-map-dark.png">
    <img src="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt/main/docs/images/setup-map-light.png" alt="What goes where. Your project: settings.py adds rest_framework and django_simple_third_party_jwt to INSTALLED_APPS, sets JWT_3RD_PREFIX = &quot;api&quot; and the Google and Microsoft client settings; urls.py includes django_simple_third_party_jwt.urls at the root and serves login.html at /login/; templates/login.html has the Google button and a link to /api/auth/microsoft/signin. Your site on http://localhost:8000 then serves /login/ and the five /api/auth/... routes, and a login gives a Simple JWT access/refresh pair for Authorization: Bearer. At the provider: Google Cloud console, an OAuth client ID of type Web application with http://localhost and http://localhost:8000 as authorized JavaScript origins, whose client ID goes into SOCIAL_GOOGLE_CLIENT_ID; Azure app registration with the redirect URI http://localhost:8000/api/auth/microsoft/callback, whose application (client) ID and client secret value go into SOCIAL_MICROSOFT_CLIENT_ID and SOCIAL_MICROSOFT_CLIENT_SECRET. The site address must match the Google origin and the callback route must match the Azure redirect URI exactly.">
  </picture>
</p>

### 1. Register your site with Google and Microsoft

The buttons only work with credentials of your own. For local testing you need:

- **Google**: an OAuth client ID of type *Web application*, with `http://localhost` and
  `http://localhost:8000` as *Authorized JavaScript origins*.
- **Microsoft**: an Azure app registration with the redirect URI
  `http://localhost:8000/api/auth/microsoft/callback` (platform *Web*), and a client secret.
  For work and school accounts, also switch on the optional claims `email` and `xms_edov`.

Click-by-click instructions are in [Getting credentials](#getting-credentials). The `api` in
the redirect URI is the `JWT_3RD_PREFIX` from the next step; the two have to agree.

### 2. Settings

In `settings.py`, add the app, choose the URL prefix and let your API accept the JWT:

```python
INSTALLED_APPS = [
    # ... Django's defaults, including "django.contrib.sessions"
    "rest_framework",
    "django_simple_third_party_jwt",
]

# The login routes live under /<JWT_3RD_PREFIX>/auth/... ("api" is also the default).
JWT_3RD_PREFIX = "api"

# Only these e-mail domains can sign in.
VALID_REGISTER_DOMAINS = ["gmail.com", "outlook.com", "hotmail.com", "live.com"]

# Let your own API views accept the JWT.
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
        "rest_framework.authentication.SessionAuthentication",
    ],
}
```

For Google, add:

```python
SOCIAL_GOOGLE_CLIENT_ID = "<your-client-id>.apps.googleusercontent.com"

# Let Google's sign-in popup talk back to your page, and send the referrer
# when testing on http://localhost (see Google's setup guide, linked below).
SECURE_CROSS_ORIGIN_OPENER_POLICY = "same-origin-allow-popups"
SECURE_REFERRER_POLICY = "no-referrer-when-downgrade"
```

For Microsoft, add the following, and keep the secret out of your code:

```python
import os

SOCIAL_MICROSOFT_CLIENT_ID = "<your-application-client-id>"
SOCIAL_MICROSOFT_CLIENT_SECRET = os.environ["SOCIAL_MICROSOFT_CLIENT_SECRET"]

# Where the browser goes after a Microsoft login: the page from step 4.
LOGIN_REDIRECT_URL = "/login/"
```

```bash
export SOCIAL_MICROSOFT_CLIENT_SECRET="<your-client-secret-value>"   # before runserver
```

Left one provider out? Without its settings, Google falls back to a shared demo client and
logs a warning. Microsoft has no demo app, so `manage.py check` warns
(`django_simple_third_party_jwt.W002`) and its sign-in link shows a "not set up" page. If
you only use Google, add `"django_simple_third_party_jwt.W002"` to `SILENCED_SYSTEM_CHECKS`.

### 3. URLs

In your project's `urls.py`, include the app **at the root**. The `api/` part comes
from `JWT_3RD_PREFIX`, so don't put it in `path()` as well (that gives `/api/api/auth/...`).
The Simple JWT views let the frontend refresh and check tokens, and the last line serves
the login page from step 4.

```python
from django.urls import include, path
from django.views.generic import TemplateView
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView, TokenVerifyView

urlpatterns = [
    # ...
    path("", include("django_simple_third_party_jwt.urls")),
    path("api/auth/token", TokenObtainPairView.as_view(), name="token_get"),  # optional: username/password login
    path("api/auth/token/refresh", TokenRefreshView.as_view(), name="token_refresh"),
    path("api/auth/token/verify", TokenVerifyView.as_view(), name="token_verify"),
    path("login/", TemplateView.as_view(template_name="login.html"), name="login"),
]
```

That gives you these routes:

| Route | Name | What it does |
|---|---|---|
| `POST /api/auth/google/token` | `google-token` | Google credential in, JWT pair out |
| `POST /api/auth/google/token/session` | `google-token-session` | Same, and also logs the user into the Django session |
| `GET /api/auth/microsoft/signin` | `microsoft-signin` | Sends the browser to Microsoft's sign-in page |
| `GET /api/auth/microsoft/callback` | `microsoft-callback` | Microsoft sends the browser back here; logs in and hands over the JWTs |
| `GET /api/auth/microsoft/signout` | `microsoft-signout` | Forgets the Microsoft token cache, then goes to sign-in |

### 4. Login page

A plain HTML page is enough. Save it as `templates/login.html` next to `manage.py`, and
tell Django to look in that folder: in `settings.py`, set `"DIRS": [BASE_DIR / "templates"]`
in `TEMPLATES`. Google's script turns the `g_id_onload` div into a sign-in button and
calls your function with the credential:

```html
<!doctype html>
<title>Sign in</title>
<script src="https://accounts.google.com/gsi/client" async></script>

<div id="g_id_onload"
     data-client_id="<your-client-id>.apps.googleusercontent.com"
     data-callback="onGoogleCredential"></div>
<div class="g_id_signin" data-type="standard"></div>

<p><a href="/api/auth/microsoft/signin">Sign in with Microsoft</a></p>
<p id="status"></p>

<script>
  async function onGoogleCredential({ credential }) {
    const response = await fetch("/api/auth/google/token", {  // or .../token/session
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ credential }),
    });
    if (!response.ok) {
      console.error("Login refused:", response.status, await response.json());
      return;
    }
    const { access, refresh } = await response.json();
    // The same keys the Microsoft callback page uses by default.
    localStorage.setItem("access_token", access);
    localStorage.setItem("refresh_token", refresh);
    showStatus();
  }

  // Later, call your API with the token:
  function callApi(url) {
    return fetch(url, {
      headers: { Authorization: `Bearer ${localStorage.getItem("access_token")}` },
    });
  }

  // Microsoft comes back to this page (LOGIN_REDIRECT_URL) with the tokens already stored.
  function showStatus() {
    const token = localStorage.getItem("access_token");
    document.getElementById("status").textContent =
      token ? "Signed in. Access token: " + token.slice(0, 24) + "…" : "Not signed in yet.";
  }
  showStatus();
</script>
```

The login endpoints need no CSRF token. In a Django template you can render the client
ID from `settings.SOCIAL_GOOGLE_CLIENT_ID` instead of typing it twice.

### 5. Migrate and run

```bash
python manage.py migrate
python manage.py runserver
```

Run the full `migrate`: the app's own table *and* Django's session table are needed.

Then open <http://localhost:8000/login/>. Use `localhost`, not `127.0.0.1`: Google only
accepts the origins you registered, and the Microsoft redirect URI is built from the
address in your browser.

### 6. Check that it works

Sign in with either button. The page then says `Signed in. Access token: eyJhbGciOi…`
(with Microsoft, after a short "Welcome!" page). To check a token by hand, copy it from
the browser's `localStorage` (developer tools → Application) and ask Simple JWT:

```bash
curl -i -X POST http://localhost:8000/api/auth/token/verify -d "token=<access token>"
```

`200` with `{}` means the token is valid; anything else answers `401` with
`"code": "token_not_valid"`.

Your own views see the signed-in user once the request carries the token. For example,
in a `views.py` next to `urls.py`:

```python
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response


@api_view(["GET"])
@permission_classes([IsAuthenticated])
def me(request):
    return Response({"username": request.user.username, "email": request.user.email})
```

Add `path("api/me", views.me)` to `urlpatterns` (with `from . import views`), then
`callApi("/api/me")` in the page, or
`curl -H "Authorization: Bearer <access token>" http://localhost:8000/api/me`, answers
with the user. Without the token it is `401`.

What the Google endpoint answers:

| Situation | Status | Body |
|---|---|---|
| Signed in | `200` | `{"access": "...", "refresh": "...", "access_token": "...", "refresh_token": "..."}` (two names for the same pair) |
| No `credential` in the request | `400` | `{"credential": ["This field is required."]}` |
| E-mail domain not in `VALID_REGISTER_DOMAINS` | `401` | `{"status": "error", "detail": "This email is invalid."}` |
| Google does not accept the credential (malformed, expired, issued for another client ID) | `401` | `{"status": "error", "detail": "Google did not accept the credential: <reason>"}` |
| Google has not verified the e-mail address (`email_verified`) | `401` | `{"status": "error", "detail": "Google has not verified this e-mail address."}` |

After a Microsoft login, the callback page shows a short "Welcome!" and redirects to
`LOGIN_REDIRECT_URL` after a few seconds, with the tokens already in `localStorage`.
The user is also logged into the Django session.
If the domain is not allowed, it says so in red and stores nothing.

## Getting credentials

<details>
<summary><b>Google: client ID</b></summary>

1. Open [Google Cloud console → APIs & Services → Credentials](https://console.cloud.google.com/apis/credentials)
   and pick or create a project. If asked, set up the OAuth consent screen first.
2. **Create credentials → OAuth client ID**, application type **Web application**.
3. Under **Authorized JavaScript origins** add every origin that shows the button.
   For local work add both `http://localhost` and `http://localhost:8000`.
4. Create it and copy the **Client ID** (`....apps.googleusercontent.com`) into
   `SOCIAL_GOOGLE_CLIENT_ID`. The client secret is not needed.

More in Google's guide: [Get your Google API client ID](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid).

</details>

<details>
<summary><b>Microsoft: client ID and secret</b></summary>

1. Open [Azure portal → Microsoft Entra ID → App registrations](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps)
   and choose **New registration**.
2. **Supported account types**: *Accounts in any organizational directory and personal
   Microsoft accounts*. The app signs in through the `common` endpoint, which serves both.
3. **Redirect URI**: platform **Web**, value
   `http://localhost:8000/api/auth/microsoft/callback`, i.e.
   `<site root>/<JWT_3RD_PREFIX>/auth/microsoft/callback`. Add your production URL too.
4. On the app's **Overview** page, copy the **Application (client) ID** into
   `SOCIAL_MICROSOFT_CLIENT_ID`.
5. **Certificates & secrets → New client secret**. Copy the **Value** column right away
   (Azure shows it once; the *Secret ID* is something else) and put it in the
   `SOCIAL_MICROSOFT_CLIENT_SECRET` environment variable.
6. **API permissions** already lists Microsoft Graph `User.Read`. The sign-in also asks for
   `email` (*View users' email address*), so users may see a consent prompt for it once.
7. Work and school accounts only: **Token configuration → Add optional claim → ID**, tick
   `email` and `xms_edov`. The app checks the allowed domain on that address, and only
   when `xms_edov` says the domain's owner is verified. Personal Microsoft accounts need
   nothing here.

</details>

## Example project

[`example/`](https://github.com/NatLee/django-simple-3rd-party-jwt/tree/main/example) is
a small site with a dev dashboard where you can try both logins and see the tokens,
plus Swagger and the admin.

```bash
git clone https://github.com/NatLee/django-simple-3rd-party-jwt
cd django-simple-3rd-party-jwt/example/django_simple_third_party_jwt_example
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

Open <http://localhost:8000/api/__hidden_dev_dashboard/>. Other pages:
`/api/__hidden_swagger/`, `/api/__hidden_redoc/` and `/api/__hidden_admin/`
(`python manage.py createsuperuser` first).

![The example's dev dashboard](https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt/main/docs/images/example-dashboard.png)

Google uses the shared demo client unless you export your own; Microsoft needs your own:

```bash
export SOCIAL_GOOGLE_CLIENT_ID="<your-client-id>.apps.googleusercontent.com"
export SOCIAL_MICROSOFT_CLIENT_ID="<your-application-client-id>"
export SOCIAL_MICROSOFT_CLIENT_SECRET="<your-client-secret-value>"
```

For a fuller playground, see
[django-simple-3rd-party-jwt-dev-dashboard](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard),
a reusable dashboard app built on this package.
