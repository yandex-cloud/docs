---
title: PlaybackConfig — SDK видеоплеера {{ video-full-name }} для Flutter
description: Параметры воспроизведения видео.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Models/PlaybackConfig.md
    type: text/markdown
    title: Markdown version
---

# PlaybackConfig

```dart
class PlaybackConfig
```

Параметры воспроизведения видео.


## Содержание {#contents}

* [Описание](#discussion)
* [Свойства](#properties)
* [Конструкторы](#constructors)
* [Пример](#examples)


## Описание {#discussion}

Передайте параметры вторым аргументом метода [VideoPlayerController.setSource](../VideoPlayerController.md#source).
По умолчанию автозапуск отключен, звук включен, а начальная позиция равна нулю.


## Свойства {#properties}

#|
|| **Имя** | **Тип** | **По умолчанию** | **Описание** ||
|| `autoplay` | `bool` | `false` | Если указано `true`, плеер запускает видео автоматически. ||
|| `isMuted` | `bool` | `false` | Если указано `true`, плеер запускает видео без звука. ||
|| `startPosition` | `Duration` | `Duration.zero` | Начальная позиция воспроизведения. ||
|#


## Конструкторы {#constructors}

```dart
const PlaybackConfig({
  bool autoplay = false,
  bool isMuted = false,
  Duration startPosition = Duration.zero,
})
```


## Пример {#examples}

Плеер автоматически запускает видео без звука с отметки 30 секунд. В примере `player` — инициализированный контроллер, а `url` — объект `Uri` с прямой ссылкой на видео.

```dart
const config = PlaybackConfig(
  autoplay: true,
  isMuted: true,
  startPosition: Duration(seconds: 30),
);
await player.setSource(url, config);
```
