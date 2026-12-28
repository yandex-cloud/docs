---
title: CaptionStyleCompat в SDK видеоплеера для Android
description: Задает цвета, оформление краев и шрифт субтитров.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-ui/CaptionStyleCompat.md
    type: text/markdown
    title: Markdown version
---

# CaptionStyleCompat

Задает цвета, оформление краев и шрифт субтитров.

Модуль `cloud-video-player-ui`. Полное имя `com.yandex.cloud.video.player.ui.text.CaptionStyleCompat`.

```kotlin
class CaptionStyleCompat
constructor(foregroundColor: Int, backgroundColor: Int, windowColor: Int, edgeType: Int, edgeColor: Int, typeface: Typeface?)
```

Передайте стиль в `setStyle` компонента [SubtitleView](SubtitleView.md). Чтобы воспользоваться готовым стилем, передайте `CaptionStyleCompat.DEFAULT`. Для преобразования системных настроек вызовите `CaptionStyleCompat.createFromCaptionStyle(style)` с объектом `CaptioningManager.CaptionStyle`.

#|
|| **Параметр** | **Описание** ||
|| `val foregroundColor: Int` | Цвет текста ||
|| `val backgroundColor: Int` | Цвет фона текста ||
|| `val windowColor: Int` | Цвет окна субтитров ||
|| `val edgeType: Int` | Вариант оформления края символов ||
|| `val edgeColor: Int` | Цвет края ||
|| `val typeface: Typeface?` | Гарнитура шрифта ||
|#

Для `edgeType` доступны `EDGE_TYPE_NONE` (без эффекта), `EDGE_TYPE_OUTLINE` (контур), `EDGE_TYPE_DROP_SHADOW` (тень), `EDGE_TYPE_RAISED` (выпуклый текст) и `EDGE_TYPE_DEPRESSED` (вдавленный текст). Константа `USE_TRACK_COLOR_SETTINGS` позволяет использовать настройки цвета из дорожки.

```kotlin
fun createFromCaptionStyle(captionStyle: CaptioningManager.CaptionStyle): CaptionStyleCompat
```


## Константы и типы {#values}

```kotlin
val DEFAULT: CaptionStyleCompat
val EDGE_TYPE_DEPRESSED: Int = 4
val EDGE_TYPE_DROP_SHADOW: Int = 2
val EDGE_TYPE_NONE: Int = 0
val EDGE_TYPE_OUTLINE: Int = 1
val EDGE_TYPE_RAISED: Int = 3
val USE_TRACK_COLOR_SETTINGS: Int = 1
annotation class EdgeType
```


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
