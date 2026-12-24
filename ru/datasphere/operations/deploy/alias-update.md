---
title: Как изменить алиас в {{ ml-platform-full-name }}
description: Следуя данной инструкции, вы сможете изменить алиас.
alternate:
  - href: ru/datasphere/operations/deploy/alias-update.md
    type: text/markdown
    title: Markdown version
---

# Изменить алиас

Чтобы изменить [алиас](../../concepts/deploy/index.md#alias):
1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** выберите **Алиас**.
1. Напротив нужного алиаса нажмите ![Options](../../../_assets/console-icons/ellipsis.svg) и выберите ![Edit](../../../_assets/console-icons/pencil.svg) **Редактировать**.
1. Измените параметры алиаса:
    * [Ноды](../../concepts/deploy/index.md#node), на которые будут перенаправляться запросы к алиасу.
    * Процент запросов, который будет перенаправляться к каждой ноде.
    * Метаданные алиаса.
    * Список управления доступом с [идентификаторами каталогов](../../../resource-manager/operations/folder/get-id.md), из которых можно подключаться к алиасу.
    * Каталог, в котором создаются новые ресурсы.
1. Нажмите кнопку **Сохранить**.

#### Полезные ссылки {#see-also}

* [{#T}](alias-delete.md)
