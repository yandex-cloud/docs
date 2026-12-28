---
title: Credentials в SDK видеоплеера для Android
description: Задает данные для аутентификации при воспроизведении видео.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/Credentials.md
    type: text/markdown
    title: Markdown version
---

# Credentials

Задает данные для аутентификации при воспроизведении видео.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.config.Credentials`.

```kotlin
@Serializable
class Credentials
```

Метод `Credentials.serializer()` возвращает `KSerializer<Credentials>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun Credentials(builderAction: Credentials.Builder.() -> Unit = {}): Credentials
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val authToken: String?` | Токен без префикса схемы аутентификации. По умолчанию значение равно `null`, и плеер не передает токен ||
|#

Для общедоступного видео токен не нужен. Если для воспроизведения требуется аутентификация, задайте `credentials` в [PlayerInitConfig](PlayerInitConfig.md). Если сервер лицензий DRM требует авторизации, передайте данные для него в [DrmConfig](DrmConfig.md). Не записывайте токены в журнал приложения.


## Credentials.Builder {#builder}

```kotlin
class Builder
fun build(): Credentials
fun setAuthToken(authToken: String?): Credentials.Builder
var authToken: String?
```


#### Полезные ссылки {#see-also}

* [Начало работы с SDK видеоплеера для Android](../../getting-started.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
