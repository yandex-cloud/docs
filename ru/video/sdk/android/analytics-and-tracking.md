---
title: Телеметрия плеера {{ video-full-name }} в SDK для Android
description: Узнайте, как настроить отправку телеметрии, получить идентификатор сессии воспроизведения и отслеживать события в приложении.
alternate:
  - href: ru/video/sdk/android/analytics-and-tracking.md
    type: text/markdown
    title: Markdown version
---

# Телеметрия плеера

По умолчанию плеер отправляет в {{ video-name }} телеметрию — данные о запуске воспроизведения, буферизации, изменениях качества видео и ошибках.


## Получите идентификатор сессии {#vsid}

Метод `player.getVideoSessionId()` возвращает идентификатор сессии воспроизведения (VSID). По нему можно сопоставить ошибку в приложении с событиями плеера.

VSID сохраняется, пока существует экземпляр плеера, в том числе при смене видео через `setSource`. Чтобы различать видео в одной сессии, сохраняйте вместе с VSID [идентификатор видео](api/cloud-video-player-api/VideoData.md#properties).

При ошибке воспроизведения [CloudVideoPlayerSkinView](api/cloud-video-player-ui/CloudVideoPlayerSkinView.md#properties) показывает кнопку повтора и VSID. По умолчанию нажатие на VSID копирует его в буфер обмена. Чтобы изменить это действие, задайте обработчик `fatalErrorVsidClickListener`.


## Сгруппируйте сессии по пользователю или устройству {#identifiers}

При создании плеера передайте идентификатор пользователя в свойстве `clientUserId` объекта [TrackingConfig](api/cloud-video-player-api/TrackingConfig.md), а идентификатор устройства — в свойстве `deviceId` объекта [DeviceInfoConfig](api/cloud-video-player-api/DeviceInfoConfig.md). Оба свойства необязательны.

В примере `userId` и `installationId` — переменные приложения с обезличенными идентификаторами. Не передавайте имена, телефоны, адреса электронной почты или токены.

В [начальном примере](getting-started.md#player) замените блок создания плеера в методе `onCreate` следующим кодом.

```kotlin
val config = PlayerInitConfig(usePlayerInitThread = false) {
    trackingConfig = TrackingConfig {
        clientUserId = userId
    }
    deviceInfoConfig = DeviceInfoConfig {
        deviceId = installationId
    }
}
player = CloudVideoPlayerFactory.getInstance().createPlayer(this, config)
```

Оставьте привязку `playerView.player = player`, вызов `player.setSource(...)` и освобождение плеера в `onDestroy()`.

Чтобы отправлять телеметрию на свой сервер, укажите его адрес в свойстве `trackingUrlParams` объекта `TrackingConfig`. Формат адреса приведен в разделе [TrackingUrlParams](api/cloud-video-player-api/TrackingUrlParams.md).


## Получайте события в приложении {#events}

Чтобы не пропустить начало буферизации и показ первого кадра, до вызова `setSource` подпишитесь на [изменения состояния](playback-and-events.md#state) через `PlayerStateListener` и [события плеера](playback-and-events.md#events) через `PlayerListener`.

Переход в `PlayerState.BUFFERING` означает начало буферизации. Чтобы узнать, сколько времени прошло до показа первого кадра, измерьте интервал между вызовами `setSource` и `onRenderedFirstFrame`. О смене дорожки сообщает `onTrackChanged`, а причину остановки при ошибке передает `onPlaybackError`.
