---
title: "ViewSets"
domain: webdev
tags: [django, rest-api, python, class-based-views]
created: 2026-04-06
updated: 2026-04-06
source: "Django REST Framework Tutorial"
confidence: high
---

# ViewSets

A **ViewSet** in Django REST Framework is a class that combines the logic for multiple related views into a single class. Instead of defining separate methods for `GET`, `POST`, `PUT`, etc., ViewSets provide operations like `list`, `create`, `retrieve`, `update`, and `destroy`.

## Key Difference from Views

| Views | ViewSets |
|-------|----------|
| Method handlers: `get()`, `post()`, `put()` | Operations: `list()`, `create()`, `retrieve()` |
| Manual URL configuration | Auto-generated URLs via Routers |
| More explicit | More concise |

## Basic ViewSet

```python
from rest_framework import viewsets

class UserViewSet(viewsets.ReadOnlyModelViewSet):
    """
    This viewset automatically provides `list` and `retrieve` actions.
    """
    queryset = User.objects.all()
    serializer_class = UserSerializer
```

## ModelViewSet

`ModelViewSet` provides the complete set of default read-write operations:

```python
class SnippetViewSet(viewsets.ModelViewSet):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly, IsOwnerOrReadOnly]

    @action(detail=True, renderer_classes=[renderers.StaticHTMLRenderer])
    def highlight(self, request, *args, **kwargs):
        snippet = self.get_object()
        return Response(snippet.highlighted)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
```

## ViewSet Classes

| Class | Provides |
|-------|----------|
| `ViewSet` | Base class, no default operations |
| `GenericViewSet` | Base with generic view behavior |
| `ModelViewSet` | Full CRUD: list, create, retrieve, update, partial_update, destroy |
| `ReadOnlyModelViewSet` | Read-only: list, retrieve |

## Custom Actions with @action

Use the `@action` decorator to add custom endpoints:

```python
from rest_framework.decorators import action
from rest_framework.response import Response

@action(detail=True, methods=['get', 'post'])
def highlight(self, request, *args, **kwargs):
    snippet = self.get_object()
    return Response(snippet.highlighted)
```

- `detail=True` - Action operates on a single instance (e.g., `/snippets/1/highlight/`)
- `detail=False` - Action operates on the collection (e.g., `/snippets/highlight/`)
- `methods` - HTTP methods the action responds to (default: `['get']`)
- `url_path` - Custom URL path (default: method name)

## Binding ViewSets to URLs

### Explicit Binding

Manually bind ViewSet methods to views:

```python
snippet_list = SnippetViewSet.as_view({"get": "list", "post": "create"})
snippet_detail = SnippetViewSet.as_view({
    "get": "retrieve",
    "put": "update",
    "patch": "partial_update",
    "delete": "destroy"
})

urlpatterns = [
    path("snippets/", snippet_list, name="snippet-list"),
    path("snippets/<int:pk>/", snippet_detail, name="snippet-detail"),
]
```

### Using Routers (Recommended)

Let a Router automatically generate URLs:

```python
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register(r"snippets", views.SnippetViewSet, basename="snippet")
router.register(r"users", views.UserViewSet, basename="user")

urlpatterns = [
    path("", include(router.urls)),
]
```

The `DefaultRouter`:
- Generates URL patterns for all standard actions
- Creates the API root view automatically
- Supports format suffixes (`.json`, `.api`, etc.)

## When to Use ViewSets

**Use ViewSets when:**
- You need standard CRUD operations
- You want consistent URL conventions
- You want to minimize boilerplate code

**Use individual Views when:**
- You need highly customized behavior
- URL structure doesn't follow REST conventions
- You prefer explicit over implicit

## See Also

- [[routers]]
- [[class-based-views]]
- [[mixins]]
- [[api-view-decorator]]
