---
title: VideoType — SDK видеоплеера {{ video-full-name }} для Flutter
description: Тип видеоконтента.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Models/VideoType.md
    type: text/markdown
    title: Markdown version
---

# VideoType

```dart
enum VideoType
```

Чтобы узнать тип видеоконтента, вызовите метод [getVideoType()](../VideoPlayerController.md#content).


## Значения {#values}

#|
|| **Значение** | **Описание** ||
|| `vod` | Видео по запросу (Video on Demand). ||
|| `live` | Прямая трансляция. ||
|| `event` | Событийная трансляция. ||
|| `unknown` | Тип контента не определен. ||
|#
