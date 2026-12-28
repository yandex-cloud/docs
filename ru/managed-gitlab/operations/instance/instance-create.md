---
title: Как создать инстанс {{ mgl-full-name }}
description: Из статьи вы узнаете, как создать инстанс {{ mgl-name }}.
alternate:
  - href: ru/managed-gitlab/operations/instance/instance-create.md
    type: text/markdown
    title: Markdown version
---

# Создание и активация инстанса {{ mgl-full-name }}

## Создать инстанс {{ mgl-name }} {#create}

Для создания инстанса {{ mgl-name }} нужна роль [vpc.user](../../../vpc/security/index.md#vpc-user) и роль [gitlab.editor или выше](../../security/index.md#roles-list). Как назначить роль, описано в [документации {{ iam-name }}](../../../iam/operations/roles/grant.md).

{% include [warn-subnet](../../../_includes/managed-gitlab/warn-subnet.md) %}

Чтобы [подключить свой домен](../../concepts/domains-and-certificates.md) при создании инстанса в консоли управления, заранее [подготовьте сертификат и проверьте права доступа](custom-domain.md#before-you-begin).

В консоли управления вы также можете включить [интеграцию с {{ src-name }} Security](../sourcecraft-security.md), чтобы автоматически проверять безопасность кода в репозиториях.

{% list tabs group=instructions %}

- Консоль управления {#console}

  {% include [instance-create-console](../../../_includes/managed-gitlab/instance-create-console.md) %}

- CLI {#cli}

  {% include [instance-create-cli](../../../_includes/managed-gitlab/instance-create-cli.md) %}

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  Чтобы создать инстанс {{ GL }}:

  1. Опишите в конфигурационном файле {{ TF }} параметры ресурсов, которые необходимо создать:

     ```hcl
     resource "yandex_gitlab_instance" "my_gitlab_instance" {
       name                      = "<имя_инстанса>"
       resource_preset_id        = "<класс_хостов>"
       disk_size                 = <размер_диска_ГБ>
       admin_login               = "<логин_администратора>"
       admin_email               = "<электронная_почта_администратора>"
       domain                    = "<доменное_имя_инстанса>"
       subnet_id                 = "<идентификатор_подсети>"
       approval_rules_id         = "<конфигурация_правил_ревью_кода>"
       backup_retain_period_days = <срок_хранения_копий>
       deletion_protection       = <true_или_false>
     }
     ```

     Где:
     * `name` — имя инстанса, уникальное в рамках {{ yandex-cloud }}. Требования к имени:

        {% include [name-format](../../../_includes/name-format.md) %}

     * `resource_preset_id` — класс хостов. Он определяет технические характеристики виртуальной машины, на которой будет развернут инстанс {{ GL }}. Возможные значения:
        * `s2.micro` — 2 vCPU, 8 ГБ RAM.
        * `s2.small` — 4 vCPU, 16 ГБ RAM.
        * `s2.medium` — 8 vCPU, 32 ГБ RAM.
        * `s2.large` — 16 vCPU, 64 ГБ RAM.
     * `disk_size` — размер диска в ГБ.
     * `admin_login` — логин администратора инстанса {{ GL }}.
     * `admin_email` — адрес электронной почты администратора. На этот адрес придет письмо со ссылкой для создания пароля.
     * `domain` — [доменное имя инстанса](../../../compute/concepts/network.md#hostname) в формате `<имя>.gitlab.yandexcloud.net`. Для него будут автоматически созданы нужные DNS-записи в домене `.gitlab.yandexcloud.net`.

        {% include [domain-name-format](../../../_includes/managed-gitlab/domain-name-format.md) %}

     * `subnet_id` — идентификатор выбранной подсети.
     * `approval_rules_id` — конфигурация [правил ревью кода](../../concepts/approval-rules.md). Возможные значения:
        * `BASIC` — базовая.
        * `STANDARD` — стандартная.
        * `ADVANCED` — продвинутая.

        {% include [note-approval-rules-pricing](../../../_includes/managed-gitlab/note-approval-rules-pricing.md) %}

     * `backup_retain_period_days` — срок хранения автоматических резервных копий (в днях).
     * `deletion_protection` — защита инстанса от случайного удаления пользователем. Возможные значения: `true` или `false`.

     Подробнее о параметрах ресурса `yandex_gitlab_instance` в [документации провайдера]({{ tf-provider-resources-link }}/gitlab_instance).

  1. Создайте ресурсы:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     {{ TF }} создаст все требуемые ресурсы. Проверить появление ресурсов можно в [консоли управления]({{ link-console-main }}) или с помощью команды [CLI](../../../cli/):

     ```bash
     {{ yc-gl }} instance list
     ```

- API {#api}

  Воспользуйтесь методом REST API [Create](../../api-ref/Instance/create.md) для ресурса [Instance](../../api-ref/Instance/index.md) или вызовом gRPC API [InstanceService/Create](../../api-ref/grpc/Instance/create.md).

{% endlist %}


## Активировать инстанс {{ mgl-name }} {#activate}

Дождитесь успешного завершения операции создания и перехода инстанса в статус **Running**.

{% include [HTTPS info](../../../_includes/managed-gitlab/note-https.md) %}

1. Откройте письмо для создания пароля, которое пришло на электронную почту администратора. Проверьте домен в ссылке.

   Если вы подключили свой домен, а ссылка ведет на стандартный адрес в зоне `.gitlab.yandexcloud.net`, [запросите новую ссылку]({{ gl.docs }}/user/profile/user_passwords/#reset-your-password):

   1. Откройте страницу входа в {{ GL }} на своем домене, например `https://git.example.com/users/sign_in`.
   1. Нажмите **Forgot your password?**.
   1. В поле **Email** введите адрес администратора, который вы указали при создании инстанса, и нажмите **Reset password**.
   1. Дождитесь нового письма и убедитесь, что ссылка ведет на ваш домен.

1. Перейдите по ссылке из последнего письма и задайте пароль администратора.

   Если веб-интерфейс {{ GL }} не открывается, [проверьте правила группы безопасности](../configure-security-group.md). Для своего домена также [проверьте запись CNAME и сертификат](custom-domain.md#dns).
1. Войдите в {{ GL }} с логином и паролем администратора.

Если вы используете стандартный домен, [откройте страницу инстанса](instance-list.md#get) и перейдите по ссылке в поле **{{ ui-key.yacloud.gitlab.field_domain }}**. Если вы подключили свой домен, открывайте {{ GL }} по этому адресу, например `https://git.example.com`.
