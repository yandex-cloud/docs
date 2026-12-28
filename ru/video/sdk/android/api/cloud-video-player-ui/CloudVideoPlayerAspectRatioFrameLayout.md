---
title: CloudVideoPlayerAspectRatioFrameLayout в SDK видеоплеера для Android
description: Подбирает размеры области видео с учетом пропорций кадра.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-ui/CloudVideoPlayerAspectRatioFrameLayout.md
    type: text/markdown
    title: Markdown version
---

# CloudVideoPlayerAspectRatioFrameLayout

Подбирает размеры области видео с учетом пропорций кадра.

Модуль `cloud-video-player-ui`. Полное имя `com.yandex.cloud.video.player.ui.CloudVideoPlayerAspectRatioFrameLayout`.

```kotlin
class CloudVideoPlayerAspectRatioFrameLayout : FrameLayout
constructor(context: Context)
constructor(context: Context, attrs: AttributeSet?)
```

```kotlin
fun setAspectRatio(widthHeightRatio: Float)
var resizeMode: Int
```

Передайте отношение ширины к высоте в `setAspectRatio`. Свойство `resizeMode` задает, как разместить видео в доступной области.

#|
|| **Режим** | **Описание** ||
|| `val RESIZE_MODE_FIT: Int = 0` | Вписать видео целиком с сохранением пропорций. По краям могут остаться поля ||
|| `val RESIZE_MODE_FIXED_WIDTH: Int = 1` | Сохранить ширину и пересчитать высоту ||
|| `val RESIZE_MODE_FIXED_HEIGHT: Int = 2` | Сохранить высоту и пересчитать ширину ||
|| `val RESIZE_MODE_FILL: Int = 3` | Заполнить всю область. Пропорции кадра могут измениться ||
|| `val RESIZE_MODE_ZOOM: Int = 4` | Заполнить область с сохранением пропорций. Края кадра могут оказаться за ее пределами ||
|#


## Изменение пропорций {#listener}

Метод `setAspectRatioListener` регистрирует слушателя. Метод `onAspectRatioUpdated` получает заданное соотношение сторон, исходное соотношение сторон области и признак расхождения.

```kotlin
fun setAspectRatioListener(listener: CloudVideoPlayerAspectRatioFrameLayout.AspectRatioListener?)
interface AspectRatioListener
fun onAspectRatioUpdated(targetAspectRatio: Float, naturalAspectRatio: Float, aspectRatioMismatch: Boolean)
```


## Константы и типы {#values}

```kotlin
annotation class ResizeMode
```


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
