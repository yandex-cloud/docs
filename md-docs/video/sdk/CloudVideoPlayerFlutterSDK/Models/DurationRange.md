[Документация Yandex Cloud](../../../../index.md) > [Yandex Cloud Video](../../../index.md) > Видеоплеер > [SDK](../../index.md) > Flutter > Справочник API > Модели > DurationRange

# DurationRange

```dart
class DurationRange
```

Временной диапазон видео.


## Содержание {#contents}

* [Описание](#discussion)
* [Свойства](#properties)
* [Конструкторы](#constructors)


## Описание {#discussion}

Метод [getBufferedTimeRanges()](../VideoPlayerController.md#timeline) возвращает диапазоны времени, для которых плеер уже загрузил данные в буфер, а `getSeekableTimeRanges()` — диапазоны, доступные для перемотки.


## Свойства {#properties}

#|
|| **Имя** | **Тип** | **Описание** ||
|| `from` | `Duration` | Начало диапазона. ||
|| `to` | `Duration` | Конец диапазона. ||
|#


## Конструкторы {#constructors}

```dart
const DurationRange({required Duration from, required Duration to})
```