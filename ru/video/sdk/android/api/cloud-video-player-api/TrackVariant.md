---
title: TrackVariant в SDK видеоплеера для Android
description: Описывает один вариант в списке доступных дорожек.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/TrackVariant.md
    type: text/markdown
    title: Markdown version
---

# TrackVariant

Описывает один вариант в списке доступных дорожек.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.domain.track.TrackVariant`.

```kotlin
class TrackVariant
```


## Создание {#create}

```kotlin
fun TrackVariant(type: Int, title: String, selected: Boolean, trackType: Int, builderAction: TrackVariant.Builder.() -> Unit = {}): TrackVariant
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val type: Int` | Режим выбора дорожки из `TrackVariant.Type` ||
|| `val title: String` | Название для меню, например `720p` ||
|| `val selected: Boolean` | Значение `true` у текущего варианта для этого типа дорожек ||
|| `val trackType: Int` | Тип дорожки из [TrackType](TrackType.md) ||
|| `val format: Format?` | Параметры [Format](Format.md). Для отключенной дорожки и при отсутствии сведений о формате вернется `null` ||
|#


## Режимы выбора {#type}

```kotlin
annotation class Type
```

#|
|| **Константа** | **Описание** ||
|| `const val AUTO: Int = 1` | Плеер сам выбирает вариант ||
|| `const val FIXED: Int = 2` | Плеер использует конкретную дорожку ||
|| `const val DISABLED: Int = 0` | Дорожка отключена ||
|#

Передавайте в `setTrack` вариант из текущего списка `getAvailableTracks`. Созданный вручную объект может отсутствовать в этом списке.


## TrackVariant.Builder {#builder}

```kotlin
class Builder(var type: Int, var title: String, var selected: Boolean, var trackType: Int)
fun build(): TrackVariant
fun setFormat(format: Format?): TrackVariant.Builder
fun setSelected(selected: Boolean): TrackVariant.Builder
fun setTitle(title: String): TrackVariant.Builder
fun setTrackType(trackType: Int): TrackVariant.Builder
fun setType(type: Int): TrackVariant.Builder
var format: Format?
var selected: Boolean
var title: String
var trackType: Int
var type: Int
```


#### Полезные ссылки {#see-also}

* [Выбор качества видео, аудиодорожки и субтитров](../../track-selection.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
