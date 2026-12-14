---
title: Как активировать, приостановить и деактивировать синхронизацию SCIM в {{ org-full-name }}
description: Следуя данной инструкции, вы активируете, приостановите или деактивируете синхронизацию SCIM в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/scim-activate-deactivate.md
    type: text/markdown
    title: Markdown version
---

# Активировать, приостановить или деактивировать синхронизацию SCIM


{% include [preview-tp](../../../_includes/preview-tp.md) %}


{% include [scim-roles](../../../_includes/organization/scim-roles.md) %}

## Активировать синхронизацию {#activate}

После настройки [SCIM-подключения](../../concepts/applications/scim.md) синхронизация неактивна. Чтобы автоматически синхронизировать данные, активируйте синхронизацию.

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.scim }}**.
  1. Справа сверху нажмите ![alt](../../../_assets/console-icons/power.svg) **{{ ui-key.yacloud_org.organization.apps.scimSync.i18n.ts.action_enable_vhNQN }}**.

  После активации синхронизация выполняется автоматически каждые 30 минут. Чтобы запустить синхронизацию немедленно, нажмите ![alt](../../../_assets/console-icons/arrows-rotate-right.svg) **{{ ui-key.yacloud_org.organization.apps.scimSync.i18n.ts.action_sync-now_2Y6Np }}**.

  Чтобы посмотреть историю синхронизации, нажмите ![alt](../../../_assets/console-icons/clock-arrow-rotate-left.svg) **{{ ui-key.yacloud_org.organization.apps.AppScimSyncStatus.sync_log_utb2H }}**.

{% endlist %}

## Приостановить синхронизацию {#pause}

Пока синхронизация приостановлена, [настройки подключения](./scim-create.md#update) нельзя редактировать.

Чтобы приостановить синхронизацию:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.scim }}**.
  1. Справа сверху нажмите ![alt](../../../_assets/console-icons/layout-split-columns.svg) **{{ ui-key.yacloud_org.organization.apps.scimSync.i18n.ts.action_pause_pxhF2 }}**.

  Чтобы возобновить синхронизацию, нажмите ![alt](../../../_assets/console-icons/triangle-right.svg) **{{ ui-key.yacloud_org.organization.apps.scimSync.i18n.ts.action_resume_pezXG }}**. При возобновлении запускается [инкрементальная синхронизация](../../concepts/applications/scim.md#sync-types): во внешнее приложение передаются только изменения, которые накопились с момента приостановки. Далее синхронизация выполняется автоматически каждые 30 минут.

{% endlist %}

## Деактивировать синхронизацию {#deactivate}

Деактивация полностью останавливает синхронизацию. При повторной активации запустится [полная синхронизация](../../concepts/applications/scim.md#sync-types) данных.

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.scim }}**.
  1. Справа сверху нажмите **{{ ui-key.yacloud_org.common.more }}** ![chevron-down](../../../_assets/console-icons/chevron-down.svg) и выберите **{{ ui-key.yacloud_org.organization.apps.scimSync.i18n.ts.action_deactivate_65J48 }}**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](./scim-create.md)
* [{#T}](./scim-configure.md)
* [{#T}](./scim-delete.md)
