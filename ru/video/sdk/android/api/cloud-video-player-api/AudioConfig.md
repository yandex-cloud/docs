---
title: AudioConfig в SDK видеоплеера для Android
description: Определяет, как плеер реагирует на смену аудиофокуса и отключение наушников.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/AudioConfig.md
    type: text/markdown
    title: Markdown version
---

# AudioConfig

Определяет, как плеер реагирует на смену аудиофокуса и отключение наушников.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.config.AudioConfig`.

```kotlin
@Serializable
class AudioConfig
```

Метод `AudioConfig.serializer()` возвращает `KSerializer<AudioConfig>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun AudioConfig(builderAction: AudioConfig.Builder.() -> Unit = {}): AudioConfig
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val automaticallyHandleAudioFocus: Boolean` | При `true` плеер сам управляет аудиофокусом Android. По умолчанию `true` ||
|| `val audioBecomingNoisy: Boolean` | При `true` плеер ставит видео на паузу, когда звук переключается с наушников на динамики. По умолчанию `true` ||
|#

Передайте объект в свойстве `audioConfig` при создании [PlayerInitConfig](PlayerInitConfig.md).


## AudioConfig.Builder {#builder}

```kotlin
class Builder
fun build(): AudioConfig
fun setAudioBecomingNoisy(audioBecomingNoisy: Boolean?): AudioConfig.Builder
fun setAutomaticallyHandleAudioFocus(automaticallyHandleAudioFocus: Boolean?): AudioConfig.Builder
var audioBecomingNoisy: Boolean?
var automaticallyHandleAudioFocus: Boolean?
```


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
