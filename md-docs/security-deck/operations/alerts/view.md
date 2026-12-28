[Документация Yandex Cloud](../../../index.md) > [Yandex Security Deck](../../index.md) > [Пошаговые инструкции](../index.md) > Алерты > Посмотреть алерты

# Просмотр алертов

## Посмотреть общую информацию об алертах {#general-info}

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![alt](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md).

      Открывшийся раздел содержит список [алертов](../../concepts/alerts.md).

  1. (Опционально) [Настройте](#configure) отображение алертов.

- API {#api}

  Чтобы получить список [алертов](../../concepts/alerts.md), воспользуйтесь методом REST API [Alert.List](../../api-ref/Alert/list.md) для ресурса [Alert](../../api-ref/Alert/index.md) или вызовом gRPC API [AlertService/List](../../api-ref/grpc/Alert/list.md).

{% endlist %}

{% note tip %}

Вы можете [скачать](download.md) необходимые алерты в виде файла в формате JSON.

{% endnote %}

## Найти алерты {#search}

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![alt](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md), для которого хотите найти алерты.
  1. В строке поиска укажите искомое значение.


  1. (Опционально) [Настройте](#configure) отображение результатов поиска.

  Чтобы сбросить результаты поиска, очистите строку поиска — список алертов вернется к состоянию с учетом текущих фильтров и группировки.

- API {#api}

  Чтобы получить список [алертов](../../concepts/alerts.md), воспользуйтесь методом REST API [Alert.List](../../api-ref/Alert/list.md) для ресурса [Alert](../../api-ref/Alert/index.md) или вызовом gRPC API [AlertService/List](../../api-ref/grpc/Alert/list.md).

{% endlist %}

Подробнее о принципах и возможностях полнотекстового поиска — в разделе [Полнотекстовый поиск](../../concepts/alerts.md#search).

## Настроить отображение алертов {#configure}

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![alt](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md), для которого хотите увидеть алерты.
  1. Сгруппируйте алерты по проблеме или типу алерта. Справа от строки поиска нажмите ![alt text](../../../_assets/console-icons/layout-split-rows.svg) и выберите группировку.
  1. Отсортируйте алерты по дате или уровню критичности. Над панелью фильтров нажмите ![alt text](../../../_assets/console-icons/bars-ascending-align-left-arrow-up.svg) и выберите тип сортировки.
  1. Чтобы отфильтровать алерты, используйте панель над таблицей. В выпадающих списках выберите необходимые значения.

     Для настройки видимости фильтров, справа от них нажмите кнопку ![plus](../../../_assets/console-icons/plus.svg) и выберите значения, которые нужно показать или скрыть.
  1. Настройте видимость столбцов. В правой части шапки таблицы нажмите значок ![gear](../../../_assets/console-icons/gear.svg). Выберите необходимые значения и нажмите **Применить**.

{% endlist %}

   
   <iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplvyplmbyux73hihha4?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


## Посмотреть подробную информацию об алерте {#detailed-info}

{% note tip %}

На страницах алертов модулей CSPM и KSPM вы можете [создавать исключения](work.md#create-exception), чтобы исключать из проверок отдельные правила безопасности и/или определенные ресурсы.

{% endnote %}

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![alt](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md).
  1. Чтобы посмотреть дополнительную информацию об алерте, нажмите на строку таблицы с его именем. Открывшееся окно с подробными сведениями содержит следующие вкладки:

      {% list tabs %}

      - Обзор

        Вкладка **Обзор** содержит:
        * Базовую информацию.
        * Список срабатываний.
        * Список затронутых ресурсов.

      - Детали

        Вкладка **Детали** содержит информацию в формате JSON в зависимости от типа угрозы. Например, идентификаторы ресурсов и количество находок по типам данных.

      - Рекомендации

        Вкладка **Рекомендации** содержит рекомендации для устранения угрозы.

        В алертах модулей [CSPM](../../concepts/cspm.md), [KSPM](../../concepts/kspm.md) и [Обнаружение угроз (TD)](../../concepts/threat-detector.md) доступны расширенные экспертные рекомендации ([плейбуки](../../concepts/playbook.md)), которые помогают быстрее анализировать алерты, оценивать риски и устранять нарушения безопасности.

      - Комментарии

        Вкладка **Комментарии** содержит обсуждение алерта.

      - История

        Вкладка **История** содержит информацию об изменениях, происходивших с алертом.

      {% endlist %}

- API {#api}

  Чтобы посмотреть подробную информацию об алерте, воспользуйтесь методом REST API [Alert.Get](../../api-ref/Alert/get.md) для ресурса [Alert](../../api-ref/Alert/index.md) или вызовом gRPC API [AlertService/Get](../../api-ref/grpc/Alert/get.md).

{% endlist %}

   
   <iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplv44swef22cbojj2ib?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>