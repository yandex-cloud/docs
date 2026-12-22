---
title: VideoPlayerValue — SDK видеоплеера {{ video-full-name }} для Flutter
description: Состояние видеоплеера в определенный момент времени.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Models/VideoPlayerValue.md
    type: text/markdown
    title: Markdown version
---

# VideoPlayerValue

```dart
class VideoPlayerValue
```

Состояние видеоплеера в определенный момент времени.


## Содержание {#contents}

* [Описание](#discussion)
* [Свойства](#properties)
* [Конструкторы](#constructors)
* [Методы](#methods)
* [Пример](#examples)
* [Полезные ссылки](#see-also)


## Описание {#discussion}

Текущее состояние доступно в свойстве `value` контроллера [VideoPlayerController](../VideoPlayerController.md).
Чтобы отслеживать изменения, вызовите `addListener` или добавьте `ValueListenableBuilder` в дерево виджетов.

Чтобы управлять воспроизведением, вызывайте методы контроллера. Например, `controller.pause()` приостанавливает видео, а `controller.value.pause()` только возвращает копию состояния с признаком паузы.

{% note warning %}

До завершения инициализации плеера проверяйте только `isInitialized` и `hasError`.
Остальные поля содержат значения по умолчанию.

{% endnote %}


## Свойства {#properties}

#|
|| **Имя** | **Тип** | **Описание** ||
|| `duration` | `Duration` | Длительность видео. ||
|| `position` | `Duration` | Текущая позиция воспроизведения. На Android [точка отсчета](../VideoPlayerController.md#playback) зависит от типа контента. ||
|| `buffered` | `List<DurationRange>` | Диапазоны времени, для которых плеер уже загрузил данные в буфер. ||
|| `isInitialized` | `bool` | `true`, если плеер инициализирован. ||
|| `isPlaying` | `bool` | `true`, если плеер воспроизводит видео. ||
|| `isLooping` | `bool` | Признак циклического воспроизведения. В версии плагина `0.1.0` всегда равен `false`. ||
|| `isBuffering` | `bool` | `true`, если плеер загружает данные в буфер. ||
|| `isMuted` | `bool` | `true`, если звук отключен. ||
|| `volume` | `double` | Текущий уровень громкости от `0.0` до `1.0`. ||
|| `playbackSpeed` | [PlaybackSpeed](./PlaybackSpeed.md) | Текущая скорость воспроизведения. ||
|| `errorDescription` | `String?` | Описание ошибки воспроизведения. Если ошибок нет, значение равно `null`. ||
|| `isCompleted` | `bool` | `true`, если воспроизведение завершилось. ||
|| `hasError` | `bool` | `true`, если значение `errorDescription` отличается от `null`. ||
|#


## Конструкторы {#constructors}

```dart
factory VideoPlayerValue.uninitialized()
```

Создает состояние плеера до инициализации.

```dart
factory VideoPlayerValue.initialized()
```

Создает начальное состояние плеера после инициализации.


## Методы {#methods}

Каждый метод возвращает новый объект `VideoPlayerValue`. Исходный объект остается без изменений.

#|
|| **Метод** | **Состояние плеера в новом объекте** ||
|| `play()` | Видео воспроизводится. Значение `isPlaying` равно `true`, а `isBuffering` и `isCompleted` — `false`. ||
|| `pause()` | Воспроизведение приостановлено. Значения `isPlaying` и `isBuffering` равны `false`. ||
|| `buffering()` | Идет буферизация. Значение `isBuffering` равно `true`, а `isPlaying` — `false`. ||
|| `completed()` | Воспроизведение завершено. Значение `isCompleted` равно `true`, а `isPlaying` и `isBuffering` — `false`. ||
|| `fatal()` | Произошла критическая ошибка. Сохраняются только значения `isInitialized` и `errorDescription`. Остальные свойства принимают значения по умолчанию. ||
|#

Методы с префиксом `with` возвращают копию состояния, в которой только одно свойство получает переданное значение:

#|
|| **Метод** | **Свойство** ||
|| `withPosition(Duration position)` | `position` ||
|| `withDuration(Duration duration)` | `duration` ||
|| `withBuffered(List<DurationRange> buffered)` | `buffered` ||
|| `withMuted(bool isMuted)` | `isMuted` ||
|| `withVolume(double volume)` | `volume` (от `0.0` до `1.0`) ||
|| `withPlaybackSpeed(PlaybackSpeed speed)` | `playbackSpeed` ||
|#


## Пример {#examples}

```dart
ValueListenableBuilder<VideoPlayerValue>(
  valueListenable: controller,
  builder: (context, value, child) {
    if (value.hasError) {
      return Text('Ошибка: ${value.errorDescription}');
    }
    if (!value.isInitialized) {
      return const CircularProgressIndicator();
    }
    return Text('${value.position} / ${value.duration}');
  },
);
```


#### Полезные ссылки {#see-also}

* [DurationRange](./DurationRange.md)
* [PlaybackSpeed](./PlaybackSpeed.md)
