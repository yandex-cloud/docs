---
title: Инструкция по созданию подключения к {{ MS }} в {{ datalens-full-name }}
description: Из статьи вы узнаете, как подключиться к {{ MS }} Server в {{ datalens-full-name }}.
alternate:
  - href: ru/datalens/operations/connection/create-mssql-server.md
    type: text/markdown
    title: Markdown version
---

# Создание подключения к {{ MS }} в {{ datalens-full-name }}


{% note warning %}

{% include [connection-note](../../../_includes/datalens/datalens-connection-note.md) %}

{% endnote %}


Чтобы создать подключение к {{ MS }}:



<iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplvclo7m25x6u4lvivv?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>





1. Перейдите на [страницу создания нового подключения]({{ link-datalens-main }}/connections/new).
1. В разделе **Базы данных** выберите подключение **MS SQL Server**.
1. Укажите параметры подключения:


   * **Имя хоста**. Укажите путь до хоста-мастера или IP-адрес хоста-мастера {{ MS }}. Вы можете указать несколько хостов через запятую. Если к первому хосту подключиться не получится, {{ datalens-short-name }} выберет следующий из списка.
   * **Порт**. Укажите порт подключения к {{ MS }}. Порт по умолчанию — 1433.
   * **Путь к базе данных**. Укажите имя подключаемой базы данных.
   * **Имя пользователя**. Укажите имя пользователя для подключения к {{ MS }}.
   * **Пароль**. Укажите пароль для указанного пользователя.
   * **Время жизни кеша в секундах**. Укажите время жизни кеша или оставьте значение по умолчанию. Рекомендованное значение — 300 секунд (5 минут).

   
   {% include [datalens-db-sql-level](../../../_includes/datalens/datalens-db-connection-sql-level.md) %}


   ![image](../../../_assets/datalens/operations/connection/connection-mssql.png)

1. (опционально) Проверьте работоспособность подключения. Для этого нажмите кнопку **Проверить подключение**.
1. Нажмите кнопку **Создать подключение**.
1. Выберите [воркбук](../../workbooks-collections/index.md), в котором сохранится подключение, или создайте новый. Если вы пользуетесь старой навигацией по папкам, выберите папку для сохранения подключения. Нажмите кнопку **Создать**.
1. Укажите название подключения и нажмите кнопку **Создать**.


![image](../../../_assets/datalens/operations/connection/connection-mssql.png)



## Лимиты запросов к источнику {#request-limit-settings}

{% include [datalens-db-connection-request-limit](../../../_includes/datalens/operations/datalens-db-connection-request-limit.md) %}


## Дополнительные настройки {#additional-settings}

{% include [datalens-db-connection-export-settings](../../../_includes/datalens/operations/datalens-db-connection-export-settings.md) %}
