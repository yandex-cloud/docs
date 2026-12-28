---
title: CloudVideoPlayerView в SDK видеоплеера для Android
description: Выводит видео без готовой панели управления.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-ui/CloudVideoPlayerView.md
    type: text/markdown
    title: Markdown version
---

# CloudVideoPlayerView

Выводит видео без готовой панели управления.

Модуль `cloud-video-player-ui`. Полное имя `com.yandex.cloud.video.player.ui.CloudVideoPlayerView`.

```kotlin
class CloudVideoPlayerView : FrameLayout
constructor(context: Context)
constructor(context: Context, attrs: AttributeSet?)
constructor(context: Context, attrs: AttributeSet?, defStyleAttr: Int)
constructor(context: Context, attrs: AttributeSet?, defStyleAttr: Int, playerAttrs: AttributeSet?)
```

```kotlin
var player: CloudVideoPlayer?
```

Создайте `CloudVideoPlayerView(context)`. Плеер должен [работать в главном потоке](../cloud-video-player-api/PlayerInitConfig.md#properties). В этом же потоке присвойте свойству `player` экземпляр плеера, а при отсоединении — `null`.

Чтобы использовать готовые кнопки и меню настроек, выберите [CloudVideoPlayerSkinView](CloudVideoPlayerSkinView.md).

Чтобы перенести плеер на другой экран, передайте старый и новый компоненты в `switchTargetView`.


## Вывод видео {#surface}

```kotlin
fun switchTargetView(player: CloudVideoPlayer, oldPlayerView: CloudVideoPlayerView?, newPlayerView: CloudVideoPlayerView?)
```

#|
|| **Метод** | **Описание** ||
|| `fun getVideoSurfaceView(): View?` | Возвращает `SurfaceView` или `TextureView`. Если компонент вывода отсутствует, вернет `null` ||
|| `switchTargetView` | Статический метод. Переключает плеер между двумя компонентами ||
|| `fun setVisibility(visibility: Int)` | Меняет видимость компонента ||
|| `fun setKeepContentOnPlayerReset(keepContentOnPlayerReset: Boolean)` | При `true` сохраняет предыдущий кадр или обложку при смене плеера или источника, пока новый источник не подготовлен ||
|| `fun setShutterBackgroundColor(color: Int)` | Задает цвет фона, который закрывает кадр при сбросе ||
|| `fun setUseFirstFrame(useFirstFrame: Boolean)` | Включает или отключает заставку с первым кадром ||
|| `fun setShowBuffering(showBuffering: Int)` | При `SHOW_BUFFERING_NEVER` скрывает индикатор загрузки. При `SHOW_BUFFERING_WHEN_PLAYING` показывает его во время буферизации ||
|#


## Масштабирование {#scale}

#|
|| **Метод** | **Описание** ||
|| `fun getResizeMode(): Int` | Возвращает текущий режим масштабирования ||
|| `fun setResizeMode(resizeMode: Int)` | Применяет одну из констант [CloudVideoPlayerAspectRatioFrameLayout](CloudVideoPlayerAspectRatioFrameLayout.md) ||
|| `fun setAspectRatioListener(listener: CloudVideoPlayerAspectRatioFrameLayout.AspectRatioListener?)` | Регистрирует обработчик изменения пропорций кадра ||
|#


## Константы и типы {#values}

```kotlin
val SHOW_BUFFERING_NEVER: Int = 0
val SHOW_BUFFERING_WHEN_PLAYING: Int = 1
annotation class ShowBuffering
```


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
