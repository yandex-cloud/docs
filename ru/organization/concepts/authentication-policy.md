---
title: Политики аутентификации в {{ org-full-name }}
description: Политики аутентификации позволяют гибко настраивать доступ пользователей {{ org-full-name }} к приложениям.
alternate:
  - href: ru/organization/concepts/authentication-policy.md
    type: text/markdown
    title: Markdown version
---

# Политики аутентификации в {{ org-full-name }}

_Политики аутентификации_ — это инструмент {{ org-full-name }}, позволяющий гибко настраивать доступ [пользователей](*user_accounts) и [групп пользователей](*user_groups) к [SAML- и OIDC-приложениям](*applications) {{ org-full-name }}, [запрещая или разрешая](#action) аутентификацию в зависимости от условий, которые заданы в [области применения](#conditions) политики.

[Создавать](../operations/authentication-policies/create.md), [изменять](../operations/authentication-policies/update.md), [активировать](../operations/authentication-policies/activate-deactivate.md#activate), [деактивировать](../operations/authentication-policies/activate-deactivate.md#deactivate) и [удалять](../operations/authentication-policies/delete.md) политики аутентификации может пользователь, которому назначена [роль](*org_manager_admin) `organization-manager.admin` или выше.

## Область применения политики {#conditions}

Политика аутентификации позволяет устанавливать следующие типы условий, при которых политика будет применяться к событиям аутентификации пользователя:

* [пользователи и группы пользователей](#users-and-groups);
* [приложения](#applications);
* [сети и IP-адреса](#ip-addresses).

{% include [auth-policy-and-logic-notice](../../_includes/organization/auth-policy-and-logic-notice.md) %}

### Пользователи и группы пользователей {#users-and-groups}

В политике аутентификации вы можете выбрать как всех пользователей [организации](*organization) {{ org-full-name }}, так и определенных пользователей или группы пользователей, к которым будет применяться политика.

Вы можете исключить из политики определенных пользователей или группы пользователей. При этом одинаковые пользователи или группы не могут быть заданы одновременно в списках включения и исключения.

### Приложения {#applications}

В политике аутентификации вы можете выбрать как все SAML- и OIDC-приложения, созданные в организации {{ org-full-name }}, так и определенные приложения, к аутентификации в которых будет применяться политика.

Вы можете исключить из политики определенные приложения.

Политику аутентификации нельзя применить к [приложениям-ссылкам](./applications/linked.md).

### Сети и IP-адреса {#ip-addresses}

В политике аутентификации вы можете выбрать как все возможные IP-адреса, так и определенные диапазоны IPv4- или IPv6-адресов в нотации [CIDR](https://ru.wikipedia.org/wiki/Бесклассовая_адресация), к аутентификации с которых будет применяться политика.

Вы можете исключить из политики определенные диапазоны адресов. При этом одинаковые диапазоны IP-адресов не могут быть заданы одновременно в списках включения и исключения.

## Результат применения политики {#action}

Политики аутентификации позволяют запрещать или разрешать аутентификацию пользователя, если событие аутентификации соответствует заданным в политике [условиям](#conditions). Если политика разрешает аутентификацию, она также задает дополнительные требования к [методам аутентификации](./mfa.md#mfa-methods), которые пользователи должны использовать при входе.

{% note warning %}

{% include [mfa-related-policies-mutual-exclusion-warn](../../_includes/organization/mfa-related-policies-mutual-exclusion-warn.md) %}

{% endnote %}

## Статусы политики {#status}

Политика аутентификации может быть активна (статус `Active`) или неактивна (статус `Inactive`). Неактивная политика не применяется к событиям аутентификации пользователей.

#### Полезные ссылки {#see-also}

* [{#T}](../operations/authentication-policies/create.md)
* [{#T}](../operations/authentication-policies/activate-deactivate.md)
* [{#T}](../operations/authentication-policies/update.md)
* [{#T}](../operations/authentication-policies/delete.md)
* [{#T}](./applications/index.md)
* [{#T}](./mfa.md)
* [{#T}](./auth-security/mfa-policy.md)
* [{#T}](./auth-security/authenticator-usage-policy.md)

[*organization]: Организация — это высший ресурс в иерархии ресурсной модели {{ yandex-cloud }}, который объединяет ресурсы всех остальных сервисов, а также используется для управления пользователями и параметрами их аутентификации и авторизации. Подробнее читайте в разделе [{#T}](./organization.md).

[*user_groups]: Пользователей {{ org-full-name }} можно объединять в группы, что упрощает управление доступом в {{ yandex-cloud }}. Подробнее читайте в разделе [{#T}](./groups.md).

[*applications]: SAML- и OIDC-приложения {{ org-full-name }} позволяют пользователям {{ yandex-cloud }} аутентифицироваться в сервисах сторонних поставщиков услуг. Подробнее читайте в разделе [{#T}](./applications/index.md).

[*user_accounts]: В {{ yandex-cloud }} используются аккаунты пользователей на Яндексе, а также федеративные и локальные пользовательские аккаунты. Подробнее читайте в разделе [{#T}](../../iam/concepts/users/accounts.md).

[*org_manager_admin]: Роль `organization-manager.admin` позволяет управлять настройками организации, федерациями удостоверений, пулами пользователей, SAML-приложениями, OIDC-приложениями, пользователями и их группами, а также правами доступа пользователей к организации и ресурсам в ней. Подробнее читайте в разделе [Управление доступом в {{ org-full-name }}](../security/index.md#organization-manager-admin).
