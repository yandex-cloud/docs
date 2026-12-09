---
title: Создание дашборда в {{ monium-name }}
description: Как создать и настроить дашборд в {{ monium-name }}, добавить лейблы, найти дашборд и создать его снапшот или скриншот.
alternate:
  - href: ru/monium/operations/dashboard/create.md
    type: text/markdown
    title: Markdown version
---

# Создание и управление дашбордом в {{ monium-name }}

[Дашборды](../../concepts/visualization/dashboard.md) — это визуальные панели, которые позволяют быстро оценить состояние и производительность ваших облачных ресурсов. Вы можете воспользоваться готовыми дашбордами, которые предоставляют многие сервисы, или создать свой собственный. 

Если у вас уже есть дашборд в {{ grafana-name }}, [импортируйте его конфигурацию](grafana-import.md) в {{ monium-name }}.

## Создание дашборда {#create}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. На главной странице [{{ monium-name }}]({{ link-monium }}) слева выберите ![alt](../../../_assets/console-icons/layout-cells-large.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}**.
  1. Слева вверху выберите проект каталога, в котором находится нужный ресурс.
  1. Справа вверху нажмите **Создать**.
  1. Добавьте [виджет](../../concepts/visualization/widget.md) на дашборд. Например, виджет **{{ ui-key.yacloud_monitoring.dashboard.widget-placeholder.add-title }}**.
      1. Нажмите **{{ ui-key.yacloud_monitoring.dashboard.widget-placeholder.add-title }}**.
      1. Введите текст в поле ввода.
      1. Выберите размер заголовка.
      1. Нажмите **{{ ui-key.yacloud_monitoring.actions.common.add }}**. Виджет с заголовком добавится на дашборд.
  1. Нажмите **{{ ui-key.yacloud_monitoring.actions.common.save }}** в правом верхнем углу.
  1. Введите имя дашборда и нажмите **{{ ui-key.yacloud_monitoring.actions.common.save }}**.

{% endlist %}
  
