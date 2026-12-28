[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Создание плеера > CloudVideoPlayerUtil

# CloudVideoPlayerUtil

Предоставляет точку входа в SDK для приложений на Java.

Модуль `cloud-video-player`. Полное имя `com.yandex.cloud.video.player.CloudVideoPlayerUtil`.

```kotlin
object CloudVideoPlayerUtil
```

```kotlin
fun getCloudVideoPlayerFactoryInstance(): CloudVideoPlayerFactory
```

Статический метод `getCloudVideoPlayerFactoryInstance()` возвращает [CloudVideoPlayerFactory](../cloud-video-player-api/CloudVideoPlayerFactory.md). Задайте настройки в `PlayerInitConfig.Builder` и передайте их фабрике.

```java
CloudVideoPlayerFactory factory = CloudVideoPlayerUtil.getCloudVideoPlayerFactoryInstance();
CloudVideoPlayer player = factory.createPlayer(
    context,
    new PlayerInitConfig.Builder(false).build()
);
```

После завершения работы вызовите `player.destroy()`.


#### Полезные ссылки {#see-also}

* [Начало работы с SDK видеоплеера для Android](../../getting-started.md)
* [Справочник SDK для Android](../index.md)