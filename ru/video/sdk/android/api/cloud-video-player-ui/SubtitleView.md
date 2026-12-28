---
title: SubtitleView в SDK видеоплеера для Android
description: Показывает текстовые и графические субтитры поверх видео.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-ui/SubtitleView.md
    type: text/markdown
    title: Markdown version
---

# SubtitleView

Показывает текстовые и графические субтитры поверх видео.

Модуль `cloud-video-player-ui`. Полное имя `com.yandex.cloud.video.player.ui.text.SubtitleView`.

```kotlin
class SubtitleView : FrameLayout
constructor(context: Context)
constructor(context: Context, attrs: AttributeSet?)
```

Для собственного интерфейса создайте `SubtitleView(context)` и передавайте ему элементы [Cue](../cloud-video-player-api/Cue.md) при каждом вызове `PlayerListener.onCues`.


## Отображение {#display}

#|
|| **Метод** | **Описание** ||
|| `fun setCues(cues: List<Cue>?)` | Обновляет список субтитров. Чтобы очистить экран, передайте пустой список ||
|| `fun setViewType(viewType: Int)` | Задает способ отрисовки. В SDK доступен `VIEW_TYPE_CANVAS` ||
|| `fun setStyle(style: CaptionStyleCompat)` | Применяет оформление [CaptionStyleCompat](CaptionStyleCompat.md) ||
|| `fun setUserDefaultStyle()` | Применяет системные настройки оформления субтитров ||
|| `fun setUserDefaultTextSize()` | Учитывает размер шрифта, который пользователь выбрал в настройках субтитров Android ||
|| `fun setApplyEmbeddedStyles(applyEmbeddedStyles: Boolean)` | Разрешает применять стили из потока. По умолчанию включено ||
|| `fun setApplyEmbeddedFontSizes(applyEmbeddedFontSizes: Boolean)` | Разрешает применять размеры шрифта из потока. По умолчанию включено. Действует только при включенных встроенных стилях ||
|#


## Размер и положение {#size}

#|
|| **Метод** | **Описание** ||
|| `fun setFixedTextSize(unit: Int, size: Float)` | Задает размер шрифта в единицах `TypedValue` ||
|| `fun setFractionalTextSize(fractionOfHeight: Float)` | Задает размер как долю высоты компонента за вычетом отступов ||
|| `fun setFractionalTextSize(fractionOfHeight: Float, ignorePadding: Boolean)` | При `ignorePadding = true` использует полную высоту компонента ||
|| `fun setBottomPaddingFraction(bottomPaddingFraction: Float)` | Задает нижний отступ как долю доступной высоты, если у элемента не задана строка ||
|#

По умолчанию доля высоты для размера текста `DEFAULT_TEXT_SIZE_FRACTION` равна `0.0533f`, а доля нижнего отступа `DEFAULT_BOTTOM_PADDING_FRACTION` равна `0.08f`.


## Константы и типы {#values}

```kotlin
val DEFAULT_BOTTOM_PADDING_FRACTION: Float = 0.08f
val DEFAULT_TEXT_SIZE_FRACTION: Float = 0.0533f
val VIEW_TYPE_CANVAS: Int = 1
annotation class ViewType
```


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
