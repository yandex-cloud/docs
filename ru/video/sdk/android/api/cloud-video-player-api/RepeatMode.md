---
title: RepeatMode в SDK видеоплеера для Android
description: Задает действие после завершения воспроизведения.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/RepeatMode.md
    type: text/markdown
    title: Markdown version
---

# RepeatMode

Задает действие после завершения воспроизведения.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.RepeatMode`.

```kotlin
annotation class RepeatMode
```

Передайте режим в `player.setRepeatMode(RepeatMode.INFINITY)`. Узнать текущий режим можно с помощью `player.getRepeatMode()`.

#|
|| **Константа** | **Значение** ||
|| `const val NONE: Int = 0` | Воспроизвести один раз. Режим по умолчанию ||
|| `const val INFINITY: Int = 1` | Повторять воспроизведение ||
|#


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Справочник SDK для Android](../index.md)
