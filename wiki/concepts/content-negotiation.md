---
title: "Content Negotiation"
domain: webdev
tags: [django, rest-api, http, web]
created: 2026-04-06
updated: 2026-04-06
source: "Django REST Framework Tutorial"
confidence: high
---

# Content Negotiation

**Content negotiation** is the process of selecting the appropriate content type (JSON, HTML, XML, etc.) for a response based on the client's request.

## How DRF Handles It

DRF's `Response` class uses content negotiation to determine the correct content type:

```python
from rest_framework.response import Response

# DRF chooses content type based on client request
return Response(data)
```

## Requesting Specific Formats

### Via Accept Header

```bash
# Request JSON
http http://127.0.0.1:8000/snippets/ Accept:application/json

# Request HTML
http http://127.0.0.1:8000/snippets/ Accept:text/html
```

### Via Format Suffix

```bash
# JSON suffix
http http://127.0.0.1:8000/snippets.json

# API (browsable) suffix
http http://127.0.0.1:8000/snippets.api
```

## Content Renderers

Renderers convert response data into different content types:

| Renderer | Content Type | Use Case |
|----------|--------------|----------|
| `JSONRenderer` | `application/json` | API responses |
| `BrowsableAPIRenderer` | `text/html` | Web browser exploration |
| `StaticHTMLRenderer` | `text/html` | Pre-rendered HTML |
| `AdminRenderer` | `text/html` | Admin-style interface |
| `XMLRenderer` | `application/xml` | XML responses |

## Content Parsers

Parsers handle incoming request data:

| Parser | Content Type | Use Case |
|--------|--------------|----------|
| `JSONParser` | `application/json` | JSON requests |
| `FormParser` | `application/x-www-form-urlencoded` | HTML form submissions |
| `MultiPartParser` | `multipart/form-data` | File uploads |
| `FileUploadParser` | `*/*` | Raw file uploads |

## Configuring Renderers

### At View Level

```python
from rest_framework.renderers import JSONRenderer

class SnippetDetail(generics.RetrieveUpdateDestroyAPIView):
    renderer_classes = [JSONRenderer]
```

### At Global Level

```python
REST_FRAMEWORK = {
    "DEFAULT_RENDERER_CLASSES": [
        "rest_framework.renderers.JSONRenderer",
        "rest_framework.renderers.BrowsableAPIRenderer",
    ],
}
```

## Configuring Parsers

```python
from rest_framework.parsers import JSONParser, FormParser

class SnippetCreate(generics.CreateAPIView):
    parser_classes = [JSONParser, FormParser]
```

## request.data

The `request.data` attribute handles parsed content from various formats:

```python
# Works for POST, PUT, PATCH
# Handles JSON, form data, multipart, etc.
data = request.data
```

Compare to Django's `request.POST`:
- `request.POST` - Only form data, only POST method
- `request.data` - Any format, POST/PUT/PATCH methods

## Browsable API

When accessed via web browser, DRF returns an HTML representation:

- Interactive forms for POST/PUT
- Links to related resources
- Raw data display
- API documentation

This is a **major usability win** for API development and testing.

## Custom Content Types

Create custom renderers for specialized formats:

```python
from rest_framework.renderers import BaseRenderer

class CSVRenderer(BaseRenderer):
    media_type = "text/csv"
    format = "csv"

    def render(self, data, accepted_media_type=None, renderer_context=None):
        # Convert data to CSV format
        ...
```

## See Also

- [[content-renderer]]
- [[request-object]]
- [[response-object]]
- [[hyperlinked-api]]
