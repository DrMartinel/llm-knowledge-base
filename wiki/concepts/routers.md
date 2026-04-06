---
title: "Routers"
domain: webdev
tags: [django, rest-api, url-routing]
created: 2026-04-06
updated: 2026-04-06
source: "Django REST Framework Tutorial"
confidence: high
---

# Routers

**Routers** in Django REST Framework automatically generate URL patterns from `ViewSet` classes, eliminating the need to manually write URL configurations.

## DefaultRouter

The most commonly used router:

```python
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register(r"snippets", views.SnippetViewSet, basename="snippet")
router.register(r"users", views.UserViewSet, basename="user")

urlpatterns = [
    path("", include(router.urls)),
]
```

## What DefaultRouter Provides

- URL patterns for all standard actions (`list`, `create`, `retrieve`, `update`, `partial_update`, `destroy`)
- API root view (automatically generated)
- Format suffix support (`.json`, `.api`, etc.)
- Browsable API navigation

## Generated URLs

For a registered ViewSet like `router.register(r"snippets", SnippetViewSet)`:

| URL Pattern | Action |
|-------------|--------|
| `/snippets/` | `list` (GET), `create` (POST) |
| `/snippets/{id}/` | `retrieve` (GET), `update` (PUT), `partial_update` (PATCH), `destroy` (DELETE) |
| `/snippets/{id}/{action}/` | Custom actions via `@action` |

## Router Registration Options

```python
router.register(prefix, viewset, basename=None)
```

| Argument | Description |
|----------|-------------|
| `prefix` | URL prefix for the ViewSet |
| `viewset` | The ViewSet class |
| `basename` | Base name for URL pattern names |

## Custom Actions with Routers

Custom actions defined with `@action` are automatically included:

```python
class SnippetViewSet(viewsets.ModelViewSet):
    @action(detail=True, methods=['get'])
    def highlight(self, request, pk=None):
        snippet = self.get_object()
        return Response(snippet.highlighted)
```

Generates: `/snippets/{id}/highlight/`

## SimpleRouter

A lighter alternative to `DefaultRouter`:

```python
from rest_framework.routers import SimpleRouter

router = SimpleRouter()
router.register(r"snippets", SnippetViewSet)
```

Difference: `SimpleRouter` does NOT generate an API root view.

## Nested Routers

For nested relationships (not included in core DRF, use `drf-nested-routers`):

```python
from rest_framework_nested.routers import NestedDefaultRouter

router = NestedDefaultRouter()
router.register(r"snippets", SnippetViewSet)

snippets_router = router.nest(
    r"snippets",
    lookup="snippet",
)
snippets_router.register(r"comments", CommentViewSet)
```

Generates: `/snippets/{snippet_id}/comments/`

## When to Use Routers

**Use Routers when:**
- Using ViewSets
- Following REST conventions
- Wanting to minimize URL configuration

**Don't use Routers when:**
- Using function-based views or `APIView`
- Need custom URL structures
- Need fine-grained URL control

## See Also

- [[viewsets]]
- [[hyperlinked-api]]
- [[url-patterns]]