## Настройка дашборда {#settings}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}
  
  1. Перейдите в раздел ![alt](../../../_assets/console-icons/layout-cells-large.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}**.
  1. Выберите нужный дашборд.
  1. Справа вверху нажмите ![image](../../../_assets/console-icons/gear.svg) **{{ ui-key.yacloud_monitoring.header.action.settings }}** и выберите один из вариантов:
     * **{{ ui-key.yacloud_monitoring.dashboard.settings.tab.general }}**. В этом окне можно настроить:
       * **Заголовок** — отображается вверху дашборда.
       * **Имя** — используется в URL-ссылке на дашборд. Если имя не указано, в ссылке будет использоваться заголовок дашборда.
       * **Описание** — дополнительная информация о дашборде.
       * **{{ ui-key.yacloud_monitoring.dashboard.settings.general.labels.title }}** — [лейблы](#labels) для более гибкого поиска дашбордов.
     * **{{ ui-key.yacloud_monitoring.dashboard.settings.tab.json }}** — редактирование дашборда в формате JSON.
     * **{{ ui-key.yacloud_monitoring.component.parametrizer.parameters }}** — в этом окне можно добавить [параметры](add-parameters.md) для интерактивных дашбордов.
     * **{{ ui-key.yacloud_monitoring.wizard.tab.links-key-value }}** — в этом окне можно [добавить ссылки](../../concepts/visualization/context-links.md#dashboard-links) на внешние ресурсы или другие дашборды.
  1. Справа вверху нажмите ![image](../../../_assets/console-icons/floppy-disk.svg) **{{ ui-key.yacloud_monitoring.dashboard.dash.save }}**.

{% endlist %}

## Настройка лейблов на дашборде {#labels}

Лейбл — характеристика дашборда в формате `ключ=значение`, например `team=backend`. По лейблам можно искать и фильтровать дашборды.

Лейблы отличаются от [меток](../../concepts/data-model.md#label), которые описывают метрики, логи и трейсы и используются в запросах для поиска данных.

Чтобы добавить лейблы на дашборд:

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}
  
  1. Перейдите в раздел ![alt](../../../_assets/console-icons/layout-cells-large.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}**.
  1. Выберите нужный дашборд.
  1. Справа вверху нажмите ![image](../../../_assets/console-icons/gear.svg) **{{ ui-key.yacloud_monitoring.header.action.settings }}** и выберите **{{ ui-key.yacloud_monitoring.dashboard.settings.tab.general }}**.
  1. В блоке **{{ ui-key.yacloud_monitoring.dashboard.settings.general.labels.title }}** введите значения в формате `ключ=значение`.
  1. Нажмите **{{ ui-key.yacloud_monitoring.navigation.dialogs.button_save }}**.
  1. Справа вверху нажмите ![image](../../../_assets/console-icons/floppy-disk.svg) **{{ ui-key.yacloud_monitoring.dashboard.dash.save }}**.

{% endlist %}

## Настройка комментариев {#comment}

Добавляйте [комментарии](../../concepts/visualization/dashboard.md#comments) к моментам или интервалам времени на графиках.

### Добавление комментария на график {#add-comment}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. В разделе **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}** откройте нужный дашборд.
  1. На графике дашборда или в режиме редактирования графика нажмите на точку или выделите интервал.
  1. В тултипе нажмите **Добавить комментарий**.

     ![Добавление комментария к выбранному интервалу на графике](../../../_assets/monium/tooltip-add-comment.png)

  1. Введите комментарий.
  1. В списке **Применить комментарий** выберите нужные графики или вариант **Ко всему дашборду**.
  1. При необходимости измените момент или интервал в полях **Дата и время**.
  1. Выберите **Цвет** отметки.
  1. Нажмите **Сохранить**.

{% endlist %}

### Просмотр комментария {#view-comments}

Наведите указатель на треугольную отметку под осью времени, чтобы увидеть текст комментария. Нажмите на отметку, чтобы открыть тултип с текстом, автором и отмеченным моментом или интервалом. Здесь же можно [изменить или удалить комментарий](#edit-delete-comment).

![Просмотр комментария с кнопками редактирования и удаления](../../../_assets/monium/comment-details.png =451x)

В тултипе графика видно число комментариев. Чтобы открыть ленту комментариев, нажмите ![Комментарии](../../../_assets/console-icons/comment.svg) в левом верхнем углу тултипа. В ленте отображаются только комментарии к временному диапазону, для которого открыт тултип.

В ленте доступны поиск по тексту и фильтр по текущему графику. Здесь же можно добавлять и удалять комментарии.

### Изменение или удаление комментария {#edit-delete-comment}

Чтобы изменить или удалить комментарий, откройте его на графике или в ленте и нажмите ![image](../../../_assets/console-icons/pencil.svg) или удалить комментарий {#edit-delete-comment}

Чтобы изменить или удалить комментарий, откройте его на графике или в ленте и нажмите ![image](../../../_assets/console-icons/pencil.svg) или ![image](../../../_assets/console-icons/trash-bin.svg).

### Настройка отображения комментариев {#show-hide-comments}

Комментарии включены по умолчанию. Изменить это можно в [настройках дашборда](#settings). Чтобы скрыть комментарии и оставить только метрики, используйте контекстное меню дашборда.

## Поиск дашбордов {#search}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. Перейдите в раздел ![alt](../../../_assets/console-icons/layout-cells-large.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}**.
  1. В поле **{{ ui-key.yacloud_monitoring.component.entities-list.common-filter-placeholder }}** начните вводить один из параметров поиска:
     * ID (идентификатор);
     * заголовок;
     * имя или описание дашборда;
     * ключ или значение лейбла.

{% endlist %}

## Создание снапшота и скриншота дашборда {#create-snapshot}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. В разделе ![alt](../../../_assets/console-icons/layout-cells-large.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}** откройте нужный дашборд.
  1. Задайте временной интервал и, если нужно, значения параметров.
  1. Справа вверху рядом с кнопкой ![image](../../../_assets/console-icons/arrow-shape-turn-up-right.svg) **Поделиться** нажмите ![image](../../../_assets/console-icons/chevron-down.svg) и выберите:

     * В разделе **Поделиться снапшотом** → **Короткая ссылка** или **Код для вставки в Трекер**. Ссылка или код сохранится в буфере обмена.
     * В разделе **Поделиться скриншотом** → **Получить ссылку** или **Копировать в буфер обмена**.

{% endlist %}

Чтобы вернуться из снапшота к исходному дашборду с актуальными данными, нажмите **Перейти к актуальному дашборду**. Подробнее в разделе [{#T}](../../concepts/visualization/snapshots.md).

#### Что дальше {#what-is-next}

- [Концепции дашбордов](../../concepts/visualization/dashboard.md)
- [Концепции виджетов](../../concepts/visualization/widget.md)
- [{#T}](add-widget.md)
