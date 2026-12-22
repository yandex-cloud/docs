---
title: HTTPMethod — SDK видеоплеера {{ video-full-name }} для Flutter
description: HTTP-методы для выполнения запросов.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Models/HTTPMethod.md
    type: text/markdown
    title: Markdown version
---

# HTTPMethod

```dart
enum HTTPMethod
```

HTTP-методы, которые можно указать в параметре `method` при [настройке эндпоинта телеметрии](./TelemetryEndpoint.md#discussion). В версии плагина `0.1.0` этот параметр применяется только на iOS.


## Значения {#values}

#|
|| **Значение** | **Описание** ||
|| `get` | Метод GET для получения данных. ||
|| `post` | Метод POST для отправки данных. ||
|| `put` | Метод PUT для полного обновления ресурса. ||
|| `patch` | Метод PATCH для частичного обновления ресурса. ||
|| `delete` | Метод DELETE для удаления ресурса. ||
|| `head` | Метод HEAD для получения заголовков без тела ответа. ||
|| `options` | Метод OPTIONS для получения поддерживаемых методов. ||
|#
