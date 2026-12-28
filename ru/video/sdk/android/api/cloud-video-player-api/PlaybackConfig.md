---
title: PlaybackConfig в SDK видеоплеера для Android
description: Задает источник видео и параметры начала воспроизведения.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/PlaybackConfig.md
    type: text/markdown
    title: Markdown version
---

# PlaybackConfig

Задает источник видео и параметры начала воспроизведения.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.config.PlaybackConfig`.

```kotlin
@Serializable
class PlaybackConfig
```

Метод `PlaybackConfig.serializer()` возвращает `KSerializer<PlaybackConfig>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun PlaybackConfig(contentUrl: String, builderAction: PlaybackConfig.Builder.() -> Unit = {}): PlaybackConfig
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val contentUrl: String` | Прямая ссылка на [видео](../../../../operations/video/get-link.md) или [эпизод трансляции](../../../../operations/streams/get-link.md). В {{ video-name }} выберите формат `link` и скопируйте ссылку со всеми параметрами запроса ||
|| `val autoPlay: Boolean` | При `true` видео начнет воспроизводиться после подготовки. По умолчанию `false`, плеер ждет вызова `play()` ||
|| `val startPosition: Long?` | Начальная позиция в миллисекундах. При `null` плеер выбирает ее сам, например начало записи или текущий момент эфира ||
|| `val isMuted: Boolean` | При `true` воспроизведение начнется без звука. По умолчанию `false` ||
|#


## Смена параметров {#copy}

Метод `fun copy(builderAction: PlaybackConfig.Builder.() -> Unit = {}): PlaybackConfig` создает копию. Чтобы применить изменения, передайте копию в `setSource` плеера [CloudVideoPlayer](CloudVideoPlayer.md).

```kotlin
player.getPlaybackConfig()?.let { config ->
    player.setSource(config.copy { autoPlay = true })
}
```

В Java передайте исходный объект `config` в конструктор `PlaybackConfig.Builder`. В примере плеер запускает видео без звука. Исходная конфигурация не меняется.

```java
PlaybackConfig mutedConfig = new PlaybackConfig.Builder(config)
    .setIsMuted(true)
    .setAutoPlay(true)
    .build();
player.setSource(mutedConfig);
```


## PlaybackConfig.Builder {#builder}

```kotlin
class Builder(var contentUrl: String)
fun build(): PlaybackConfig
fun setAutoPlay(autoPlay: Boolean?): PlaybackConfig.Builder
fun setContentUrl(contentUrl: String): PlaybackConfig.Builder
fun setIsMuted(isMuted: Boolean?): PlaybackConfig.Builder
fun setStartPosition(startPosition: Long?): PlaybackConfig.Builder
var autoPlay: Boolean?
var contentUrl: String
var isMuted: Boolean?
var startPosition: Long?
```


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
