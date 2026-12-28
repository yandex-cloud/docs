---
title: CloudMediaConfig в SDK видеоплеера для Android
description: Настраивает уведомление о воспроизведении и кнопки в режиме «Картинка в картинке».
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-mediasession/CloudMediaConfig.md
    type: text/markdown
    title: Markdown version
---

# CloudMediaConfig

Настраивает уведомление о воспроизведении и кнопки в режиме «Картинка в картинке».

Модуль `cloud-video-player-mediasession`. Полное имя `com.yandex.cloud.video.player.mediasession.api.model.CloudMediaConfig`.

```kotlin
class CloudMediaConfig
```


## Создание {#create}

```kotlin
fun CloudMediaConfig(inInitializer: CloudMediaConfig.Builder.() -> Unit = {}): CloudMediaConfig
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val notificationIconRes: Int` | Идентификатор ресурса значка уведомления. По умолчанию используется значок SDK ||
|| `val notificationTapAction: PendingIntent?` | Действие при нажатии на уведомление. По умолчанию `null` ||
|| `val availableMediaActions: Set<Long>` | Дополнительные действия из [CloudMedia](CloudMedia.md). По умолчанию набор пуст ||
|| `val skipToPreviousMediaActionIntent: PendingIntent?` | Действие при переходе к предыдущему видео. По умолчанию `null` ||
|| `val skipToNextMediaActionIntent: PendingIntent?` | Действие при переходе к следующему видео. По умолчанию `null` ||
|| `val maxNumPictureInPictureActions: Int` | Максимальное число кнопок в окне «Картинка в картинке». По умолчанию `3` ||
|| `val keepForegroundWhenIsOngoingFalse: Boolean` | При `true` сервис остается на переднем плане, даже если уведомление можно смахнуть. По умолчанию `false` ||
|#

Передайте настройки в `connect` или `updateMediaConfig` объекта [CloudPlayerBackgroundManager](CloudPlayerBackgroundManager.md).


## CloudMediaConfig.Builder {#builder}

```kotlin
class Builder
fun build(): CloudMediaConfig
fun setAvailableMediaActions(availableMediaActions: Set<Long>?): CloudMediaConfig.Builder
fun setKeepForegroundWhenIsOngoingFalse(keepForegroundWhenIsOngoingFalse: Boolean?): CloudMediaConfig.Builder
fun setMaxNumPictureInPictureActions(maxNumPictureInPictureActions: Int?): CloudMediaConfig.Builder
fun setNotificationIconRes(notificationIconRes: Int?): CloudMediaConfig.Builder
fun setNotificationTapAction(notificationTapAction: PendingIntent?): CloudMediaConfig.Builder
fun setSkipToNextMediaActionIntent(skipToNextMediaActionIntent: PendingIntent?): CloudMediaConfig.Builder
fun setSkipToPreviousMediaActionIntent(skipToPreviousMediaActionIntent: PendingIntent?): CloudMediaConfig.Builder
var availableMediaActions: Set<Long>?
var keepForegroundWhenIsOngoingFalse: Boolean?
var maxNumPictureInPictureActions: Int?
var notificationIconRes: Int?
var notificationTapAction: PendingIntent?
var skipToNextMediaActionIntent: PendingIntent?
var skipToPreviousMediaActionIntent: PendingIntent?
```


#### Полезные ссылки {#see-also}

* [Фоновое воспроизведение](../../background-playback.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)
