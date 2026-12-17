---
title: Включение и выключение проверки по пользовательскому набору правил в {{ sd-full-name }}
description: В данном разделе вы узнаете, как в {{ sd-full-name }} включить и выключить проверку по пользовательскому набору правил.
alternate:
  - href: ru/security-deck/operations/custom-rules-sets/enable-disable-set.md
    type: text/markdown
    title: Markdown version
---

# Включить или выключить проверку по пользовательскому набору правил

{% include [custom-reuirements-role](../../../_includes/security-deck/custom-reuirements-role.md) %}

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![seal-check](../../../_assets/console-icons/seal-check.svg) **{{ ui-key.yacloud_org.security-center.label_comp }}**.
  1. В верхней части окна выберите окружение.
  1. В строке с пользовательским набором правил нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![check](../../../_assets/console-icons/check.svg) **{{ ui-key.yacloud_org.security.comp.CompSetPageLayout.turn_on_checking_button_bWBXb }}** или ![xmark](../../../_assets/console-icons/xmark.svg) **{{ ui-key.yacloud_org.security.comp.CompSetPage.urn_off_checking_button }}**.

{% endlist %}