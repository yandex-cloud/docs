---
title: Тепловая карта в {{ datalens-full-name }}
description: Из статьи вы узнаете, как в {{ datalens-full-name }} создать и настроить тип визуализации Тепловая карта.
alternate:
  - href: ru/datalens/visualization-ref/heat-map-chart.md
    type: text/markdown
    title: Markdown version
---

# Тепловая карта ![](../../_assets/datalens/heatmap.svg) в {{ datalens-full-name }}

Тепловая карта показывает плотность распределения точек. Области на карте окрашиваются градиентом от зеленого цвета к красному: чем больше точек сгруппированы в области, тем ближе к красному будет ее цвет. 


{% include [geointellect-using](../../_includes/datalens/visualization-ref/geointellect-using.md) %}


### Что нужно знать о тепловых картах

+ Тепловые карты используются для отображения скоплений большого количества точек.

   {% note info %}

   Если точек мало, это может исказить выявленные зависимости.

   {% endnote %}

+ Тепловая карта наиболее эффективна при работе с набором данных, содержащим много точек в небольшой географической области. 

   Если точек на карте немного, интенсивность их цвета может быть выражена значением показателя: чем выше значение показателя, тем ближе к красному будет цвет точки.

+ Тепловая карта помогает найти зависимости, которые могли быть скрыты из-за перекрывающихся точек на карте (в случае с [точечной](point-map-chart.md) картой). 

   Например, с помощью тепловой карты можно определить районы, в которые наиболее часто заказывают доставку.

   ![heat-map](../../_assets/datalens/visualization-ref/heatmap/heatmap.png =800x)

## Секции в визарде {#wizard-sections}

Секция<br/> в визарде| Описание
----- | ----
Теплокарта (Геоточки) | Измерение с типом [Геоточка](../dataset/data-types.md#geopoint).
Цвета  | Измерение или показатель. Влияет на интенсивность закрашивания точек.
Фильтры слоя | Измерение или показатель. Используется в качестве фильтра текущего слоя.
Фильтры | Измерение или показатель. Используется в качестве фильтра всего чарта.

## Создание тепловой карты {#create-diagram}

{% include [datalens-workbooks-collections-note](../../_includes/datalens/operations/datalens-workbooks-collections-note-step4.md) %}

1. {% include [create-1](../../_includes/datalens/visualization-ref/create-1.md) %}
1. {% include [create-2](../../_includes/datalens/visualization-ref/create-2.md) %}
1. {% include [create-3](../../_includes/datalens/visualization-ref/create-3.md) %}
1. {% include [create-4](../../_includes/datalens/visualization-ref/create-4.md) %}
1. {% include [create-5](../../_includes/datalens/visualization-ref/create-5.md) %}
1. Выберите тип слоя **Теплокарта (Геоточки)**.
1. Перетащите измерение с типом [Геоточка](../dataset/data-types.md#geopoint) из датасета в секцию с выбором типа слоя.
1. Измените вес точек на тепловой карте. Для этого перенесите показатель в секцию **Цвета**.
1. (опционально) Измените [настройки цвета](#color-settings) для показателя.

{% include [datalens-map-scale-note](../../_includes/datalens/datalens-map-scale-note.md) %}

{% include [you-can-2](../../_includes/datalens/visualization-ref/you-can-2.md) %}

### Настройка цвета {#color-settings}

Чтобы изменить настройки цвета:

1. В секции **Цвета** нажмите значок ![image](../../_assets/console-icons/gear.svg) (значок появляется при наведении указателя на секцию).
1. В настройках цвета укажите:

   {% include [color-setting](../../_includes/datalens/visualization-ref/color-setting.md) %}

1. Нажмите кнопку **Применить**.

## Рекомендации {#recomendations}

* Используйте тепловую карту, если в наборе данных достаточно большое число точек. Если точек мало, это может исказить выявленные зависимости.
* Интенсивность закрашивания точек и областей на тепловой карте меняется в зависимости от масштаба. Обращайте на это внимание.


## Примеры использования {#examples}

* [{#T}](../tutorials/data-from-csv-geo-visualization.md)


{% include [see-also](../../_includes/datalens/visualization-ref/see-also-sub.md) %}