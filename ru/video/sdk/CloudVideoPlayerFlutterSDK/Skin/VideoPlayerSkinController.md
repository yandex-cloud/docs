---
title: VideoPlayerSkinController — SDK видеоплеера {{ video-full-name }} для Flutter
description: Контроллер плеера со встроенными элементами управления.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Skin/VideoPlayerSkinController.md
    type: text/markdown
    title: Markdown version
---

# VideoPlayerSkinController

```dart
class VideoPlayerSkinController extends VideoPlayerController
```

Контроллер плеера со встроенными элементами управления.


## Содержание {#contents}

* [Описание](#discussion)
* [Конструкторы](#constructors)
* [Методы](#methods)
* [Пример](#examples)
* [Полезные ссылки](#see-also)


## Описание {#discussion}

Передайте контроллер виджету [VideoPlayerSkin](./VideoPlayerSkin.md). Для управления воспроизведением и режимом «Картинка в картинке» используйте методы базового класса [VideoPlayerController](../VideoPlayerController.md#methods).


## Конструкторы {#constructors}

```dart
VideoPlayerSkinController.environment(TelemetryEnvironment environment)
```

Создает контроллер с заданными [настройками телеметрии](../Models/TelemetryEnvironment.md).


## Методы {#methods}

```dart
Future<void> setupLogo(ImageProvider provider)
```

Устанавливает логотип поверх плеера.

Если виджет еще не появился на экране, плеер покажет логотип вместе с виджетом.

#|
|| **Параметр** | **Тип** | **Описание** ||
|| `provider` | `ImageProvider` | Источник изображения логотипа. ||
|#

```dart
Future<void> dispose()
```

Освобождает ресурсы плеера и встроенных элементов управления.

После вызова `dispose()` использовать контроллер повторно нельзя.

```dart
Future<void> setFullScreen(bool isFullScreen)
```

Переключает полноэкранный режим плеера на Android.

Вызывайте метод после того, как виджет [VideoPlayerSkin](./VideoPlayerSkin.md) создаст нативное представление плеера.
На iOS вызов метода не меняет режим.

#|
|| **Параметр** | **Тип** | **Описание** ||
|| `isFullScreen` | `bool` | `true` для перехода в полноэкранный режим, `false` для выхода из него. ||
|#


## Пример {#examples}

Чтобы показать логотип в [примере со встроенными элементами управления](../../flutter-sdk.md#play-video), сохраните изображение в файле `assets/logo.png` и укажите путь к нему в разделе `flutter` → `assets` файла `pubspec.yaml`.

В методе `_openVideo()` перед вызовом `player.setSource()` вставьте код:

```dart
await player.setupLogo(const AssetImage('assets/logo.png'));
if (!mounted) return;
```


#### Полезные ссылки {#see-also}

* [TelemetryEnvironment](../Models/TelemetryEnvironment.md)
* [VideoPlayerController](../VideoPlayerController.md)
