# Email and Feeds

## Mail configuration and call signatures

### Named email backends (6.1)

Configure backend aliases and options in `MAILERS` and select an alias with `using=` when sending email. `EMAIL_BACKEND` and its related settings still work and are deprecated ahead of Django 7.0.

```python
from django.core.mail import send_mail

send_mail(
    "Order shipped",
    "Your order is on its way.",
    "orders@example.com",
    ["customer@example.com"],
    using="transactional",
)
```

### Email positional arguments (6.0)

Pass optional parameters such as `fail_silently` and `connection` by keyword in the mail helpers. For `EmailMessage` and `EmailMultiAlternatives`, only `subject`, `body`, `from_email`, and `to` can remain positional without a deprecation warning.

### Administrator and manager addresses (6.0)

Set `ADMINS` and `MANAGERS` to lists of email address strings. Replace `("Ops", "ops@example.com")` entries with strings such as `'"Ops" <ops@example.com>'` to include display names.

## Message construction, serialization, and attachments

### Email alternatives (5.2)

Add alternatives with `message.attach_alternative(html, "text/html")` to store their named-tuple representation. `message.body_contains(text)` requires the text to appear in the main body and every `text/*` alternative.

### Email serialization and attachments (6.0)

Django’s `EmailMessage.message(policy=...)` returns Python’s `email.message.EmailMessage` and defaults to `email.policy.default`. Use Python’s `MIMEPart` for custom attachments and catch `ValueError` for prohibited header characters as `MIMEBase` and `BadHeaderError` are deprecated. Review subclasses that rely on private methods or the withdrawn support for `mixed_subtype`, `alternative_subtype`, and legacy `email.charset.Charset` values for `encoding`.

### Legacy email helpers (deprecation-roadmap)

Django 7.0 removes `SafeMIMEText`, `SafeMIMEMultipart`, and `forbid_multi_line_headers()` from `django.core.mail`, along with `django.core.mail.message.sanitize_address()`.

## Feed presentation

### Feed stylesheets (5.2)

Pass a `stylesheets` list to a `SyndicationFeed` generator to emit one `xml-stylesheet` processing instruction per stylesheet at the top of the feed.
