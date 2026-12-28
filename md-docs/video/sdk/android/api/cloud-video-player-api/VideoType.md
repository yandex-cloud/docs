[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Воспроизведение > VideoType

# VideoType

Определяет, от какого момента плеер отсчитывает время.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.VideoType`.

```kotlin
annotation class VideoType
```

Время для всех типов видео измеряется в миллисекундах. Пока тип неизвестен, `getVideoType()` возвращает `null`. Об изменении типа сообщает `PlayerListener.onVideoTypeChanged`.

#|
|| **Константа** | **Значение** ||
|| `const val VOD: Int = 0` | Видео по запросу. Длительность фиксирована. Позиция отсчитывается от начала видео ||
|| `const val EVENT: Int = 2` | Событийная трансляция. Позиция отсчитывается от начала трансляции. Во время эфира диапазон перемотки расширяется ||
|| `const val LIVE: Int = 1` | Прямая трансляция. Позиция отсчитывается от начала эпохи Unix. Длительность равна `CloudVideoPlayer.TIME_INFINITY` ||
|#


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Справочник SDK для Android](../index.md)