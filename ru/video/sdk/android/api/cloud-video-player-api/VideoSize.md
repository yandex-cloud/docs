---
title: VideoSize в SDK видеоплеера для Android
description: Описывает размеры и ориентацию видеокадра.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/VideoSize.md
    type: text/markdown
    title: Markdown version
---

# VideoSize

Описывает размеры и ориентацию видеокадра.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.video.VideoSize`.

```kotlin
class VideoSize
```


## Создание {#create}

```kotlin
fun VideoSize(builderAction: VideoSize.Builder.() -> Unit = {}): VideoSize
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val width: Int` | Ширина в пикселях. Если неизвестна, `0` ||
|| `val height: Int` | Высота в пикселях. Если неизвестна, `0` ||
|| `val unappliedRotationDegrees: Int` | Угол поворота по часовой стрелке, который еще нужно применить к кадру, в градусах ||
|| `val pixelWidthHeightRatio: Float` | Отношение ширины пикселя к высоте. Для квадратного пикселя равно `1.0` ||
|#

`val UNKNOWN: VideoSize` обозначает неизвестный размер. Пока плеер не определил размеры, не делите ширину на высоту. Обновления поступают в `PlayerListener.onVideoSizeChanged`.


## VideoSize.Builder {#builder}

```kotlin
class Builder
fun build(): VideoSize
fun setHeight(height: Int?): VideoSize.Builder
fun setPixelWidthHeightRatio(pixelWidthHeightRatio: Float?): VideoSize.Builder
fun setUnappliedRotationDegrees(unappliedRotationDegrees: Int?): VideoSize.Builder
fun setWidth(width: Int?): VideoSize.Builder
var height: Int?
var pixelWidthHeightRatio: Float?
var unappliedRotationDegrees: Int?
var width: Int?
```


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
