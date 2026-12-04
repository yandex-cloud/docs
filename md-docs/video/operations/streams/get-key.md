[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Video](../../index.md) > [Пошаговые инструкции](../index.md) > Трансляции > Получить адрес сервера и ключ трансляции

# Получить адрес сервера и ключ трансляции

{% list tabs group=instructions %}

- Интерфейс Cloud Video {#console}

  1. На [главной странице](https://video.yandex.cloud/) Cloud Video выберите канал.
  1. В разделе ![image](../../../_assets/console-icons/antenna-signal.svg) **Трансляции** выберите трансляцию.
  1. Скопируйте параметры трансляции:

      * **Адрес сервера**;
      * **Ключ трансляции**.

  1. Если вы планируете [настроить резервный источник](start.md#configure-backup) для трансляции `RTMP Push`, в блоке **Резервный адрес и ключ** скопируйте параметры:

      * **Резервный адрес сервера**;
      * **Резервный ключ трансляции**.

- API {#api}

    Получите адреса серверов методом REST API [get](../../api-ref/StreamLine/get.md) для ресурса [StreamLine](../../api-ref/StreamLine/index.md) или вызовом gRPC API [StreamLineService/Get](../../api-ref/grpc/StreamLine/get.md), а ключи — методом REST API [getStreamKey](../../api-ref/StreamLine/getStreamKey.md) или вызовом gRPC API [StreamLineService/GetStreamKey](../../api-ref/grpc/StreamLine/getStreamKey.md).

    Для трансляций `RTMP Push` используйте поля ответа:

    #|
    || **Параметр** | **REST API** | **gRPC API** ||
    || Основной адрес сервера | `rtmpPush.url` | `rtmp_push.url` ||
    || Основной ключ | `key` | `key` ||
    || Резервный адрес сервера | `rtmpPush.backupUrl` | `rtmp_push.backup_url` ||
    || Резервный ключ | `backupKey` | `backup_key` ||
    |#

    Если вы планируете [настроить резервный источник](start.md#configure-backup), сохраните обе пары параметров.

{% endlist %}