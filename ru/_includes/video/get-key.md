{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. На [главной странице]({{ link-video-main }}) {{ video-name }} выберите канал.
  1. В разделе ![image](../../_assets/console-icons/antenna-signal.svg) **{{ ui-key.yacloud_video.streams.title_streams }}** выберите трансляцию.
  1. Скопируйте параметры трансляции:

      * **{{ ui-key.yacloud_video.stream-lines.label_server-address }}**;
      * **{{ ui-key.yacloud_video.stream-lines.label_stream-key }}**.

  1. Если вы планируете [настроить резервный источник](../../video/operations/streams/start.md#configure-backup) для трансляции `RTMP Push`, в блоке **{{ ui-key.yacloud_video.stream-lines.label_backup-address-and-key }}** скопируйте параметры:

      * **{{ ui-key.yacloud_video.stream-lines.label_backup-server-address }}**;
      * **{{ ui-key.yacloud_video.stream-lines.label_backup-stream-key }}**.

- API {#api}

    Получите адреса серверов методом REST API [get](../../video/api-ref/StreamLine/get.md) для ресурса [StreamLine](../../video/api-ref/StreamLine/index.md) или вызовом gRPC API [StreamLineService/Get](../../video/api-ref/grpc/StreamLine/get.md), а ключи — методом REST API [getStreamKey](../../video/api-ref/StreamLine/getStreamKey.md) или вызовом gRPC API [StreamLineService/GetStreamKey](../../video/api-ref/grpc/StreamLine/getStreamKey.md).

    Для трансляций `RTMP Push` используйте поля ответа:

    #|
    || **Параметр** | **REST API** | **gRPC API** ||
    || Основной адрес сервера | `rtmpPush.url` | `rtmp_push.url` ||
    || Основной ключ | `key` | `key` ||
    || Резервный адрес сервера | `rtmpPush.backupUrl` | `rtmp_push.backup_url` ||
    || Резервный ключ | `backupKey` | `backup_key` ||
    |#

    Если вы планируете [настроить резервный источник](../../video/operations/streams/start.md#configure-backup), сохраните обе пары параметров.

{% endlist %}
