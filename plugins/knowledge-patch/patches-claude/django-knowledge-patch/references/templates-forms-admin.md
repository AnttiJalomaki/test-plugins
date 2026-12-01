# Templates, Forms, and Admin

## Admin overrides, logging, and rendering

### Request argument in admin lookup overrides (deprecation-roadmap)

Django 6.0 requires `request` in `ModelAdmin.lookup_allowed()` overrides. Use the signature `lookup_allowed(self, lookup, value, request)`.

### Admin bulk deletion logging (5.1)

When `delete_selected` removes multiple objects, it bulk-creates `LogEntry` rows and skips their `pre_save` and `post_save` signals. For custom logging, migrate the deprecated `ModelAdmin.log_deletion()` and `LogEntryManager.log_action()` overrides to `log_deletions()` and `log_actions()`.

### Collapsible admin fieldsets (5.1)

Named fieldsets with the `collapse` class now render using `<details>` and `<summary>`, including on inlines. Update custom admin templates that load the removed `collapse.js` asset.

### Related fields in admin lists (5.1)

`ModelAdmin.list_display` accepts related-field paths, so a book admin can use `list_display = ("title", "author__name")` to show the author’s name.

### Admin URL field rendering (5.2.17)

On admin changelists and read-only fields, `display_for_field()` links `URLField` values that pass `URLValidator` and renders values that fail validation as plain text.

### Admin body-extension block (5.2)

Override `{% block extrabody %}` in an admin template that extends `admin/base.html` to insert markup immediately before `</body>`.

### Admindocs model permissions (5.2)

Admindocs model pages require the corresponding model’s view or change permission.

### Admindocs link labels (5.2)

Use an explicit label in a docstring cross-reference, for example `` :model:`customer records <customers.Customer>` ``.

## Form binding, errors, and media

### Custom bound fields (5.2)

Set `BaseRenderer.bound_field_class` on the project’s renderer, `Form.bound_field_class` on a form class, or `bound_field_class` on an individual field to customize how that scope binds fields for rendering.

### Accessible form errors (5.2)

`BoundField.aria_describedby` exposes the description IDs to custom templates. `ErrorList(field_id=...)` lets the error template emit an ID that the field’s `aria-describedby` can reference.

### Script attributes in form media (5.2)

Use `Script` in a `Media` JavaScript list to add HTML attributes to the script tag.

```python
from django.forms import Media, Script

media = Media(js=[Script("widgets/editor.js", defer=True)])
```

### Composite primary keys in model forms (5.2-guide)

Include editable component fields in a `ModelForm` to accept their values. Listing the virtual `pk` in `Meta.fields` raises `FieldError`.

## Template tags, filters, and HTML

### Simple block template tags (5.2-guide)

A function registered with `simple_block_tag()` takes the rendered block as its first argument. Close the block with `end` followed by the tag name.

```python
from django import template
from django.utils.html import format_html

register = template.Library()


@register.simple_block_tag
def panel(content):
    return format_html("<section>{}</section>", content)
```

```django
{% load panel_tags %}
{% panel %}Hello {{ name }}{% endpanel %}
```

### Template query string mappings (6.0)

Pass multiple mappings to `{% querystring %}`, for example `{% querystring request.GET filters page=2 %}` with a `filters` dictionary. The tag supplies the leading `?` for the generated query string.

### HTTPS for URL template filters (6.0)

Set `URLIZE_ASSUME_HTTPS = True` during the 6.x series to make `urlize` and `urlizetrunc` assume HTTPS for scheme-less URLs. This transitional setting is deprecated, and HTTPS becomes the default in Django 7.0.

### Named arguments in HTML joins (5.2)

`format_html_join()` accepts an iterable of mappings to fill named placeholders, for example `format_html_join("", "<li>{name}</li>", [{"name": "Ada"}])`.

### Template engine system checks (5.1)

A custom template engine can implement `check()` to report configuration problems through the system check framework, which already invokes the hook.

## Pagination

### Paginator orphan limits (deprecation-roadmap)

In Django 7.0, `orphans` must be strictly less than `per_page` for both `Paginator` and `AsyncPaginator`.
