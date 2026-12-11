---
title: Версионирование в {{ mtr-name }}
description: В разделе представлены поддерживаемые версии {{ TR }} и особенности их обновления в {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/concepts/versions.md
    type: text/markdown
    title: Markdown version
---

# Версионирование в {{ mtr-name }}

## Доступные версии {{ TR }} {#available-versions}


Список доступных версий {{ TR }} и версию по умолчанию можно посмотреть в форме [создания кластера](../operations/cluster-create.md).


## Обновление версий {#update}

Версию {{ TR }} можно повысить или понизить до любой поддерживаемой версии. Перед обновлением изучите [историю изменений {{ TR }}](https://trino.io/docs/current/release.html) и проверьте новую версию на тестовом кластере.

Обновления и исправления внутри одной версии устанавливаются автоматически во время [технического обслуживания](maintenance.md).

Чтобы изменить версию {{ TR }}, воспользуйтесь [инструкцией](../operations/cluster-version-update.md).
