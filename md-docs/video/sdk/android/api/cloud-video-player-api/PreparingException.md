[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Ошибки > PlaybackException.PreparingException

# PlaybackException.PreparingException

Видео еще недоступно для воспроизведения.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException.PreparingException`.

```kotlin
class PreparingException(cause: Throwable) : PlaybackException
```

Например, обработка записи еще идет или трансляция не началась. В SDK 2.3.0 плеер не переходит в состояние `PlayerState.PREPARING`. Когда видео станет доступно, снова вызовите `setSource`.


#### Полезные ссылки {#see-also}

* [PlaybackException](PlaybackException.md)
* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)