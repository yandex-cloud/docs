---
title: PlayerStateListener в SDK видеоплеера для Android
description: Получает уведомления о смене состояния плеера.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/PlayerStateListener.md
    type: text/markdown
    title: Markdown version
---

# PlayerStateListener

Получает уведомления о смене состояния плеера.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.domain.listener.PlayerStateListener`.

```kotlin
fun interface PlayerStateListener
```

Для подписки вызовите `player.addPlayerStateChangeListener(getLastValue = true, listener = listener)`. Плеер сразу передаст текущее состояние. При `false` слушатель получит только последующие изменения.

#|
|| **Метод** | **Описание** ||
|| `fun onPlayerStateChanged(state: Int)` | Принимает одно из значений [PlayerState](PlayerState.md). Для этой формы достаточно лямбда-выражения ||
|| `fun onPlayerStateChanged(state: Int, error: PlaybackException?)` | При переходе в `FATAL` плеер передает в параметре `error` объект [PlaybackException](PlaybackException.md). При переходе в `DESTROYED` в параметре `error` может остаться последняя ошибка. Перед обработкой ошибки проверьте, что `state == PlayerState.FATAL` и `error != null` ||
|#

По умолчанию метод с двумя параметрами вызывает метод с одним параметром. Чтобы узнать причину ошибки, переопределите обе формы. Когда закроете экран, вызовите `player.removePlayerStateChangeListener(listener)`.


#### Полезные ссылки {#see-also}

* [Обработка ошибок](../../error-handling.md)
* [Справочник SDK для Android](../index.md)
