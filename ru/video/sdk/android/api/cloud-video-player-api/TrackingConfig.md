---
title: TrackingConfig в SDK видеоплеера для Android
description: Настраивает отправку телеметрии плеера.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/TrackingConfig.md
    type: text/markdown
    title: Markdown version
---

# TrackingConfig

Настраивает отправку телеметрии плеера.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.config.tracking.TrackingConfig`.

```kotlin
@Serializable
class TrackingConfig
```

Метод `TrackingConfig.serializer()` возвращает `KSerializer<TrackingConfig>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun TrackingConfig(builderAction: TrackingConfig.Builder.() -> Unit = {}): TrackingConfig
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val clientUserId: String?` | Идентификатор пользователя в приложении. По умолчанию `null`, плеер не передает этот идентификатор ||
|| `val trackingUrlParams: TrackingUrlParams` | Адрес сервера для отправки телеметрии. По умолчанию плеер отправляет телеметрию в {{ video-name }} ||
|#

Передайте конфигурацию в `PlayerInitConfig.trackingConfig`. Формат адреса описан в [TrackingUrlParams](TrackingUrlParams.md).


## TrackingConfig.Builder {#builder}

```kotlin
class Builder
fun build(): TrackingConfig
fun setClientUserId(clientUserId: String?): TrackingConfig.Builder
fun setTrackingUrlParams(trackingUrlParams: TrackingUrlParams?): TrackingConfig.Builder
var clientUserId: String?
var trackingUrlParams: TrackingUrlParams?
```


#### Полезные ссылки {#see-also}

* [Телеметрия плеера](../../analytics-and-tracking.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
