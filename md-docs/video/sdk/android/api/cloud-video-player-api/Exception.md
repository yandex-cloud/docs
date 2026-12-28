[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Ошибки > PlaybackException.Exception

# PlaybackException.Exception

Плеер не смог отнести ошибку к более узкой категории.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException.Exception`.

```kotlin
class Exception(cause: Throwable) : PlaybackException
```

Для диагностики используйте `cause` и [идентификатор сессии воспроизведения](../../analytics-and-tracking.md#vsid). В коде указывайте `PlaybackException.Exception`, чтобы отличить этот класс от `kotlin.Exception`.


#### Полезные ссылки {#see-also}

* [PlaybackException](PlaybackException.md)
* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)