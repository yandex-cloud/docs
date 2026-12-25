[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Detection and Response](../../index.md) > [Пошаговые инструкции](../index.md) > [Алерты](index.md) > Просмотр алертов

# Просмотр алертов

## Посмотреть общую информацию об алертах {#general-info}

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Перейдите на вкладку [Security](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `YCDR`.
  1. (Опционально) [Настройте](#configure) отображение [алертов](../../concepts/alerts.md).

- API {#api}

  Чтобы получить список [алертов](../../concepts/alerts.md), воспользуйтесь методом REST API [Alert.List](../../api-ref/Alert/list.md) для ресурса [Alert](../../api-ref/Alert/index.md) или вызовом gRPC API [AlertService/List](../../api-ref/grpc/Alert/list.md).

{% endlist %}

{% note tip %}

Вы можете [скачать](download.md) необходимые алерты в виде файла в формате JSON.

{% endnote %}

## Найти алерты {#search}

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Перейдите на вкладку [Security](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `YCDR`.
  1. В строке поиска введите часть заголовка или описания необходимого алерта.
  1. (Опционально) [Настройте](#configure) отображение результатов поиска.

{% endlist %}

## Настроить отображение алертов {#configure}

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Перейдите на вкладку [Security](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `YCDR`.
  1. Сгруппируйте алерты по проблеме или типу алерта. Справа от строки поиска нажмите ![layout-split-rows](../../../_assets/console-icons/layout-split-rows.svg) и выберите группировку.
  1. Отсортируйте алерты по дате или уровню критичности. Над панелью фильтров нажмите ![bars-ascending-align-left-arrow-up](../../../_assets/console-icons/bars-ascending-align-left-arrow-up.svg) и выберите тип сортировки.
  1. Чтобы отфильтровать алерты, используйте панель над таблицей. В выпадающих списках выберите необходимые значения.

      Для настройки видимости фильтров справа от них нажмите кнопку ![plus](../../../_assets/console-icons/plus.svg) и выберите значения, которые нужно показать или скрыть.

  1. Настройте видимость столбцов. В правой части шапки таблицы нажмите значок ![gear](../../../_assets/console-icons/gear.svg). Выберите необходимые значения и нажмите **Применить**.

{% endlist %}

## Посмотреть подробную информацию об алерте {#detailed-info}

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Перейдите на вкладку [Security](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `YCDR`.
  1. Чтобы посмотреть дополнительную информацию об алерте, нажмите на строку таблицы с его именем. Открывшаяся панель с подробными сведениями содержит следующие вкладки:

      {% list tabs %}
      
      - Обзор
      
        Вкладка **Обзор** содержит:
        * Базовую информацию.
        * Список фактов.
        * Список затронутых ресурсов.
      
      - Детали
      
        Вкладка **Детали** содержит информацию в формате JSON в зависимости от типа угрозы. Например, идентификаторы ресурсов и количество находок по типам данных.
      
      - Рекомендации
      
        Вкладка **Рекомендации** содержит рекомендации для устранения угрозы.
      
      - Комментарии
      
        Вкладка **Комментарии** содержит обсуждение алерта.
      
      - История
      
        Вкладка **История** содержит информацию об изменениях, происходивших с алертом.
      
      {% endlist %}

- API {#api}

  Чтобы посмотреть подробную информацию об алерте, воспользуйтесь методом REST API [Alert.Get](../../api-ref/Alert/get.md) для ресурса [Alert](../../api-ref/Alert/index.md) или вызовом gRPC API [AlertService/Get](../../api-ref/grpc/Alert/get.md).

{% endlist %}