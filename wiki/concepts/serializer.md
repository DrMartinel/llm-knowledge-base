---
title: "Serializer"
domain: webdev
tags: [django, rest-api, python, serialization]
created: 2026-04-06
updated: 2026-04-06
source: "Django REST Framework Tutorial"
confidence: high
---

# Serializer

A **Serializer** in Django REST Framework (DRF) converts complex data types (like Django model instances or querysets) into native Python datatypes that can then be rendered into JSON, XML, or other content types. The reverse process is called **deserialization**.

## Basic Serializer

A basic serializer explicitly defines fields and implements `create()` and `update()` methods:

```python
from rest_framework import serializers

class SnippetSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    title = serializers.CharField(required=False, allow_blank=True, max_length=100)
    code = serializers.CharField(style={"base_template": "textarea.html"})
    linenos = serializers.BooleanField(required=False)
    language = serializers.ChoiceField(choices=LANGUAGE_CHOICES, default="python")
    style = serializers.ChoiceField(choices=STYLE_CHOICES, default="friendly")

    def create(self, validated_data):
        return Snippet.objects.create(**validated_data)

    def update(self, instance, validated_data):
        instance.title = validated_data.get("title", instance.title)
        instance.code = validated_data.get("code", instance.code)
        instance.linenos = validated_data.get("linenos", instance.linenos)
        instance.language = validated_data.get("language", instance.language)
        instance.style = validated_data.get("style", instance.style)
        instance.save()
        return instance
```

## ModelSerializer

`ModelSerializer` is a shortcut that automatically generates fields from a Django model:

```python
class SnippetSerializer(serializers.ModelSerializer):
    class Meta:
        model = Snippet
        fields = ["id", "title", "code", "linenos", "language", "style"]
```

What `ModelSerializer` provides:
- An automatically determined set of fields
- Simple default implementations for `create()` and `update()` methods

## Serialization Workflow

```python
# Model instance → Python datatypes
serializer = SnippetSerializer(snippet)
serializer.data  # {'id': 1, 'title': '', 'code': '...', ...}

# Python datatypes → JSON
from rest_framework.renderers import JSONRenderer
content = JSONRenderer().render(serializer.data)

# JSON → Python datatypes (deserialization)
from rest_framework.parsers import JSONParser
import io
stream = io.BytesIO(content)
data = JSONParser().parse(stream)

# Python datatypes → Model instance
serializer = SnippetSerializer(data=data)
serializer.is_valid()  # True
serializer.save()
```

## Serializing Multiple Objects

Add `many=True` to serialize a queryset:

```python
serializer = SnippetSerializer(Snippet.objects.all(), many=True)
serializer.data  # [{'id': 1, ...}, {'id': 2, ...}, ...]
```

## Common Field Types

| Field | Description |
|-------|-------------|
| `IntegerField` | Integer value |
| `CharField` | Text string |
| `BooleanField` | True/False |
| `ChoiceField` | Value from predefined choices |
| `ReadOnlyField` | Read-only, always computed |
| `PrimaryKeyRelatedField` | Relationship as PK |
| `HyperlinkedRelatedField` | Relationship as URL |
| `HyperlinkedIdentityField` | Object's own URL |

## Field Options

- `required` - Whether the field must be provided
- `allow_blank` - Whether empty strings are valid
- `max_length` - Maximum string length
- `default` - Default value
- `read_only` - Field cannot be modified
- `style` - Controls HTML rendering in browsable API

## HyperlinkedModelSerializer

For hyperlinked APIs, use `HyperlinkedModelSerializer`:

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

Differences from `ModelSerializer`:
- Does not include `id` by default
- Includes a `url` field using `HyperlinkedIdentityField`
- Relationships use `HyperlinkedRelatedField` instead of `PrimaryKeyRelatedField`

## Important: Context for Hyperlinked Serializers

When manually instantiating serializers that use hyperlinked fields, pass the request context:

```python
serializer = SnippetSerializer(snippet, context={"request": request})
```

Without context, the serializer cannot build absolute URLs.

## See Also

- [[deserialization]]
- [[modelserializer]]
- [[hyperlinked-api]]
- [[content-renderer]]
