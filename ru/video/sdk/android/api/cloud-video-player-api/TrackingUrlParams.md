---
title: TrackingUrlParams в SDK видеоплеера для Android
description: Задает адрес сервера, который принимает телеметрию плеера.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/TrackingUrlParams.md
    type: text/markdown
    title: Markdown version
---

# TrackingUrlParams

Задает адрес сервера, который принимает телеметрию плеера.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.config.tracking.TrackingUrlParams`.

```kotlin
@Serializable
class TrackingUrlParams
```

Метод `TrackingUrlParams.serializer()` возвращает `KSerializer<TrackingUrlParams>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun TrackingUrlParams(scheme: String, host: String, pathSegments: String, builderAction: TrackingUrlParams.Builder.() -> Unit = {}): TrackingUrlParams
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val scheme: String` | Схема адреса, `https` или `http` ||
|| `val host: String` | Доменное имя или IP-адрес сервера без схемы и пути ||
|| `val pathSegments: String` | Путь, который начинается с `/`. Пустая строка и `/` обозначают корень ||
|#

Все три аргумента обязательны. Для адреса `https://example.org/log` передайте `TrackingUrlParams("https", "example.org", "/log")` в [TrackingConfig](TrackingConfig.md).


## TrackingUrlParams.Builder {#builder}

```kotlin
class Builder(var scheme: String, var host: String, var pathSegments: String)
fun build(): TrackingUrlParams
fun setHost(host: String): TrackingUrlParams.Builder
fun setPathSegments(pathSegments: String): TrackingUrlParams.Builder
fun setScheme(scheme: String): TrackingUrlParams.Builder
var host: String
var pathSegments: String
var scheme: String
```


#### Полезные ссылки {#see-also}

* [Телеметрия плеера](../../analytics-and-tracking.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
