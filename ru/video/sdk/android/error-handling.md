---
title: Обработка ошибок в SDK видеоплеера {{ video-full-name }} для Android
description: Узнайте, как отличить ошибку от завершения воспроизведения, определить причину ошибки и повторно запустить видео.
alternate:
  - href: ru/video/sdk/android/error-handling.md
    type: text/markdown
    title: Markdown version
---

# Обработка ошибок

Если после ошибки плеер не может самостоятельно возобновить воспроизведение, он переходит в состояние `PlayerState.FATAL`. Объект [PlaybackException](api/cloud-video-player-api/PlaybackException.md) содержит исходное исключение в свойстве `cause`.


## Получите причину остановки {#listen}

Если вы уже обрабатываете события [PlayerListener](api/cloud-video-player-api/PlayerListener.md), переопределите `onPlaybackError(playbackException: PlaybackException)`. Если экран подключается к уже созданному плееру, используйте [PlayerStateListener](api/cloud-video-player-api/PlayerStateListener.md) с параметром `getLastValue = true`. Так вы получите причину и в том случае, если ошибка произошла до подписки.

```kotlin
val errorListener = object : PlayerStateListener {
    override fun onPlayerStateChanged(state: Int) = Unit

    override fun onPlayerStateChanged(state: Int, error: PlaybackException?) {
        if (state != PlayerState.FATAL || error == null) return
        val message = when (error) {
            is PlaybackException.NetworkMediaException -> "Проверьте подключение к сети"
            is PlaybackException.AccessException -> "Нет доступа к видео"
            is PlaybackException.DrmException -> "Не удалось воспроизвести защищенное видео"
            is PlaybackException.PreparingException -> "Видео еще не готово"
            else -> "Не удалось воспроизвести видео"
        }
        Toast.makeText(this@MainActivity, message, Toast.LENGTH_LONG).show()
    }
}
player.addPlayerStateChangeListener(getLastValue = true, listener = errorListener)
```

При закрытии экрана вызовите `player.removePlayerStateChangeListener(errorListener)`. Если подписались обоими способами, одно и то же сообщение может появиться дважды.


## Повторите попытку {#retry}

После восстановления сети предложите пользователю повторить попытку. В обработчике кнопки передайте плееру последнюю конфигурацию.

```kotlin
player.getPlaybackConfig()?.let { config ->
    player.setSource(config)
}
```

Если в конфигурации `autoPlay` равен `false`, для начала просмотра вызовите `play()`. Если причина в адресе потока, передайте исправленный [PlaybackConfig](api/cloud-video-player-api/PlaybackConfig.md). При ошибке доступа сначала проверьте права на видео.


## Отличите ошибку от завершения просмотра {#end}

Во время подготовки видео плеер переходит в `BUFFERING`. Когда воспроизведение завершается, он переходит в `ENDED`. Обрабатывайте ошибку, только если плеер перешел в `FATAL` и передал исключение.

В SDK 2.3.0 плеер не переходит в состояния `PREPARING`, `CANCELLED` и `FINISHED`. Если вы получили [PreparingException](api/cloud-video-player-api/PreparingException.md), дождитесь, когда видео станет доступно, и снова вызовите `setSource`.


## Проверьте доступ к защищенному видео {#drm}

Ошибка [PlaybackException.DrmException](api/cloud-video-player-api/DrmException.md) означает, что плеер не смог получить лицензию DRM или расшифровать видео.

Если сервер лицензий требует авторизации, проверьте токен или cookie в [DrmConfig](api/cloud-video-player-api/DrmConfig.md). Если для воспроизведения видео требуется аутентификация, задайте токен в [Credentials.authToken](api/cloud-video-player-api/Credentials.md#properties).

Если вы изменили настройки DRM, освободите ресурсы старого плеера методом `destroy()`. Создайте плеер с обновленным [PlayerInitConfig](api/cloud-video-player-api/PlayerInitConfig.md) и снова вызовите `setSource`.


## Соберите сведения об ошибке {#diagnostics}

Для диагностики сохраните [идентификатор сессии воспроизведения](analytics-and-tracking.md#vsid) и [тип исключения](api/cloud-video-player-api/PlaybackException.md#types). Не записывайте в журнал ссылки с параметрами авторизации.
