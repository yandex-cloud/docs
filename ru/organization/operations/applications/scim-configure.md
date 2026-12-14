---
title: Как настроить синхронизацию SCIM в {{ org-full-name }}
description: Следуя данной инструкции, вы настроите синхронизацию SCIM в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/scim-configure.md
    type: text/markdown
    title: Markdown version
---

# Настроить синхронизацию SCIM


{% include [preview-tp](../../../_includes/preview-tp.md) %}


В настройках синхронизации [SCIM](../../concepts/applications/scim.md) можно разрешить или запретить создание, обновление и удаление пользователей и групп, а также задать соответствие атрибутов между {{ org-full-name }} и внешним приложением.

Перед настройкой [деактивируйте синхронизацию](./scim-activate-deactivate.md#deactivate), если она активна или приостановлена.

{% include [scim-roles](../../../_includes/organization/scim-roles.md) %}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.scim }}**.
  1. В блоке **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.title_tronj }}** выберите категорию, которую необходимо настроить: **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.tab_users_iPZsn }}** или **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.tab_groups_7ExoU }}**. На выбранной вкладке:

     1. Чтобы изменить основные параметры синхронизации, нажмите ![alt](../../../_assets/console-icons/gear.svg) **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.configure_button_e7Vit }}**. В открывшемся окне:

        Для пользователей:

        * В поле **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.field_allowed-operations_3WjPT }}** отметьте операции, которые SCIM может выполнять с пользователями:

          * **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.operation_add_gpZrt }}** — создавать новых пользователей;
          * **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.operation_modify_9wzZU }}** — изменять атрибуты существующих пользователей;
          * **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.operation_remove_v4Dmw }}** — выберите действие при удалении пользователя:
              * **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.deprovision_delete_g2Vnw }}** — полное удаление пользователя из приложения;
              * **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.deprovision_deactivate_ea8Ex }}** — пользователь останется в системе, но доступ будет заблокирован.

            Если разрешена операция **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.operation_remove_v4Dmw }}**, задайте **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.field_deprovision-threshold_fh2dc }}** — количество пользователей, которых можно удалить или заблокировать за одну сессию. При превышении лимита синхронизация остановится. Чтобы возобновить процесс, увеличьте лимит или отмените изменения.

        * Включите опцию **{{ ui-key.yacloud_org.organization.apps.UsersSyncSettingsDialog.field_user-management_2MimJ }}**, чтобы разрешить связывать учетные записи, созданные во внешнем приложении до подключения SCIM, с пользователями {{ org-full-name }} при совпадении атрибута `userName`. Атрибуты связанных учетных записей будут обновляться при синхронизации. Если опция выключена, попытка создать учетную запись с существующим идентификатором завершится ошибкой, но синхронизация остальных пользователей продолжится.
        * Нажмите **{{ ui-key.yacloud.common.save }}**.

        Для групп:

        * В поле **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.field_allowed-operations_3WjPT }}** отметьте операции, которые SCIM может выполнять с группами:
          
          * **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.operation_add_gpZrt }}** — создавать новые группы;
          * **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.operation_modify_9wzZU }}** — изменять названия групп и состав участников;
          * **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.operation_remove_v4Dmw }}** — удалять группы.

        * Включите опцию **{{ ui-key.yacloud_org.organization.apps.GroupsSyncSettingsDialog.field_group-management_6QPLy }}**, чтобы разрешить связывать группы, созданные во внешнем приложении до подключения SCIM, с группами {{ org-full-name }} при совпадении атрибута `displayName`. Атрибуты связанных групп будут обновляться при синхронизации. Если опция выключена, попытка создать группу с существующим идентификатором завершится ошибкой, но синхронизация остальных групп продолжится.
        * Нажмите **{{ ui-key.yacloud.common.save }}**.

     1. В блоке **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.title_x8YQb }}** настройте атрибуты пользователей или групп:

        1. Чтобы добавить новый атрибут, нажмите ![alt](../../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud_org.organization.apps.ScimSyncSettingsSection.action_add_attribute_sAMKr }}**. В открывшемся окне:
           * **{{ ui-key.yacloud_org.organization.apps.AttributeFormDialogNew.field_attribute_name_sTyet }}** — выберите целевой для записи атрибут из схемы.
           * **{{ ui-key.yacloud_org.organization.apps.AttributeFormDialogNew.field_attribute_value_dgUAv }}** — источник данных, из которого берется значение.

        1. Чтобы редактировать существующий атрибут, в строке с ним нажмите ![alt](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**. В открывшемся окне укажите новое имя и значение атрибута.
        1. Чтобы удалить атрибут, в строке с ним нажмите ![alt](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**. Удалять можно только необязательные атрибуты.

        Подробнее об атрибутах читайте в разделах [Атрибуты пользователя и групп SAML-приложения](../../concepts/applications/saml.md#saml-attributes) и [Атрибуты пользователя OIDC-приложения](../../concepts/applications/oidc.md#oidc-attributes).

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](./scim-create.md)
* [{#T}](./scim-activate-deactivate.md)
* [{#T}](./scim-delete.md)
