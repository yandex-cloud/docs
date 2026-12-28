---
title: DrmConfig в SDK видеоплеера для Android
description: Задает настройки Widevine DRM для воспроизведения защищенного видео.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/DrmConfig.md
    type: text/markdown
    title: Markdown version
---

# DrmConfig

Задает настройки Widevine DRM для воспроизведения защищенного видео.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.config.DrmConfig`.

```kotlin
@Serializable
class DrmConfig
```

Метод `DrmConfig.serializer()` возвращает `KSerializer<DrmConfig>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun DrmConfig(builderAction: DrmConfig.Builder.() -> Unit = {}): DrmConfig
```

Передайте настройки в свойстве `drmConfig` при создании [PlayerInitConfig](PlayerInitConfig.md). Например, если сервер лицензий требует токен, передайте его в `authToken`. В примере `licenseToken` — строка с токеном.

```kotlin
val config = PlayerInitConfig(usePlayerInitThread = false) {
    drmConfig = DrmConfig {
        authToken = licenseToken
    }
}
```

Если для воспроизведения видео требуется аутентификация, задайте токен в [Credentials.authToken](Credentials.md#properties). Не записывайте в журнал приложения токены, cookie и объекты, которые их содержат.


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val authToken: String?` | Токен сервера лицензий. Передайте его без префикса схемы авторизации. По умолчанию `null` ||
|| `val authorizationCookie: String` | Значение cookie для авторизации на сервере лицензий. По умолчанию пустая строка ||
|| `val enableDrmSessionForClearVideo: Boolean` | Флаг для подключения сеанса DRM к незашифрованным фрагментам видео. По умолчанию `false`. В SDK 2.3.0 изменение этого параметра не влияет на воспроизведение ||
|#


## DrmConfig.Builder {#builder}

```kotlin
class Builder
fun build(): DrmConfig
fun setAuthToken(authToken: String?): DrmConfig.Builder
fun setAuthorizationCookie(authorizationCookie: String?): DrmConfig.Builder
fun setEnableDrmSessionForClearVideo(enableDrmSessionForClearVideo: Boolean?): DrmConfig.Builder
var authToken: String?
var authorizationCookie: String?
var enableDrmSessionForClearVideo: Boolean?
```


#### Полезные ссылки {#see-also}

* [PlaybackException.DrmException](DrmException.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
