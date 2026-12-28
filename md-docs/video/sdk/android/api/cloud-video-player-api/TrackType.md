[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Дорожки и качество > TrackType

# TrackType

Указывает, для какой части потока плеер возвращает дорожки.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.domain.track.TrackType`.

```kotlin
annotation class TrackType
```

Передайте тип в `getAvailableTracks` или `getCurrentTrack`. Поле `trackType` объекта [TrackVariant](TrackVariant.md) содержит одну из этих констант.

#|
|| **Константа** | **Значение** ||
|| `const val VIDEO: Int = 1` | Видео, в том числе варианты качества ||
|| `const val AUDIO: Int = 0` | Аудиодорожки ||
|| `const val TEXT: Int = 2` | Субтитры ||
|#


#### Полезные ссылки {#see-also}

* [Выбор качества видео, аудиодорожки и субтитров](../../track-selection.md)
* [Справочник SDK для Android](../index.md)