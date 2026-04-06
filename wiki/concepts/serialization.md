---
title: "Serialization"
domain: webdev
tags: [django, rest-api, python, data-processing]
created: 2026-04-06
updated: 2026-04-06
source: "Django REST Framework Tutorial"
confidence: high
---

# Serialization

**Serialization** is the process of converting complex data types (like Django model instances, querysets, or other Python objects) into simpler data formats that can be easily transmitted over a network, typically JSON or XML.

**Deserialization** is the reverse process - converting received data back into complex Python objects.

## The Serialization Process

```
Model Instance → Python Dict → JSON → Network → JSON → Python Dict → Model Instance
    (serialize)              (render)            (parse)    (deserialize)
```

## Step by Step

### 1. Model to Python Datatypes

```python
snippet = Snippet.objects.get(pk=1)
serializer = SnippetSerializer(snippet)
serializer.data
# {'id': 1, 'title': '', 'code': 'print("hello")\n', 'linenos': False, ...}
```

### 2. Python Datatypes to JSON

```python
from rest_framework.renderers import JSONRenderer

content = JSONRenderer().render(serializer.data)
# b'{"id":1,"title":"","code":"print(\\"hello\\")\\n",...}'
```

### 3. JSON to Python Datatypes (Deserialization)

```python
from rest_framework.parsers import JSONParser
import io

stream = io.BytesIO(content)
data = JSONParser().parse(stream)
# {'id': 1, 'title': '', 'code': 'print("hello")\n', ...}
```

### 4. Python Datatypes to Model Instance

```python
serializer = SnippetSerializer(data=data)
if serializer.is_valid():
    serializer.save()  # Creates new Snippet in database
```

## Serializing Multiple Objects

Use `many=True` for querysets:

```python
serializer = SnippetSerializer(Snippet.objects.all(), many=True)
serializer.data
# [{'id': 1, ...}, {'id': 2, ...}, {'id': 3, ...}]
```

## Where Serialization Happens

### In Views

```python
# List view
snippets = Snippet.objects.all()
serializer = SnippetSerializer(snippets, many=True)
return Response(serializer.data)  # Response handles final rendering

# Detail view
snippet = Snippet.objects.get(pk=pk)
serializer = SnippetSerializer(snippet)
return Response(serializer.data)
```

### In Deserialization

```python
serializer = SnippetSerializer(data=request.data)
if serializer.is_valid():
    serializer.save()
    return Response(serializer.data, status=201)
return Response(serializer.errors, status=400)
```

## Serializer Types

| Type | Use Case |
|------|----------|
| `Serializer` | Full control, explicit fields |
| `ModelSerializer` | Auto-fields from model |
| `HyperlinkedModelSerializer` | Hyperlinked relationships |
| `ListSerializer` | Multiple objects (auto-used with `many=True`) |

## Validation

During deserialization, data is validated:

```python
serializer = SnippetSerializer(data={"code": "", "language": "invalid"})
serializer.is_valid()  # Returns False
serializer.errors  # {'code': ['This field may not be blank.'], 'language': [...]}
```

## Why Serialization Matters

1. **API Communication** - Convert database objects to JSON for clients
2. **Validation** - Ensure incoming data meets requirements
3. **Security** - Control which fields are exposed
4. **Flexibility** - Different representations for different contexts

## See Also

- [[serializer]]
- [[deserialization]]
- [[content-renderer]]
- [[content-negotiation]]
