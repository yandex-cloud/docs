---
title: PlayerListener в SDK видеоплеера для Android
description: Получает события воспроизведения, изменения дорожек и ошибки.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/PlayerListener.md
    type: text/markdown
    title: Markdown version
---

# PlayerListener

Получает события воспроизведения, изменения дорожек и ошибки.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.domain.listener.PlayerListener`.

```kotlin
interface PlayerListener
```

Реализуйте только нужные методы. Остальные по умолчанию ничего не делают. Зарегистрируйте слушателя вызовом `player.addPlayerListener(listener)`. Для отписки передайте тот же объект в `player.removePlayerListener(listener)`.


## События видео {#video}

#|
|| **Метод** | **Описание** ||
|| `fun onVideDataPrepared(videoData: VideoData)` | Плеер получил метаданные [VideoData](VideoData.md). В SDK 2.3.0 перед `Data` пропущена буква `o` ||
|| `fun onVideoTypeChanged(videoType: Int)` | Плеер определил или изменил [VideoType](VideoType.md) ||
|| `fun onRenderedFirstFrame()` | На поверхности появился первый кадр ||
|| `fun onVideoSizeChanged(videoSize: VideoSize)` | Изменились параметры кадра [VideoSize](VideoSize.md), например при смене качества ||
|| `fun onPlaybackError(playbackException: PlaybackException)` | Воспроизведение остановилось из-за ошибки [PlaybackException](PlaybackException.md) ||
|#


## Позиция и скорость {#position}

#|
|| **Метод** | **Описание** ||
|| `fun onCurrentTimeChanged(currentTime: Long)` | Обновилась позиция. Если она неизвестна, плеер передает `CloudVideoPlayer.TIME_UNSET` ||
|| `fun onSeek(newPositionMs: Long, oldPositionMs: Long)` | При перемотке плеер передает сначала новую позицию, затем старую ||
|| `fun onDurationChanged(duration: Long)` | Обновилась длительность. Для прямого эфира плеер передает `CloudVideoPlayer.TIME_INFINITY` ||
|| `fun onUtcStartTimeChanged(utcStartTime: Long)` | Изменилось время начала трансляции в UTC. Если время неизвестно, плеер передает `CloudVideoPlayer.TIME_UNSET` ||
|| `fun onSeekableRangeChanged(seekableRange: PositionRange)` | Изменился диапазон перемотки [PositionRange](PositionRange.md) ||
|| `fun onBufferedRangeChanged(bufferedRange: PositionRange)` | Изменились границы загруженного участка ||
|| `fun onPlaybackRateChanged(rate: Float)` | Изменилась скорость воспроизведения ||
|#

Время и позиции указаны в миллисекундах. Подробнее о точке отсчета для каждого типа видео — в разделе [Время и перемотка](CloudVideoPlayer.md#timeline).


## Звук, дорожки и субтитры {#tracks}

#|
|| **Метод** | **Описание** ||
|| `fun onVolumeChanged(volume: Float, muted: Boolean)` | Изменилась громкость или пользователь включил либо выключил звук ||
|| `fun onAvailableTracksChanged(trackType: Int, availableTracks: List<TrackVariant>)` | Обновился список вариантов для указанного [TrackType](TrackType.md) ||
|| `fun onTrackChanged(trackType: Int, newTrackVariant: TrackVariant)` | Изменился текущий вариант [TrackVariant](TrackVariant.md) ||
|| `fun onCues(cueGroup: CueGroup)` | Пора обновить субтитры. Если группа [CueGroup](CueGroup.md) пуста, уберите предыдущие субтитры ||
|#


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Справочник SDK для Android](../index.md)
