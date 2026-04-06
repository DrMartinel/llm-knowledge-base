---
title: "Django REST Framework Tutorial - Complete Guide"
domain: webdev
tags: [django, rest-api, python, web-development, tutorial]
created: 2026-04-06
updated: 2026-04-06
source: "https://www.django-rest-framework.org/tutorial/"
confidence: high
---

# Django REST Framework Tutorial - Deep Analysis

A comprehensive 6-part tutorial series on building a pastebin-style code sharing API using Django REST Framework (DRF).

---

## Part 1: Serialization

### Core Concepts

**Serialization** is the process of converting complex data types (like Django model instances) into native Python datatypes, then into JSON/XML for API responses. The reverse process is **deserialization**.

### The Snippet Model

The tutorial builds a `Snippet` model for storing code snippets with syntax highlighting:

```python
class Snippet(models.Model):
    created = models.DateTimeField(auto_now_add=True)
    title = models.CharField(max_length=100, blank=True, default="")
    code = models.TextField()
    linenos = models.BooleanField(default=False)
    language = models.CharField(choices=LANGUAGE_CHOICES, default="python", max_length=100)
    style = models.CharField(choices=STYLE_CHOICES, default="friendly", max_length=100)
```

### Serializer Classes

**Basic Serializer** - Explicit field definition with `create()` and `update()` methods:

```python
class SnippetSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    title = serializers.CharField(required=False, allow_blank=True, max_length=100)
    code = serializers.CharField(style={"base_template": "textarea.html"})
    linenos = serializers.BooleanField(required=False)
    language = serializers.ChoiceField(choices=LANGUAGE_CHOICES, default="python")
    style = serializers.ChoiceField(choices=STYLE_CHOICES, default="friendly")
```

**ModelSerializer** - Shortcut that auto-generates fields from the model:

```python
class SnippetSerializer(serializers.ModelSerializer):
    class Meta:
        model = Snippet
        fields = ["id", "title", "code", "linenos", "language", "style"]
```

### Serialization Workflow

1. Model instance → Python datatypes: `serializer = SnippetSerializer(snippet)`
2. Python datatypes → JSON: `JSONRenderer().render(serializer.data)`
3. JSON → Python datatypes: `JSONParser().parse(stream)`
4. Python datatypes → Model instance: `serializer.save()`

### Function-Based Views (Initial Approach)

Basic Django views using `@csrf_exempt` and `JsonResponse`:

```python
@csrf_exempt
def snippet_list(request):
    if request.method == "GET":
        snippets = Snippet.objects.all()
        serializer = SnippetSerializer(snippets, many=True)
        return JsonResponse(serializer.data, safe=False)
    elif request.method == "POST":
        data = JSONParser().parse(request)
        serializer = SnippetSerializer(data=data)
        if serializer.is_valid():
            serializer.save()
            return JsonResponse(serializer.data, status=201)
        return JsonResponse(serializer.errors, status=400)
```

---

## Part 2: Requests and Responses

### Request Objects

DRF's `Request` extends Django's `HttpRequest` with `request.data`:

| Attribute | Handles | Methods |
|-----------|---------|---------|
| `request.POST` | Form data only | POST only |
| `request.data` | Arbitrary data (JSON, etc.) | POST, PUT, PATCH |

### Response Objects

`Response` is a `TemplateResponse` that uses **content negotiation** to return the correct content type based on client request.

### Status Codes

Use named constants from `rest_framework.status`:
- `HTTP_200_OK`, `HTTP_201_CREATED`, `HTTP_204_NO_CONTENT`
- `HTTP_400_BAD_REQUEST`, `HTTP_404_NOT_FOUND`

### @api_view Decorator

Wraps function-based views to provide:
- `Request` instances instead of `HttpRequest`
- Content negotiation for responses
- Automatic `405 Method Not Allowed` handling
- `ParseError` handling for malformed input

