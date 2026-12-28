---
title: PositionRange в SDK видеоплеера для Android
description: Задает диапазон позиций воспроизведения. Обе границы входят в диапазон.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/PositionRange.md
    type: text/markdown
    title: Markdown version
---

# PositionRange

Задает диапазон позиций воспроизведения. Обе границы входят в диапазон.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.video.PositionRange`.

```kotlin
class PositionRange
```


## Создание {#create}

```kotlin
fun PositionRange(startPosition: Long, endPosition: Long, builderAction: PositionRange.Builder.() -> Unit = {}): PositionRange
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val startPosition: Long` | Начало диапазона в миллисекундах ||
|| `val endPosition: Long` | Конец диапазона в миллисекундах ||
|#

Для `VOD` отсчет идет от начала видео, для `EVENT` — от начала трансляции, для `LIVE` — от начала эпохи Unix.

Метод `getSeekableRange()` возвращает диапазон перемотки, а `getBufferedRange()` — загруженный участок. Оба метода могут вернуть `null`.


## PositionRange.Builder {#builder}

```kotlin
class Builder(var startPosition: Long, var endPosition: Long)
fun build(): PositionRange
fun setEndPosition(endPosition: Long): PositionRange.Builder
fun setStartPosition(startPosition: Long): PositionRange.Builder
var endPosition: Long
var startPosition: Long
```


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
