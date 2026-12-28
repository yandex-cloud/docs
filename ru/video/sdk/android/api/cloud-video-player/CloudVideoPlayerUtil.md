---
title: CloudVideoPlayerUtil в SDK видеоплеера для Android
description: Предоставляет точку входа в SDK для приложений на Java.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player/CloudVideoPlayerUtil.md
    type: text/markdown
    title: Markdown version
---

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
