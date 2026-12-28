---
title: Управление воспроизведением и события
description: Узнайте, как управлять плеером, отслеживать его состояние и перематывать видео с учетом типа трансляции.
alternate:
  - href: ru/video/sdk/android/playback-and-events.md
    type: text/markdown
    title: Markdown version
---

# Управление воспроизведением и события

Используйте объект `player` из [примера подключения](getting-started.md#player). Вызывайте методы [CloudVideoPlayer](api/cloud-video-player-api/CloudVideoPlayer.md) в потоке, который выбрали при создании плеера. Метод `player.getApplicationLooper()` возвращает `Looper` этого потока.


## Управляйте воспроизведением {#controls}

Свяжите кнопки интерфейса с методами плеера.

#|
|| **Вызов** | **Действие** ||
|| `player.play()` | Начать или продолжить просмотр ||
|| `player.pause()` | Приостановить просмотр ||
|| `player.setPlaybackRate(1.5f)` | Увеличить скорость в полтора раза ||
|| `player.setVolume(0.5f)` | Задать половину максимальной громкости плеера ||
|| `player.setMuted(true)` | Выключить звук, сохранив значение громкости ||
|| `player.setRepeatMode(RepeatMode.INFINITY)` | Включить повтор. Для отключения повтора передайте `RepeatMode.NONE` ||
|#


## Отслеживайте состояние {#state}

Создайте слушателя [PlayerStateListener](api/cloud-video-player-api/PlayerStateListener.md) и передайте его в `addPlayerStateChangeListener`. Используйте `getLastValue = true`, чтобы сразу получить состояние. Это полезно, если экран подключился уже после начала загрузки.

```kotlin
val stateListener = PlayerStateListener { state ->
    when (state) {
        PlayerState.BUFFERING -> Log.d("Video", "Загрузка данных")
        PlayerState.PLAY -> Log.d("Video", "Воспроизведение")
        PlayerState.PAUSE -> Log.d("Video", "Пауза")
        else -> Unit
    }
}
player.addPlayerStateChangeListener(getLastValue = true, listener = stateListener)
```

Состояние `BUFFERING` означает, что плеер загружает данные. Метод `getPlayWhenReady()` показывает, должен ли плеер начать воспроизведение после загрузки. Список состояний приведен в разделе [PlayerState](api/cloud-video-player-api/PlayerState.md).


## Получайте события {#events}

Чтобы получить метаданные видео и уведомление о показе первого кадра, реализуйте методы [PlayerListener](api/cloud-video-player-api/PlayerListener.md). В [примере подключения](getting-started.md#player) добавьте следующий код перед вызовом `player.setSource(...)`:

```kotlin
val events = object : PlayerListener {
    override fun onRenderedFirstFrame() {
        Log.d("Video", "Первый кадр на экране")
    }

    override fun onVideDataPrepared(videoData: VideoData) {
        title = videoData.title.orEmpty()
    }
}
player.addPlayerListener(events)
```

В SDK 2.3.0 метод называется `onVideDataPrepared` — без буквы `o` перед `Data`.

Плеер не передает повторно события, которые произошли до подписки. Если вы подключаетесь к уже запущенному плееру, запросите метаданные методом `player.getVideoData()`. Пока метаданные недоступны, метод возвращает `null`.

Сохраните ссылки на обоих слушателей. При закрытии экрана отмените подписки:

```kotlin
player.removePlayerListener(events)
player.removePlayerStateChangeListener(stateListener)
```


## Перематывайте видео {#seek}

Метод `getCurrentTime()` возвращает текущую позицию в миллисекундах. В тех же единицах задайте позицию для `seekTo()`. Точка отсчета зависит от [типа видео](api/cloud-video-player-api/VideoType.md).

#|
|| **Тип видео** | **От какой точки отсчитывается позиция** ||
|| Видео по запросу (`VideoType.VOD`) | От начала видео ||
|| Событийная трансляция (`VideoType.EVENT`) | От начала трансляции ||
|| Прямая трансляция (`VideoType.LIVE`) | От начала эпохи Unix ||
|#

Чтобы перейти к отметке 30 секунд от начала видео, проверьте, что эта позиция входит в диапазон перемотки:

```kotlin
if (player.getVideoType() == VideoType.VOD) {
    player.getSeekableRange()?.let { range ->
        if (30_000L in range.startPosition..range.endPosition) {
            player.seekTo(30_000L)
        }
    }
}
```

У событийной трансляции начало диапазона перемотки остается фиксированным, а конец сдвигается по мере поступления данных. У прямой трансляции сдвигаются обе границы.

Перед перемоткой запросите диапазон заново или обновляйте его в обработчике `onSeekableRangeChanged`. Чтобы проверить, воспроизводит ли плеер трансляцию вблизи текущего момента эфира, вызовите `player.isInLive()`.

Когда время неизвестно, плеер может вернуть специальное значение. Перед расчетом прогресса проверьте [константы времени](api/cloud-video-player-api/CloudVideoPlayer.md#timeline).
