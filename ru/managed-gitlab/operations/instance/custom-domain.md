---
title: Как использовать свой домен и сертификат в {{ mgl-full-name }}
description: Подключите свой домен к новому или существующему инстансу {{ mgl-name }}, предоставьте доступ к TLS-сертификату и настройте DNS.
alternate:
  - href: ru/managed-gitlab/operations/instance/custom-domain.md
    type: text/markdown
    title: Markdown version
---

# Использовать свой домен и сертификат для инстанса {{ mgl-name }}

Вы можете подключить [собственный домен](../../concepts/domains-and-certificates.md) к инстансу {{ mgl-name }}. После этого инстанс будет доступен, например, по адресу `https://git.example.com` вместо стандартного домена `my-instance.gitlab.yandexcloud.net`.

Чтобы настроить собственный домен:
1. [Подготовьтесь к работе](#before-you-begin).
1. В зависимости от того, есть ли у вас инстанс:
    * [Подключите домен к новому инстансу](#configure).
    * [Подключить домен к существующему инстансу](#configure-existing).
1. [Настройте DNS-записи](#dns).
1. [Проверьте подключение](#check).

При необходимости вы также сможете в дальнейшем [вернуться на стандартный домен](#restore-default).


## Перед началом работы {#before-you-begin}

1. Выберите поддомен, например `git.example.com`, и убедитесь, что можете управлять DNS-записями в зоне `example.com`. В корне зоны создать запись `CNAME` нельзя. Если переносите существующий домен, оставьте его DNS-записи без изменений до завершения настройки инстанса.
1. Если вы используете [{{ GL }} Pages](../../concepts/index.md#pages), выберите отдельный домен для сайтов, например `pages.example.com`. Убедитесь, что сертификат действителен для обоих доменов.
1. В {{ certificate-manager-full-name }} проверьте, есть ли [подходящий TLS-сертификат](../../concepts/domains-and-certificates.md#certificate) в каталоге инстанса. Если сертификата нет, добавьте его одним из способов:

   * [Запросите управляемый сертификат](../../../certificate-manager/operations/managed/cert-create.md) и [подтвердите права на домены](../../../certificate-manager/operations/managed/cert-validate.md). Если вы используете {{ lets-encrypt }}, для автоматического продления выберите проверку через DNS с помощью записи `CNAME`.
   * [Загрузите сертификат](../../../certificate-manager/operations/import/cert-create.md#create-certificate) стороннего удостоверяющего центра с приватным ключом и цепочкой промежуточных сертификатов.

   Проверьте срок действия сертификата и убедитесь, что его [статус](../../../certificate-manager/concepts/index.md#statuses) — `Issued`.
1. Проверьте [права доступа](../../security/index.md#required-roles). Для подключения домена нужен сервисный аккаунт с ролью [certificate-manager.certificates.downloader](../../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) на выбранный сертификат в {{ certificate-manager-name }}. [Создать сервисный аккаунт](../../../iam/operations/sa/create.md) и назначить ему роль можно заранее или при настройке инстанса.


## Подключить домен к новому инстансу {#configure}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог с сертификатом и [перейдите]({{ link-console-main }}/link/managed-gitlab) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-gitlab }}**.
  1. Нажмите **{{ ui-key.yacloud.gitlab.button_create-instance }}**. [Заполните форму создания инстанса](instance-create.md#create) до выбора сертификата.
  1. В блоке **{{ ui-key.yacloud.gitlab.label_configuration-section }}** настройте доступ по своему домену.

     {% include [custom-domain-settings](../../../_includes/managed-gitlab/custom-domain-settings.md) %}

  1. В поле **{{ ui-key.yacloud.gitlab.field_internal-domain }}** введите первую часть стандартного домена, например `my-instance`. Окончание `.gitlab.yandexcloud.net` добавляется автоматически. Сохраните полное имя для настройки DNS.
  1. Если вам доступен [{{ GL }} Pages](../../concepts/index.md#pages) и вы хотите публиковать сайты, включите опцию **{{ ui-key.yacloud.gitlab.field_pages-enabled }}**. В поле **{{ ui-key.yacloud.gitlab.field_pages-domain-custom }}** укажите домен сайтов, например `pages.example.com`.
  1. Заполните оставшиеся поля, в том числе данные администратора, и нажмите **{{ ui-key.yacloud.common.create }}**.
  1. На вкладке [**{{ ui-key.yacloud.common.operations-key-value }}**](instance-list.md#list-operations) дождитесь, когда статус операции изменится на **{{ ui-key.yacloud.common.operations.column_value_done }}**. Убедитесь, что инстанс перешел в статус `Running`.

     {{ mgl-name }} сначала настраивает стандартный домен, а затем применяет ваш сертификат. Страница входа в {{ GL }} по стандартному адресу может открыться до завершения операции.

{% endlist %}

{% note warning %}

Если установить сертификат не удалось, не переключайте DNS. [Проверьте список инстансов](instance-list.md#list). Инстанс может уже работать и [тарифицироваться](../../pricing.md). В этом случае устраните причину ошибки и [измените настройки созданного инстанса](#configure-existing).

{% endnote %}

После успешного завершения операции [настройте DNS](#dns).


## Подключить домен к существующему инстансу {#configure-existing}

{% note warning %}

При смене домена или сертификата инстанс может быть временно недоступен. {{ mgl-name }} также перезапускает [управляемые раннеры](../../concepts/index.md#managed-runners). Запланируйте изменение на время, когда раннеры не выполняют задания.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В консоли управления [откройте страницу инстанса](instance-list.md#get).
  1. Скопируйте из поля **{{ ui-key.yacloud.gitlab.field_domain }}** стандартное имя, например `my-instance.gitlab.yandexcloud.net`. Оно понадобится для настройки DNS.
  1. Нажмите ![image](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В блоке **{{ ui-key.yacloud.gitlab.label_configuration-section }}** настройте доступ по своему домену.

     {% include [custom-domain-settings](../../../_includes/managed-gitlab/custom-domain-settings.md) %}

  1. Если вы используете [{{ GL }} Pages](../../concepts/index.md#pages), в поле **{{ ui-key.yacloud.gitlab.field_pages-domain-custom }}** укажите домен сайтов, например `pages.example.com`.
  1. Нажмите **{{ ui-key.yacloud.common.save }}**.
  1. На вкладке [**{{ ui-key.yacloud.common.operations-key-value }}**](instance-list.md#list-operations) дождитесь, когда статус операции изменится на **{{ ui-key.yacloud.common.operations.column_value_done }}**. Убедитесь, что инстанс перешел в статус `Running`.

     Если операция завершилась с ошибкой, не переключайте DNS. Проверьте настройки инстанса. Прежние настройки домена и сертификата могут не восстановиться автоматически.

{% endlist %}

Если вы подключили или сменили домен, [настройте DNS](#dns). Если вы только заменили сертификат, [проверьте подключение](#check).


## Настроить DNS {#dns}

1. У DNS-провайдера создайте [запись CNAME](../../../dns/concepts/resource-record.md#cname) для своего домена. В качестве значения укажите стандартный домен инстанса с точкой в конце. Если вы переносите домен, замените прежнюю запись. Для одного имени нельзя одновременно использовать `CNAME` и другие типы записей.

   Если вы [делегировали домен](../../../dns/concepts/dns-zone.md#public-zones) сервису {{ dns-full-name }}, [создайте](../../../dns/operations/resource-record-create.md) или [измените](../../../dns/operations/resource-record-update.md) запись в публичной зоне. При создании записи в поле **{{ ui-key.yacloud.common.name }}** выберите **{{ ui-key.yacloud.dns.label_create-subdomain }}**. Для зоны `example.com` укажите следующие значения:

   #|
   || **Назначение** | **Имя поддомена** | **Тип** | **Значение** ||
   || Инстанс {{ GL }} | `git` | `CNAME` | `my-instance.gitlab.yandexcloud.net.` ||
   || {{ GL }} Pages, если используется | `pages` | `CNAME` | `my-instance.gitlab.yandexcloud.net.` ||
   |#

   Если для проверки прав на домены вы создали записи `CNAME` с префиксом `_acme-challenge`, например `_acme-challenge.git.example.com`, сохраните их. Они указывают на {{ certificate-manager-name }} и нужны для [автоматического подтверждения прав](../../../certificate-manager/concepts/challenges.md#auto-cname) при продлении сертификата.
1. Дождитесь обновления DNS. Проверьте, что запись `CNAME` для `git.example.com` указывает на `my-instance.gitlab.yandexcloud.net.`.


## Проверить подключение {#check}

1. Введите в браузере адрес со своим доменом, например `https://git.example.com`. Убедитесь, что открывается страница {{ GL }} без предупреждения о сертификате. Если в {{ GL }} Pages уже опубликован сайт, проверьте его по новому адресу.

   {% note info %}

   В поле **{{ ui-key.yacloud.gitlab.field_domain }}** на странице инстанса остается ссылка на стандартный адрес. При переходе по ней браузер предупредит, что сертификат выдан для другого домена.

   {% endnote %}

1. Если вы создали новый инстанс, [активируйте его](instance-create.md#activate).

   {% note tip %}

   Если в письме для создания пароля указан стандартный домен, запросите новую ссылку на странице входа в {{ GL }} на своем домене. Нажмите **Forgot your password?** и укажите адрес электронной почты администратора.

   {% endnote %}

1. Если вы изменили домен существующего инстанса, обновите адреса удаленных репозиториев и настройки интеграций. Например, для [OmniAuth](../omniauth.md) измените адрес перенаправления на стороне провайдера идентификации.
1. Если вы перестали использовать прежний поддомен, [удалите его запись CNAME](../../../dns/operations/resource-record-delete.md), которая указывает на инстанс.


## Вернуться на стандартный домен {#restore-default}

При возврате на стандартный домен {{ mgl-name }} настроит для него TLS-сертификат. Ваш сертификат останется в {{ certificate-manager-name }}.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Откройте страницу инстанса](instance-list.md#get) и скопируйте стандартное имя из поля **{{ ui-key.yacloud.gitlab.field_domain }}**.
  1. Убедитесь, что [правила группы безопасности](../configure-security-group.md#ingress-rules-instance) разрешают {{ lets-encrypt }} подключаться к порту `80` для подтверждения прав на стандартный домен.
  1. У DNS-провайдера [удалите запись CNAME](../../../dns/operations/resource-record-delete.md) для своего домена или [измените ее значение](../../../dns/operations/resource-record-update.md), если переносите домен на другой ресурс. Если вы использовали отдельный домен для {{ GL }} Pages, сделайте то же самое для него.
  1. На странице инстанса нажмите ![image](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В поле **{{ ui-key.yacloud.gitlab.field_certificate }}** нажмите ![image](../../../_assets/console-icons/xmark.svg) справа от имени сертификата. Поля сервисного аккаунта и внешнего домена исчезнут.
  1. Нажмите **{{ ui-key.yacloud.common.save }}**. Дождитесь [завершения операции](instance-list.md#list-operations) и перехода инстанса в статус `Running`.
  1. Откройте {{ GL }} по стандартному адресу, например `https://my-instance.gitlab.yandexcloud.net`, и убедитесь, что браузер не предупреждает об ошибке сертификата.

{% endlist %}

#### Полезные ссылки {#see-also}

[{#T}](../../concepts/domains-and-certificates.md)
