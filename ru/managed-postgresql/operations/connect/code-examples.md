---
title: Примеры кода для подключения к кластеру {{ PG }} в {{ mpg-full-name }}
description: Следуя этим примерам, вы сможете подключиться к базе данных в кластере {{ PG }} из кода вашего приложения.
alternate:
  - href: ru/managed-postgresql/operations/connect/code-examples.md
    type: text/markdown
    title: Markdown version
---

# Примеры кода для подключения к кластеру {{ PG }}

{% include [conn-strings-environment](../../../_includes/mdb/mpg-conn-strings-env.md) %}

Для подключения с проверкой сертификата [подготовьте сертификат](./index.md#get-ssl-cert).

В примерах ниже предполагается, что SSL-сертификат `root.crt` расположен в директории:

* `/home/<домашняя_директория>/.postgresql/` для Ubuntu;
* `$HOME\AppData\Roaming\postgresql` для Windows.

Примеры подключения без SSL работают, только если [режим TLS](../../concepts/settings-list.md#setting-client-tls-mode) и способ подключения допускают соединения без TLS. Для новых кластеров по умолчанию требуется TLS. При подключении без SSL трафик внутри облачной сети не шифруется.

В приведенных примерах подключения используется [особый FQDN](./fqdn.md#special-fqdns) мастера (RW).

{% include [see-fqdn-in-console](../../../_includes/mdb/see-fqdn-in-console-rw.md) %}

![image](../../../_assets/managed-postgresql/connect-console-rw.png)

{% include [mpg-connection-strings](../../../_includes/mdb/mpg-conn-strings.md) %}

При успешном подключении к кластеру и выполнении тестового запроса будет выведена версия {{ PG }}. Исключение — [пример для фреймворка userver](#cpp-userver), в котором будет выполняться тестовый запрос `SELECT 1 as ping` для периодической проверки доступности кластера {{ PG }}.
