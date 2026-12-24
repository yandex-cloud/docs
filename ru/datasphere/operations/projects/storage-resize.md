---
title: Изменить размер хранилища проекта
description: В этой статье вы узнаете, как изменить размер хранилища проекта.
alternate:
  - href: ru/datasphere/operations/projects/storage-resize.md
    type: text/markdown
    title: Markdown version
---

# Изменить размер хранилища проекта

{% note info %}

Вы можете изменить размер хранилища проекта, если у вас есть [роль](../../security/index.md) `datasphere.community-projects.admin` в проекте или роль `datasphere.communities.admin` в сообществе проекта.

Изменение размера хранилища проекта может быть [ограничено](../community/manage-community-config.md) в настройках сообщества.

{% endnote %}

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Информация о размере хранилища проекта доступна на странице проекта на вкладке **Обзор** в блоке **Хранилище проекта**. Нажмите значок ![pencil](../../../_assets/console-icons/pencil-to-line.svg) **Изменить размер**.
1. Укажите желаемый размер — целое число.
1. Нажмите **Изменить размер**.
1. Проект можно будет открыть, когда завершится изменение размера хранилища.

{% note warning %}

Хранилище проекта используется не только для хранения файлов, но и для нужд файловой системы и другого технического обеспечения.

{% endnote %}
