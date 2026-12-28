---
title: Фоновое воспроизведение
description: Оставьте звук включенным при сворачивании приложения и добавьте управление воспроизведением в уведомление Android.
alternate:
  - href: ru/video/sdk/android/background-playback.md
    type: text/markdown
    title: Markdown version
---

# Фоновое воспроизведение

Чтобы звук продолжал воспроизводиться после сворачивания приложения, передайте управление плеером сервису. [CloudPlayerBackgroundManager](api/cloud-video-player-mediasession/CloudPlayerBackgroundManager.md) создает плеер, поддерживает медиасеанс и сообщает, когда можно задать источник.


## Подключите модуль {#dependency}

Добавьте зависимость к [библиотекам из примера](getting-started.md#dependencies).

```kotlin
implementation("com.yandex.cloud.video.player:cloud-video-player-mediasession:2.3.0")
```

Сервис и разрешения для его работы уже объявлены в манифесте библиотеки. В приложении оставьте разрешение `INTERNET`.


## Подключите экран к сервису {#connect}

В `onCreate` из начального примера оставьте вызов `super.onCreate`, создание `playerView` и вызов `setContentView`. Удалите поле `player` и обработчики `onStop` и `onDestroy` из начального примера. Теперь плеером управляет сервис.

Добавьте импорты для модуля фонового воспроизведения.

```kotlin
import com.yandex.cloud.video.player.mediasession.api.CloudPlayerBackgroundManager
import com.yandex.cloud.video.player.mediasession.api.getInstance
import com.yandex.cloud.video.player.mediasession.api.model.CloudMedia
import com.yandex.cloud.video.player.mediasession.api.model.CloudMediaConfig
```

В классе `MainActivity` сохраните полную ссылку на видео из {{ video-name }} в свойстве `videoUrl` типа `String`. Добавьте настройки уведомления и слушателя событий сервиса. Для сообщения об ошибке импортируйте `android.widget.Toast`. Методы слушателя вызываются в главном потоке.

```kotlin
private lateinit var manager: CloudPlayerBackgroundManager
private val mediaConfig = CloudMediaConfig {
    availableMediaActions = setOf(
        CloudMedia.ACTION_REWIND,
        CloudMedia.ACTION_FAST_FORWARD
    )
}

private val listener = object : CloudPlayerBackgroundManager.CloudBackgroundManagerListener {
    override fun onPlayerReady(player: CloudVideoPlayer, playerInitConfig: PlayerInitConfig) {
        playerView.player = player
        if (player.getPlaybackConfig() == null) {
            player.setSource(PlaybackConfig(videoUrl) { autoPlay = true })
        }
    }

    override fun onFailure(throwable: Throwable) {
        Toast.makeText(this@MainActivity, "Сервис недоступен", Toast.LENGTH_LONG).show()
    }
}
```

При повторном подключении передайте те же настройки `PlayerInitConfig`. Если они изменились, сервис освободит плеер и создаст новый для всех подключенных экранов. Каждый слушатель получит новый плеер в `onPlayerReady`.

Если сервис сохранил плеер, проверка `getPlaybackConfig()` позволяет продолжить просмотр без повторной загрузки видео. Чтобы запустить другое видео по выбору пользователя, явно вызовите `setSource` с новым адресом.

В `onStart` получите менеджер и подключите экран к сервису. В `onStop` вызовите `disconnect` у этого же менеджера. Передайте ему слушателя, которого указали в `connect`.

```kotlin
override fun onStart() {
    super.onStart()
    manager = CloudPlayerBackgroundManager.getInstance()
    manager.connect(this, PlayerInitConfig(usePlayerInitThread = false), mediaConfig, listener)
}

override fun onStop() {
    playerView.player = null
    manager.disconnect(this, listener)
    super.onStop()
}
```

Запустите видео и сверните приложение. Убедитесь, что звук по-прежнему слышен. Вернитесь в приложение. Видео должно продолжиться с текущей позиции.


## Настройте уведомление {#notification}

Перемотку плеер выполняет сам. Если приложение управляет списком видео, добавьте `ACTION_SKIP_TO_NEXT` или `ACTION_SKIP_TO_PREVIOUS` и задайте соответствующие `PendingIntent` для переходов. Для нажатия на само уведомление задайте `notificationTapAction`. Изменить настройки без переподключения можно через `manager.updateMediaConfig(mediaConfig)`. Настройки описаны в [CloudMediaConfig](api/cloud-video-player-mediasession/CloudMediaConfig.md) и [CloudMedia](api/cloud-video-player-mediasession/CloudMedia.md).


## Завершите воспроизведение {#release}

Когда пользователь явно завершит просмотр, вызовите `manager.release(this)` в обработчике закрытия. Это остановит сервис для всех подключенных экранов.

После вызова `release` менеджер больше не принимает подключения. Если пользователь начнет новый просмотр до следующего вызова `onStart()`, перед подключением снова выполните `manager = CloudPlayerBackgroundManager.getInstance()`.


#### Полезные ссылки {#see-also}

* [Режим «Картинка в картинке»](pip-integration.md#actions)
* [Справочник API](api/index.md)
