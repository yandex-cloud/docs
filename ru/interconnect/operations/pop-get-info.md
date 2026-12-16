---
title: Как получить информацию о точках присутствия {{ interconnect-name }}
description: Следуя этой инструкции, вы сможете получить информацию о точках присутствия {{ interconnect-name }}.
alternate:
  - href: ru/interconnect/operations/pop-get-info.md
    type: text/markdown
    title: Markdown version
---

# Получить информацию о точках присутствия

{% note info %}

Для выполнения операции необходима роль [cic.viewer](../security/index.md#cic-viewer).

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте форму заявки на транковое подключение.

     {% include [open-trunk-ticket-form](../../_includes/interconnect/open-trunk-ticket-form.md) %}

  1. В поле **{{ ui-key.yacloud.interconnect.trunk-connection.point-of-presence_265QN }}** раскройте список доступных точек присутствия.
  1. Чтобы закрыть форму без отправки заявки, нажмите **{{ ui-key.yacloud.common.cancel }}**.

- CLI {#cli}

  1. Получите информацию о [точках присутствия](../concepts/pops.md) {{ interconnect-name }}:

      ```bash
      yc cic point-of-presence list
      ```

      Результат:

      
      ```text
      +----------------+-------------+
      |       ID       |  REGION ID  |
      +----------------+-------------+
      | ru-msk-m9-0    | {{ region-id }} |
      | ru-msk-nord-0  | {{ region-id }} |
      | ru-msk-ost-0   | {{ region-id }} |
      | ru-msk-std-0   | {{ region-id }} |
      | ru-msk-tehno-0 | {{ region-id }} |
      +----------------+-------------+
      ```



      Где:

      * `ID` — идентификатор точки присутствия.
      * `REGION ID` — регион облака, к которому данная точка присутствия относится.

{% endlist %}
