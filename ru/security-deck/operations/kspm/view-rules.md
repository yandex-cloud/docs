---
title: Просмотр правил контроля {{ k8s }}
description: В данном разделе вы узнаете, как можно посмотреть задействованные правила контроля {{ k8s }}.
alternate:
  - href: ru/security-deck/operations/kspm/view-rules.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть правила контроля {{ k8s }}

Для просмотра правил контроля {{ k8s }} необходима роль `security-deck.viewer` или выше на каталог, в котором находятся ресурсы модуля {{ kspm-name }}.

Чтобы посмотреть задействованные правила контроля {{ k8s }}:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security.label_security-deck_wtaTT }}** → ![file-text](../../../_assets/console-icons/file-text.svg) **{{ ui-key.yacloud_org.app.security.control_rules_rWmUV }}**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md), для которого хотите посмотреть информацию о правилах.
  1. На открывшейся странице **{{ ui-key.yacloud_org.security.controls.ControlsPage.security_control_r4yn7 }}** перейдите на вкладку **{{ k8s }}®**. Открывшийся раздел содержит список правил контроля, которые входят в состав заданных для текущего окружения [стандартов безопасности](../../concepts/workspace.md#standards).

      {% note tip %}

      {% include [rules-display-settings](../../../_includes/security-deck/rules-display-settings.md) %}

      {% endnote %}

      Для каждого правила в таблице отображается следующая информация:
      
      
      * ![traffic-light](../../../_assets/console-icons/traffic-light.svg) — уровень критичности правила: значок, информирующий о том, насколько критичным для безопасности является нарушение правила:
      
          * ![cspm-rule-notice-icon](../../../_assets/security-deck/cspm-rule-notice-icon.svg) — {{ ui-key.yacloud_org.security-center.alert.alert_severity-info }};
          * ![cspm-low-severity-icon](../../../_assets/security-deck/cspm-low-severity-icon.svg) — {{ ui-key.yacloud.cloud-registry.label_vulnerability-severity-tooltip-low }}.
          * ![cspm-moderate-severity-icon](../../../_assets/security-deck/cspm-moderate-severity-icon.svg) — {{ ui-key.yacloud.cloud-registry.label_vulnerability-severity-tooltip-medium }}.
          * ![cspm-high-severity-icon](../../../_assets/security-deck/cspm-high-severity-icon.svg) — {{ ui-key.yacloud.cloud-registry.label_vulnerability-severity-tooltip-high }}.
      * **{{ ui-key.yacloud_org.security.controls.rule-result.controlRule_kr2Bv }}** — название правила и его краткая суть.
      * **{{ ui-key.yacloud_org.security.controls.rule-result.standards_iv6a5 }}** — значок (значки), соответствующие [стандартам безопасности](../../../security-deck/concepts/workspace.md#standards), которые используют данное правило. Если значок цветной, значит, правило проверяется для соответствующего стандарта. Если значок серый — значит, не проверяется.
      * **{{ ui-key.yacloud_org.security.controls.rule-result.verificationMethod_dS9B2 }}** — тип проверки на соответствие контролируемой в окружении инфраструктуры данному правилу:

          * `Runtime` — тип правил, применяемый к средам выполнения контейнеров и узлам {{ k8s }};
          * `Admission` — тип правил, применяемый к ресурсам кластера {{ k8s }}. Правила, относящиеся к типу `Admission`, имеют два режима работы:

              {% include [kspm-admission-modes](../../../_includes/security-deck/kspm-admission-modes.md) %}

          * `HostSecurity` — тип правил из [стандарта CIS Benchmark™](../../concepts/standard-compliance/cis-kubernetes-benchmark.md), применяемый к компонентам на рабочих узлах {{ k8s }}.
          * `Inventory` — тип правил, применяемый к рабочим узлам {{ k8s }}. Используется для сбора информации о компонентах, параметрах, процессах и аудита запусков процессов. Для анализа результатов проверок настройте сбор [событий для Security Deck](../../../security-deck/at-ref.md) в {{ at-full-name }} с последующим экспортом в системы SIEM/SOC.

      * **{{ ui-key.yacloud_org.security.controls.ExceptionDrawer.resources_field_id }}** — идентификатор правила в {{ yandex-cloud }}.
      * **{{ ui-key.yacloud_org.security.controls.rule-result.violations_q7AcU }}** — количество выявленных нарушений правила.

  1. {% include [kspm-view-detailed-info](../../../_includes/security-deck/kspm-view-detailed-info.md) %}

{% endlist %}

   
   <iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplvmct5yt4z3y3tgcq2?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>
