---
title: PlaybackException.NetworkMediaException в SDK видеоплеера для Android
description: Не удалось выполнить сетевой запрос, необходимый для воспроизведения.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/NetworkMediaException.md
    type: text/markdown
    title: Markdown version
---

# PlaybackException.NetworkMediaException

Не удалось выполнить сетевой запрос, необходимый для воспроизведения.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException.NetworkMediaException`.

```kotlin
class NetworkMediaException(cause: Throwable) : PlaybackException
```

Ошибка может возникнуть при загрузке манифеста или сегмента видео. Проверьте подключение и доступность источника. После восстановления связи предложите пользователю повторить попытку.


#### Полезные ссылки {#see-also}

* [PlaybackException](PlaybackException.md)
* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)
