---
title: Работа со списком исключений в {{ yandex-siem-full-name }}
description: Следуя данной инструкции, вы научитесь просматривать, фильтровать исключения и управлять их развертыванием в {{ yandex-siem-full-name }}.
alternate:
  - href: ru/siem/operations/exceptions/exceptions-list.md
    type: text/markdown
    title: Markdown version
---

# Работа со списком исключений

{% include [connect-to-siem](../../../_includes/yandex-siem/connect-to-siem.md) %}

В этом разделе описано, как просматривать список исключений, применять фильтры и управлять развертыванием исключений.

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../../../_includes/yandex-siem/before-you-begin.md) %}

## Просмотр списка исключений {#list}

Чтобы просмотреть список исключений:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.exceptions }}**.

  Откроется список всех доступных исключений с их статусами и статусами развертывания.

{% endlist %}

## Просмотр истории исключения {#history}

Чтобы просмотреть историю исключений:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.exceptions }}**.
  1. Выберите исключение.
  1. В открывшемся окне перейдите на вкладку **{{ ui-key.yacloud_org.security.siem.exception-drawer.tab_history }}**.

  Откроется история исключения.

{% endlist %}

## Фильтрация исключений {#filter}

Чтобы отфильтровать исключения по нужным параметрам:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.exceptions }}**.
  1. Используйте фильтры над списком:
     * **Статус** — отфильтруйте исключения по статусу: **Healthy**, **Unhealthy** или **Inactive**;
     * **Привязанное правило** — отфильтруйте по правилу корреляции, к которому привязано исключение.

  Список обновится и отобразит только исключения, соответствующие выбранным условиям.

{% endlist %}

## Отметка исключения для развертывания {#mark-for-deploy}

Чтобы применить изменения в исключении, отметьте его для развертывания:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.exceptions }}**.
  1. В строке нужного исключения нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_org.security.siem.action_mark-for-deployment_sUf3V }}**.

  Статус развертывания исключения изменится на **{{ ui-key.yacloud_org.security.siem.detect-deployment_created_2GEyZ }}**. После завершения развертывания статус изменится на **{{ ui-key.yacloud_org.security.siem.detect-deployment_deployed_ejgvu }}**.

{% endlist %}

## Отмена развертывания исключения {#cancel-deploy}

Чтобы отменить запланированное развертывание исключения:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.exceptions }}**.
  1. В строке нужного исключения нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_org.security.siem.action_not-deploy_sPzwj }}**.

  Статус развертывания исключения изменится обратно на **{{ ui-key.yacloud_org.security.siem.deployment_status_changed }}**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/correlation-rules.md)
* [{#T}](manage-exceptions.md)
* [{#T}](../correlation-rules/manage-rules.md)
