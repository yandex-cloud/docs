---
title: История изменений в {{ serverless-containers-full-name }}
description: В разделе представлена история изменений сервиса {{ serverless-containers-name }}.
alternate:
  - href: ru/serverless-containers/release-notes.md
    type: text/markdown
    title: Markdown version
---

# История изменений в {{ serverless-containers-full-name }}

## Ноябрь 2026 {#november-2026}

### Исправления и улучшения {#fixes-improvements-november-2026}

* Исправлены ошибки при [создании ревизии контейнера](operations/manage-revision.md) из Docker-образа по алиасу реестра {{ cloud-registry-name }} или по адресу `cr.yandex` после миграции реестра.
* Если вместо URL Docker-образа указан URL реестра, теперь возвращается ошибка проверки параметров вместо внутренней ошибки.

## Октябрь 2026 {#october-2026}

### Исправления и улучшения {#fixes-improvements-october-2026}

* Исправлена ошибка, из-за которой в консоли управления не удавалось создать [триггер для {{ container-registry-name }}](concepts/trigger/cr-trigger.md).
* Исправлена ошибка проверки поля `image_spec` в [аудитных логах](at-ref.md) {{ at-name }} при создании ревизии контейнера из нескольких образов.

## Сентябрь 2026 {#september-2026}

### Обновления {#updates-september-2026}

* Добавлена возможность [создавать ревизии контейнеров](operations/manage-revision.md) из Docker-образов {{ cloud-registry-name }}.

### Исправления и улучшения {#fixes-improvements-september-2026}

* При создании ревизии контейнера теперь сохраняется исходное время изменения файлов Docker-образа. Это позволяет повторно использовать кеши, которые зависят от времени изменения файлов, например JDK AOT и AppCDS.
* При передаче [секрета {{ lockbox-name }}](operations/lockbox-secret-transmit.md) с пустым идентификатором вместо внутренней ошибки стала возвращаться ошибка проверки параметров.
* Время ожидания ответа контейнера на вызов [триггера](concepts/trigger/index.md) ограничено одним часом.
* Исправлена ошибка, из-за которой запросы с неверными данными авторизации могли блокировать доставку сообщений [триггеру для Telegram](concepts/trigger/telegram-trigger.md).
* Исправлено заполнение поля `request_parameters.rule` в [аудитных логах](at-ref.md) {{ at-name }} для триггеров.

## Апрель 2026 {#april-2026}

### Исправления и улучшения {#fixes-improvements}

* Параметр `batch_cutoff` для триггеров в {{ TF }} теперь опциональный, а `terraform plan` больше не предлагает задать нулевые значения для настроек группирования.

## Март 2026 {#march-2026}

### Обновления {#updates}

* Добавлена передача параметров сервиса метаданных контейнера в аудитные логи {{ at-name }}.

### Исправления и улучшения {#fixes-improvements}

* Исправлена работа триггера для {{ container-registry-name }}, который срабатывает при изменении тегов Docker-образов: теперь в сообщении от триггера передается имя добавленного или удаленного тега.
* Исправлены аудитные логи {{ at-name }} триггеров для {{ objstorage-name }} и {{ yds-name }}: устранены ошибки proto-валидации в полях `request_parameters.rule` и `details.trigger_rule`.

## Февраль 2026 {#february-2026}

### Обновления {#updates}

* Добавлена поддержка сервиса {{ serverless-containers-name }} в [калькуляторе цен](https://yandex.cloud/ru/prices).

### Исправления и улучшения {#fixes-improvements}

* Исправлено вычисление [метрик](metrics.md) {{ monium-name }}.

## Сентябрь 2025 {#september-2025}

### Обновления {#updates}

* Добавлена поддержка [запуска Docker внутри контейнера](tutorials/serverless-gitlab-runner.md).

## Июль 2025 {#july-2025}

### Обновления {#updates}

* Увеличено количество [пользовательских сетей](concepts/networking.md#user-network) в одном облаке по умолчанию с 1 до 10. Теперь это не лимит, а [квота](concepts/limits.md#serverless-containers-quotas), которую можно изменить по запросу в техническую поддержку.

## Апрель 2025 {#april-2025}

### Исправления и улучшения {#fixes-improvements}

* Более чем в 2 раза ускорена сборка ревизий контейнеров.

## Февраль 2025 {#february-2025}

### Обновления {#updates}

* Добавлена поддержка [настройки параметров сервиса метаданных контейнера](operations/metadata-options.md).

## Декабрь 2024 {#december-2024}

### Обновления {#updates}

* Добавлена поддержка выбора [режима работы контейнера](operations/update-runtime.md#console_1) в консоли управления.

## Ноябрь 2024 {#november-2024}

### Обновления {#updates}

* Добавлена поддержка выбора [режима работы контейнера](operations/update-runtime.md) в CLI, API и {{ TF }}.

## Сентябрь — октябрь 2024 {#sept-oct-2024}

### Обновления {#updates}

* Добавлена поддержка [долгоживущих контейнеров](concepts/long-lived-containers.md).
* Добавлена поддержка отправки [уведомлений о завершении выполнения контейнера](concepts/termination-notifications.md).
* Добавлена поддержка [монтирования эфемерных дисков](concepts/mounting.md#mount-ephemeral-storage).

## Апрель 2024 {#april-2024}

### Исправления и улучшения {#fixes-improvements}

* Удалено требование для [пользовательской сети](concepts/networking.md#user-network) иметь подсеть в зоне доступности `ru-central1-c` в связи с [выводом этой зоны из эксплуатации](../overview/concepts/region.md).

## Март 2024 {#march-2024}

### Обновления {#updates}

* Добавлена поддержка редактирования всех параметров триггеров в {{ TF }}.
* [Монтирование бакетов {{ objstorage-full-name }}](concepts/mounting.md) в контейнер перешло на [стадию General Availability](../overview/concepts/launch-stages.md).

### Исправления и улучшения {#fixes-improvements}

* Максимальный размер группы в [триггере для {{ message-queue-full-name }}](concepts/trigger/ymq-trigger.md) увеличен до 1000 сообщений.

## Январь — февраль 2024 {#jan-feb-2024}

### Обновления {#updates}

* Добавлена поддержка настроек логирования для контейнера в {{ TF }}.
* Добавлена поддержка [монтирования бакетов {{ objstorage-full-name }}](concepts/mounting.md) в контейнер в CLI и {{ TF }}.
