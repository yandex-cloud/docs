---
title: PlaybackException.MediaException в SDK видеоплеера для Android
description: Плееру не удалось обработать медиаданные.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/MediaException.md
    type: text/markdown
    title: Markdown version
---

# PlaybackException.MediaException

Плееру не удалось обработать медиаданные.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException.MediaException`.

```kotlin
class MediaException(cause: Throwable) : PlaybackException
```

Возможные причины включают поврежденный или неполный файл, неподдерживаемый кодек или контейнер. Проверьте формат источника и исходное исключение в `cause`.


#### Полезные ссылки {#see-also}

* [PlaybackException](PlaybackException.md)
* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)
