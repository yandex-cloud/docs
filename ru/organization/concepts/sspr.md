---
title: Самостоятельный сброс пароля пользователем в {{ org-full-name }}
description: В настройках политики MFA локальным пользователям можно разрешить самостоятельный сброс пароля без участия администратора.
alternate:
  - href: ru/organization/concepts/sspr.md
    type: text/markdown
    title: Markdown version
---

# Самостоятельный сброс пароля пользователем в {{ org-full-name }}

[Локальным](../../iam/concepts/users/accounts.md#local) пользователям {{ org-full-name }} может быть разрешен самостоятельный сброс пароля (SSPR — [self-service password reset](https://en.wikipedia.org/wiki/Self-service_password_reset)). Эта возможность полезна, когда пользователи забывают или теряют свои пароли.

Самостоятельно [сбросить свой пароль](../operations/user-account/reset-password.md) пользователь может на странице входа в {{ yandex-cloud }}. При этом пользователь должен подтвердить свою личность, пройдя верификацию способами, установленными [политикой MFA](./auth-security/mfa-policy.md).

Опция самостоятельного сброса пользователями своих паролей, а также доступные при этом _способы сброса_ [задаются](../operations/manage-sspr.md) в настройках политики MFA. Чтобы управлять политиками MFA, необходима [роль](../security/index.md#organization-manager-editor) `organization-manager.editor` или выше.

## Способы сброса пароля {#reset-methods}

Для включения возможности самостоятельного сброса пользователями паролей в настройках политики MFA необходимо установить как минимум один способ сброса пароля:

{% include [password-reset-mfa-methods](../../_includes/organization/password-reset-mfa-methods.md) %}

При этом в настройках самостоятельного сброса пароля в политике MFA вы можете включить одновременно несколько способов сброса пароля.

#### Полезные ссылки {#see-also}

* [{#T}](./mfa.md)
* [{#T}](../operations/manage-sspr.md)
* [{#T}](../operations/user-account/reset-password.md)
