---
alternate:
  - href: ru/managed-gitlab/concepts/managed-gitlab-vs-custom-installation.md
    type: text/markdown
    title: Markdown version
---
# Преимущества {{ mgl-name }} перед пользовательской инсталляцией {{ GL }} Community Edition

_Пользовательская инсталляция_ — это {{ GL }}, который установлен на сервер или локальный компьютер (self-managed {{ GL }}). Ниже рассматривается пользовательская инсталляция [{{ GL }} Community Edition](https://about.gitlab.com/install/ce-or-ee/).

{{ mgl-name }} имеет поддержку [правил ревью кода](approval-rules.md), которой нет в Community Edition. Правила являются альтернативой инструменту [Approval Rules]({{ gl.docs }}/ee/user/project/merge_requests/approvals/rules.html) в {{ GL }} Enterprise Edition.

Пользовательская инсталляция устанавливается и администрируется вручную. Это требует больше затрат по сравнению с поддержкой {{ mgl-name }}. Администрирование сервиса включает в себя следующие преимущества:

* При [создании инстанса](../operations/instance/instance-create.md) {{ mgl-name }} автоматически выпускает TLS-сертификат для стандартного домена. Вы также можете [использовать свой домен и сертификат](domains-and-certificates.md).
* {{ yandex-cloud }} регулярно обслуживает [инстансы {{ GL }}](index.md#instance) и обновляет версию {{ GL }}.
* {{ yandex-cloud }} регулярно создает [резервные копии](backup.md) инстанса по расписанию, указанному в его настройках.

## Что дальше {#whats-next}

* [Попробуйте {{ mgl-full-name }}]({{ link-console-main }}/link/managed-gitlab/).
* Перенесите свои проекты из пользовательской инсталляции в {{ mgl-name }} и сократите затраты на администрирование сервиса. Подробнее о миграции читайте в разделе [{#T}](migration.md).
