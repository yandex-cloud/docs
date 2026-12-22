---
title: Справочник аудитных логов {{ cr-full-name }} в {{ at-full-name }}
description: События уровня конфигурации сервиса {{ cr-name }}, которые отслеживает {{ at-name }}.
noIndex: true
alternate:
  - href: ru/cloud-router/at-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник аудитных логов {{ at-full-name }}

В {{ at-name }} можно отслеживать [события уровня конфигурации](../audit-trails/concepts/format.md) (Control Plane) сервиса {{ cr-full-name }}.

Значение поля `event_type` (_тип события_) включает имя сервиса и имя события.

```text
{{ at-event-prefix }}.audit.cloudrouter.<имя_события>
```

{% include [cloud-router-events](../_includes/audit-trails/events/cloud-router-events.md) %}
