<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt/main/docs/images/hero-dark.png">
    <img src="https://raw.githubusercontent.com/NatLee/django-simple-3rd-party-jwt/main/docs/images/hero-light.png" alt="Django Simple 3rd Party JWT: the browser signs in with Google (POST /api/auth/google/token) or Microsoft (GET /api/auth/microsoft/signin), your Django site checks the login with the provider, keeps only the VALID_REGISTER_DOMAINS and finds or creates the user, and you get a Simple JWT access/refresh pair back to send as Authorization: Bearer">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/django-simple-3rd-party-jwt/actions/workflows/test.yml"><img src="https://github.com/NatLee/django-simple-3rd-party-jwt/actions/workflows/test.yml/badge.svg" alt="Test"></a>
  <a href="https://pypi.org/project/django-simple-third-party-jwt/"><img src="https://img.shields.io/pypi/v/django-simple-third-party-jwt" alt="PyPI"></a>
  <a href="https://pypi.org/project/django-simple-third-party-jwt/"><img src="https://img.shields.io/pypi/pyversions/django-simple-third-party-jwt" alt="Python"></a>
  <a href="https://pypi.org/project/django-simple-third-party-jwt/"><img src="https://img.shields.io/pypi/frameworkversions/django/django-simple-third-party-jwt?label=django" alt="Django"></a>
  <a href="https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/LICENSE"><img src="https://img.shields.io/github/license/NatLee/django-simple-3rd-party-jwt" alt="License: MIT"></a>
</p>

Let people sign in to your Django site with **Google** or **Microsoft**, and hand your frontend a **JWT** it can send to your API. Add one app and a few settings, and you get the login endpoints: they check the provider's answer, let in only the e-mail domains you allow, create the Django user on first login and answer with a [Simple JWT](https://github.com/jazzband/djangorestframework-simplejwt) access/refresh pair.

No passwords to store, no OAuth plumbing to write.

- **Google**: your page shows Google's sign-in button, then POSTs the credential to `/api/auth/google/token`.
- **Microsoft**: a link to `/api/auth/microsoft/signin`; the user comes back with the tokens in `localStorage`.
- **Your API**: accepts `Authorization: Bearer <access token>` like any Simple JWT project.
- **Your users**: any `AUTH_USER_MODEL` works. A returning user gets the same account, even after changing their name or address.

> **Upgrading?** 0.4.0 or earlier with Microsoft sign-in needs a look at your Azure app first, and 0.3.x moved some addresses and imports: see the [upgrade notes](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/upgrading.md).

## Quick start

```bash
pip install django-simple-third-party-jwt
```

`settings.py`:

```python
import os

INSTALLED_APPS = [
    # ... Django's defaults, including "django.contrib.sessions"
    "rest_framework",
    "django_simple_third_party_jwt",
]

# Only these e-mail domains can sign in.
VALID_REGISTER_DOMAINS = ["gmail.com", "outlook.com", "hotmail.com", "live.com"]

# Use one provider or both.
SOCIAL_GOOGLE_CLIENT_ID = "<your-client-id>.apps.googleusercontent.com"
SOCIAL_MICROSOFT_CLIENT_ID = "<your-application-client-id>"
SOCIAL_MICROSOFT_CLIENT_SECRET = os.environ["SOCIAL_MICROSOFT_CLIENT_SECRET"]

# Let your own API views accept the JWT.
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
        "rest_framework.authentication.SessionAuthentication",
    ],
}
```

`urls.py`, included at the root (the routes already start with `api/`):

```python
from django.urls import include, path

urlpatterns = [
    # ...
    path("", include("django_simple_third_party_jwt.urls")),
]
```

Then run `python manage.py migrate`. In your page, send Google's credential to the endpoint and keep the pair it answers with:

```js
const response = await fetch("/api/auth/google/token", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ credential }),
});
const { access, refresh } = await response.json();
```

The [setup guide](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/setup.md#quick-start) does the whole thing step by step: a working login page with both buttons, and [where to get the Google and Microsoft credentials](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/setup.md#getting-credentials).

## Try the example

[`example/`](https://github.com/NatLee/django-simple-3rd-party-jwt/tree/main/example) is a small site where you can try both logins and look at the tokens. [How to run it](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/setup.md#example-project).

For a fuller playground, see [django-simple-3rd-party-jwt-dev-dashboard](https://github.com/NatLee/django-simple-3rd-party-jwt-dev-dashboard), a reusable dashboard app built on this package.

## Documentation

| Document | What's in it |
|---|---|
| [Setup guide](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/setup.md) | How the two logins work, the full walk-through, getting credentials, the example project |
| [Settings reference](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/settings.md) | Every setting, its default, and what to know about proxies, CORS and tokens |
| [Troubleshooting](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/troubleshooting.md) | Error messages and what to do, linking a sign-in to an existing account |
| [Upgrading](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/upgrading.md) | What changed after 0.4.0, 0.3.2 and 0.3.0 |
| [Development](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/development.md) | Supported Django and Python versions, tests, releases |

Works with Django 4.0 to 6.1 and Python 3.8 to 3.14; CI tests [every supported combination](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/docs/development.md#supported-versions).

## License

[MIT](https://github.com/NatLee/django-simple-3rd-party-jwt/blob/main/LICENSE)
