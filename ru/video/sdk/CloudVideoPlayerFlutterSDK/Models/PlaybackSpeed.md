---
title: PlaybackSpeed — SDK видеоплеера {{ video-full-name }} для Flutter
description: Скорость воспроизведения видео.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Models/PlaybackSpeed.md
    type: text/markdown
    title: Markdown version
---

# PlaybackSpeed

```dart
class PlaybackSpeed
```

Скорость воспроизведения видео.


## Содержание {#contents}

* [Описание](#discussion)
* [Свойства](#properties)
* [Конструкторы](#constructors)
* [Методы](#methods)


## Описание {#discussion}

Выберите стандартную скорость из списка `PlaybackSpeed.allCases` или задайте положительный коэффициент `rate` в конструкторе. Передайте полученный объект в [setPlaybackSpeed()](../VideoPlayerController.md#speed).

Чтобы приостановить воспроизведение, вызовите [pause()](../VideoPlayerController.md#playback).


## Свойства {#properties}

#|
|| **Имя** | **Тип** | **Описание** ||
|| `rate` | `double` | Коэффициент скорости воспроизведения. Значение `1.0` соответствует обычной скорости. ||
|| `PlaybackSpeed.paused` | `PlaybackSpeed` | Пауза (`rate` равен `0`). ||
|| `PlaybackSpeed.x025` | `PlaybackSpeed` | Скорость 0,25×. ||
|| `PlaybackSpeed.x050` | `PlaybackSpeed` | Скорость 0,5×. ||
|| `PlaybackSpeed.x075` | `PlaybackSpeed` | Скорость 0,75×. ||
|| `PlaybackSpeed.x100` | `PlaybackSpeed` | Обычная скорость 1×. ||
|| `PlaybackSpeed.x125` | `PlaybackSpeed` | Скорость 1,25×. ||
|| `PlaybackSpeed.x150` | `PlaybackSpeed` | Скорость 1,5×. ||
|| `PlaybackSpeed.x175` | `PlaybackSpeed` | Скорость 1,75×. ||
|| `PlaybackSpeed.x200` | `PlaybackSpeed` | Скорость 2×. ||
|| `PlaybackSpeed.allCases` | `List<PlaybackSpeed>` | Список всех стандартных скоростей воспроизведения, кроме `paused`. ||
|| `hashCode` | `int` | Хеш-код на основе коэффициента скорости. ||
|#


## Конструкторы {#constructors}

```dart
const PlaybackSpeed({required double rate})
```


## Методы {#methods}

```dart
bool operator ==(Object other)
```

Возвращает `true`, если `other` — объект `PlaybackSpeed` с таким же коэффициентом скорости.

```dart
String toString()
```

Возвращает строковое представление коэффициента скорости.
