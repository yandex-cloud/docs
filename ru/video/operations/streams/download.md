---
title: Как скачать запись трансляции в {{ video-full-name }}
description: Следуя данной инструкции, вы сможете скачать запись эпизода трансляции из сервиса {{ video-name }}.
alternate:
  - href: ru/video/operations/streams/download.md
    type: text/markdown
    title: Markdown version
---

# Скачать запись трансляции

Скачивание доступно для [эпизодов](../../concepts/streams.md#episodes) трансляции при выполнении следующих условий:

* Тип эпизода — `{{ ui-key.yacloud_video.streams.label_episode-type-broadcast }}`.
* Время начала и окончания эпизода — в прошлом.
* Запись трансляции с этим эпизодом сохранена.

Если трансляция еще идет и вы хотите скачать запись раньше, завершите трансляцию, выключите опцию **{{ ui-key.yacloud_video.streams.label_enable-broadcast }}** и дождитесь сохранения записи.

{% note info %}

Подготовленный файл хранится трое суток после завершения подготовки, затем удаляется. При изменении времени начала или окончания эпизода подготовленный файл также становится недоступным. В обоих случаях для скачивания записи потребуется повторно подготовить файл.

{% endnote %}

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. Откройте [главную страницу]({{ link-video-main }}) {{ video-name }}.
  1. Выберите канал.
  1. На вкладке ![image](../../../_assets/console-icons/antenna-signal.svg) **{{ ui-key.yacloud_video.streams.title_streams }}** выберите нужную трансляцию.
  1. На вкладке **{{ ui-key.yacloud_video.streams.title_stream-episodes }}** в строке с нужным эпизодом нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/filmstrip.svg) **Подготовить**.
  1. В открывшемся окне нажмите **Подготовить**.
  1. Дождитесь завершения подготовки файла. Подготовка занимает до 15 минут. Во время подготовки в меню эпизода отображается неактивный пункт **Файл создаётся**.
  1. Скачайте запись одним из способов:

     * В строке с нужным эпизодом нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/arrow-down-to-square.svg) **{{ ui-key.yacloud_video.common.action_download }}**.
     * На странице эпизода нажмите ![image](../../../_assets/console-icons/arrow-down-to-square.svg) **{{ ui-key.yacloud_video.common.action_download }}**.

  1. В открывшемся окне подтвердите скачивание: нажмите **{{ ui-key.yacloud_video.common.action_download }}**.

  Чтобы повторно подготовить файл после истечения срока хранения или изменения времени эпизода, в меню эпизода выберите **Подготовить заново** и подтвердите подготовку.

{% endlist %}
