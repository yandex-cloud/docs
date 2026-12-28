---
title: Cue в SDK видеоплеера для Android
description: Описывает текст или изображение субтитров, их размер и положение в кадре.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/Cue.md
    type: text/markdown
    title: Markdown version
---

# Cue

Описывает текст или изображение субтитров, их размер и положение в кадре.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.text.Cue`.

```kotlin
class Cue
```

Плеер передает элементы в составе [CueGroup](CueGroup.md). Для текста используйте `text`, для графических субтитров используйте `bitmap`. Чтобы создать элемент, вызовите `Cue.Builder()`.


## Содержимое и оформление {#content}

#|
|| **Поле** | **Описание** ||
|| `val text: CharSequence?` | Текст субтитров. Для изображения равен `null` ||
|| `val bitmap: Bitmap?` | Изображение. Для текстовых субтитров равно `null` ||
|| `val textAlignment: Layout.Alignment?` | Выравнивание текста ||
|| `val multiRowAlignment: Layout.Alignment?` | Выравнивание строк многострочного текста ||
|| `val textSize: Float` | Размер текста в единицах `textSizeType` ||
|| `val textSizeType: Int` | `TEXT_SIZE_TYPE_ABSOLUTE` задает размер в пикселях. `TEXT_SIZE_TYPE_FRACTIONAL` задает долю высоты без отступов, `TEXT_SIZE_TYPE_FRACTIONAL_IGNORE_PADDING` учитывает всю высоту ||
|| `val windowColorSet: Boolean` | Указывает, задан ли цвет окна ||
|| `val windowColor: Int` | Цвет окна субтитров. Используется, если `windowColorSet` равен `true` ||
|| `val shearDegrees: Float` | Наклон текста в градусах ||
|#


## Положение и размер {#layout}

#|
|| **Поле** | **Описание** ||
|| `val line: Float` | Координата строки в единицах `lineType` ||
|| `val lineType: Int` | `LINE_TYPE_FRACTION` задает долю области вывода, `LINE_TYPE_NUMBER` задает номер строки ||
|| `val position: Float` | Положение вдоль строки как доля размера области вывода ||
|| `val lineAnchor: Int` | Точка привязки для `line` ||
|| `val positionAnchor: Int` | Точка привязки для `position` ||
|| `val size: Float` | Доля доступного размера вдоль строки ||
|| `val bitmapHeight: Float` | Высота изображения как доля высоты области вывода ||
|| `val verticalType: Int` | Направление вертикального текста. `VERTICAL_TYPE_RL` располагает столбцы справа налево, `VERTICAL_TYPE_LR` слева направо ||
|#

Для привязки выберите начало (`ANCHOR_TYPE_START`), середину (`ANCHOR_TYPE_MIDDLE`) или конец (`ANCHOR_TYPE_END`). Значения `DIMEN_UNSET` и `TYPE_UNSET` обозначают незаданные размеры и типы соответственно. `Cue.EMPTY` содержит пустой текст.


## Cue.Builder {#builder}

Задайте текст или изображение и вызовите `build()`. Чтобы продолжить настройку, объедините вызовы методов в цепочку.

```kotlin
val cue = Cue.Builder().setText("Субтитры").setPosition(0.5f)
    .setPositionAnchor(Cue.ANCHOR_TYPE_MIDDLE).build()
```

Метод `setText` принимает текст, а `setBitmap` принимает изображение. Передайте только одно из этих значений. Не передавайте `null` в эти методы. Чтобы разместить субтитры в кадре, используйте `setLine`, `setPosition` и `setPositionAnchor`. Вызов `buildUpon()` создает построитель на основе существующего элемента. Метод `toBundle()` сохраняет данные элемента в `Bundle`.

```kotlin
fun buildUpon(): Cue.Builder
fun toBundle(): Bundle
```

```kotlin
class Builder
fun build(): Cue
fun clearWindowColor(): Cue.Builder
fun isWindowColorSet(): Boolean
fun setLine(line: Float, lineType: Int): Cue.Builder
fun setMultiRowAlignment(multiRowAlignment: Layout.Alignment?): Cue.Builder
fun setShearDegrees(shearDegrees: Float): Cue.Builder
fun setTextSize(textSize: Float, textSizeType: Int): Cue.Builder
var bitmap: Bitmap?
var bitmapHeight: Float
val line: Float
var lineAnchor: Int
val lineType: Int
var position: Float
var positionAnchor: Int
var size: Float
var text: CharSequence?
var textAlignment: Layout.Alignment?
val textSize: Float
val textSizeType: Int
var verticalType: Int
var windowColor: Int
```


## Константы и типы {#values}

```kotlin
val ANCHOR_TYPE_END: Int = 2
val ANCHOR_TYPE_MIDDLE: Int = 1
val ANCHOR_TYPE_START: Int = 0
val DIMEN_UNSET: Float = -3.4028235E38f
val EMPTY: Cue
val LINE_TYPE_FRACTION: Int = 0
val LINE_TYPE_NUMBER: Int = 1
val TEXT_SIZE_TYPE_ABSOLUTE: Int = 2
val TEXT_SIZE_TYPE_FRACTIONAL: Int = 0
val TEXT_SIZE_TYPE_FRACTIONAL_IGNORE_PADDING: Int = 1
val TYPE_UNSET: Int = -2147483648
val VERTICAL_TYPE_LR: Int = 2
val VERTICAL_TYPE_RL: Int = 1
annotation class LineType
annotation class VerticalType
annotation class TextSizeType
annotation class AnchorType
```


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
