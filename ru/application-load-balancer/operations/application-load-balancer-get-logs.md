---
title: Посмотреть логи L7-балансировщика {{ alb-full-name }}
description: Как найти и просмотреть логи L7-балансировщика {{ alb-name }} в консоли управления и в {{ monium-name }}.
alternate:
  - href: ru/application-load-balancer/operations/application-load-balancer-get-logs.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть логи L7-балансировщика

[Логи](../concepts/monitoring.md#logging) L7-балансировщика записываются в [{{ monium-logs-name }}](../../monium/logs/quickstart-resources.md). Если запись отключена, [включите ее](application-load-balancer-manage-logs.md#enable-logs).

Для просмотра логов нужна роль [monium.logs.reader](../../monium/security/index.md#monium-logs-reader) на каталог с балансировщиком.

{% include [view-logs-monium](../../_includes/application-load-balancer/view-logs-monium.md) %}
