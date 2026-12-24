---
title: Как удалить ноутбук или проект в {{ ml-platform-full-name }}
description: Из статьи вы узнаете, как удалить ноутбук или проект в {{ ml-platform-name }}.
alternate:
  - href: ru/datasphere/operations/projects/delete.md
    type: text/markdown
    title: Markdown version
---

# Удалить ноутбук или проект

## Удалить ноутбук {#delete-notebook}

Чтобы удалить ноутбук из проекта:
1. {% include [include](../../../_includes/datasphere/ui-find-project.md) %}
1. Нажмите **Открыть проект в JupyterLab**.
1. На панели слева нажмите правой кнопкой мыши на имя ноутбука, который вы хотите удалить.
1. Выберите ![image](../../../_assets/console-icons/xmark.svg) **Delete** и в открывшемся окне нажмите кнопку **Delete**.

## Удалить проект {#delete-project}

{% note alert %}

После удаления проекта все ноутбуки и созданные ресурсы будут потеряны.

{% endnote %}

Чтобы удалить проект:
1. {% include [include](../../../_includes/datasphere/ui-find-project.md) %}
1. В правом верхнем углу экрана нажмите **Еще** и выберите ![image](../../../_assets/console-icons/trash-bin.svg) **Удалить**.
1. В открывшемся окне нажмите кнопку **Удалить**.

{% include [deletion-time](../../../_includes/datasphere/deletion-time.md) %}