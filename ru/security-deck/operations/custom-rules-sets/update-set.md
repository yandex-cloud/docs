---
title: Изменение пользовательского набора правил в {{ sd-full-name }}
description: В данном разделе вы узнаете, как в {{ sd-full-name }} изменить пользовательский набор правил.
alternate:
  - href: ru/security-deck/operations/custom-rules-sets/update-set.md
    type: text/markdown
    title: Markdown version
---

# Изменить пользовательский набор правил

{% include [custom-reuirements-role](../../../_includes/security-deck/custom-reuirements-role.md) %}

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![seal-check](../../../_assets/console-icons/seal-check.svg) **{{ ui-key.yacloud_org.security-center.label_comp }}**.
  1. В верхней части окна выберите окружение.
  1. В строке с пользовательским набором правил нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud_org.actions.edit }}**.
  1. Измените параметры набора.
  1. Нажмите **{{ ui-key.yacloud.common.save-changes }}**.

{% endlist %}