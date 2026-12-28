[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Ошибки > PlaybackException.ConfigException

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