---
title: VideoPlayerController — SDK видеоплеера {{ video-full-name }} для Flutter
description: Контроллер для управления воспроизведением видео и отслеживания состояния плеера.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/VideoPlayerController.md
    type: text/markdown
    title: Markdown version
---

# VideoPlayerController

```dart
class VideoPlayerController extends ValueNotifier<VideoPlayerValue>
```

Контроллер для управления воспроизведением видео и отслеживания состояния плеера.


## Содержание {#contents}

* [Описание](#discussion)
* [Свойства](#properties)
* [Конструкторы](#constructors)
* [Методы](#methods)
* [Отслеживание ошибок воспроизведения](#examples)
* [Полезные ссылки](#see-also)


## Описание {#discussion}

Чтобы вывести видео на экран, выберите контроллер и соответствующий ему виджет:

* [VideoPlayerSkinController](./Skin/VideoPlayerSkinController.md) и [VideoPlayerSkin](./Skin/VideoPlayerSkin.md) — для плеера со встроенными элементами управления.
* [VideoPlayerSurfaceController](./Surface/VideoPlayerSurfaceController.md) и [VideoPlayerSurface](./Surface/VideoPlayerSurface.md) — для плеера без встроенных элементов управления.

Оба контроллера наследуют методы `VideoPlayerController`. Чтобы [запустить видео](../flutter-sdk.md#play-video), выполните следующие действия:

1. Создайте выбранный контроллер с помощью конструктора `environment`.
1. Вызовите `initialize()` и дождитесь завершения инициализации.
1. Передайте ссылку на видео и параметры воспроизведения в `setSource()` и дождитесь завершения вызова.
1. Передайте контроллер виджету плеера. Если автозапуск выключен, вызовите `play()`.

Когда плеер больше не нужен, вызовите `dispose()`.


### Настройка режима «Картинка в картинке» на Android {#detail-1}

Чтобы приложение реагировало на переходы в режим «Картинка в картинке» (Picture-in-Picture, PiP):

1. В файле `AndroidManifest.xml` для нужного элемента `<activity>` укажите `android:supportsPictureInPicture="true"`
   и добавьте `screenSize|smallestScreenSize|screenLayout|orientation` в `android:configChanges`.

1. Переопределите метод `Activity.onPictureInPictureModeChanged` и вызовите в нем
   `PipModeNotifier.notifyPipModeChanged(isInPictureInPictureMode)`.

Без вызова `notifyPipModeChanged` приложение не получит уведомление о переходе в режим PiP через поток [pictureInPictureChanges](#properties). Настройка показана в классе `MainActivity` в [примере приложения](../flutter-sdk.md#example).


### Настройка режима «Картинка в картинке» на iOS {#pip-ios}

1. В Xcode выберите целевое приложение и откройте вкладку **Signing & Capabilities**.
1. Нажмите **+ Capability** и добавьте **Background Modes**.
1. В блоке **Background Modes** выберите **Audio, AirPlay, and Picture in Picture**.
1. В коде приложения задайте для `AVAudioSession` категорию `.playback` и активируйте аудиосессию.

Настройка аудиосессии показана в файле `ios/Runner/AppDelegate.swift` в [примере приложения](../flutter-sdk.md#example).


## Свойства {#properties}

#|
|| **Имя** | **Тип** | **Описание** ||
|| `value` | [VideoPlayerValue](./Models/VideoPlayerValue.md) | Текущее состояние плеера. Чтобы отслеживать изменения, вызовите `addListener` или используйте виджет `ValueListenableBuilder`. ||
|| `playerId` | `String?` | Уникальный идентификатор экземпляра плеера. `null` до инициализации. ||
|| `pictureInPictureChanges` | `Stream<bool>` | При входе в режим PiP поток передает `true`, при выходе — `false`. Подпишитесь на поток после инициализации плеера. ||
|#


## Конструкторы {#constructors}

```dart
VideoPlayerController.environment(TelemetryEnvironment environment)
```

Создает контроллер с заданными [настройками телеметрии](./Models/TelemetryEnvironment.md).


## Методы {#methods}

### Инициализация и выбор источника {#source}

```dart
Future<void> initialize()
```

Инициализирует плеер. Дождитесь завершения вызова, прежде чем передавать ссылку на видео в `setSource()`.

```dart
Future<void> setSource(Uri url, PlaybackConfig config)
```

Задает источник видео и параметры воспроизведения.

Плеер может сообщить об ошибке загрузки после завершения вызова. Чтобы [отслеживать ошибки](#examples), проверяйте `value.hasError`. Описание ошибки доступно в `value.errorDescription`.

#|
|| **Параметр** | **Тип** | **Описание** ||
|| `url` | `Uri` | [Прямая ссылка на видео](../../operations/video/get-link.md). ||
|| `config` | [PlaybackConfig](./Models/PlaybackConfig.md) | Параметры воспроизведения. ||
|#


### Управление воспроизведением {#playback}

```dart
Future<void> play()
```

Запускает воспроизведение.

```dart
Future<void> pause()
```

Ставит воспроизведение на паузу.

```dart
Future<void> seekTo(Duration position)
```

Перемещает позицию воспроизведения к отметке `position`. На Android точка отсчета зависит от [типа контента](./Models/VideoType.md):

* Для `vod` и `event` укажите время от начала видео или трансляции.
* Для `live` укажите время от начала эпохи Unix (1 января 1970 года, 00:00 UTC).

Чтобы узнать, какие участки доступны для перемотки, вызовите [getSeekableTimeRanges()](#timeline).


### Звук и громкость {#volume}

```dart
Future<void> setMute(bool isMuted)
```

Включает или отключает звук.

#|
|| **Параметр** | **Тип** | **Описание** ||
|| `isMuted` | `bool` | `true` — отключить звук, `false` — включить. ||
|#

```dart
Future<void> setVolume(double volume)
```

Устанавливает уровень громкости.

#|
|| **Параметр** | **Тип** | **Описание** ||
|| `volume` | `double` | Уровень громкости от `0.0` до `1.0`. ||
|#

```dart
Future<double> getVolume()
```

Возвращает текущий уровень громкости от `0.0` до `1.0`. Это значение также доступно в [VideoPlayerValue.volume](./Models/VideoPlayerValue.md#properties).


### Скорость воспроизведения {#speed}

```dart
Future<bool> canSetPlaybackSpeed(PlaybackSpeed speed)
```

На iOS возвращает `true`, если плеер поддерживает указанную [скорость воспроизведения](./Models/PlaybackSpeed.md).

На Android в версии плагина `0.1.0` метод возвращает `true` при любом неотрицательном значении `speed.rate`. Это не гарантирует, что плеер применит выбранную скорость.

```dart
Future<void> setPlaybackSpeed(PlaybackSpeed speed)
```

Задает скорость воспроизведения. Передайте `PlaybackSpeed` с положительным коэффициентом `rate`. Чтобы приостановить воспроизведение, вызовите `pause()`.


### Длительность, позиция и диапазоны времени {#timeline}

```dart
Future<Duration> getDuration()
```

Возвращает длительность видео. Она также доступна в [VideoPlayerValue.duration](./Models/VideoPlayerValue.md#properties). У прямой трансляции (`live`) длительность заранее неизвестна.

```dart
Future<Duration> getCurrentTime()
```

Возвращает текущую позицию воспроизведения. Она также доступна в [VideoPlayerValue.position](./Models/VideoPlayerValue.md#properties). На Android точка отсчета та же, что и у [seekTo()](#playback).

```dart
Future<List<DurationRange>> getBufferedTimeRanges()
```

Возвращает список [диапазонов времени](./Models/DurationRange.md), для которых плеер уже загрузил данные в буфер. Список также доступен в [VideoPlayerValue.buffered](./Models/VideoPlayerValue.md#properties).

```dart
Future<List<DurationRange>> getSeekableTimeRanges()
```

Возвращает список диапазонов времени, доступных для перемотки.


### Тип контента и сессия воспроизведения {#content}

```dart
Future<VideoType> getVideoType()
```

Возвращает [тип видеоконтента](./Models/VideoType.md). Если тип еще не определен, возвращает `VideoType.unknown`.

```dart
Future<String?> getVideoSessionID()
```

Возвращает идентификатор текущей сессии воспроизведения или `null`, если сессия недоступна.


### Режим «Картинка в картинке» {#pip}

Перед использованием режима PiP настройте приложение для [Android](#detail-1) или [iOS](#pip-ios).

```dart
Future<void> setAutoPictureInPicture(bool isEnabled)
```

Включает или отключает автоматический переход в режим PiP.

#|
|| **Параметр** | **Тип** | **Описание** ||
|| `isEnabled` | `bool` | `true` — включить автоматический переход в режим PiP, `false` — отключить. ||
|#

```dart
Future<void> enterPipMode()
```

Запрашивает переход в режим PiP.

Вызовите метод у [VideoPlayerSkinController](./Skin/VideoPlayerSkinController.md) или [VideoPlayerSurfaceController](./Surface/VideoPlayerSurfaceController.md) после того,
как соответствующий виджет создаст нативное представление плеера.
Если вызвать метод раньше или использовать базовый `VideoPlayerController`, плеер проигнорирует запрос.


### Освобождение ресурсов {#dispose}

```dart
Future<void> dispose()
```

Освобождает ресурсы плеера. После вызова `dispose()` использовать контроллер повторно нельзя.


## Отслеживание ошибок воспроизведения {#examples}

Чтобы вывести описание ошибки в журнал отладки, добавьте обработчик в [пример запуска видео](../flutter-sdk.md#play-video). В методе `_openVideo()` перед вызовом `player.setSource()` вставьте код:

```dart
player.addListener(() {
  final value = player.value;
  if (value.hasError) debugPrint('Ошибка: ${value.errorDescription}');
});
```


#### Полезные ссылки {#see-also}

* [DurationRange](./Models/DurationRange.md)
* [PlaybackConfig](./Models/PlaybackConfig.md)
* [PlaybackSpeed](./Models/PlaybackSpeed.md)
* [TelemetryEnvironment](./Models/TelemetryEnvironment.md)
* [VideoPlayerValue](./Models/VideoPlayerValue.md)
* [VideoType](./Models/VideoType.md)
