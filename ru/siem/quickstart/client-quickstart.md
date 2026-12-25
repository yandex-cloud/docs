---
title: Подключение к {{ yandex-siem-full-name }}
description: Следуя этой инструкции, вы подключите организацию к {{ yandex-siem-full-name }}, подготовите инфраструктуру и передадите необходимые данные команде сервиса.
alternate:
  - href: ru/siem/quickstart/client-quickstart.md
    type: text/markdown
    title: Markdown version
---

# Подключение к {{ yandex-siem-full-name }}

С помощью этого руководства вы подключите организацию к {{ yandex-siem-full-name }}, подготовите инфраструктуру для сбора событий и передадите необходимые данные команде сервиса.

## Создайте заявку на подключение {#create-ticket}

Заявку создает [владелец организации](../../organization/security/index.md#organization-manager-organizations-owner) или [пользователь с правами администратора](../../organization/security/index.md#organization-manager-admin) на уровне организации.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте [главную страницу поддержки]({{ link-console-support }}) в {{ support-center-name }}.
  1. Нажмите **Создать обращение**.
  1. Выберите формат обращения **Вопрос**.
  1. В поле **Сервис** укажите сервис `{{ yandex-siem-full-name }}`.
  1. В поле **Тема** введите тему, например: `Запрос на подключение к {{ yandex-siem-full-name }}`.
  1. Нажмите **{{ ui-key.yacloud.common.continue }}** и укажите, что хотите получить доступ к {{ yandex-siem-full-name }}.
  1. Отправьте обращение и сохраните его идентификатор — он понадобится, чтобы дополнить заявку данными об инфраструктуре.

{% endlist %}

## Перед началом работы {#before-you-begin}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Если вы еще не зарегистрированы в {{ yandex-cloud }}, перейдите в [консоль управления]({{ link-console-main }}) и следуйте инструкциям.
  1. В [сервисе {{ billing-name }}]({{ link-console-billing }}) убедитесь, что у вас подключен [платежный аккаунт](../../billing/concepts/billing-account.md), и он находится в [статусе](../../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../billing/quickstart/index.md).
  1. Для размещения ресурсов {{ yandex-siem-full-name }} и другой инфраструктуры [создайте отдельный каталог](../../resource-manager/operations/folder/create.md). В заявке на подключение можно указать только один каталог.
  1. Убедитесь, что у вас есть необходимые [права](../security/index.md) `editor` или `admin` в целевом каталоге, где будет развернута инфраструктура для {{ yandex-siem-full-name }}.

{% endlist %}

## Настройте роли {#setup-roles}

Назначение ролей требуется двум субъектам:

* [сервисному аккаунту](../../iam/concepts/users/service-accounts.md), от имени которого {{ yandex-siem-full-name }} будет собирать данные и работать с ресурсами;
* специалисту по безопасности, который будет работать в интерфейсе {{ yandex-siem-full-name }}.

### Роли для сервисного аккаунта {#sa-roles}

Для работы {{ yandex-siem-full-name }} необходимо [создать сервисный аккаунт](../../iam/operations/sa/create.md) и [назначить ему роли](../../iam/operations/sa/assign-role-for-sa.md):

| Роль | Назначение |
|---|---|
| `audit-trails.viewer` | Чтение событий аудита облачной инфраструктуры. |
| `yds.writer` | Запись событий в поток данных {{ yds-name }}. Требуется на этапе первичной настройки для создания потребителя. |
| `ydb.editor` | Управление схемой и данными в базе {{ ydb-name }}. Требуется на этапе первичной настройки. |

{% note info %}

После завершения настройки и создания всех необходимых связей роли `yds.writer` и `ydb.editor` могут быть пересмотрены в сторону ограничения до уровня чтения. При этом созданный потребитель должен остаться активным.

{% endnote %}

### Роли для пользователя {#user-roles}

[Назначьте](../../iam/operations/roles/grant.md) следующие роли пользователям команды безопасности, которые будут работать в интерфейсе {{ yandex-siem-full-name }}:

| Роль | Назначение |
|---|---|
| `siem.securityAdmin` | Работа с расследованиями и правилами корреляции |
| `security-deck.viewer` | Базовый доступ к интерфейсу {{ sd-name }} и просмотр дашбордов |
| `security-deck.alertSinks.viewer` | Просмотр настроек приемников алертов |
| `monitoring.viewer` | Просмотр метрик работоспособности системы мониторинга |
| `monium.viewer` | Просмотр данных в подсистеме {{ monium-name }} |
| `auditor` | Просмотр логов аудита действий пользователей в системе |

## Создайте базу данных {#create-ydb}

База данных {{ ydb-short-name }} используется как хранилище для потока событий и требуется для корректной работы {{ yds-name }}, через который события будут передаваться в {{ yandex-siem-full-name }}.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором хотите создать базу данных.
  1. [Перейдите]({{ link-console-main }}/link/ydb/) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_ydb }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.ydb.databases.button_create }}**.
  1. Введите имя базы данных, например `siem-ydb`.
  1. В блоке **{{ ui-key.yacloud.ydb.forms.label_field_database-type }}** выберите **{{ ui-key.yacloud.ydb.forms.label_serverless-type }}**.
  1. В блоке **{{ ui-key.yacloud.ydb.forms.label_section-compute }}** выберите **{{ ui-key.yacloud.ydb.DatabaseForm.sections.label_resource-type-name_oltp_6uKPW }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.ydb.forms.button_create-database }}**.

  В созданной базе данных на вкладке **{{ ui-key.yacloud.ydb.overview.label_title }}** скопируйте содержимое строки **{{ ui-key.yacloud.ydb.overview.label_path }}** — оно потребуется для дальнейшей передачи команде {{ yandex-siem-full-name }}.

