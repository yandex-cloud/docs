---
title: PlaybackException.ConfigException в SDK видеоплеера для Android
description: Плеер получил недопустимые параметры.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/ConfigException.md
    type: text/markdown
    title: Markdown version
---

# PlaybackException.ConfigException

Плеер получил недопустимые параметры.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException.ConfigException`.

```kotlin
class ConfigException(cause: Throwable) : PlaybackException
```

Проверьте [PlayerInitConfig](PlayerInitConfig.md) и [PlaybackConfig](PlaybackConfig.md). В частности, `contentUrl` должен содержать непустой URL. При изменении настроек инициализации создайте плеер заново.


#### Полезные ссылки {#see-also}

* [PlaybackException](PlaybackException.md)
* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)
