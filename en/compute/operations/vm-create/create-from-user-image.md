---
title: How to create a VM from a custom image
description: Follow this guide to create a VM from a custom image.
alternate:
  - href: en/compute/operations/vm-create/create-from-user-image.md
    type: text/markdown
    title: Markdown version
---

# Creating a VM from a custom image

{% include [role-note](../../../_includes/compute/role-note.md) %}

## Getting started {#before-you-begin}

[Prepare and upload](../image-create/upload.md) an [image](../../concepts/image.md) to {{ compute-name }} to create a VM from.

Make sure the image you upload has the `READY` status.

## Creating a VM from a pre-built image {#create-vm-from-image}

{% include [create-vm-from-image](../../../_includes/compute/create-vm-from-image.md) %}

## Disabling metadata verification {#disable-metadata-check}

{% include [disable-metadata-check](../../../_includes/compute/disable-metadata-check.md) %}

#### Useful links {#see-also}

* [{#T}](../image-create/custom-image.md)
* [{#T}](../vm-connect/ssh.md)
