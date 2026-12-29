---
title: Как управлять суммаризацией в {{ video-full-name }}
description: Следуя данной инструкции, вы сможете управлять суммаризацией в сервисе {{ video-full-name }}.
alternate:
  - href: ru/video/operations/video/summarization.md
    type: text/markdown
    title: Markdown version
---

# Управлять суммаризацией

Вы можете [добавлять](#enable) и [удалять](#disable) суммаризацию во время загрузки или изменения видео. Суммаризация позволяет автоматически создавать краткое содержание видео, которое передает его основные моменты и ключевую информацию. При включении к видео автоматически добавляются таймкоды. Вы можете скорректировать предложенные таймкоды или [добавить свои вручную](add-timecodes.md).

Внешним видом суммаризации можно управлять через [шаблоны](../style-presets/create.md).

{% include [free-neuro](../../../_includes/video/free-neuro.md) %}

## Включить суммаризацию {#enable}

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. Откройте [главную страницу]({{ link-video-main }}) {{ video-name }}.
  1. Выберите канал.
  1. На вкладке ![image](../../../_assets/console-icons/circle-play.svg) **{{ ui-key.yacloud_video.videos.title_videos }}** в строке с нужным видео нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_video.common.action_edit }}**.

      {% note info %}

      Суммаризация недоступна, если видео находится в статусе `{{ ui-key.yacloud_video.videos.status_processing }}` или длится более 4 часов.

      {% endnote %}

  1. В блоке **{{ ui-key.yacloud_video.videos.field_summarization }}** включите опцию **Создать содержание**.
  1. Нажмите кнопку **{{ ui-key.yacloud_video.common.action_accept }}**.

{% endlist %}


## Выключить суммаризацию {#disable}

{% list tabs group=instructions %}

- Интерфейс {{ video-name }} {#console}

  1. Откройте [главную страницу]({{ link-video-main }}) {{ video-name }}.
  1. Выберите канал.
  1. На вкладке ![image](../../../_assets/console-icons/circle-play.svg) **{{ ui-key.yacloud_video.videos.title_videos }}** в строке с нужным видео нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud_video.common.action_edit }}**.
  1. В блоке **{{ ui-key.yacloud_video.videos.field_summarization }}** выключите опцию **Создать содержание**.
  1. Нажмите кнопку **{{ ui-key.yacloud_video.common.action_accept }}**.

{% endlist %}
