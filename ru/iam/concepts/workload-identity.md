---
title: Федерации сервисных аккаунтов в {{ iam-full-name }}
description: В данном разделе описаны федерации сервисных аккаунтов (Workload Identity Federations) — инструмент {{ iam-name }}, позволяющий настроить процесс обмена токенов любой системы, совместимой с OpenID Connect, на IAM-токены для обращения к API {{ yandex-cloud }}.
alternate:
  - href: ru/iam/concepts/workload-identity.md
    type: text/markdown
    title: Markdown version
---

# Федерации сервисных аккаунтов

Федерация сервисных аккаунтов (Workload Identity Federation) — это инструмент {{ iam-full-name }}, позволяющий настроить процесс обмена токенов любой системы, совместимой с протоколом [OpenID Connect](https://openid.net/developers/how-connect-works/), на [IAM-токены](./authorization/iam-token.md), которые можно использовать для обращения к [API {{ yandex-cloud }}](../../api-design-guide/index.yaml).

Популярные варианты использования этого инструмента:

* Запрос пода {{ k8s }} к API {{ yandex-cloud }} для получения содержимого [секрета](../../lockbox/concepts/secret.md) {{ lockbox-full-name }}.
* Запрос к API {{ yandex-cloud }} из [CI/CD](/blog/posts/2022/10/ci-cd) системы, такой как {{ GL }} или [{{ src-name }}]({{ link-src-docs }}/), для развертывания облачных сервисов с помощью [{{ TF }}](../../tutorials/infrastructure-management/terraform-quickstart.md).

Такое взаимодействие не предусматривает создания долгоживущих ключей, что повышает удобство и безопасность пользователей.

Подробнее о протоколе OpenID Connect в [спецификации OIDC](https://openid.net/specs/openid-connect-core-1_0.html).

[Настроить](../operations/wlif/setup-wlif.md) федерацию сервисных аккаунтов можно в [консоли управления]({{ link-console-main }}), с помощью [{{ yandex-cloud }} CLI](../../cli/quickstart.md), {{ TF }} или API.

Чтобы создать федерацию сервисных аккаунтов, необходима [роль](../security/index.md#iam-workloadIdentityFederations-editor) `iam.workloadIdentityFederations.editor` или выше.

## Схема работы федерации {#work-scheme}

Федерация сервисных аккаунтов создается в [каталоге](../../resource-manager/concepts/resources-hierarchy.md#folder) и настраивается с помощью параметров совместимого с OpenID Connect провайдера (OIDC-провайдера):

* `issuer` — URL сервера OIDC-провайдера. Обязательный параметр.
* `jwks-url` — URL, по которому можно получить актуальный открытый ключ, выпущенный OIDC-провайдером и используемый для проверки подписи [JWT](https://ru.wikipedia.org/wiki/JSON_Web_Token). Обязательный параметр.
* `audiences` — список доверенных значений утверждения `aud`, которое OIDC-провайдер передает в JWT внешнего субъекта. Значения передаются в формате `StringOrURI`. Необязательный параметр.

    Для одной федерации может быть задано как одно, так и несколько значений `audiences`.

В одном каталоге можно создать несколько федераций сервисных аккаунтов.

Федерация сервисных аккаунтов состоит из набора [_привязок_](#federated-credentials), каждая из которых содержит информацию о связи определенного [сервисного аккаунта](./users/service-accounts.md) с определенным _внешним субъектом_.

Внешний субъект — это авторизованный у стороннего OIDC-провайдера субъект внешнего по отношению к {{ yandex-cloud }} сервиса, которому требуется получить IAM-токен {{ yandex-cloud }}. Например, это может быть [сервисный аккаунт {{ k8s }}](../../managed-kubernetes/concepts/index.md#service-accounts), задание [{{ GL }}](../../managed-gitlab/index.yaml) или [кубик]({{ link-src-docs }}/sourcecraft/concepts/ci-cd#cubes) в {{ src-name }}.

Этапы получения IAM-токена с помощью сервисного аккаунта, привязанного к федерации:

1. При необходимости получить IAM-токен {{ yandex-cloud }} внешний субъект обращается к OIDC-провайдеру, который на своей стороне выпускает для него JWT-токен.
1. Внешний субъект передает полученный JWT-токен в федерацию сервисных аккаунтов {{ iam-name }}.
1. Сервис {{ iam-name }} проверяет полномочия внешнего субъекта (по наличию подходящей [привязки](#federated-credentials)) и действительность переданного JWT-токена (с помощью публичного ключа).
1. Если полномочия подтверждены, а JWT-токен действителен, {{ iam-name }} обменивает этот JWT-токен на IAM-токен сервисного аккаунта {{ yandex-cloud }}, связанного с этим внешним субъектом в соответствующей привязке.
1. Внешний субъект выполняет необходимые запросы к API {{ yandex-cloud }} с помощью полученного IAM-токена от имени заданного в привязке сервисного аккаунта.

[Обменять](../operations/wlif/setup-wlif.md#exchange-jwt-for-iam) JWT-токен внешнего субъекта на IAM-токен сервисного аккаунта можно с помощью POST-запроса к эндпоинту `https://{{ auth-main-host }}/oauth/token`.

## Привязки в федерации {#federated-credentials}

{% note info %}

{% include [access-control-sa-wlif-notice](../../_includes/iam/access-control-wlif-notice.md) %}

{% endnote %}

_Привязка_ — это связь, настроенная между федерацией сервисных аккаунтов, одним сервисным аккаунтом {{ yandex-cloud }} и одним внешним субъектом.

Привязка создается в федерации удостоверений и требует настройки обязательных параметров:

* `Идентификатор или имя сервисного аккаунта` — данные сервисного аккаунта, для которого будет выдаваться IAM-токен при запросе от внешнего субъекта.

    Сервисный аккаунт может быть расположен в каталоге, отличном от каталога федерации сервисных аккаунтов (только при [создании](../operations/wlif/setup-wlif.md#create-federated-credential) привязки через CLI, {{ TF }} или API).

    Сервисному аккаунту должны быть назначены [роли](./access-control/roles.md), предоставляющие разрешения на выполнение необходимых действий с ресурсами или данными в {{ yandex-cloud }}.
* `Идентификатор федерации сервисных аккаунтов` — данные федерации сервисных аккаунтов, для которой добавляется привязка.
* `subject` — идентификатор, присвоенный OIDC-провайдером внешнему субъекту, выполняющему запрос к API {{ yandex-cloud }}.

Создать привязку можно в [консоли управления]({{ link-console-main }}), с помощью [CLI](../../cli/quickstart.md), {{ TF }} или API.

Чтобы создать привязку, пользователю необходимы:
* [роль](../security/index.md#iam-serviceAccounts-federatedCredentialEditor) `iam.serviceAccounts.federatedCredentialEditor` или выше, выданная на сервисный аккаунт, который будет использоваться в привязке.
* [роль](../security/index.md#iam-workloadIdentityFederations-user) `iam.workloadIdentityFederations.user` или выше на каталог, в котором находится нужная федерация сервисных аккаунтов.

## Примеры использования {#examples}

* [{#T}](../tutorials/wlif-github-integration.md)
* [{#T}](../tutorials/wlif-managed-k8s-integration.md)
* [{#T}](../tutorials/wlif-k8s-integration.md)