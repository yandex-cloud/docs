[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Ошибки > PlaybackException.MediaException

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