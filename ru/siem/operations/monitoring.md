---
title: Мониторинг в {{ yandex-siem-full-name }}
description: Следуя данной инструкции, вы научитесь просматривать графики, выбирать период и выгружать данные в {{ yandex-siem-full-name }}.
alternate:
  - href: ru/siem/operations/monitoring.md
    type: text/markdown
    title: Markdown version
---

# Мониторинг

{% include [preview-by-request](../../_includes/note-preview-by-request.md) %}

В этом разделе описано, как просматривать графики в {{ yandex-siem-full-name }}.

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../../_includes/yandex-siem/before-you-begin.md) %}

## Просмотр графиков {#view}

Чтобы просмотреть графики:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![siem](../../_assets/siem/siem.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.siem.SiemPageLayout.monitoring_g8HSZ }}**.
  1. Выберите период из списка или укажите произвольный диапазон дат.

      Метрики дашборда пересчитаются автоматически с учетом выбранного периода.

  Вы можете выбрать клиента в выпадающем списке рядом с графиками. Графики пересчитаются автоматически с учетом выбранного клиента.

  Чтобы открыть график в {{ monium-name }}, нажмите на название нужного графика. Подробнее о возможностях работы с графиками смотрите в разделе [Дашборды в {{ monium-name }}](../../monium/concepts/visualization/dashboard.md).

{% endlist %}


#### Полезные ссылки {#see-also}

* [{#T}](../concepts/monitoring.md)
* [{#T}](../concepts/investigations.md)
* [{#T}](../quickstart/quickstart.md)
* [Создание алерта в {{ monium-name }}](../../monium/operations/alert/create-alert.md)