```python
@api_view(["GET", "POST"])
def snippet_list(request):
    if request.method == "GET":
        snippets = Snippet.objects.all()
        serializer = SnippetSerializer(snippets, many=True)
        return Response(serializer.data)
    elif request.method == "POST":
        serializer = SnippetSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

### Format Suffixes

Add `format_suffix_patterns` to support URLs like `/snippets.json`:

```python
urlpatterns = format_suffix_patterns([
    path("snippets/", views.snippet_list),
    path("snippets/<int:pk>/", views.snippet_detail),
])
```

### Browsability

DRF's **Browsable API** renders HTML representations when accessed via web browser - a major usability win for API exploration.

---

## Part 3: Class-Based Views

### APIView Class

Refactoring to class-based views provides better separation of HTTP methods:

```python
class SnippetList(APIView):
    def get(self, request, format=None):
        snippets = Snippet.objects.all()
        serializer = SnippetSerializer(snippets, many=True)
        return Response(serializer.data)

    def post(self, request, format=None):
        serializer = SnippetSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

### Mixins

DRF provides reusable mixin classes for common operations:

| Mixin | Provides |
|-------|----------|
| `ListModelMixin` | `.list()` - GET all |
| `CreateModelMixin` | `.create()` - POST new |
| `RetrieveModelMixin` | `.retrieve()` - GET one |
| `UpdateModelMixin` | `.update()` - PUT full update |
| `DestroyModelMixin` | `.destroy()` - DELETE |

Usage with `GenericAPIView`:

```python
class SnippetList(mixins.ListModelMixin, mixins.CreateModelMixin, generics.GenericAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer

    def get(self, request, *args, **kwargs):
        return self.list(request, *args, **kwargs)

    def post(self, request, *args, **kwargs):
        return self.create(request, *args, **kwargs)
```

### Generic Class-Based Views

Pre-mixed views for common patterns:

| View | Provides |
|------|----------|
| `ListCreateAPIView` | GET list + POST create |
| `RetrieveUpdateDestroyAPIView` | GET one + PUT update + DELETE |

```python
class SnippetList(generics.ListCreateAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer

class SnippetDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
```

---

## Part 4: Authentication and Permissions

### Model Changes for User Association

Add owner tracking and code highlighting:

```python
owner = models.ForeignKey("auth.User", related_name="snippets", on_delete=models.CASCADE)
highlighted = models.TextField()

def save(self, *args, **kwargs):
    lexer = get_lexer_by_name(self.language)
    formatter = HtmlFormatter(style=self.style, linenos="table" if self.linenos else False)
    self.highlighted = highlight(self.code, lexer, formatter)
    super().save(*args, **kwargs)
```

### User Serializer

```python
class UserSerializer(serializers.ModelSerializer):
    snippets = serializers.PrimaryKeyRelatedField(many=True, queryset=Snippet.objects.all())

    class Meta:
        model = User
        fields = ["id", "username", "snippets"]
```

### Associating Snippets with Users

Override `perform_create()` to set the owner from the request:

```python
def perform_create(self, serializer):
    serializer.save(owner=self.request.user)
```

### ReadOnlyField

Display owner username without allowing it to be set:

```python
owner = serializers.ReadOnlyField(source="owner.username")
```

### Permission Classes

**IsAuthenticatedOrReadOnly** - Built-in permission:
- Authenticated users: read-write access
- Unauthenticated users: read-only access

```python
permission_classes = [permissions.IsAuthenticatedOrReadOnly]
```

### Custom Object-Level Permissions

Create custom permission for owner-only editing:

```python
class IsOwnerOrReadOnly(permissions.BasePermission):
    def has_object_permission(self, request, view, obj):
        if request.method in permissions.SAFE_METHODS:
            return True
        return obj.owner == request.user
```

### Session Authentication

Add login URLs for the browsable API:

```python
urlpatterns += [
    path("api-auth/", include("rest_framework.urls")),
]
```

---

## Part 5: Relationships and Hyperlinked APIs

### Hyperlinking vs Primary Keys

Relationships can be represented as:
- Primary keys (default)
- **Hyperlinks** (more discoverable)
- Slug fields
- String representations
- Nested entities

### HyperlinkedModelSerializer

Differs from `ModelSerializer`:
- No `id` field by default
- Includes `url` field (`HyperlinkedIdentityField`)
- Relationships use `HyperlinkedRelatedField`

