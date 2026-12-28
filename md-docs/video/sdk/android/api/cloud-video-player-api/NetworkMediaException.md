[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Ошибки > PlaybackException.NetworkMediaException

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