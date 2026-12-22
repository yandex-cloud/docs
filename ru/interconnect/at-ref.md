---
title: Справочник аудитных логов {{ interconnect-full-name }} в {{ at-full-name }}
description: События уровня конфигурации сервиса {{ interconnect-name }}, которые отслеживает {{ at-name }}.
alternate:
  - href: ru/interconnect/at-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник аудитных логов {{ at-full-name }}

В {{ at-name }} можно отслеживать [события уровня конфигурации](../audit-trails/concepts/format.md) (Control Plane) сервиса {{ interconnect-full-name }}.

Значение поля `event_type` (_тип события_) включает имя сервиса и имя события.

```text
{{ at-event-prefix }}.audit.cic.<имя_события>
```

{% include [interconnect-events](../_includes/audit-trails/events/interconnect-events.md) %}
