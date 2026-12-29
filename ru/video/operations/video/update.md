---
title: Как изменить видео в {{ video-full-name }}
description: Следуя данной инструкции, вы сможете изменить видео в сервисе {{ video-full-name }}.
alternate:
  - href: ru/video/operations/video/update.md
    type: text/markdown
    title: Markdown version
---

# Изменить видео

Чтобы заменить видеофайл, воспользуйтесь [отдельной инструкцией](change-file.md).

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. Откройте [главную страницу]({{ link-video-main }}) {{ video-name }}.
  1. Выберите канал.
  1. На вкладке ![image](../../../_assets/console-icons/circle-play.svg) **{{ ui-key.yacloud_video.videos.title_videos }}** в строке с нужным видео нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_video.common.action_edit }}**.
  1. Измените название видео.
  1. (Опционально) В поле **{{ ui-key.yacloud_video.videos.label_description }}** укажите таймкоды к видео в формате:
   
     {% include [video-timecodes](../../../_includes/video/video-timecodes.md) %}

  1. В списке **{{ ui-key.yacloud_video.videos.label_accessRights }}** измените тип доступа к видео:
      
      * **{{ ui-key.yacloud_video.videos.label_access_rights-sign-url-access }}** — видео будет доступно по специальной ссылке.
      
        {% include [video-temporary-links](../../../_includes/video/video-temporary-links.md) %}

      * **{{ ui-key.yacloud_video.videos.label_access_rights-public }}** — видео будет доступно неограниченное время и всем, у кого есть ссылка на видео.
  
  1. Включите или выключите монетизацию.
  1. Чтобы изменить обложку:

      1. Если у видео уже есть обложка, наведите указатель на превью обложки и нажмите ![image](../../../_assets/console-icons/circle-xmark.svg).
      1. Нажмите ![image](../../../_assets/console-icons/cloud-arrow-up-in.svg) **Выберите файл** и выберите новое изображение для обложки.

          {% include [image-characteristic](../../../_includes/video/image-characteristic.md) %}

  1. Чтобы изменить [шаблон плеера](../../concepts/player.md#player-presets), в списке **{{ ui-key.yacloud_video.presets.label_style-preset }}** выберите нужный из доступных в канале или создайте новый.
  1. При необходимости настройте [суммаризацию](summarization.md), [субтитры](subtitles.md) и [нейроперевод](translation.md).

  1. Нажмите **{{ ui-key.yacloud_video.common.action_accept }}**.

- API {#api}

  Воспользуйтесь методом REST API [update](../../api-ref/Video/update.md) для ресурса [Video](../../api-ref/Video/index.md) или вызовом gRPC API [VideoService/Update](../../api-ref/grpc/Video/update.md).

{% endlist %}

#### Полезные ссылки {#see-also}

[{#T}](get-link.md)
