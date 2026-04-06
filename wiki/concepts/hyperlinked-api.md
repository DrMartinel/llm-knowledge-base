---
title: "Hyperlinked API"
domain: webdev
tags: [django, rest-api, hypermedia, api-design]
created: 2026-04-06
updated: 2026-04-06
source: "Django REST Framework Tutorial"
confidence: high
---

# Hyperlinked API

A **Hyperlinked API** uses URLs (hyperlinks) to represent relationships between resources instead of primary keys. This improves API **discoverability** and **cohesion** - clients can navigate the API by following links.

## Primary Key vs Hyperlink Representation

### Primary Key Style
```json
{
    "id": 1,
    "title": "Example",
    "owner": 42,
    "snippets": [1, 2, 3]
}
```

### Hyperlinked Style
```json
{
    "url": "http://api.example.com/users/42/",
    "title": "Example",
    "owner": "http://api.example.com/users/42/",
    "snippets": [
        "http://api.example.com/snippets/1/",
        "http://api.example.com/snippets/2/",
        "http://api.example.com/snippets/3/"
    ]
}
```

## HyperlinkedModelSerializer

Use `HyperlinkedModelSerializer` for hyperlinked APIs:

```python
class SnippetSerializer(serializers.HyperlinkedModelSerializer):
    owner = serializers.ReadOnlyField(source="owner.username")
    highlight = serializers.HyperlinkedIdentityField(
        view_name="snippet-highlight", format="html"
    )

    class Meta:
        model = Snippet
        fields = ["url", "id", "highlight", "owner", "title", "code", "linenos", "language", "style"]
```

### Key Differences from ModelSerializer

| Feature | ModelSerializer | HyperlinkedModelSerializer |
|---------|-----------------|---------------------------|
| `id` field | Included by default | Not included |
| `url` field | Not included | Included automatically |
| Relationships | `PrimaryKeyRelatedField` | `HyperlinkedRelatedField` |

## Hyperlink Field Types

### HyperlinkedIdentityField

Points to the object's own URL:

```python
url = serializers.HyperlinkedIdentityField(view_name="snippet-detail")
highlight = serializers.HyperlinkedIdentityField(
    view_name="snippet-highlight",
    format="html"
)
```

### HyperlinkedRelatedField

Points to related objects:

```python
snippets = serializers.HyperlinkedRelatedField(
    many=True,
    view_name="snippet-detail",
    read_only=True
)
```

## Important: Context Requirement

Hyperlinked serializers need the request context to build absolute URLs:

```python
# In a view
serializer = SnippetSerializer(snippet, context={"request": request})
```

When using generic views, this is handled automatically via `get_serializer_context()`.

## URL Naming Requirement

Hyperlinked APIs require **named URL patterns**:

```python
urlpatterns = [
    path("", views.api_root, name="api-root"),
    path("snippets/", views.SnippetList.as_view(), name="snippet-list"),
    path("snippets/<int:pk>/", views.SnippetDetail.as_view(), name="snippet-detail"),
    path("snippets/<int:pk>/highlight/", views.SnippetHighlight.as_view(), name="snippet-highlight"),
    path("users/", views.UserList.as_view(), name="user-list"),
    path("users/<int:pk>/", views.UserDetail.as_view(), name="user-detail"),
]
```

## API Root Endpoint

Create an entry point for API discoverability:

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework.reverse import reverse

@api_view(["GET"])
def api_root(request, format=None):
    return Response({
        "users": reverse("user-list", request=request, format=format),
        "snippets": reverse("snippet-list", request=request, format=format),
    })
```

## Relationship Representation Options

DRF supports multiple styles:

| Style | Example |
|-------|---------|
| Primary keys | `"owner": 42` |
| Hyperlinks | `"owner": "/users/42/"` |
| Slug fields | `"owner": "admin"` |
| String representation | `"owner": "admin (Administrator)"` |
| Nested | `"owner": {"id": 42, "username": "admin"}` |
| Custom | Any custom representation |

## Benefits of Hyperlinked APIs

1. **Discoverability** - Clients can navigate by following links
2. **Cohesion** - Resources are connected through URLs
3. **Decoupling** - Clients don't need to construct URLs manually
4. **HATEOAS** - Hypermedia as the Engine of Application State

## See Also

- [[serializer]]
- [[rest-api-design]]
- [[routers]]
- [[content-negotiation]]
