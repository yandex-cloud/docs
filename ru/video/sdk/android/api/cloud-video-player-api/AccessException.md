---
title: PlaybackException.AccessException в SDK видеоплеера для Android
description: Сервис отклонил запрос на доступ к видео.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/AccessException.md
    type: text/markdown
    title: Markdown version
---

# PlaybackException.AccessException

Сервис отклонил запрос на доступ к видео.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException.AccessException`.

```kotlin
class AccessException(cause: Throwable) : PlaybackException
```

Проверьте доступ к видео и настройки [Credentials](Credentials.md). Например, у организации может быть отключен доступ к {{ video-name }}.


#### Полезные ссылки {#see-also}

* [PlaybackException](PlaybackException.md)
* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)
