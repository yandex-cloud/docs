---
title: Инструкция по созданию подключения к {{ SR }} в {{ datalens-full-name }}
description: Из статьи вы узнаете, как подключиться к {{ SR }} в {{ datalens-full-name }}.
alternate:
  - href: ru/datalens/operations/connection/create-starrocks.md
    type: text/markdown
    title: Markdown version
---

# Создание подключения к {{ SR }} в {{ datalens-full-name }}


{% note warning %}

{% include [connection-note](../../../_includes/datalens/datalens-connection-note.md) %}

{% endnote %}


Чтобы создать подключение к {{ SR }}:

1. Перейдите на [страницу создания нового подключения]({{ link-datalens-main }}/connections/new).
1. В разделе **Базы данных** выберите подключение **{{ SR }}**.
1. Укажите параметры подключения для БД {{ SR }}:

   * **Имя хоста**. Укажите путь до хоста {{ SR }}. Вы можете указать несколько хостов через запятую. Если к первому хосту подключиться не получится, {{ datalens-short-name }} выберет следующий из списка.
   * **Порт**. Укажите порт подключения к {{ SR }}. Порт по умолчанию — 9030.
   * **Имя пользователя**. Укажите имя пользователя для подключения к {{ SR }}.
   * **Пароль**. Укажите пароль для пользователя.
   * **Время жизни кеша**. Укажите время жизни кеша в секундах или оставьте значение по умолчанию. Рекомендованное значение — 300 секунд (5 минут).
   
   {% include [datalens-db-sql-level](../../../_includes/datalens/datalens-db-connection-sql-level.md) %}

   ![image](../../../_assets/datalens/operations/connection/connection-starrocks.png)

1. (опционально) Проверьте работоспособность подключения. Для этого нажмите кнопку **Проверить подключение**.
1. Нажмите кнопку **Создать подключение**.
1. Выберите [воркбук](../../workbooks-collections/index.md), в котором сохранится подключение, или создайте новый. Если вы пользуетесь старой навигацией по папкам, выберите папку для сохранения подключения. Нажмите кнопку **Создать**.
1. Укажите название подключения и нажмите кнопку **Создать**.


## Лимиты запросов к источнику {#request-limit-settings}

{% include [datalens-db-connection-request-limit](../../../_includes/datalens/operations/datalens-db-connection-request-limit.md) %}


## Дополнительные настройки {#additional-settings}

Вы можете указать дополнительные параметры подключения в разделе **Продвинутые настройки подключения**:

* **TLS** — опция определяет необходимость использования протокола TLS. Когда опция включена, использование SSL для подключения становится обязательным.
* **CA Certificate** — чтобы загрузить сертификат, нажмите кнопку **Прикрепить файл** и укажите файл сертификата. Когда сертификат загружен, поле отображает название файла.
* {% include [datalens-db-connection-export-settings-item](../../../_includes/datalens/operations/datalens-db-connection-export-settings-item.md) %}
* {% include [datalens-db-connection-table-list-settings-item.md](../../../_includes/datalens/operations/datalens-db-connection-table-list-settings-item.md) %}

![image](../../../_assets/datalens/operations/connection/connection-starrocks-additional.png)

