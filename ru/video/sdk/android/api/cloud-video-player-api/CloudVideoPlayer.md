---
title: CloudVideoPlayer в SDK видеоплеера для Android
description: Управляет воспроизведением одного источника видео.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/CloudVideoPlayer.md
    type: text/markdown
    title: Markdown version
---

# CloudVideoPlayer

Управляет воспроизведением одного источника видео.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.domain.CloudVideoPlayer`.

```kotlin
interface CloudVideoPlayer
```

Создайте плеер через [CloudVideoPlayerFactory](CloudVideoPlayerFactory.md). Вызывайте методы и обрабатывайте события в потоке, который выбрали в [PlayerInitConfig](PlayerInitConfig.md). В примере быстрого старта выбран главный поток.


## Источник и воспроизведение {#playback}

#|
|| **Метод** | **Описание** ||
|| `fun setSource(playbackConfig: PlaybackConfig)` | Заменяет источник и готовит видео. Если в [PlaybackConfig](PlaybackConfig.md) включен `autoPlay`, плеер начнет воспроизведение после подготовки. Метод доступен и в состоянии `FATAL` ||
|| `fun getPlaybackConfig(): PlaybackConfig?` | Возвращает последнюю конфигурацию или `null` до первого вызова `setSource` ||
|| `fun play()` | Запускает или возобновляет воспроизведение. Пока источник не задан, вызов не меняет состояние ||
|| `fun pause()` | Приостанавливает воспроизведение ||
|| `fun getPlayerState(): Int` | Возвращает текущее состояние из [PlayerState](PlayerState.md) ||
|| `fun getPlayWhenReady(): Boolean` | Показывает, должен ли плеер начать воспроизведение, как только данные будут готовы. Во время буферизации может возвращать `true` ||
|| `fun setPlaybackRate(rate: Float)` | Задает положительный множитель скорости. Поддерживаемый диапазон зависит от видео и декодера ||
|| `fun getPlaybackRate(): Float` | Возвращает множитель скорости. Обычная скорость соответствует `1.0f` ||
|| `fun setRepeatMode(mode: Int)` | Задает режим повтора из [RepeatMode](RepeatMode.md) ||
|| `fun getRepeatMode(): Int` | Возвращает текущий режим. По умолчанию `RepeatMode.NONE` ||
|#


## События и поток выполнения {#events}

#|
|| **Метод** | **Описание** ||
|| `fun getApplicationLooper(): Looper` | Возвращает `Looper` потока плеера. Этот метод можно вызвать из любого потока ||
|| `fun addPlayerListener(listener: PlayerListener)` | Подписывает [PlayerListener](PlayerListener.md) на события плеера ||
|| `fun removePlayerListener(listener: PlayerListener)` | Отменяет подписку на события ||
|| `fun addPlayerStateChangeListener(getLastValue: Boolean = false, listener: PlayerStateListener)` | Подписывает [PlayerStateListener](PlayerStateListener.md) на изменения состояния. При `true` сразу передает текущее состояние ||
|| `fun removePlayerStateChangeListener(listener: PlayerStateListener)` | Отменяет подписку на изменения состояния ||
|#


## Время и перемотка {#timeline}

#|
|| **Метод** | **Описание** ||
|| `fun getVideoType(): Int?` | Возвращает [VideoType](VideoType.md) или `null`, пока тип неизвестен ||
|| `fun getCurrentTime(): Long` | Возвращает текущую позицию или `TIME_UNSET` ||
|| `fun seekTo(position: Long)` | Переходит к заданной позиции. Если диапазон перемотки недоступен, позиция не меняется. Если позиция выходит за пределы диапазона, плеер переходит к ближайшей границе ||
|| `fun getSeekableRange(): PositionRange?` | Возвращает доступный для перемотки диапазон [PositionRange](PositionRange.md) или `null`, пока границы неизвестны ||
|| `fun getBufferedRange(): PositionRange?` | Возвращает загруженный участок или `null`, если данных еще нет ||
|| `fun getDuration(): Long` | Возвращает длительность в миллисекундах. Для `LIVE` возвращает `TIME_INFINITY` ||
|| `fun getUtcStartTime(): Long?` | Для `EVENT` возвращает время первого сегмента в миллисекундах Unix, для `LIVE` возвращает `0`, для записи проверяйте результат на `null` и `TIME_UNSET` ||
|| `fun isInLive(): Boolean` | Показывает, воспроизводит ли плеер трансляцию вблизи текущего момента эфира. Для `VOD` возвращает `false` ||
|#

Позиции и границы диапазонов указаны в миллисекундах. Для `VOD` отсчет идет от начала видео, для `EVENT` — от начала трансляции, для `LIVE` — от начала эпохи Unix. Прежде чем вычислять разность или долю времени, проверьте специальные значения.

#|
|| **Константа** | **Описание** ||
|| `const val TIME_UNSET: Long` | Время еще неизвестно ||
|| `const val TIME_INFINITY: Long` | У прямого эфира нет фиксированной длительности ||
|| `const val TIME_CONTENT_DURATION_NOT_PRESENTED: Long` | В манифесте потока нет длительности ||
|| `const val START_EPOCH_UNIX_TIMESTAMP: Long = 0` | Начало эпохи Unix, `0` миллисекунд ||
|#


## Звук, дорожки и субтитры {#tracks}

#|
|| **Метод** | **Описание** ||
|| `fun setVolume(volume: Float)` | Задает громкость плеера от `0.0f` до `1.0f`. Системная громкость не меняется ||
|| `fun getVolume(): Float` | Возвращает текущую громкость плеера. При выключенном звуке возвращает `0.0f` ||
|| `fun setMuted(muted: Boolean)` | При `true` сохраняет текущую громкость и выключает звук. При `false` восстанавливает сохраненную громкость. Если сохраненного значения нет, устанавливает `1.0f` ||
|| `fun isMuted(): Boolean` | Возвращает `true`, если звук выключен ||
|| `fun getAvailableTracks(trackType: Int): List<TrackVariant>` | Возвращает варианты для [TrackType](TrackType.md). До загрузки дорожек список пуст ||
|| `fun getCurrentTrack(trackType: Int): TrackVariant?` | Возвращает выбранный вариант или `null`, если дорожки пока недоступны ||
|| `fun setTrack(trackVariant: TrackVariant): Boolean` | Выбирает [TrackVariant](TrackVariant.md) из текущего списка. Если варианта нет, возвращает `false` ||
|| `fun getCurrentCues(): CueGroup` | Возвращает [CueGroup](CueGroup.md). Если субтитров нет, группа пуста ||
|#


## Сведения о видео {#video}

#|
|| **Метод** | **Описание** ||
|| `fun getVideoData(): VideoData?` | Возвращает метаданные [VideoData](VideoData.md) или `null`, пока плеер их не получил ||
|| `fun getVideoSize(): VideoSize` | Возвращает [VideoSize](VideoSize.md). До определения размера ширина и высота равны нулю ||
|| `fun getVideoSessionId(): String` | Возвращает [идентификатор сессии воспроизведения](../../analytics-and-tracking.md#vsid) (VSID). У одного экземпляра плеера VSID не меняется, в том числе при смене видео через `setSource` ||
|#


## Вывод видео {#surface}

#|
|| **Метод** | **Описание** ||
|| `fun setVideoSurfaceView(surfaceView: SurfaceView?)` | Подключает `SurfaceView` и отслеживает доступность поверхности ||
|| `fun setVideoTextureView(textureView: TextureView?)` | Подключает `TextureView` и отслеживает доступность текстуры ||
|| `fun setVideoSurfaceHolder(surfaceHolder: SurfaceHolder?)` | Подключает поверхность через `SurfaceHolder.Callback` ||
|| `fun setVideoSurface(surface: Surface?)` | Задает поверхность напрямую. Перед ее уничтожением вызовите `setVideoSurface(null)` ||
|| `fun clearVideoSurface()` | Отключает текущую поверхность независимо от ее типа ||
|| `fun clearVideoSurface(surface: Surface?)` | Отключает указанную поверхность, если она подключена ||
|| `fun clearVideoSurfaceView(surfaceView: SurfaceView?)` | Отключает указанный `SurfaceView`, если он подключен ||
|| `fun clearVideoTextureView(textureView: TextureView?)` | Отключает указанный `TextureView`, если он подключен ||
|| `fun clearVideoSurfaceHolder(surfaceHolder: SurfaceHolder?)` | Отключает указанный `SurfaceHolder`, если он подключен ||
|#

Обработчики событий `SurfaceHolder` и `TextureView` должны работать в потоке плеера. Если используете [CloudVideoPlayerSkinView](../cloud-video-player-ui/CloudVideoPlayerSkinView.md), присвойте плеер свойству `player`. Компонент сам подключит поверхность.


## Освобождение ресурсов {#destroy}

Метод `fun destroy()` останавливает воспроизведение, отсоединяет поверхность, удаляет слушателей и освобождает ресурсы.

[Слушатели состояния](PlayerStateListener.md) получат уведомление о переходе в `DESTROYED`. Если вызвать `destroy()` в обработчике события, другие слушатели могут еще получить это событие.

Для следующего просмотра создайте новый экземпляр плеера.


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Справочник SDK для Android](../index.md)
