---
title: Работа со списком правил корреляции в {{ yandex-siem-full-name }}
description: Следуя данной инструкции, вы научитесь просматривать, фильтровать правила корреляции и управлять их развертыванием в {{ yandex-siem-full-name }}.
alternate:
  - href: ru/siem/operations/correlation-rules/rules-list.md
    type: text/markdown
    title: Markdown version
---

# Работа со списком правил корреляции

{% include [connect-to-siem](../../../_includes/yandex-siem/connect-to-siem.md) %}

В этом разделе описано, как просматривать список правил корреляции, применять фильтры и управлять развертыванием правил.

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../../../_includes/yandex-siem/before-you-begin.md) %}

## Просмотр списка правил {#list}

Чтобы просмотреть список правил корреляции:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.correlationRules }}**.

  Откроется список всех доступных правил с их статусами и статусами развертывания. Нажмите на заголовок столбца, чтобы отсортировать список по этому столбцу.

{% endlist %}

## Просмотр истории правила {#history}

Чтобы просмотреть историю правила корреляции:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.correlationRules }}**.
  1. Выберите правило.
  1. В открывшемся окне перейдите на вкладку **{{ ui-key.yacloud_org.security.siem.tab_history }}**.

  Откроется история правила корреляции.

{% endlist %}

## Фильтрация правил {#filter}

Чтобы отфильтровать правила корреляции по нужным параметрам:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.correlationRules }}**.
  1. Используйте фильтры над списком:
     * **Статус** — отфильтруйте правила по статусу: **Healthy**, **Unhealthy** или **Inactive**;
     * **Тип** — отфильтруйте по типу: **Предустановленные** или **Пользовательские**;
     * **{{ ui-key.yacloud_org.security.siem.CorrelationRuleTable.category }}** — отфильтруйте по категории угрозы;
     * **Критичность** — отфильтруйте по уровню серьезности срабатывания.

  Список обновится и отобразит только правила, соответствующие выбранным условиям.

{% endlist %}

## Отметка правила для развертывания {#mark-for-deploy}

Чтобы применить изменения в правиле, отметьте его для развертывания:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.correlationRules }}**.
  1. В строке нужного правила нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_org.security.siem.action_mark-for-deployment_sUf3V }}**.

  Статус развертывания правила изменится на **{{ ui-key.yacloud_org.security.siem.detect-deployment_created_2GEyZ }}**. После завершения развертывания статус изменится на **{{ ui-key.yacloud_org.security.siem.detect-deployment_deployed_ejgvu }}**.

{% endlist %}

## Отмена развертывания правила {#cancel-deploy}

Чтобы отменить запланированное развертывание правила:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.correlationRules }}**.
  1. В строке нужного правила нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_org.security.siem.action_not-deploy_sPzwj }}**.

  Статус развертывания правила изменится обратно на **{{ ui-key.yacloud_org.security.siem.deployment_status_changed }}**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/correlation-rules.md)
* [{#T}](manage-rules.md)
* [{#T}](../exceptions/manage-exceptions.md)
