---
alternate:
  - href: ru/cdn/concepts/resource.md
    type: text/markdown
    title: Markdown version
---
# CDN-ресурс

_Ресурс_ — это основная логическая сущность сервиса {{ cdn-full-name }}, позволяющая настраивать и управлять распространением контента с [источников](origins.md) через CDN. Распространение контента осуществляется через [точки присутствия](points-of-presence.md).

Чтобы начать распространять контент через CDN, нужно создать ресурс по [инструкции](../operations/resources/create-resource.md), указав в нем:

* источник или группу источников, которые содержат контент;
* [доменные имена для раздачи контента](#hostnames);
* основные настройки обмена данными [между клиентами и CDN](clients-to-servers.md) и [между CDN и источниками](servers-to-origins.md).

После создания ресурса в нем также можно настроить:

* [кеширование](caching.md);
* HTTP-заголовки и методы с помощью [инструкции](../operations/resources/configure-http.md);
* обработку [кросс-доменных запросов (CORS)](cors.md);
* [сжатие](compression.md) и [сегментирование](slicing.md) контента.
* [нестандартные HTTP-ответы](../operations/resources/configure-response.md).


При включенном [экранировании источников](./origins-shielding.md) для ресурса можно подключить [оптимизацию изображений](./image-optimization.md).


Доступ к ресурсу можно ограничить с помощью [защищенных токенов](./secure-tokens.md), [политики доступа по IP-адресам](./ip-address-acl.md) и [политики доступа по странам](./geo-acl.md).

Можно настроить [перенаправление запросов](./http-rewrite.md) от CDN-ресурса к источнику, изменив [URI](https://ru.wikipedia.org/wiki/URI) запроса с помощью [правила](./http-rewrite.md#rewrite-rule) `Rewrite`.

Настройки ресурса [начинают действовать через некоторое время](#delay) после создания или изменения ресурса. На это может потребоваться до 15 минут.

{% note tip %}

{% include [fault-tolerance-recommendations](../../_includes/cdn/fault-tolerance-recommendations.md) %}

{% endnote %}

## Доменные имена для раздачи контента {#hostnames}

_Доменные имена для раздачи контента_ используются в запросах клиентов к CDN-серверам. Например, чтобы файл `styles/common.css` был доступен по адресу `cdn.example.com/styles/common.css`, нужно указать доменное имя `cdn.example.com`.  

В {{ cdn-name }} поддерживаются любые доменные имена, в том числе [IDN](https://ru.wikipedia.org/wiki/IDN) с символами национальных алфавитов не из ASCII, например кириллическими. Такие имена можно указывать в исходном виде (`пример.рф`) или преобразовывать в [Punycode](https://{{ lang }}.wikipedia.org/wiki/Punycode) с добавлением префиксов `xn--` (`xn--e1afmkfd.xn--p1ai`). В информации о ресурсе в [консоли управления]({{ link-console-main }}) IDN будут отображаться в исходном виде, без преобразования в Punycode.

При создании ресурса нужно указать хотя бы одно доменное имя. Первое имя является основным, его нельзя изменить после создания ресурса.

Для корректной работы ресурса у вас должны быть:

* Права на все указанные доменные имена.
* Доступ к настройкам [DNS](../../glossary/dns.md) для имен. 

  Для каждого имени в настройках вашего DNS-хостинга нужно создать CNAME-запись, связывающую это имя с доменным именем CDN-балансировщика вида `{{ cname-example-yc }}`. Оно отображается при создании ресурса и на странице уже созданного ресурса в консоли управления. Например, так может выглядеть запись для доменного имени `cdn.example.com`:

  ``` 
  cdn.example.com. CNAME {{ cname-example-yc }}
  ```

{% note info %}

Нельзя на одном домене второго уровня иметь и CDN-ресурс, и почтовый сервер. Рекомендуем создать два домена:

* Для контента, распространяемого через CDN. Обратите внимание, что {{ cdn-name }} следует использовать только с ресурсными записями [CNAME](../../dns/concepts/resource-record.md#cname), поскольку при использовании записи [ANAME](../../dns/concepts/resource-record.md#aname) конечный пользователь получит ответ, не зависящий от его геолокации. Подробнее о CNAME-записях и их [ограничениях](https://www.rfc-editor.org/rfc/rfc1912#section-2.4) в [RFC-1035](https://www.ietf.org/rfc/rfc1035.html#section-3.3.1).
* Для легковесного контента и почтового сервера. В этом случае вы можете использовать ресурсные записи ANAME и [MX](../../dns/concepts/resource-record.md#mx).

{% endnote %}

## Проверка конфигурации {#configuration-validation}

Конфигурация CDN-ресурса автоматически проверяется на работоспособность перед тем, как будет применена:
* _Создание ресурса_ — раздача контента становится возможной только после успешной проверки конфигурации. Если в конфигурации обнаружены ошибки, она не поступает на CDN-серверы.
* _Изменение ресурса_ — на CDN-серверах продолжают использоваться предыдущие настройки во время проверки новой конфигурации, а также в случае обнаружения в ней ошибок.

Чтобы узнать статус проверки последней сохраненной версии, запросите атрибуты ресурса через gRPC API. Статус указан в поле `validation_status` в ответах на вызовы [ResourceService/GetAttributes](../api-ref/grpc/Resource/getAttributes.md) и [ResourceService/ListAttributes](../api-ref/grpc/Resource/listAttributes.md).

#|
|| **Статус** | **Описание** ||
|| `PENDING` | Проверка конфигурации еще идет. ||
|| `SUCCEEDED` | Конфигурация прошла проверку. ||
|| `FAILED` | Конфигурация не прошла проверку. ||
|| `ERROR` | Сервису не удалось выполнить проверку. ||
|| `NOT_CHECKED` | Проверка конфигурации не выполнялась. ||
|#

При статусах `FAILED` и `ERROR`, а также при ошибке применения конфигурации в атрибутах ресурса появляется объект `last_change`. Поле `entity_version` содержит номер версии в виде строки, поле `message` — сообщение об ошибке. При ошибке применения после успешной проверки статус проверки остается `SUCCEEDED`.

При статусе `FAILED` измените настройки ресурса и сохраните их снова. При статусе `ERROR` повторите сохранение. Если ошибка повторяется, обратитесь в [техническую поддержку]({{ link-console-support }}).

## Время, требуемое на применение настроек {#delay}

CDN-ресурс начинает корректно работать через некоторое время после создания или изменения: 

* {% include [after-creation-tip](../../_includes/cdn/after-creation-tip.md) %}
* {% include [after-changes-tip](../../_includes/cdn/after-changes-tip.md) %}


## Статусы ресурса {#status}

Статус доступа к контенту зависит от опции **{{ ui-key.yacloud.cdn.field_access }}** в основных настройках ресурса.

* `Active` — контент доступен всем или станет доступен [после применения настроек](#delay).
* `Not active` — контент недоступен.

Если к ресурсу в течение 90 дней нет пользовательских запросов, он переходит в статус `Not active`.

## Статистика использования ресурса {#stats}

{{ cdn-name }} предоставляет метрики использования ресурса за последние 30 дней:

* **{{ ui-key.yacloud.cdn.label_metrics-upstream-bytes }}** — объем трафика, загруженного CDN-серверами из источников.
* **{{ ui-key.yacloud.cdn.label_metrics-send-bytes }}** — объем трафика, отправленного с CDN-серверов клиентам.
* **{{ ui-key.yacloud.cdn.label_metrics-total-bytes }}** — сумма метрик **{{ ui-key.yacloud.cdn.label_metrics-upstream-bytes }}** и **{{ ui-key.yacloud.cdn.label_metrics-send-bytes }}**.
* **{{ ui-key.yacloud.cdn.label_metrics-requests }}** — количество запросов клиентов к CDN.
* **{{ ui-key.yacloud.cdn.label_responses-hit }}** — количество запросов клиентов, в ответ на которые CDN-серверы отправили [кешированные](caching.md) копии файлов, не запрашивая их у источников (если кеширование на CDN-серверах включено).
* **{{ ui-key.yacloud.cdn.label_responses-miss }}** — количество запросов клиентов, в ответ на которые CDN-серверы не смогли отправить кешированные копии файлов (например, кеширование отключено, файл еще не кешировался сервером или [время жизни кеша](caching.md#server-side-cache-age) истекло) и обратились за ними к источникам.
* **{{ ui-key.yacloud.cdn.label_cache-hit-ratio }}** — доля трафика, отправленного с CDN-серверов клиентам, за которым не потребовалось обращаться к источникам. Рассчитывается по формуле `(1 − ({{ ui-key.yacloud.cdn.label_metrics-upstream-bytes }} / {{ ui-key.yacloud.cdn.label_metrics-send-bytes }})) × 100%`.
* **{{ ui-key.yacloud.cdn.label_metrics-shield-bytes }}** — объем трафика, загруженного экранирующим сервером из источников (если [экранирование](origins-shielding.md) включено).
* **{{ ui-key.yacloud.cdn.label_responses2xx }}**, **3xx**, **4xx**, **5xx** — количество ответов, отправленных CDN-серверами клиентам, с соответствующими HTTP-кодами состояния.

Посмотреть статистику можно на странице ресурса в [консоли управления]({{ link-console-main }}).

## Метрики {{ metrics-name }} {#resource-stats}

{{ cdn-name }} автоматически отправляет метрики работы ресурсов в [{{ metrics-name }}](../../monium/metrics/overview.md) — в [проект каталога](*monium-folder-project), в котором находится CDN-ресурс.

Вы можете посмотреть статистику работы на [странице ресурса](../operations/resources/get-stats.md#cdn-ui) или в [интерфейсе {{ monium-name }}](../operations/resources/get-stats.md#monitoring).

{% include [metrics-note](../../_includes/cdn/metrics-note.md) %}

Список метрик представлен в [справочнике](../metrics-yc.md).

## Примеры использования {#examples}

* [{#T}](../tutorials/migrate-to-yc-cdn.md)
* [{#T}](../tutorials/prefetch.md)
* [{#T}](../tutorials/thumbor.md)
* [{#T}](../tutorials/blue-green-canary-deployment.md)
* [{#T}](../tutorials/cdn-storage-integration/index.md)
* [{#T}](../tutorials/protected-access-to-content/index.md)

#### Полезные ссылки {#see-also}

* [Инструкции по работе с ресурсами](../operations/index.md#resources)
* [Инструкция по работе с основными настройками ресурса](../operations/resources/configure-basics.md)

[*monium-folder-project]: {% include [folder-project](../../_includes/monium/folder-project.md) %}
