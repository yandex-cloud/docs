---
title: Настройки безопасности в {{ datalens-full-name }}
description: Настройки безопасности в {{ datalens-full-name }} позволяют настроить ограничения на использование некоторых функциональностей сервиса.
alternate:
  - href: ru/datalens/settings/restrictions.md
    type: text/markdown
    title: Markdown version
---

# Настройки безопасности в {{ datalens-full-name }}

Настройки безопасности позволяют накладывать ограничения на использование некоторых возможностей сервиса на уровне экземпляра {{ datalens-name }}:

* [Нейроаналитик](../concepts/neuroanalyst.md#prohibit) — ограничение использования Нейроаналитика.
* [Только внутренние модели в Нейроаналитике](../concepts/neuroanalyst.md#security) — настройка для запрета или разрешения обрабатывать запросы к Нейроаналитику моделями за пределами контура {{ yandex-cloud }}. По умолчанию опция включена, то есть используются только внутренние модели.
* [Возможность публикации](../concepts/datalens-public.md#publication-disable) — запрет на публикацию чартов и дашбордов.
* [Роль на создаваемые объекты](../security/roles.md#workbooks-collections-roles) — определяет прямую роль, которую пользователь получает на созданный им объект. Возможные значения: `Администрирование`, `Редактирование` или `Не выдавать` роль.
* [Экспорт воркбуков](../workbooks-collections/export-and-import.md#workbooks-export-disable) — запрет на экспорт воркбуков в виде файла.
* [Экспорт данных](../concepts/chart/data-export.md#data-export-disable) — ограничение возможности скачивать данные из чартов в виде файлов.

Доступ к настройкам безопасности есть только у [администратора](../security/roles.md#datalens-admin) экземпляра {{ datalens-short-name }} (пользователь с ролью `{{ roles-datalens-admin }}`).

Чтобы перейти к настройкам безопасности:

1. На панели слева выберите ![image](../../_assets/console-icons/sliders.svg) **Настройки сервиса**. Если на панели не отображается ![image](../../_assets/console-icons/sliders.svg), сначала выберите ![image](../../_assets/console-icons/ellipsis.svg) **Ещё**, а затем — ![image](../../_assets/console-icons/sliders.svg) **Настройки сервиса**.
1. Выберите вкладку **Безопасность**.

