[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for PostgreSQL](../index.md) > [Пошаговые инструкции](index.md) > Кластеры > Управление балансировщиком нагрузки DB Proxy

# Управление балансировщиком нагрузки DB Proxy

В Managed Service for PostgreSQL доступен [балансировщик нагрузки DB Proxy](../concepts/load-balancer.md), который автоматически распределяет запросы по хостам БД в зависимости от их роли и доступности.

{% note info %}

Функциональность находится на стадии [Preview](../../overview/concepts/launch-stages.md) и предоставляется по запросу в техническую поддержку.

{% endnote %}

Вы можете:

* [Получить FQDN балансировщика](#fqdn).
* [Включить или изменить настройки балансировщика](#enable-or-change-settings-of-balancer).
* [Изменить настройки балансировщика](#change-settings).

## Получить FQDN балансировщика {#fqdn}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-postgresql) в сервис **Managed Service for&nbsp;PostgreSQL**.
  1. Нажмите на имя нужного кластера.
  1. Скопируйте значение в поле **FQDN балансировщика**.

{% endlist %}

## Включить или изменить настройки балансировщика {#enable-or-change-settings-of-balancer}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-postgresql) в сервис **Managed Service for&nbsp;PostgreSQL**.
  1. Выберите кластер и нажмите кнопку ![image](../../_assets/console-icons/pencil.svg) **Редактировать** на панели сверху.
  1. В блоке **DB Proxy** включите опцию **Балансировка DB Proxy** и укажите параметры балансировки по репликам:

      * **Лаг** — максимальное отставание реплик, в секундах. При превышении этого отставания реплика не попадет в балансировку. Указывается только для портов, отправляющих запросы репликам с ролями `allReplicasLag` и `cascadeReplicas`.
      * **Политика балансировки** — способ распределения запросов по репликам кластера. Указывается для каждого открытого порта отдельно. Подробнее о политиках балансировки читайте в [соответствующем разделе](../concepts/load-balancer.md#balancing-policies).

  Если балансировщик вам больше не нужен, таким же образом отключите опцию **Балансировка DB Proxy**.

{% endlist %}