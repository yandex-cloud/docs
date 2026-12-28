[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Ошибки > PlaybackException

# PlaybackException

Сообщает о причине остановки воспроизведения в состоянии FATAL.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.exception.PlaybackException`.

```kotlin
open class PlaybackException(cause: Throwable) : Exception
```

Исходное исключение доступно в `cause`. Обработайте ошибку в `PlayerListener.onPlaybackError` или в `PlayerStateListener.onPlayerStateChanged` с двумя параметрами. Чтобы запустить воспроизведение после ошибки, вызовите `setSource`.


## Вложенные классы {#types}

* [AccessException](AccessException.md). Сервис отклонил запрос на доступ к видео.
* [ConfigException](ConfigException.md). Плеер получил недопустимые параметры.
* [DrmException](DrmException.md). Плееру не удалось получить лицензию DRM или расшифровать видео.
* [MediaException](MediaException.md). Плееру не удалось обработать медиаданные.
* [NetworkMediaException](NetworkMediaException.md). Не удалось выполнить сетевой запрос, необходимый для воспроизведения.
* [PreparingException](PreparingException.md). Видео еще недоступно для воспроизведения.
* [UnsupportedEnvironmentException](UnsupportedEnvironmentException.md). Устройство не поддерживает функцию, необходимую для воспроизведения.
* [Exception](Exception.md). Плеер не смог отнести ошибку к более узкой категории.


#### Полезные ссылки {#see-also}

* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)