[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Ошибки > PlaybackException.DrmException

# PlaybackException.DrmException

Плееру не удалось получить лицензию DRM или расшифровать видео.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException.DrmException`.

```kotlin
class DrmException(cause: Throwable) : PlaybackException
```

Если сервер лицензий требует авторизации, проверьте токен или cookie в [DrmConfig](DrmConfig.md). После изменения настроек создайте плеер заново с обновленным [PlayerInitConfig](PlayerInitConfig.md).


#### Полезные ссылки {#see-also}

* [PlaybackException](PlaybackException.md)
* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)