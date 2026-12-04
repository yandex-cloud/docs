---
title: Синхронизация пользователей и групп с {{ microsoft-idp.ad-full }}
description: В этом разделе вы узнаете об особенностях синхронизации пользователей и групп в пуле {{ org-full-name }} с пользователями и группами в {{ microsoft-idp.ad-full }}.
alternate:
  - href: ru/organization/concepts/sync-external/ad-sync.md
    type: text/markdown
    title: Markdown version
---

# Синхронизация пользователей и групп с {{ microsoft-idp.ad-full }}


Если для управления пользователями ваша компания использует [{{ microsoft-idp.ad-full }}](https://docs.microsoft.com/ru-ru/windows-server/identity/ad-ds/active-directory-domain-services) и вы хотите организовать для ваших пользователей доступ к {{ yandex-cloud }}, вам не нужно создавать учетные записи для них вручную. Вместо этого вы можете [настроить](../../operations/sync-external/sync-ad.md) синхронизацию с {{ org-full-name }} пользователей и групп из вашего каталога {{ microsoft-idp.ad-short }}.

Синхронизация пользователей и групп выполняется [агентом синхронизации {{ ad-sync-agent }}](#sync-agent), который может быть запущен на любом сервере под управлением ОС [Linux](https://ru.wikipedia.org/wiki/Linux) или [Windows](https://ru.wikipedia.org/wiki/Windows).


## Схема синхронизации {sync-flow-chart}

{% include [sync-agent](../../../_mermaid/other/identity-hub/sync-agent.md) %}

На сервере, где [запущен](../../operations/sync-external/sync-ad.md) агент синхронизации, должны быть открыты следующие сетевые порты для входящего и исходящего трафика:

* Для обращения к API {{ yandex-cloud }}:

    * `443 (TCP)` — для [HTTPS](https://ru.wikipedia.org/wiki/HTTPS);

* Для обращения к контроллеру домена {{ microsoft-idp.ad-short }}:

    {% include [ad-sync-ports](../../../_includes/organization/external-sync/ad-sync-ports.md) %}

## Объекты синхронизации {#sync-objects}

Агент {{ ad-sync-agent }} синхронизирует с каталогом {{ microsoft-idp.ad-short }} следующие объекты:

* **Пользователи**.

    В [конфигурации](#agent-config) агента синхронизации вы можете выбрать определенные Organization Units (OU) и группы пользователей в {{ microsoft-idp.ad-short }}, в которых будет выполняться синхронизация пользователей, а также настроить синхронизацию только тех пользователей, атрибуты которых соответствуют заданным фильтрам.

* **Атрибуты пользователей**.

    Таблица сопоставления атрибутов пользователей:

    Имя атрибута </br>в конфигурации агента | Имя атрибута </br>в {{ org-full-name }} | Имя атрибута </br>в {{ microsoft-idp.ad-short }} </br>(по умолчанию) | Дополнительные атрибуты </br>в {{ microsoft-idp.ad-short }}
    --- | --- | --- | ---
    `FullName` | `full_name` | `displayName` | —
    `GivenName` | `given_name` | `givenName` | —
    `FamilyName` | `family_name` | `sn` | —
    `Email` | `email` | `mail` | —
    `PhoneNumber` | `phone_number` | `telephoneNumber` | `ipPhone`, `mobile`
    `Username` | `username` | `userPrincipalName` | —
    `EmployeeId` | `employee_id` | `employeeID` | `employeeNumber`, `objectSid`, `mS-DS-ConsistencyGuid`
    `Department` | `department` | `department` | `mS-DS-ConsistencyGuid`
    `JobTitle` | `job_title` | `title` | `mS-DS-ConsistencyGuid`
    `CompanyName` | `company_name` | `company` | `mS-DS-ConsistencyGuid`
    н/д | `external_id` | `ObjectGUID` | —

    В параметре `user_attribute_mapping` конфигурации агента вы можете настроить сопоставление имен атрибутов пользователя, отличных от заданных по умолчанию для {{ microsoft-idp.ad-short }}, или отключить синхронизацию отдельных атрибутов.

    Дополнительные атрибуты в {{ microsoft-idp.ad-short }} можно использовать через маппинг атрибутов. Например, чтобы сопоставить `mS-DS-ConsistencyGuid` и `EmployeeId`, укажите:


    ```yml
    ...
    user_attribute_mapping:
      - source: "mS-DS-ConsistencyGuid"
        target: "EmployeeId"
        type: "direct"
    ...
    ```

    Атрибут `mS-DS-ConsistencyGuid` синхронизируется в формате [Base64](https://{{ lang }}.wikipedia.org/wiki/Base64).


* **Группы пользователей**.

    В [конфигурации](#agent-config) агента синхронизации вы можете настроить синхронизацию только тех групп пользователей, атрибуты которых соответствуют заданным фильтрам.

* **Атрибуты групп пользователей**.

    Таблица сопоставления атрибутов групп пользователей:

    Имя атрибута </br>в конфигурации агента | Имя атрибута </br>в {{ org-full-name }} | Имя атрибута в {{ microsoft-idp.ad-short }} </br>(по умолчанию)
    --- | --- | ---
    `Name` | `name` | `name`
    `Description` | `description` | `description`
    н/д | `external_id` | `ObjectGUID`

    В параметре `group_attribute_mapping` конфигурации агента вы можете настроить сопоставление имен атрибутов групп пользователей, отличных от заданных по умолчанию для {{ microsoft-idp.ad-short }}, или отключить синхронизацию отдельных атрибутов.

* **Членства пользователей в группах**.
* **[Хеши](https://ru.wikipedia.org/wiki/Хеш-функция) паролей пользователей**.

    Пароли пользователей хранятся в {{ microsoft-idp.ad-short }} не в открытом виде, а в виде хешей. {{ yandex-cloud }}, получив из каталога {{ microsoft-idp.ad-short }} хеш пароля пользователя, формирует на его основе собственный хеш с использованием современного и устойчивого к взлому алгоритма [Argon2](https://ru.wikipedia.org/wiki/Argon2).

    {% note alert %}

    {{ yandex-cloud }} не хранит в своих базах данных пароли пользователей в открытом виде.

    {% endnote %}

Агент также синхронизирует время последней установки пароля пользователя в {{ microsoft-idp.ad-short }} с {{ org-full-name }}.

## Обратная запись паролей в {{ microsoft-idp.ad-short }} {#password-writeback}

{% include [pw-writeback-preview-notice](../../../_includes/organization/external-sync/pw-writeback-preview-notice.md) %}

Агент синхронизации позволяет выполнять _обратную запись паролей_ пользователей (password writeback) в {{ microsoft-idp.ad-short }}. Обратная запись паролей обновляет пароль пользователя в {{ microsoft-idp.ad-short }}, если пароль этого пользователя был изменен на стороне {{ org-full-name }} в следующих случаях:

* пользователь, для которого настроена синхронизация с {{ microsoft-idp.ad-short }}, [изменил свой пароль](../../../organization/operations/manage-account.md#edit-password) в {{ org-full-name }};
* администратор организации [сбросил пароль](../../../organization/operations/user-pools/reset-user-password.md#reset) пользователя, для которого настроена синхронизация с {{ microsoft-idp.ad-short }};
* пользователь, для которого настроена синхронизация с {{ microsoft-idp.ad-short }}, установил новый пароль в {{ org-full-name }} после того, как пароль этого пользователя был сброшен администратором.

Обратная запись паролей выполняется в следующем порядке:

1. Пользователь или администратор выполняют запрос на изменение пароля пользователя в {{ org-full-name }}.
1. Агент синхронизации предпринимает попытку обновить пароль этого пользователя в {{ microsoft-idp.ad-short }}.

    Попытка смены пароля в {{ microsoft-idp.ad-short }} может завершиться неудачей. Например, если новый пароль не соответствует требованиям, которые установлены в политиках безопасности {{ microsoft-idp.ad-short }}.
1. Если попытка изменить пароль в {{ microsoft-idp.ad-short }} завершилась успехом, пароль пользователя изменяется также и на стороне {{ org-full-name }}.
1. Если попытка изменить пароль в {{ microsoft-idp.ad-short }} завершилась неудачей, пароль пользователя на стороне {{ org-full-name }} также остается неизменным.

Для работы обратной записи паролей аккаунту {{ microsoft-idp.ad-short }}, от имени которого агент выполняет синхронизацию, дополнительно нужны разрешения `Change Password`, `Reset Password` и `Write pwdLastSet`. Назначьте их на весь домен или на те Organization Units (OU), которые попадают под выбранные в конфигурации агента фильтры `sync_settings.filter`.

Чтобы включить обратную запись паролей, [опишите настройки синхронизации](../../operations/sync-external/sync-ad.md#enable-password-writeback) и задайте параметр `enable_password_writeback: true` в конфигурации агента.

## Настройка синхронизации {#sync-setup}

Чтобы реализовать синхронизацию пользователей и групп {{ org-full-name }} с {{ microsoft-idp.ad-short }}, необходимо выполнить предварительные настройки, как на стороне вашего [контроллера домена](https://ru.wikipedia.org/wiki/Контроллер_домена) с развернутыми службами {{ microsoft-idp.ad-short }}, так и на стороне {{ yandex-cloud }}.

{% include [ad-sync-kerberos-components-installation-info](../../../_includes/organization/external-sync/ad-sync-kerberos-components-installation-info.md) %}

### Настройка на стороне контроллера домена {{ microsoft-idp.ad-short }} {#dc-setup}

Для корректной работы агента синхронизации на стороне {{ microsoft-idp.ad-short }} выполните следующие действия:

{% include [ad-sync-presetup-ad](../../../_includes/organization/external-sync/ad-sync-presetup-ad.md) %}

### Настройка на стороне {{ yandex-cloud }} {#yc-setup}

{% include [concept-common-yc-setup-part](../../../_includes/organization/external-sync/concept-common-yc-setup-part.md) %}

## Агент синхронизации {#sync-agent}

Агент синхронизации {{ ad-sync-agent }} читает данные о пользователях и группах пользователей в [выбранных](#agent-config) Organization Units (OU) в каталоге {{ microsoft-idp.ad-short }} и синхронизирует их с данными пользователей и групп пользователей в [пуле](../user-pools.md) {{ org-full-name }}. При этом синхронизируются только те пользователи и группы, которые удовлетворяют фильтрам, заданным в конфигурации агента.

Скрипт установки агента синхронизации доступен для следующих операционных систем:

* [Linux]({{ ad-sync-agent-linuxlink }});
* [Windows]({{ ad-sync-agent-windowslink }}).

### Аутентификация на стороне {{ microsoft-idp.ad-short }} {#agent-ad-auth}

На стороне {{ microsoft-idp.ad-short }} агент синхронизации получает данные пользователей и групп от имени аккаунта, [созданного](#dc-setup) в домене {{ microsoft-idp.ad-short }}. При получении этих данных используются протоколы [LDAP](https://learn.microsoft.com/en-us/windows/win32/api/_ldap/) и [DRSR](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/), запросы отправляются на адрес контроллера домена {{ microsoft-idp.ad-short }}, заданный в [конфигурации](#agent-config) агента.

Вне зависимости от операционной системы сервера, на котором установлен агент синхронизации, аутентификация агента на стороне {{ microsoft-idp.ad-short }} может осуществляться по имени и паролю пользователя домена или с использованием протокола [Kerberos](https://ru.wikipedia.org/wiki/Kerberos) версии 5.

Кроме того, при установке агента синхронизации на сервер с ОС Windows аутентификацию агента на стороне {{ microsoft-idp.ad-short }} можно настроить от имени [аккаунта gMSA](*gmsa_account).

{% note tip %}

Аккаунт gMSA является предпочтительным способом аутентификации в {{ microsoft-idp.ad-short }}, так как не требует сохранения пароля в файле конфигурации агента или ключей Kerberos на сервере.

{% endnote %}

### Аутентификация на стороне {{ yandex-cloud }} {#agent-yc-auth}

{% include [concept-common-agent-yc-auth-part](../../../_includes/organization/external-sync/concept-common-agent-yc-auth-part.md) %}

### Процесс синхронизации {#sync-process}

В процессе синхронизации данных агент {{ ad-sync-agent }} может создавать, изменять или удалять пользователей и группы пользователей в {{ org-full-name }}. Синхронизация пользователей и групп {{ org-full-name }} с пользователями и группами в {{ microsoft-idp.ad-short }} выполняется в два этапа: [первичная синхронизация](#full-sync) и [инкрементальная синхронизация](#incremental-sync).

При выполнении синхронизации в пуле пользователей может обнаружиться пользователь или группа пользователей с именами, идентичными именам пользователя или группы, которые требуется синхронизировать. В этом случае агент, в зависимости от [заданных настроек](#agent-config), перезапишет данные из {{ microsoft-idp.ad-short }} для существующего пользователя или группы {{ org-full-name }} либо выведет сообщение об ошибке.

#### Полная (первичная) синхронизация {#full-sync}

При выполнении полной синхронизации агент считывает данные всех пользователей, групп и их атрибутов в [выбранных](#agent-config) Organization Units в каталоге {{ microsoft-idp.ad-short }} и создает аналогичных пользователей и группы с аналогичными атрибутами в пуле пользователей {{ org-full-name }}, если эти пользователи и группы удовлетворяют фильтрам, которые заданы в конфигурации агента.

{% include [concept-common-full-sync-part](../../../_includes/organization/external-sync/concept-common-full-sync-part.md) %}

#### Частичная (инкрементальная) синхронизация {#incremental-sync}

Инкрементальная синхронизация непрерывно выполняется запущенным агентом со следующей периодичностью:

* _Синхронизация паролей и состояний пользователей_ — агент отслеживает статус блокировки/разблокировки пользователей в домене {{ microsoft-idp.ad-short }} и смену пользовательских паролей и переносит эти изменения в {{ org-full-name }} с периодичностью один раз в несколько секунд. Частоту выполнения этого типа синхронизации изменить нельзя.
* _Синхронизация иных значений_ — агент отслеживает прочие изменения свойств, атрибутов и параметров пользователей и групп с периодичностью, которая [установлена](#agent-config) в файле конфигурации агента.

#### Тестовый запуск (dry run) {#dry-run}

{% include [concept-common-concept-common-dry-run-part-part](../../../_includes/organization/external-sync/concept-common-dry-run-part.md) %}

Подробнее о том, как запустить агент в режиме dry run, читайте в разделе [{#T}](../../operations/sync-external/sync-ad.md#dry-run).

### Отслеживаемые изменения {#tracked-changes}

В процессе непрерывной синхронизации агент отслеживает следующие изменения в {{ microsoft-idp.ad-short }} и переносит их в {{ org-full-name }}:

{% include [concept-common-tracked-changes-part](../../../_includes/organization/external-sync/concept-common-tracked-changes-part.md) %}

{% include [ad-sync-account-expires-solution](../../../_includes/organization/external-sync/ad-sync-account-expires-solution.md) %}

### Логирование процесса синхронизации {#logging}

{% include [concept-common-logging-part](../../../_includes/organization/external-sync/concept-common-logging-part.md) %}

{% include [ad-sync-log-levels](../../../_includes/organization/external-sync/ad-sync-log-levels.md) %}

### Проверка прав доступа к файлам с аутентификационными данными {#auth-data-security}

При запуске агент синхронизации может проверять права доступа, назначенные файлам, которые используются агентом и содержат чувствительные данные:

* файл [конфигурации агента](#agent-config) может содержать пароль от учетной записи пользователя, от имени которого агент выполняет синхронизацию на стороне {{ microsoft-idp.ad-short }};
* файл `keytab` содержит ключи шифрования, необходимые для аутентификации в {{ microsoft-idp.ad-short }} по протоколу Kerberos;
* файл с [авторизованным ключом](../../../iam/concepts/authorization/key.md) сервисного аккаунта содержит ключ, позволяющий получить доступ к {{ yandex-cloud }}.

{% include [concept-common-auth-data-security-part](../../../_includes/organization/external-sync/concept-common-auth-data-security-part.md) %}

### Конфигурация агента {#agent-config}

Конфигурация агента синхронизации задается в [YAML](https://yaml.org/)-файле и зависит от [способа аутентификации](#agent-ad-auth) на стороне {{ microsoft-idp.ad-short }}.

Примеры конфигурации приведены в [инструкции по настройке синхронизации](../../operations/sync-external/sync-ad.md#setup-agent), а описание полей — в разделе [{#T}](../../operations/sync-external/sync-ad.md#agent-config).

#### Полезные ссылки {#see-also}

* [{#T}](../../operations/sync-external/sync-ad.md)
* [{#T}](./ldap-sync.md)

[*gmsa_account]: {% include notitle [get-folder-id](../../../_popups/identity-hub/gmsa.md) %}
