# HTTP, Security, and Authentication

## Authentication and login redirects

### Per-view redirects with login middleware (5.1)

With `django.contrib.auth.middleware.LoginRequiredMiddleware` in `MIDDLEWARE`, set a view’s `login_url` and `redirect_field_name` through the `login_required()` decorator. The middleware runs before `LoginRequiredMixin` can apply its redirect settings.

### Explicit users for login (deprecation-roadmap)

Django 6.1 removes the fallback to `request.user` in `login()` and to `request.auser()` in `alogin()` when `user` is `None`. Pass the authenticated user explicitly with `login(request, user)` or `await alogin(request, user)`.

### Remote-user middleware overrides (5.2)

A `RemoteUserMiddleware` subclass with a custom `process_request()` should also override `aprocess_request()`. A synchronous-only override is deprecated.

### Async authentication backend hooks (5.2)

Custom authentication backends can implement `aauthenticate()` for callers of Django’s async authentication API. `RemoteUserBackend` provides `aconfigure_user()` for user configuration on its async path, and `UserManager` provides `acreate_user()` and `acreate_superuser()`.

### Request-preserving redirect views (6.1)

Set `RedirectView.preserve_request` to keep the request method and body when the client follows the redirect.

```python
from django.views.generic import RedirectView

redirect_view = RedirectView.as_view(url="/orders/new/", preserve_request=True)
```

## Password hashing and validation

### Scrypt parallelism (5.1)

`ScryptPasswordHasher.parallelism` defaults to 5, up from 1.

### Password validation messages (5.2)

Override `get_error_message()` in a subclass of a built-in password validator to customize its validation error.

## Content Security Policy

### Built-in Content Security Policy (6.0)

Add `django.middleware.csp.ContentSecurityPolicyMiddleware` and configure directives in `SECURE_CSP` or `SECURE_CSP_REPORT_ONLY` for enforcement or monitoring, respectively. To use nonces in templates, enable the `django.template.context_processors.csp` context processor and include `CSP.NONCE` in the directive.

```python
from django.utils.csp import CSP

MIDDLEWARE += ["django.middleware.csp.ContentSecurityPolicyMiddleware"]
SECURE_CSP = {"default-src": [CSP.SELF], "script-src": [CSP.SELF, CSP.NONCE]}
```

### Per-view CSP overrides (6.0-guide)

Import `csp_override` and `csp_report_only_override` from `django.views.decorators.csp` to control a view's enforced and report-only policies, respectively. Supply a complete directive mapping to replace the corresponding global policy, or pass an empty mapping to suppress that header.

```python
from django.http import HttpResponse
from django.utils.csp import CSP
from django.views.decorators.csp import csp_override


@csp_override({"default-src": [CSP.SELF], "img-src": [CSP.SELF, "data:"]})
def preview(request):
    return HttpResponse("Image preview")
```

### CSP nonce generation and caching (6.0-guide)

Use `nonce="{{ csp_nonce }}"` on the intended script or style element to trigger Django's lazy nonce generation. Generate the HTML and CSP header together for each request and keep nonce-bearing responses out of full-page caches.

### CSP violation reports (6.0-guide)

Add a reporting directive such as `"report-uri": "/csp-reports/"` to the report-only policy to have browsers send violations to that endpoint. Supply a report receiver in your application or use a monitoring service.

## Sessions, cookies, and error reports

### Cached database session writes (5.1)

The `cached_db` session backend catches cache write exceptions after database persistence and logs their tracebacks through the sessions logger.

### Signed-cookie salt derivation (6.1)

Django uses an unambiguous salt derivation by default when signing and verifying cookies.

### Error-report redaction (5.2)

`SafeExceptionReporterFilter.hidden_settings` now treats names containing `AUTH` as sensitive and redacts their values in error reports.

## Language selection

### Language-code length limit (5.2.17)

`check_for_language()` rejects language codes longer than 500 characters before the cached lookup, including codes submitted to `django.views.i18n.set_language()`.
