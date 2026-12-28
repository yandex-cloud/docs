---
title: Format в SDK видеоплеера для Android
description: Описывает параметры видео, аудиодорожки или субтитров.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/Format.md
    type: text/markdown
    title: Markdown version
---

# Format

Описывает параметры видео, аудиодорожки или субтитров.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.domain.track.Format`.

```kotlin
class Format
```


## Создание {#create}

```kotlin
fun Format(width: Int, height: Int, bitrate: Int, frameRate: Float, builderAction: Format.Builder.() -> Unit = {}): Format
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val width: Int` | Ширина кадра в пикселях, `0` при неизвестной ширине ||
|| `val height: Int` | Высота кадра в пикселях, `0` при неизвестной высоте ||
|| `val bitrate: Int` | Битрейт в битах в секунду, `-1` при неизвестном значении ||
|| `val frameRate: Float` | Число кадров в секунду, `-1` при неизвестном значении ||
|| `val label: String?` | Подпись варианта, например `720p`, или `null` ||
|| `val language: String?` | Языковой тег BCP 47, например `ru`, или `null` ||
|| `val iso3Language: String?` | Трехбуквенный код языка ISO 639-2/T или `null` ||
|#

Плеер передает эти параметры в `TrackVariant.format`. Для подписи в меню используйте `TrackVariant.title`.


## Format.Builder {#builder}

```kotlin
class Builder(var width: Int, var height: Int, var bitrate: Int, var frameRate: Float)
fun build(): Format
fun setBitrate(bitrate: Int): Format.Builder
fun setFrameRate(frameRate: Float): Format.Builder
fun setHeight(height: Int): Format.Builder
fun setIso3Language(iso3Language: String?): Format.Builder
fun setLabel(label: String?): Format.Builder
fun setLanguage(language: String?): Format.Builder
fun setWidth(width: Int): Format.Builder
var bitrate: Int
var frameRate: Float
var height: Int
var iso3Language: String?
var label: String?
var language: String?
var width: Int
```


#### Полезные ссылки {#see-also}

* [Выбор качества видео, аудиодорожки и субтитров](../../track-selection.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
