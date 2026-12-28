---
title: CloudPlayerBackgroundManager в SDK видеоплеера для Android
description: Подключает приложение к сервису фонового воспроизведения и управляет общим плеером.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-mediasession/CloudPlayerBackgroundManager.md
    type: text/markdown
    title: Markdown version
---

# CloudPlayerBackgroundManager

Подключает приложение к сервису фонового воспроизведения и управляет общим плеером.

Модуль `cloud-video-player-mediasession`. Полное имя `com.yandex.cloud.video.player.mediasession.api.CloudPlayerBackgroundManager`.

```kotlin
interface CloudPlayerBackgroundManager
```

```kotlin
fun CloudPlayerBackgroundManager.Companion.getInstance(): CloudPlayerBackgroundManager
```

Импортируйте функцию `com.yandex.cloud.video.player.mediasession.api.getInstance` и вызовите `CloudPlayerBackgroundManager.getInstance()`. Если несколько экранов подключены одновременно, они получают один экземпляр [CloudVideoPlayer](../cloud-video-player-api/CloudVideoPlayer.md).


## Управление сервисом {#service}

```kotlin
fun connect(context: Context, playerInitConfig: PlayerInitConfig, mediaConfig: CloudMediaConfig, listener: CloudPlayerBackgroundManager.CloudBackgroundManagerListener)
fun disconnect(context: Context, listener: CloudPlayerBackgroundManager.CloudBackgroundManagerListener)
```

#|
|| **Метод** | **Описание** ||
|| `connect` | Подключает слушателя и при необходимости запускает сервис. При тех же настройках [PlayerInitConfig](../cloud-video-player-api/PlayerInitConfig.md) сервис сохраняет плеер. Если настройки изменились, сервис освобождает старый плеер и создает новый. Все подключенные слушатели получают его в `onPlayerReady` ||
|| `disconnect` | Отключает указанного слушателя. Пока воспроизведение активно или есть другие подключения, сервис продолжает работать ||
|| `fun updateMediaConfig(mediaConfig: CloudMediaConfig)` | Применяет новые настройки [CloudMediaConfig](CloudMediaConfig.md) без переподключения ||
|| `fun release(context: Context)` | Останавливает воспроизведение, освобождает плеер и завершает работу сервиса для всех клиентов. Чтобы подключиться снова, получите новый экземпляр менеджера ||
|#


## Состояние сервиса {#properties}

#|
|| **Свойство** | **Описание** ||
|| `val player: CloudVideoPlayer?` | Общий плеер. До подключения и после освобождения равен `null` ||
|| `val lastPlayerInitConfig: PlayerInitConfig?` | Настройки последнего вызова `connect` или `null` до первого подключения ||
|| `val mediaSessionToken: MediaSessionCompat.Token?` | Токен медиасеанса или `null`, пока он недоступен ||
|| `val pictureOnPictureRemoteActions: List<RemoteAction>?` | Доступные кнопки окна «Картинка в картинке» или `null`, пока список не готов ||
|| `val failure: Throwable?` | Последняя ошибка сервиса или `null`, если ошибок не было ||
|| `val isReleased: Boolean` | После вызова `release` возвращает `true` ||
|#


## CloudBackgroundManagerListener {#listener}

```kotlin
interface CloudBackgroundManagerListener
```

Методы вложенного интерфейса вызываются в главном потоке. Переопределите только нужные методы.

#|
|| **Метод** | **Описание** ||
|| `fun onPlayerReady(player: CloudVideoPlayer, playerInitConfig: PlayerInitConfig)` | Можно подключить интерфейс и задать источник ||
|| `fun onMediaSessionTokenUpdated(mediaSessionToken: MediaSessionCompat.Token?)` | Токен медиасеанса изменился ||
|| `fun onPictureOnPictureRemoteActionsChanged(action: List<RemoteAction>?)` | Изменился список кнопок для режима «Картинка в картинке» ||
|| `fun onFailure(throwable: Throwable)` | Сервис сообщил об ошибке ||
|| `fun onReleased()` | Менеджер завершил работу ||
|#


#### Полезные ссылки {#see-also}

* [Фоновое воспроизведение](../../background-playback.md)
* [Справочник SDK для Android](../index.md)
