[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Ошибки > PlaybackException.AccessException

# PlaybackException.AccessException

Сервис отклонил запрос на доступ к видео.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException.AccessException`.

```kotlin
class AccessException(cause: Throwable) : PlaybackException
```

Проверьте доступ к видео и настройки [Credentials](Credentials.md). Например, у организации может быть отключен доступ к Cloud Video.


#### Полезные ссылки {#see-also}

* [PlaybackException](PlaybackException.md)
* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)