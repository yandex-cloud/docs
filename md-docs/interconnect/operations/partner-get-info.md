[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Interconnect](../index.md) > [Пошаговые инструкции](index.md) > Получить информацию о партнерах Cloud Interconnect

# Получить информацию о партнерах Cloud Interconnect



{% note info %}

Для выполнения операции необходима роль [cic.viewer](../security/index.md#cic-viewer).

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте форму заявки на транковое подключение.

     1. В [консоли управления](https://console.yandex.cloud) выберите нужный [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder).
     1. Выберите сервис **Cloud Interconnect**.
     1. На панели слева выберите ![pipeline](../../_assets/console-icons/pipeline.svg) **Транковые подключения**.
     1. Нажмите кнопку **Заказать транковое подключение**.

  1. В поле **Тип подключения** выберите `Через партнёра`.

     В блоке **Партнёр** появятся карточки партнеров. В каждой карточке указаны [точки присутствия](../concepts/pops.md) и максимальная [емкость подключения](../concepts/capacity.md).

     Если вы выберете точку присутствия и емкость подключения, список партнеров обновится автоматически.

  1. Чтобы закрыть форму без отправки заявки, нажмите **Отменить**.

- CLI {#cli}

  1. Получите информацию о партнерах Yandex Cloud по предоставлению Cloud Interconnect:

      ```bash
      yc cic partner list
      ```

      Результат:

      ```text
      +-----------+-------------+--------+
      |    ID     |  REGION ID  | STATUS |
      +-----------+-------------+--------+
      | dwdm.ru   | ru-central1 | DOWN   |
      | ertelecom | ru-central1 | UP     |
      | mastertel | ru-central1 | UP     |
      | msk_ix    | ru-central1 | UP     |
      | obit      | ru-central1 | UP     |
      | retn      | ru-central1 | UP     |
      | tnsplus   | ru-central1 | UP     |
      | vimpelkom | ru-central1 | UP     |
      +-----------+-------------+--------+
      ```

      Где:

      * `ID` — идентификатор партнера.
      * `REGION ID` — регион облака где можно подключиться через партнера.
      * `STATUS` — состояние партнерства. При значении `DOWN` в этом поле, подключение через такого партнера не предоставляется.

{% endlist %}