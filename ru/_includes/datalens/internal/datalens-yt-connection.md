
Чтобы создать подключение к {{ ytsaurus-name }} CHYT:

1. Перейдите на [страницу создания нового подключения]({{ link-datalens-main }}/connections/new).
1. В разделе **Базы данных** выберите подключение **{{ ytsaurus-name }} CHYT**.


1. Укажите параметры подключения:

   * **Имя хоста**. Укажите адрес прокси серверов {{ ytsaurus-name }}.
   * **Порт**. Укажите порт подключения к CHYT.
   * **Алиас клики**. Укажите алиас запущенной клики. По умолчанию используется публичная клика `*ch_public`.
   * **Токен {{ ytsaurus-name }}**. Укажите вручную OAuth-токен для работы с {{ ytsaurus-name }}. Подробнее в [документации {{ ytsaurus-name }}](https://ytsaurus.tech/docs/ru/user-guide/storage/auth).
   * **Время жизни кеша в секундах**. Укажите время жизни кеша или оставьте значение по умолчанию. Рекомендованное значение — 300 секунд (5 минут).

   {% include [datalens-db-sql-level](../datalens-db-connection-sql-level.md) %}

   * **HTTPS**. Активируйте опцию безопасного подключения, если ваш сервер поддерживает протокол HTTPS.

   ![image](../../../_assets/datalens/operations/connection/connection-ytsaurus.png)


1. (опционально) Проверьте работоспособность подключения. Для этого нажмите кнопку **Проверить подключение**.
1. Нажмите кнопку **Создать подключение**.
1. Выберите [воркбук](../../../datalens/workbooks-collections/index.md), в котором сохранится подключение, или создайте новый. Если вы пользуетесь старой навигацией по папкам, выберите папку для сохранения подключения. Нажмите кнопку **Создать**.
1. Укажите название подключения и нажмите кнопку **Создать**.




## Лимиты запросов к источнику {#request-limit-settings}

{% include [datalens-db-connection-request-limit](../../../_includes/datalens/operations/datalens-db-connection-request-limit.md) %}


## Дополнительные настройки {#additional-settings}

{% include [datalens-db-connection-export-settings](../../../_includes/datalens/operations/datalens-db-connection-export-settings.md) %}
