---
title: PlayerInitConfig в SDK видеоплеера для Android
description: Задает настройки плеера при его создании.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/PlayerInitConfig.md
    type: text/markdown
    title: Markdown version
---

# PlayerInitConfig

Задает настройки плеера при его создании.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.config.PlayerInitConfig`.

```kotlin
@Serializable
class PlayerInitConfig
```

Метод `PlayerInitConfig.serializer()` возвращает `KSerializer<PlayerInitConfig>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun PlayerInitConfig(usePlayerInitThread: Boolean, builderAction: PlayerInitConfig.Builder.() -> Unit = {}): PlayerInitConfig
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val usePlayerInitThread: Boolean` | Обязательный параметр. При `false` вызывайте методы в главном потоке, при `true` используйте поток, в котором вызвали `createPlayer`. Если в этом потоке нет `Looper`, плеер использует главный поток. В тот же поток приходят события ||
|| `val audioConfig: AudioConfig` | [AudioConfig](AudioConfig.md) управляет аудиофокусом и реакцией на отключение наушников ||
|| `val credentials: Credentials` | [Credentials](Credentials.md) содержит данные доступа к видео. По умолчанию токен не задан ||
|| `val deviceInfoConfig: DeviceInfoConfig` | [DeviceInfoConfig](DeviceInfoConfig.md) задает идентификатор устройства. По умолчанию идентификатора нет ||
|| `val drmConfig: DrmConfig` | [DrmConfig](DrmConfig.md) задает настройки Widevine DRM. По умолчанию токен и cookie для сервера лицензий не заданы ||
|| `val trackingConfig: TrackingConfig` | [TrackingConfig](TrackingConfig.md) определяет, куда отправлять телеметрию. По умолчанию плеер отправляет ее в {{ video-name }} ||
|#

Если используете [CloudVideoPlayerView](../cloud-video-player-ui/CloudVideoPlayerView.md) или [CloudVideoPlayerSkinView](../cloud-video-player-ui/CloudVideoPlayerSkinView.md), плеер должен работать в главном потоке. Для этого укажите `usePlayerInitThread = false`. Меняйте значение свойства `player` только в этом же потоке.

Передайте конфигурацию в `createPlayer` фабрики [CloudVideoPlayerFactory](CloudVideoPlayerFactory.md). Для смены видео в том же плеере используйте [PlaybackConfig](PlaybackConfig.md).


## PlayerInitConfig.Builder {#builder}

```kotlin
class Builder(var usePlayerInitThread: Boolean)
fun build(): PlayerInitConfig
fun setAudioConfig(audioConfig: AudioConfig?): PlayerInitConfig.Builder
fun setCredentials(credentials: Credentials?): PlayerInitConfig.Builder
fun setDeviceInfoConfig(deviceInfoConfig: DeviceInfoConfig?): PlayerInitConfig.Builder
fun setDrmConfig(drmConfig: DrmConfig?): PlayerInitConfig.Builder
fun setTrackingConfig(trackingConfig: TrackingConfig?): PlayerInitConfig.Builder
fun setUsePlayerInitThread(usePlayerInitThread: Boolean): PlayerInitConfig.Builder
var audioConfig: AudioConfig?
var credentials: Credentials?
var deviceInfoConfig: DeviceInfoConfig?
var drmConfig: DrmConfig?
var trackingConfig: TrackingConfig?
var usePlayerInitThread: Boolean
```


#### Полезные ссылки {#see-also}

* [Начало работы с SDK видеоплеера для Android](../../getting-started.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
