---
title: VideoPlayerSurfaceController — SDK видеоплеера {{ video-full-name }} для Flutter
description: Контроллер плеера без встроенных элементов управления.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Surface/VideoPlayerSurfaceController.md
    type: text/markdown
    title: Markdown version
---

# VideoPlayerSurfaceController

```dart
class VideoPlayerSurfaceController extends VideoPlayerController
```

Контроллер плеера без встроенных элементов управления.


## Содержание {#contents}

* [Описание](#discussion)
* [Конструкторы](#constructors)
* [Методы](#methods)
* [Пример](#examples)
* [Полезные ссылки](#see-also)


## Описание {#discussion}

Передайте контроллер виджету [VideoPlayerSurface](./VideoPlayerSurface.md). Для управления воспроизведением и режимом «Картинка в картинке» используйте методы базового класса [VideoPlayerController](../VideoPlayerController.md#methods).


## Конструкторы {#constructors}

```dart
VideoPlayerSurfaceController.environment(TelemetryEnvironment environment)
```

Создает контроллер с заданными [настройками телеметрии](../Models/TelemetryEnvironment.md).


## Методы {#methods}

```dart
Future<void> dispose()
```

Освобождает ресурсы плеера и поверхности для вывода видео.

После вызова `dispose()` использовать контроллер повторно нельзя.


## Пример {#examples}

Чтобы одной кнопкой запускать и приостанавливать видео, проверяйте свойство `player.value.isPlaying`. Вызывайте функцию `togglePlayback` после завершения `initialize()` и `setSource()`.

```dart
Future<void> togglePlayback(VideoPlayerSurfaceController player) {
  return player.value.isPlaying ? player.pause() : player.play();
}
```

В [примере настройки кнопки](../../flutter-sdk.md#custom-controls) значок меняется в зависимости от состояния плеера.


#### Полезные ссылки {#see-also}

* [TelemetryEnvironment](../Models/TelemetryEnvironment.md)
* [VideoPlayerController](../VideoPlayerController.md)
