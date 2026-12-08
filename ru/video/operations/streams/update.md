---
title: Как изменить трансляцию в {{ video-full-name }}
description: Следуя данной инструкции, вы сможете изменить трансляцию {{ video-full-name }}.
alternate:
  - href: ru/video/operations/streams/update.md
    type: text/markdown
    title: Markdown version
---

# Изменить трансляцию

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. Откройте [главную страницу]({{ link-video-main }}) {{ video-name }}.
  1. Выберите канал.
  1. На вкладке ![image](../../../_assets/console-icons/antenna-signal.svg) **{{ ui-key.yacloud_video.streams.title_streams }}** в строке с нужной трансляцией нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_video.common.action_edit }}**.
  1. Измените имя трансляции.
  1. В поле **{{ ui-key.yacloud_video.stream-lines.label_input-stream-protocol }}** выберите [нужный протокол](../../concepts/streams.md): `RTMP` или `SRT`.
  1. В поле **{{ ui-key.yacloud_video.stream-lines.label_input-stream-type }}** выберите:

      {% include [push-pull](../../../_includes/video/push-pull.md) %}

  1. Если вы выбрали тип потока `Pull`, в поле **{{ ui-key.yacloud_video.stream-lines.label_url }}** укажите адрес вашего сервера трансляций.
  1. Выберите **{{ ui-key.yacloud_video.streams.field_segment-duration }}**, который определяет время между захватом видео на источнике и его воспроизведением у зрителей:
     
     * **{{ ui-key.yacloud_video.streams.option_segment-duration-standart }}** (15-20 секунд) — обеспечивает высокое качество картинки и устойчивость к нестабильному соединению. Подходит для трансляций, где нет активного взаимодействия со зрителями в реальном времени.
     * **{{ ui-key.yacloud_video.streams.option_segment-duration-low }}** (4-5 секунд) — подходит для сценариев с активным взаимодействием со зрителями, но более чувствительна к качеству сети.
  
  1. Для автоматической публикации эпизодов при подаче входящего сигнала активируйте опцию **{{ ui-key.yacloud_video.streams.label_auto-publish-streams }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud_video.common.action_accept }}**.

- API {#api}

  Воспользуйтесь методом REST API [update](../../api-ref/StreamLine/update.md) для ресурса [StreamLine](../../api-ref/StreamLine/index.md) или вызовом gRPC API [StreamLineService/Update](../../api-ref/grpc/StreamLine/update.md).

{% endlist %}
  
## Изменить эпизод {#update-episode}

При изменении времени начала или окончания эпизода ранее подготовленный файл записи становится недоступным. Для [скачивания записи](download.md) подготовьте файл заново.

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. В блоке **{{ ui-key.yacloud_video.streams.title_stream-episodes }}** напротив нужного эпизода нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_video.common.action_edit }}**.
  1. В поле **{{ ui-key.yacloud_video.streams.label_episode-type }}** выберите режим:

     * `{{ ui-key.yacloud_video.streams.label_episode-type-live }}` — непрерывный эфир без заданного времени окончания. Запись не сохраняется: доступна только перемотка назад в пределах [буфера перемотки](*rewind-buffer).
     * `{{ ui-key.yacloud_video.streams.label_episode-type-broadcast }}` — эфир с заданными временем начала и окончания. Запись сохраняется и остается доступной после эфира.

  1. Измените имя и описание эпизода.
  1. В списке **Доступ** измените тип доступа к эпизоду:

     * `Для всех пользователей` — эпизод будет доступен неограниченное время всем, у кого есть ссылка.
     * `По временной ссылке` — эпизод будет доступен по специальной ссылке.

      {% include [video-temporary-links](../../../_includes/video/video-temporary-links.md) %}

  1. При выборе типа эпизода `{{ ui-key.yacloud_video.streams.label_episode-type-live }}` в поле **{{ ui-key.yacloud_video.streams.label_rewind-buffer }}** укажите время в секундах, на которое зритель может перематывать эфир назад.
  1. При выборе типа эпизода **{{ ui-key.yacloud_video.streams.label_episode-type-broadcast }}** в полях **{{ ui-key.yacloud_video.streams.label_stream-episode-start }}** и **{{ ui-key.yacloud_video.streams.label_stream-episode-end }}** укажите даты и время периода трансляции.
  
      {% note tip %}

      Чтобы поместить на сайт часть трансляции, укажите необходимые временные рамки эпизода. [Получите](get-link.md) код вставки или ссылку на трансляцию. Также вы можете добавить часть трансляции в [плейлист](add-to-playlist.md).

      {% endnote %}

  1. Включите или выключите монетизацию. Для включения заранее [настройте](../../operations/channels/settings.md#ad-settings) ее.
  1. Чтобы изменить [шаблон плеера](../../concepts/player.md#player-presets), в списке **{{ ui-key.yacloud_video.streams.label_player-template }}** выберите нужный из доступных в канале или создайте новый.
  1. Чтобы изменить обложку, нажмите ![image](../../../_assets/console-icons/cloud-arrow-up-in.svg) **Выберите файл** и выберите новое изображение для обложки.

      {% include [image-characteristic](../../../_includes/video/image-characteristic.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud_video.common.action_accept }}**.

  Вы можете добавить любое количество эпизодов. Чтобы удалить лишний эпизод, в строке эпизода нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.

- API {#api}

  Воспользуйтесь методом REST API [update](../../api-ref/Episode/update.md) для ресурса [Episode](../../api-ref/Episode/index.md) или вызовом gRPC API [EpisodeService/Update](../../api-ref/grpc/Episode/update.md).

{% endlist %}

[*rewind-buffer]: {% include notitle [rewind-buffer](../../../_popups/video/streams.md#rewind-buffer) %}
