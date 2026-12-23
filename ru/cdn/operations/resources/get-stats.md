---
title: Посмотреть статистику CDN-ресурса
description: Следуя данной инструкции, вы сможете посмотреть статистику CDN-ресурса.
alternate:
  - href: ru/cdn/operations/resources/get-stats.md
    type: text/markdown
    title: Markdown version
---

# Просмотр статистики CDN-ресурса

{{ cdn-name }} автоматически отправляет метрики работы CDN-ресурса в [{{ metrics-name }}](../../../monium/metrics/overview.md) — в [проект каталога](*monium-folder-project), в котором находится ресурс.

Метрики {{ cdn-short-name }} обновляются в среднем раз в 3 минуты.

Полный список метрик представлен в [справочнике](../../metrics-yc.md).

## Посмотреть общую статистику на странице CDN-ресурса {#cdn-ui}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором создан CDN-ресурс.
  1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}**.
  1. Выберите CDN-ресурс, статистику которого вы хотите посмотреть.
  1. Перейдите в раздел **{{ ui-key.yacloud.common.monitoring }}**. Если для ресурса включена [оптимизация изображений](../../concepts/image-optimization.md), выберите вкладку **CDN**.
  1. Выберите временной промежуток, за который хотите посмотреть статистику: 1 час, 3 часа, 1 день, 1 неделя, 1 месяц.

      На вкладке отображаются следующие графики:

      * **Requests** — количество запросов к CDN-серверам в секунду.
      * **Origin_requests** — количество запросов к источникам в секунду.
      * **Bandwidth** — скорость соединения клиентов с CDN-серверами.
      * **Origin_bandwidth** — скорость соединения CDN-серверов с [источником](../../concepts/origins.md).
      * **Requests_codes** — количество ответов с HTTP-кодами от CDN-серверов.
      * **Origin_requests_codes** — количество ответов с HTTP-кодами от источников.
      * **Requests_total** — общее количество запросов к CDN-серверам.
      * **Requests_waf_blocked/waf_passed** — общее количество запросов к CDN-серверам, разрешенных и заблокированных WAF CDN-провайдера.
      * **Hit_bytes** — объем кешированного трафика.
      * **Hit_ratio** — соотношение кешированного трафика.

{% endlist %}



## Посмотреть статистику обработки изображений {#image-optimization}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится CDN-ресурс.
  1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}** и выберите ресурс.
  1. В разделе **{{ ui-key.yacloud.common.monitoring }}** откройте вкладку **Конвертер и ресайзер изображений**. Вкладка отображается, только если для ресурса [включена обработка изображений](./optimize-images.md#enable).
  1. Выберите период, за который хотите посмотреть статистику.

      На вкладке доступны следующие графики:

      * **Image Gateway requests** — количество запросов к сервису обработки изображений в секунду.
      * **Converter responses by HTTP status** — количество ответов конвертера в секунду с разбивкой по HTTP-кодам.
      * **Image processing time** — время обработки изображений в секундах. На графике показаны перцентили p50, p75, p90 и p95. Например, если p95 равен 0,5 секунды, то 95% запросов обработаны за полсекунды или быстрее.

  HTTP-код ответа конвертера может отличаться от кода, который получает пользователь. Например, если число пикселей в обработанном изображении превышает лимит, конвертер может вернуть код HTTP 413, а CDN — исходное изображение с кодом HTTP 200 (fallback).

  Чтобы узнать, какие HTTP-коды получают пользователи, [откройте вкладку **CDN**](#cdn-ui) и посмотрите график **Requests_codes**.

  {% note tip %}

  Если ошибок стало больше или обработка занимает больше времени, проверьте [параметры запросов](../../concepts/image-optimization.md#parameters) и [ограничения на размеры изображений](../../concepts/image-optimization.md#limits).

  Чтобы найти причину ошибки в отдельном запросе, проверьте [заголовки ответа](./optimize-images.md#verify) `X-YC-Image-*`.

  {% endnote %}

{% endlist %}


## Посмотреть подробную статистику в {{ monium-name }} {#monitoring}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. Откройте [{{ monium-name }}]({{ link-monium }}).
  1. На панели сверху выберите [проект каталога](*monium-folder-project), в котором находится CDN-ресурс.
  1. На панели слева выберите ![compass](../../../_assets/console-icons/compass.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.explore }}** → ![rectangle-pulse](../../../_assets/console-icons/rectangle-pulse.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.explorer.title }}**.
  1. Задайте временной интервал для просмотра метрик.
  1. В строке запроса выберите метки:

      * `project` — `folder__<идентификатор_каталога>` для каталога с CDN-ресурсом. По умолчанию указан проект, выбранный на панели сверху.
      * `cluster` — `default`.
      * `service` — `__cdn__`.
      * `name` — имя метрики из [справочника](../../metrics-yc.md), например `edge.requests` для количества запросов к CDN-серверам в секунду.
      * `resource` — [идентификатор CDN-ресурса](get-resources-info.md).

  1. Нажмите **{{ ui-key.yacloud_monitoring.querystring.button.apply-and-parse }}**.

{% endlist %}


Подробнее о работе с графиками — в инструкции [{#T}](../../../monium/metrics/metric-explorer.md).


[*monium-folder-project]: {% include [folder-project](../../../_includes/monium/folder-project.md) %}