{% endlist %}

## Создайте поток данных {#create-yds}

Для передачи событий в {{ yandex-siem-full-name }} необходимо создать поток данных {{ yds-name }}.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором хотите создать поток данных.
  1. [Перейдите]({{ link-console-main }}/link/data-streams/) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_data-streams }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-streams.button_create-stream }}**.
  1. Укажите базу данных `siem-ydb`.
  1. Введите имя потока данных, например `siem-yds`.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

  Сохраните имя потока — оно потребуется для дальнейшей настройки.

{% endlist %}

## Создайте потребителя {#create-consumer}

После создания потока необходимо создать потребителя. Потребитель используется для чтения событий из потока данных и передачи их в {{ yandex-siem-full-name }}.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится поток данных.
  1. [Перейдите]({{ link-console-main }}/link/data-streams/) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_data-streams }}**.
  1. Выберите поток данных `siem-yds`.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-streams.label_consumers }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-streams.button_create-consumer }}**.
  1. Введите имя потребителя, например `siem-consumer`.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

  Сохраните имя потребителя для дальнейшей передачи команде {{ yandex-siem-full-name }}.

{% endlist %}

## Настройте {{ at-name }} {#setup-audit-trails}

Если вы планируете собирать события из инфраструктуры {{ yandex-cloud }}, [создайте](../../audit-trails/operations/create-trail.md) трейл {{ at-name }}. После настройки {{ at-name }} будет автоматически отправлять события в ранее созданный поток {{ yds-name }}.

При создании трейла рекомендуется:

* выбрать уровень организации;
* включить события используемых облачных сервисов;
* в качестве назначения указать ранее созданный поток {{ yds-name }}.

## Создайте приемник алертов {#create-alert-sink}

[Приемник алертов](../concepts/alerts.md#alert-sinks) — это ресурс, в который {{ yandex-siem-full-name }} будет направлять сгенерированные [алерты](../concepts/alerts.md). Разместите его в отдельном каталоге.

{% include [connect-create-alert-sink](../../_includes/security-deck/connect-create-alert-sink.md) %}

## Передайте данные в заявку {#provide-data}

После завершения настройки добавьте данные в созданную [заявку](#create-ticket):

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте [главную страницу поддержки]({{ link-console-support }}) в {{ support-center-name }}.
  1. В списке обращений выберите созданную заявку. Чтобы найти ее, укажите сохраненный идентификатор в поле **Поиск**.
  1. Добавьте в заявку:
     * [идентификатор облака](../../resource-manager/operations/cloud/get-id.md);
     * [идентификатор организации](../../organization/operations/organization-get-id.md);
     * [идентификатор каталога](../../resource-manager/operations/folder/get-id.md);
     * путь к базе данных {{ ydb-name }};
     * имена потока и потребителя {{ yds-name }};
     * [идентификатор приемника алертов]({{ link-sd-main }}/settings/alert-sink);
     * [идентификатор федерации](#get-federation-id), если используется федеративная аутентификация;
     * почтовые домены, если используются учетные записи Яндекс 360 или другие корпоративные аккаунты;
     * до пяти адресов электронной почты для получения алертов.
  1. Нажмите **Отправить**.

{% endlist %}

При необходимости продублируйте данные в рабочем чате или по электронной почте.

Дождитесь ответа в заявке о том, что доступ к {{ yandex-siem-full-name }} настроен.

### Как получить идентификатор федерации {#get-federation-id}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![VectorSquare](../../_assets/console-icons/vector-square.svg) **{{ ui-key.yacloud_org.pages.federations }}**.
  1. В строке с нужной федерацией скопируйте значение поля **{{ ui-key.yacloud_org.common.columns.column_id }}**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../concepts/index.md)
* [{#T}](./quickstart.md)
