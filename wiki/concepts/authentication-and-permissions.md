---
title: "Authentication and Permissions"
domain: webdev
tags: [django, rest-api, security, authentication]
created: 2026-04-06
updated: 2026-04-06
source: "Django REST Framework Tutorial"
confidence: high
---

# Authentication and Permissions

Django REST Framework provides a flexible system for **authentication** (verifying who a user is) and **permissions** (controlling what they can do).

## Authentication vs Permissions

- **Authentication** - Determines if a request is authenticated (who the user is)
- **Permissions** - Determines if an authenticated user has access to a specific resource

## Authentication Classes

DRF includes several built-in authentication classes:

| Class | Description |
|-------|-------------|
| `SessionAuthentication` | Uses Django's session framework (for browser clients) |
| `BasicAuthentication` | HTTP Basic Auth (for testing) |
| `TokenAuthentication` | Token-based authentication (for API clients) |

Default authentication (if not specified):
```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.BasicAuthentication",
    ],
}
```

## Permission Classes

### Built-in Permissions

| Permission | Behavior |
|------------|----------|
| `AllowAny` | Unrestricted access |
| `IsAuthenticated` | Only authenticated users |
| `IsAuthenticatedOrReadOnly` | Auth: read-write, Anonymous: read-only |
| `DjangoModelPermissions` | Tied to Django's model permissions |
| `DjangoObjectPermissions` | Tied to Django's object-level permissions |

### Using Permissions

Apply at the class level:

```python
from rest_framework import permissions

class SnippetList(generics.ListCreateAPIView):
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
```

## Custom Permissions

Create custom permissions by extending `BasePermission`:

```python
from rest_framework import permissions

class IsOwnerOrReadOnly(permissions.BasePermission):
    """
    Custom permission to only allow owners of an object to edit it.
    """

    def has_object_permission(self, request, view, obj):
        # Read permissions are allowed to any request
        if request.method in permissions.SAFE_METHODS:
            return True
        # Write permissions are only allowed to the owner
        return obj.owner == request.user
```

### Permission Methods

| Method | Purpose |
|--------|---------|
| `has_permission(request, view)` | Check if request is allowed (object-agnostic) |
| `has_object_permission(request, view, obj)` | Check if request is allowed for specific object |

`SAFE_METHODS` = `('GET', 'HEAD', 'OPTIONS')`

## Combining Permissions

Multiple permissions can be combined in a list:

```python
permission_classes = [
    permissions.IsAuthenticatedOrReadOnly,
    IsOwnerOrReadOnly,
]
```

All permissions must pass for access to be granted.

## Object-Level Permissions

Object-level permissions check access to specific instances:

```python
class SnippetDetail(generics.RetrieveUpdateDestroyAPIView):
    permission_classes = [permissions.IsAuthenticatedOrReadOnly, IsOwnerOrReadOnly]
    queryset = Snippet.objects.all()
    serializer_class = SnippetSerializer
```

## Associating Objects with Users

To enable object-level permissions, associate objects with users:

```python
# Model
class Snippet(models.Model):
    owner = models.ForeignKey(User, related_name="snippets", on_delete=models.CASCADE)

# View
class SnippetList(generics.ListCreateAPIView):
    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)

# Serializer - display owner username (read-only)
class SnippetSerializer(serializers.ModelSerializer):
    owner = serializers.ReadOnlyField(source="owner.username")
```

## Session Authentication Setup

For the browsable API, add login URLs:

```python
urlpatterns += [
    path("api-auth/", include("rest_framework.urls")),
]
```

## Testing Authentication

### Browser (Session Auth)
Navigate to the browsable API and log in via the web interface.

### Command Line (Basic Auth)
```bash
# Without auth - will fail for write operations
http POST http://127.0.0.1:8000/snippets/ code="print(123)"
# {"detail": "Authentication credentials were not provided."}

# With auth
http -a admin:password123 POST http://127.0.0.1:8000/snippets/ code="print(789)"
```

## Global Settings

Configure default authentication and permissions globally:

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.TokenAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

## See Also

- [[object-level-permissions]]
- [[session-authentication]]
- [[token-authentication]]
- [[security]]
