---
title: Как создать виртуальную машину из пользовательского образа
description: Следуя данной инструкции, вы сможете создать виртуальную машину из пользовательского образа.
alternate:
  - href: ru/compute/operations/vm-create/create-from-user-image.md
    type: text/markdown
    title: Markdown version
---

# Создать виртуальную машину из пользовательского образа

{% include [role-note](../../../_includes/compute/role-note.md) %}

## Перед началом работы {#before-you-begin}

[Подготовьте и загрузите](../image-create/upload.md) [образ](../../concepts/image.md) в {{ compute-name }}, из которого будет создаваться ВМ.

Убедитесь, что загруженный образ находится в состоянии `READY`.

## Создайте ВМ из подготовленного образа {#create-vm-from-image}

{% include [create-vm-from-image](../../../_includes/compute/create-vm-from-image.md) %}

## Отключите проверку метаданных {#disable-metadata-check}

{% include [disable-metadata-check](../../../_includes/compute/disable-metadata-check.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../image-create/custom-image.md)
* [{#T}](../vm-connect/ssh.md)
