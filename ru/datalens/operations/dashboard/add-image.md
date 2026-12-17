---
title: Как добавить изображение на дашборд в {{ datalens-full-name }}
description: Следуя данной инструкции, вы сможете добавить изображение на дашборд в {{ datalens-full-name }}.
alternate:
  - href: ru/datalens/operations/dashboard/add-image.md
    type: text/markdown
    title: Markdown version
---

# Добавление изображения на дашборд в {{ datalens-full-name }}

Для добавления [изображения](../../dashboard/widget.md#image) на дашборд выполните следующее:


{% include [datalens-workbooks-collections-select-note](../../../_includes/datalens/operations/datalens-workbooks-collections-select-note.md) %}


1. На панели слева нажмите ![image](../../../_assets/console-icons/layout-cells-large.svg) **Дашборды** и выберите нужный дашборд. Если у вас нет дашборда, [создайте его](create.md).
1. В верхней части страницы нажмите кнопку **Редактировать**.
1. На панели в нижней части страницы зажмите ![image](../../../_assets/console-icons/picture.svg) **Изображение** и перетащите его в нужную область.

   ![image](../../../_assets/datalens/operations/widget-select-image.png =535x47)

1. Настройте виджет:

   * Добавьте ссылку на [изображение](../../dashboard/markdown.md#image), размещенное в хранилище [{{ objstorage-full-name }}]({{ link-docs }}/storage/quickstart).

     {% note warning %}

     В {{ objstorage-full-name }} необходимо задать настройки [CORS](../../../storage/operations/buckets/cors.md) для бакета с изображением:

     {% include [datalens-cors-settings-note](../../../_includes/datalens/datalens-cors-settings-note.md) %}

     {% endnote %}

   * (опционально) Укажите альтернативный текст, который будет отображаться, если не удастся загрузить изображение.
   * (опционально) Отключите опцию сохранения соотношения сторон при изменении размеров виджета. По умолчанию опция включена.

1. Нажмите кнопку **Добавить**. Виджет отобразится на дашборде.
