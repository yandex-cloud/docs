[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Создание плеера > CloudVideoPlayerFactory

# CloudVideoPlayerFactory

Создает независимые экземпляры плеера.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.domain.factory.CloudVideoPlayerFactory`.

```kotlin
interface CloudVideoPlayerFactory
```

Чтобы вызвать функцию расширения `getInstance()`, импортируйте ее из модуля `cloud-video-player`.

```kotlin
import com.yandex.cloud.video.player.api.domain.factory.CloudVideoPlayerFactory
import com.yandex.cloud.video.player.api.model.config.PlayerInitConfig
import com.yandex.cloud.video.player.getInstance

val factory = CloudVideoPlayerFactory.getInstance()
val player = factory.createPlayer(context, PlayerInitConfig(usePlayerInitThread = false))
```

#|
|| **Сигнатура** | **Описание** ||
|| `fun CloudVideoPlayerFactory.Companion.getInstance(): CloudVideoPlayerFactory` | Возвращает общую фабрику. Для Java используйте [CloudVideoPlayerUtil](../cloud-video-player/CloudVideoPlayerUtil.md) ||
|| `fun createPlayer(context: Context, config: PlayerInitConfig): CloudVideoPlayer` | Создает плеер с контекстом Android и настройками [PlayerInitConfig](PlayerInitConfig.md) ||
|#

Для каждого созданного экземпляра [CloudVideoPlayer](CloudVideoPlayer.md) вызовите `destroy()`, когда он больше не нужен.


#### Полезные ссылки {#see-also}

* [Начало работы с SDK видеоплеера для Android](../../getting-started.md)
* [Справочник SDK для Android](../index.md)