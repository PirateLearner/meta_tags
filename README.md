# pi-metatags

Reusable Django SEO helper for standard meta tags, canonical links, OpenGraph (`og:*`, `article:*`), Twitter Cards, and JSON-LD (`BlogPosting` / `WebPage`) structured data.

## Installation

```bash
pip install pi-metatags
```

## Quick Setup

Add `'meta_tags'` to `INSTALLED_APPS` in `settings.py`:

```python
INSTALLED_APPS = [
    ...
    "meta_tags",
]
```

Include `meta.html` in your base template's `<head>`:

```django
{% if meta %}
  {% include "meta.html" with meta=meta only %}
{% endif %}
```
