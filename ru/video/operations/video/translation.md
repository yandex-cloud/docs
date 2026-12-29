---
title: Как управлять нейропереводом в {{ video-full-name }}
description: Следуя данной инструкции, вы сможете управлять нейропереводом в сервисе {{ video-full-name }}.
alternate:
  - href: ru/video/operations/video/translation.md
    type: text/markdown
    title: Markdown version
---

# Управлять нейропереводом

Вы можете [добавлять](#add) и [удалять](#delete) нейроперевод во время загрузки или изменения видео.

{% include [free-neuro](../../../_includes/video/free-neuro.md) %}

## Добавить нейроперевод {#add}

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. Откройте [главную страницу]({{ link-video-main }}) {{ video-name }}.
  1. Выберите канал.
  1. На вкладке ![image](../../../_assets/console-icons/circle-play.svg) **{{ ui-key.yacloud_video.videos.title_videos }}** в строке с нужным видео нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_video.common.action_edit }}**.
  1. В блоке **{{ ui-key.yacloud_video.videos.label_neuro-translation }}** нажмите кнопку **{{ ui-key.yacloud_video.common.action_add }}**.
  1. В поле **{{ ui-key.yacloud_video.videos.label_subtitles-video-language }}** укажите исходный язык или оставьте `Автоопределение`.
  1. В поле **Языки для перевода** выберите хотя бы один язык и нажмите **{{ ui-key.yacloud_video.common.action_accept }}**.
  1. В форме видео нажмите **{{ ui-key.yacloud_video.common.action_accept }}**. Нейроперевод начнется после сохранения формы.

  [Выбрать добавленную аудиодорожку](../player-control.md#audio) можно при просмотре видео в меню плеера.

{% endlist %}


## Изменить нейроперевод {#update}

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. Откройте [главную страницу]({{ link-video-main }}) {{ video-name }}.
  1. Выберите канал.
  1. На вкладке ![image](../../../_assets/console-icons/circle-play.svg) **{{ ui-key.yacloud_video.videos.title_videos }}** в строке с нужным видео нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_video.common.action_edit }}**.
  1. В блоке **{{ ui-key.yacloud_video.videos.label_neuro-translation }}** нажмите **{{ ui-key.yacloud_video.common.action_add }}**.
  1. Измените список в поле **Языки для перевода**, оставьте хотя бы один язык и нажмите **{{ ui-key.yacloud_video.common.action_accept }}**.
  1. В форме видео нажмите **{{ ui-key.yacloud_video.common.action_accept }}**.

{% endlist %}


## Удалить нейроперевод {#delete}

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. Откройте [главную страницу]({{ link-video-main }}) {{ video-name }}.
  1. Выберите канал.
  1. На вкладке ![image](../../../_assets/console-icons/circle-play.svg) **{{ ui-key.yacloud_video.videos.title_videos }}** в строке с нужным видео нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_video.common.action_edit }}**.
  1. В блоке **{{ ui-key.yacloud_video.videos.label_neuro-translation }}** в строке с нужным языком нажмите ![image](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud_video.common.action_delete }}**.
  1. В форме видео нажмите **{{ ui-key.yacloud_video.common.action_accept }}**.

{% endlist %}
