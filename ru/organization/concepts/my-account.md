---
title: Портал Мой аккаунт в {{ org-full-name }}
description: '[_Мой аккаунт_]({{ link-my-account }}) — это личное пространство пользователя, в котором он может управлять своей учетной записью в {{ org-full-name }}.'
alternate:
  - href: ru/organization/concepts/my-account.md
    type: text/markdown
    title: Markdown version
---

# Портал Мой аккаунт

[_Мой аккаунт_]({{ link-my-account }}) — это личное пространство пользователя, в котором он может управлять своей учетной записью. Сейчас пользователям доступны следующие разделы:

* ![passport](../../_assets/console-icons/passport.svg) **{{ ui-key.yacloud_org.center-layout.MyAccountLayout.profile_8kyBA }}** — информация о пользователе.
* ![shield](../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.center-layout.MyAccountLayout.security_7zQ3g }}** — управление паролем, [способами подтверждения входа](./mfa.md), активными [сессиями](./sessions.md) и [refresh-токенами](../../iam/concepts/authorization/refresh-token.md).
* ![persons](../../_assets/console-icons/persons.svg) **{{ ui-key.yacloud_org.center-layout.MyAccountLayout.groups_pqQRu }}** — просмотр [групп](../concepts/groups.md), в которые добавлен пользователь.
* ![shapes-4](../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}** — просмотр [приложений](./applications/index.md), для которых администратором включена видимость на портале «Мой аккаунт» и доступ к которым предоставлен пользователю на уровне [организации](./organization.md).
* ![clock](../../_assets/console-icons/clock.svg) **{{ ui-key.yacloud_org.center-layout.MyAccountLayout.activity_kyqSv }}** — просмотр аудитных [логов](logs.md) пользователя и истории действий с аккаунтом.

Доступность [функциональности](../operations/manage-account.md) портала «Мой аккаунт» зависит от [типа аккаунта](../../iam/concepts/users/accounts.md).

#### Полезные ссылки {#see-also}

* [{#T}](../operations/manage-account.md)
* [{#T}](../../iam/concepts/users/accounts.md)