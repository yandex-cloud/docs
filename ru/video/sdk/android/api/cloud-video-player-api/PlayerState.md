---
title: PlayerState в SDK видеоплеера для Android
description: Описывает текущее состояние плеера.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/PlayerState.md
    type: text/markdown
    title: Markdown version
---

# PlayerState

Описывает текущее состояние плеера.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.PlayerState`.

```kotlin
annotation class PlayerState
```

Метод `getPlayerState()` возвращает текущее состояние как `Int`. Чтобы получать уведомления о переходах, зарегистрируйте [PlayerStateListener](PlayerStateListener.md).

#|
|| **Константа** | **Значение** ||
|| `const val IDLE: Int = 0` | Плеер создан, источник еще не задан ||
|| `const val PREPARING: Int = 7` | Ожидание начала трансляции или премьеры. SDK 2.3.0 не возвращает это состояние ||
|| `const val PLAY: Int = 1` | Видео воспроизводится ||
|| `const val BUFFERING: Int = 4` | Плеер готовит видео или загружает данные для продолжения воспроизведения ||
|| `const val PAUSE: Int = 2` | Воспроизведение приостановлено ||
|| `const val ENDED: Int = 3` | Воспроизведение завершилось ||
|| `const val CANCELLED: Int = 8` | Отмена трансляции или премьеры до начала. SDK 2.3.0 не возвращает это состояние ||
|| `const val FINISHED: Int = 9` | Завершение прямого эфира без записи. SDK 2.3.0 не возвращает это состояние ||
|| `const val FATAL: Int = 5` | Воспроизведение остановилось из-за ошибки. Для повтора вызовите `setSource` ||
|| `const val DESTROYED: Int = 6` | Плеер завершил работу. Для следующего просмотра создайте новый экземпляр ||
|#


#### Полезные ссылки {#see-also}

* [Управление воспроизведением и события](../../playback-and-events.md)
* [Справочник SDK для Android](../index.md)
