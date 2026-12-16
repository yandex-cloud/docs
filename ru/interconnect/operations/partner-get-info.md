---
title: Как получить информацию о партнерах {{ interconnect-name }}
description: Следуя этой инструкции, вы сможете получить информацию о партнерах {{ interconnect-name }}.
alternate:
  - href: ru/interconnect/operations/partner-get-info.md
    type: text/markdown
    title: Markdown version
---

# Получить информацию о партнерах {{ interconnect-name }}



{% note info %}

Для выполнения операции необходима роль [cic.viewer](../security/index.md#cic-viewer).

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте форму заявки на транковое подключение.

     {% include [open-trunk-ticket-form](../../_includes/interconnect/open-trunk-ticket-form.md) %}

  1. В поле **{{ ui-key.yacloud.interconnect.trunk-connection.connection-type_23Twp }}** выберите `{{ ui-key.yacloud.interconnect.trunk-connection.connection-type-partner_tsPPf }}`.

     В блоке **{{ ui-key.yacloud.interconnect.trunk-connection.TrunkConnectionFormBase.components.PartnerRow.partner-section-title_kv4uf }}** появятся карточки партнеров. В каждой карточке указаны [точки присутствия](../concepts/pops.md) и максимальная [емкость подключения](../concepts/capacity.md).

     Если вы выберете точку присутствия и емкость подключения, список партнеров обновится автоматически.

  1. Чтобы закрыть форму без отправки заявки, нажмите **{{ ui-key.yacloud.common.cancel }}**.

- CLI {#cli}

  1. Получите информацию о партнерах {{ yandex-cloud }} по предоставлению {{ interconnect-name }}:

      ```bash
      yc cic partner list
      ```

      Результат:

      ```text
      +-----------+-------------+--------+
      |    ID     |  REGION ID  | STATUS |
      +-----------+-------------+--------+
      | dwdm.ru   | {{ region-id }} | DOWN   |
      | ertelecom | {{ region-id }} | UP     |
      | mastertel | {{ region-id }} | UP     |
      | msk_ix    | {{ region-id }} | UP     |
      | obit      | {{ region-id }} | UP     |
      | retn      | {{ region-id }} | UP     |
      | tnsplus   | {{ region-id }} | UP     |
      | vimpelkom | {{ region-id }} | UP     |
      +-----------+-------------+--------+
      ```

      Где:

      * `ID` — идентификатор партнера.
      * `REGION ID` — регион облака где можно подключиться через партнера.
      * `STATUS` — состояние партнерства. При значении `DOWN` в этом поле, подключение через такого партнера не предоставляется.

{% endlist %}

