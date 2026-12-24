---
title: Как изменить версию Python для проекта в {{ ml-platform-full-name }}
description: Следуя данной инструкции, вы сможете изменить версию Python для проекта.
alternate:
  - href: ru/datasphere/operations/projects/python-version.md
    type: text/markdown
    title: Markdown version
---

# Выбрать версию Python

По умолчанию в проектах {{ ml-platform-short-name }} используется Python 3.10. Чтобы изменить версию для проекта:

1. {% include [include](../../../_includes/datasphere/ui-find-project.md) %}
1. В разделе **Ресурсы проекта** выберите ![docker](../../../_assets/console-icons/logo-docker.svg) **Docker-образ**.
1. Выберите шаблон [Docker-образа](../../concepts/docker.md) с нужной версией Python.
1. Нажмите **Активировать**.
