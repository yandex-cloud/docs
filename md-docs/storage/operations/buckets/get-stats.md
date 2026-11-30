[Документация Yandex Cloud](../../../index.md) > [Yandex Object Storage](../../index.md) > [Пошаговые инструкции](../index.md) > Бакеты > Посмотреть метрики бакета

# Посмотреть метрики бакета

Object Storage автоматически отправляет метрики работы бакетов на платформу [Yandex Monium](../../../monium/metrics/overview.md).

Вы можете посмотреть общую статистику работы на [странице бакета](#storage-ui) или подробно в [интерфейсе Monium](#monitoring).

Полный список метрик представлен в [справочнике](../../metrics.md).

## Посмотреть общую статистику на странице бакета {#storage-ui}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
  1. [Перейдите](https://console.yandex.cloud/link/storage) в сервис **Object Storage**.
  1. Выберите бакет, статистику которого вы хотите посмотреть.
  1. Перейдите на вкладку **Мониторинг**.
  1. Выберите временной промежуток, за который хотите посмотреть статистику: 1 час, 3 часа, 1 день, 1 неделя, 1 месяц. 

      На странице отображаются дашборды:
      
      * ![image](../../../_assets/console-icons/chart-column.svg) **Read Requests** — количество запросов GET, HEAD, LIST и OPTIONS.
      * ![image](../../../_assets/console-icons/chart-column.svg) **Modify Requests** — количество запросов PUT, POST и DELETE.
      * ![image](../../../_assets/console-icons/chart-column.svg) **Traffic** — объем переданного трафика.
      * ![image](../../../_assets/console-icons/chart-column.svg) **Objects counts** — количество объектов в бакете.
      * ![image](../../../_assets/console-icons/chart-column.svg) **Space by object type** — использованный объем хранилища по типу объекта: без разбиения на части, загруженные по частям (multipart) и части объектов.
      * ![image](../../../_assets/console-icons/chart-column.svg) **Space by storage type** — использованный объем хранилища по классу хранилища.

{% endlist %}

## Посмотреть подробную статистику в Yandex Monium {#monitoring}

{% list tabs group=instructions %}

- Интерфейс Monium {#console}

  1. [Перейдите](https://monium.yandex.cloud) в **Monium**.
  1. На панели сверху выберите [проект](../../../monium/concepts/glossary.md#project) каталога, в котором находится бакет: `folder__<идентификатор_каталога>`.
  1. На панели слева выберите ![compass](../../../_assets/console-icons/compass.svg) **Обзор** → ![rectangle-pulse](../../../_assets/console-icons/rectangle-pulse.svg) **Метрики**.
  1. Вверху на шкале времени задайте промежуток поиска данных.
  1. В строке запроса укажите метки:

      * `project = folder__<идентификатор_каталога>`.

          {% note info %}
          
          По умолчанию в запрос подставляется идентификатор текущего [проекта](../../../monium/concepts/glossary.md#project). Если метрики находятся в другом проекте, укажите его идентификатор.
          
          {% endnote %}

      * `cluster = default`.
      * `service = __storage__`.
      * `name` — имя метрики из [справочника](../../metrics.md).
      * `resource_type = bucket`.
      * `resource_id = <имя_бакета>`.

  1. Нажмите **Выполнить**.

{% endlist %}