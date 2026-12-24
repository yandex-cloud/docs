---
title: Посмотреть детализацию использования сервисов в {{ datalens-full-name }}
description: Следуя данной инструкции, вы сможете посмотреть детализацию использования сервисов в {{ datalens-name }}.
alternate:
  - href: ru/billing/operations/dashboard.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть детализацию использования сервисов в {{ datalens-full-name }}


Вы можете посмотреть сведения по использованию сервисов {{ yandex-cloud }}, собрав дашборд в {{ datalens-full-name }}.

## Создайте подключение {#create-connection}

{% list tabs group=instructions %}

- {{ billing-interface }} {#billing}

  1. {% include [move-to-billing-step](../_includes/move-to-billing-step.md) %}
  1. Выберите аккаунт, для которого хотите получить детализацию.
  1. На панели слева выберите ![image](../../_assets/console-icons/square-chart-column.svg) **{{ ui-key.yacloud_billing_account.create-detail-export-dialog.field_detail-type }}**.
  1. Справа вверху нажмите ![image](../../_assets/console-icons/arrow-up-right-from-square.svg) **{{ ui-key.yacloud_org.billing.account.detail.button_move-to-datalens-header }}**.
  1. Нажмите **Создать подключение**.
  1. В открывшемся окне укажите название подключения и нажмите **Создать**.
  1. В списке выберите **{{ yandex-cloud }} Billing Dashboard**.
  1. Перейдите на вкладку **Resources**.
  1. В поле **Usage date** выберите нужный период времени. Дата определяется как диапазон с 0:00 до 23:59 по московскому времени (UTC +3).
  1. Справа от чарта **Resource total cost** нажмите ![options-grey](../../_assets/console-icons/ellipsis.svg) и выберите **Редактировать**.
  1. В открывшемся редакторе:
      1. В блоке **Столбцы** удалите столбцы с названиями **Cost** и **Credit**.
      1. В блоке **Фильтры** выберите фильтр **Resouce ID** и настройте его:
          1. В поле **Операция** укажите **Принадлежит множеству**.
          1. В поле **Доступны** выберите ID интересующих вас ресурсов.
          1. Нажмите **Применить фильтр**.

  В результате отобразится стоимость использования ресурсов за заданный период времени.

  {% include [final-payment-info](../../_includes/billing/final-payment-info.md) %}

{% endlist %}

## Откройте дашборд {#open-dashboard}

Перейдите на вкладку **Все объекты** и откройте дашборд **{{ yandex-cloud }} Billing Dashboard**. Если необходимо, вы можете изменить настройки дашборда. Подробнее о [работе с дашбордами](../../datalens/concepts/dashboard.md).

Дашборд регулярно обновляется новыми данными. Информация за любой день может быть изменена в течение месяца.
