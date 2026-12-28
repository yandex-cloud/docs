---
title: CloudPlayerDebugView в SDK видеоплеера для Android
description: Показывает поверх видео битрейт, разрешение, сведения о буфере и кодеке.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-debug-ui/CloudPlayerDebugView.md
    type: text/markdown
    title: Markdown version
---

# CloudPlayerDebugView

Показывает поверх видео битрейт, разрешение, сведения о буфере и кодеке.

Модуль `cloud-video-player-debug-ui`. Полное имя `com.yandex.cloud.video.player.debug.ui.view.CloudPlayerDebugView`.

```kotlin
class CloudPlayerDebugView(context: Context, attributeSet: AttributeSet? = null, defStyleAttr: Int = 0) : FrameLayout, CloudVideoPlayerSkinView.OnPlayerChangeListener
```

Используйте компонент в отладочной сборке. Создайте `CloudPlayerDebugView(context)` в главном потоке. Сначала добавьте компонент плеера в иерархию представлений с `ViewTreeLifecycleOwner`, например на экран `ComponentActivity`. Панель собирает данные только для плеера, созданного SDK. Если у панели уже есть родитель, `attachToPlayerView` может выбросить `IllegalStateException`.

#|
|| **Метод** | **Описание** ||
|| `fun attachToPlayerView(playerView: CloudVideoPlayerSkinView)` | Подключает панель к [CloudVideoPlayerSkinView](../cloud-video-player-ui/CloudVideoPlayerSkinView.md). Можно вызвать до назначения плеера. При смене плеера панель переключится на новый экземпляр ||
|| `fun detachFromPlayerView()` | Останавливает обновление показателей и удаляет ссылки на плеер и компонент. После этого панель можно подключить снова ||
|#

При закрытии экрана вызовите `detachFromPlayerView()`.


## Смена плеера {#player-change}

Панель сама подписывается на замену экземпляра плеера и обрабатывает ее в методе `onPlayerChangeListener`.

```kotlin
fun onPlayerChangeListener(oldPlayer: CloudVideoPlayer?, newPlayer: CloudVideoPlayer?)
```


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
