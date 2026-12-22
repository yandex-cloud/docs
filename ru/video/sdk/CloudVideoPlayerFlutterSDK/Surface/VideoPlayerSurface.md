---
title: VideoPlayerSurface — SDK видеоплеера {{ video-full-name }} для Flutter
description: Виджет видеоплеера без встроенных элементов управления.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Surface/VideoPlayerSurface.md
    type: text/markdown
    title: Markdown version
---

# VideoPlayerSurface

```dart
class VideoPlayerSurface extends StatelessWidget
```

Виджет видеоплеера без встроенных элементов управления.


## Описание {#discussion}

Для управления воспроизведением используйте [VideoPlayerSurfaceController](./VideoPlayerSurfaceController.md). Чтобы разместить кнопки поверх видео, добавьте в `Stack` сначала `VideoPlayerSurface`, а затем кнопки.


## Пример {#examples}

В примере `player` — контроллер `VideoPlayerSurfaceController`. Дождитесь завершения вызовов `player.initialize()` и `player.setSource()`, затем передайте контроллер виджету. Кнопка в центре плеера запускает видео.

```dart
Stack(
  fit: StackFit.expand,
  children: [
    VideoPlayerSurface(player),
    Center(
      child: IconButton.filled(
        tooltip: 'Воспроизвести',
        icon: const Icon(Icons.play_arrow),
        onPressed: player.play,
      ),
    ),
  ],
)
```

В [инструкции по настройке элементов управления](../../flutter-sdk.md#custom-controls) показано, как переключать кнопку между воспроизведением и паузой.
