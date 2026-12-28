---
title: VideoData в SDK видеоплеера для Android
description: Описывает видео, которое подготовил плеер.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/VideoData.md
    type: text/markdown
    title: Markdown version
---

# VideoData

Описывает видео, которое подготовил плеер.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.video.VideoData`.

```kotlin
@Serializable
class VideoData
```

Метод `VideoData.serializer()` возвращает `KSerializer<VideoData>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun VideoData(contentUrl: String, builderAction: VideoData.Builder.() -> Unit = {}): VideoData
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val contentUrl: String` | Идентификатор контента из метаданных видео. Чтобы получить ссылку, переданную в `setSource`, вызовите `player.getPlaybackConfig()?.contentUrl` ||
|| `val firstFrameUrl: String?` | Адрес изображения первого кадра или `null`, если изображения нет ||
|| `val startPosition: Long` | Начальная позиция в миллисекундах из `PlaybackConfig.startPosition` или из сохраненного прогресса просмотра. Перед расчетами проверьте, что значение не равно `CloudVideoPlayer.TIME_UNSET` ||
|| `val title: String?` | Название видео или `null`, если названия нет в метаданных ||
|| `val thumbnail: String?` | Адрес миниатюры или `null`, если он не задан ||
|#

Получите данные через `player.getVideoData()` или в методе `onVideDataPrepared` слушателя [PlayerListener](PlayerListener.md).


## VideoData.Builder {#builder}

```kotlin
class Builder(var contentUrl: String)
fun build(): VideoData
fun setContentUrl(contentUrl: String): VideoData.Builder
fun setFirstFrameUrl(firstFrameUrl: String?): VideoData.Builder
fun setStartPosition(startPosition: Long?): VideoData.Builder
fun setThumbnail(thumbnail: String?): VideoData.Builder
fun setTitle(title: String?): VideoData.Builder
var contentUrl: String
var firstFrameUrl: String?
var startPosition: Long?
var thumbnail: String?
var title: String?
```


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