```python
class SnippetSerializer(serializers.HyperlinkedModelSerializer):
    owner = serializers.ReadOnlyField(source="owner.username")
    highlight = serializers.HyperlinkedIdentityField(view_name="snippet-highlight", format="html")

    class Meta:
        model = Snippet
        fields = ["url", "id", "highlight", "owner", "title", "code", "linenos", "language", "style"]

class UserSerializer(serializers.HyperlinkedModelSerializer):
    snippets = serializers.HyperlinkedRelatedField(many=True, view_name="snippet-detail", read_only=True)

    class Meta:
        model = User
        fields = ["url", "id", "username", "snippets"]
```

### Important: Context for Hyperlinked Serializers

When manually instantiating serializers, pass the request context:

```python
serializer = SnippetSerializer(snippet, context={"request": request})
```

### URL Naming

Hyperlinked APIs require named URL patterns:

```python
path("snippets/", views.SnippetList.as_view(), name="snippet-list"),
path("snippets/<int:pk>/", views.SnippetDetail.as_view(), name="snippet-detail"),
path("snippets/<int:pk>/highlight/", views.SnippetHighlight.as_view(), name="snippet-highlight"),
```

### API Root Endpoint

Create a root entry point for discoverability:

```python
@api_view(["GET"])
def api_root(request, format=None):
    return Response({
        "users": reverse("user-list", request=request, format=format),
        "snippets": reverse("snippet-list", request=request, format=format),
    })
```

### Snippet Highlight Endpoint

Custom endpoint for highlighted HTML:

```python
class SnippetHighlight(generics.GenericAPIView):
    queryset = Snippet.objects.all()
    renderer_classes = [renderers.StaticHTMLRenderer]

    def get(self, request, *args, **kwargs):
        snippet = self.get_object()
        return Response(snippet.highlighted)
```

### Pagination

Configure pagination in settings:

```python
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 10,
}
```

---

## Part 6: ViewSets and Routers

### ViewSets

`ViewSet` classes provide operations like `list`, `create`, `retrieve`, `update`, `destroy` instead of HTTP method handlers:

```python
class UserViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer
```

### ModelViewSet

Provides full CRUD operations:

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

### @action Decorator

Create custom endpoints beyond standard CRUD:

```python
@action(detail=True, methods=['get', 'post'], url_path='custom')
def custom_action(self, request, pk=None):
    ...
```

### Routers

Automatically generate URL patterns from ViewSets:

```python
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register(r"snippets", views.SnippetViewSet, basename="snippet")
router.register(r"users", views.UserViewSet, basename="user")

urlpatterns = [
    path("", include(router.urls)),
]
```

The `DefaultRouter` also creates the API root view automatically.

### Trade-offs: Views vs ViewSets

| Views | ViewSets |
|-------|----------|
| More explicit | More concise |
| Full control | Convention-based |
| More code | Less code |
| Flexible URLs | Auto-generated URLs |

---

## Key Concepts Extracted

- [[serialization]] - Converting model instances to/from JSON
- [[deserialization]] - Parsing JSON into model instances
- [[serializer]] - DRF class for data conversion
- [[modelserializer]] - Auto-generating serializers from models
- [[request-object]] - DRF's extended request with `.data`
- [[response-object]] - Content-negotiated responses
- [[content-negotiation]] - Selecting response format based on client
- [[api-view-decorator]] - Wrapping function views for DRF
- [[class-based-views]] - APIView and generic views
- [[mixins]] - Reusable behavior components
- [[authentication]] - Verifying user identity
- [[permissions]] - Controlling access to API endpoints
- [[object-level-permissions]] - Per-instance access control
- [[hyperlinked-api]] - Using URLs for relationships
- [[pagination]] - Splitting large result sets
- [[viewsets]] - Combined CRUD operations
- [[routers]] - Automatic URL generation
- [[browsable-api]] - HTML interface for API exploration
- [[content-renderer]] - Converting responses to different formats

## Relations

- Part of [[web-development]] domain
- Builds on [[django]] ORM concepts
- Related to [[rest-api-design]]
- See also: [[django-models]], [[python-web-frameworks]]
