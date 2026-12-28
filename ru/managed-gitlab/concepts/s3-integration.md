---
title: Интеграция с хранилищем {{ objstorage-full-name }} в {{ mgl-full-name }}
description: Из статьи вы узнаете об интеграции с S3-хранилищем {{ objstorage-full-name }} в {{ mgl-full-name }}.
alternate:
  - href: ru/managed-gitlab/concepts/s3-integration.md
    type: text/markdown
    title: Markdown version
---

# Интеграция с хранилищем {{ objstorage-full-name }}

{% include [objstorage-pricing-warning](../../_includes/managed-gitlab/objstorage-pricing-warning.md) %}

{{ GL }} поддерживает использование S3-хранилища для хранения различных типов данных. Интеграция с S3-хранилищем позволяет уменьшить объем данных на дисках [инстанса](index.md#instance) и предотвратить их переполнение. Подробнее о хранении данных в [документации {{ GL }}](https://docs.gitlab.com/administration/object_storage/).

В {{ mgl-name }} можно [включить интеграцию с {{ objstorage-name }}](../operations/objstorage-integration.md), совместимым с S3, через [консоль управления]({{ link-console-main }}). При этом {{ mgl-name }} управляет созданием, использованием и масштабированием хранилища.

## Особенности и ограничения {#restrictions}

При включении интеграции с {{ objstorage-name }} меняется конфигурация инстанса. Если вы используете [стандартный домен](domains-and-certificates.md), в этот момент может потребоваться перевыпуск сертификата {{ lets-encrypt }}. Для проверки прав на домен по протоколу HTTP (HTTP-01) {{ lets-encrypt }} подключается к порту `80`. Убедитесь, что группа безопасности инстанса [разрешает такие подключения](../operations/configure-security-group.md). Иначе сертификат не обновится и миграция данных не запустится.

{% include [objstorage-disable-note](../../_includes/managed-gitlab/objstorage-disable-note.md) %}

## Доступные для хранения типы данных {#data-types}

Вы можете выбрать типы данных, которые будут храниться в {{ objstorage-name }}:

{% include [s3-object-type](../../_includes/managed-gitlab/s3-object-type.md) %}

Миграция файлов из больших репозиториев в {{ objstorage-name }} может занять более суток.
