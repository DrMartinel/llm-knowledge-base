---
title: "Class-Based Views"
domain: webdev
tags: [django, rest-api, python, views]
created: 2026-04-06
updated: 2026-04-06
source: "Django REST Framework Tutorial"
confidence: high
---

# Class-Based Views

Class-based views (CBVs) in Django REST Framework provide a structured way to organize API logic by HTTP method, and enable code reuse through inheritance and mixins.

## APIView

The base class for all DRF views:

```python
from rest_framework.views import APIView
from rest_framework.response import Response

class SnippetList(APIView):
    def get(self, request, format=None):
        snippets = Snippet.objects.all()
        serializer = SnippetSerializer(snippets, many=True)
        return Response(serializer.data)

    def post(self, request, format=None):
        serializer = SnippetSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=201)
        return Response(serializer.errors, status=400)
```

### Benefits over Function Views

- Separate methods for each HTTP verb (`get()`, `post()`, `put()`, `delete()`)
- Easier to extend and reuse
- Access to mixin classes

## GenericAPIView

Extends `APIView` with common functionality:

- `queryset` - Base queryset
- `serializer_class` - Serializer to use
- `get_object()` - Retrieve single object
- `get_queryset()` - Retrieve queryset
- `get_serializer()` - Get serializer instance

## Mixins

Mixins provide reusable behavior for common operations:

| Mixin | Methods | HTTP |
|-------|---------|------|
| `ListModelMixin` | `list()` | GET all |
| `CreateModelMixin` | `create()` | POST new |
| `RetrieveModelMixin` | `retrieve()` | GET one |
| `UpdateModelMixin` | `update()` | PUT full update |
| `DestroyModelMixin` | `destroy()` | DELETE |

### Using Mixins

```python
from rest_framework import mixins, generics

class SnippetList(mixins.ListModelMixin, mixins.CreateModelMixin, generics.GenericAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer

    def get(self, request, *args, **kwargs):
        return self.list(request, *args, **kwargs)

    def post(self, request, *args, **kwargs):
        return self.create(request, *args, **kwargs)
```

## Concrete Generic Views

DRF provides pre-mixed views for common patterns:

| View | Mixins | Provides |
|------|--------|----------|
| `ListAPIView` | `ListModelMixin` | GET list (read-only) |
| `CreateAPIView` | `CreateModelMixin` | POST create (write-only) |
| `ListCreateAPIView` | Both above | GET list + POST create |
| `RetrieveAPIView` | `RetrieveModelMixin` | GET one (read-only) |
| `UpdateAPIView` | `UpdateModelMixin` | PUT/PATCH update |
| `RetrieveUpdateAPIView` | Both above | GET + PUT/PATCH |
| `RetrieveUpdateDestroyAPIView` | Retrieve + Update + Destroy | Full read-write-delete |

### Example

```python
class SnippetList(generics.ListCreateAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer

class SnippetDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
```

## Method Override Pattern

For custom behavior, override specific methods:

```python
class SnippetList(generics.ListCreateAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer

    def perform_create(self, serializer):
        # Custom save logic
        serializer.save(owner=self.request.user)

    def get_queryset(self):
        # Custom queryset logic
        return super().get_queryset().filter(language="python")
```

## Comparison: Function vs Class-Based

| Function Views | Class-Based Views |
|----------------|-------------------|
| `@api_view` decorator | `APIView` class |
| Simple, explicit | More concise with generics |
| Good for custom logic | Good for standard CRUD |
| Less reusable | Highly reusable |

## See Also

- [[mixins]]
- [[viewsets]]
- [[api-view-decorator]]
- [[generic-views]]
