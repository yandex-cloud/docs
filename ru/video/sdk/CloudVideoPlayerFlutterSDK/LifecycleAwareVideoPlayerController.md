---
title: LifecycleAwareVideoPlayerController — SDK видеоплеера {{ video-full-name }} для Flutter
description: Виджет, который приостанавливает воспроизведение, когда приложение переходит в фоновый режим.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/LifecycleAwareVideoPlayerController.md
    type: text/markdown
    title: Markdown version
---

# LifecycleAwareVideoPlayerController

```dart
class LifecycleAwareVideoPlayerController extends StatefulWidget
```

Виджет, который приостанавливает воспроизведение, когда приложение переходит в фоновый режим.


## Описание {#discussion}

Оберните [VideoPlayerSurface](./Surface/VideoPlayerSurface.md) или [VideoPlayerSkin](./Skin/VideoPlayerSkin.md) в этот виджет и передайте ему тот же
[VideoPlayerController](./VideoPlayerController.md), что и плееру. Виджет реагирует на события `onHide` и `onShow`
с помощью `AppLifecycleListener`. Переход в состояние `inactive` сам по себе не прерывает воспроизведение.

При возврате в приложение плеер возобновляет воспроизведение, только если видео воспроизводилось
до сворачивания. Чтобы оставить видео на паузе, передайте `resumeOnForeground: false`.

Если вы [настроили режим «Картинка в картинке»](./VideoPlayerController.md#pip), отслеживайте его состояние через поток [pictureInPictureChanges](./VideoPlayerController.md#properties). Пока режим активен, передавайте `enabled: false`. Виджет перестанет автоматически приостанавливать и возобновлять воспроизведение.


## Пример {#examples}

```dart
LifecycleAwareVideoPlayerController(
  controller: _controller,
  child: VideoPlayerSurface(_controller),
);
```
