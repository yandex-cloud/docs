---
title: Как настроить кеширование ресурса в {{ cdn-full-name }}
description: Следуя данной инструкции, вы сможете настроить кеширование ресурса.
alternate:
  - href: ru/cdn/operations/resources/configure-caching.md
    type: text/markdown
    title: Markdown version
---

# Настройка кеширования ресурса

В настройках [CDN-ресурса](../../concepts/resource.md) вы можете включить [кеширование контента](../../concepts/caching.md) — временное хранение копий файлов из [источников](../../concepts/origins.md) на [CDN-серверах](../../concepts/points-of-presence.md).

{% include [cdn-content-caching-prgrph](../../../_includes/cdn/cdn-content-caching-prgrph.md) %}

{% note info %}

Настройки кеширования влияют на долю запросов, которые CDN-серверы могут обработать из кеша (Cache Hit). {{ cdn-name }} не гарантирует определенную долю таких запросов. Если CDN-сервер не может ответить из кеша, он запрашивает контент из источника. Учитывайте возможное увеличение трафика при оценке допустимой нагрузки на источник и расходов на его работу.

{% endnote %}

Чтобы настроить параметры кеширования для ресурса:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором расположен ресурс.

  1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}**.

  1. Нажмите на имя необходимого ресурса.

  1. Перейдите на вкладку **{{ ui-key.yacloud.cdn.label_resource-cache }}**.

  1. В правом верхнем углу нажмите кнопку ![image](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.

  1. Выберите и настройте нужные варианты кеширования:

      * В блоке **{{ ui-key.yacloud.cdn.label_resource-cache-cdn-cache }}**:

          * Включите опцию **{{ ui-key.yacloud.cdn.label_resource-cache-cdn-cache-enabled }}**.
          * Выберите режим кеширования и задайте время жизни кеша.

            * Если выбрали `{{ ui-key.yacloud.cdn.resources.label_resource-cache-cdn-cache-settings-type-origin-headers_bQ9is }}`, укажите резервный срок. Он применяется, если источник не задал срок кеширования в заголовках `Cache-Control` или `Expires`.
            * Если выбрали `{{ ui-key.yacloud.cdn.resources.label_resource-cache-cdn-cache-settings-type-cdn-settings_wWAT7 }}`, укажите срок по умолчанию. Он не зависит от заголовков ответа источника. При необходимости задайте отдельные сроки для разных HTTP-кодов ответа.

      * В блоке **{{ ui-key.yacloud.cdn.label_resource-cache-browser-cache }}**:

          * Включите опцию **{{ ui-key.yacloud.cdn.label_resource-cache-browser-cache-enabled }}**.

  1. (Опционально) В блоке **{{ ui-key.yacloud.cdn.label_additional }}**:

      * Выберите опцию игнорирования Cookie.
      * В поле **{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.label_query-params-caching_4zewB }}** выберите режим:
        * `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_do-not-cache_4J3Bg }}` — не учитывать query-параметры в ключе кеша.
        * `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-all_4pexC }}` — учитывать все query-параметры.
        * `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-all-except_vEGRW }}` — учитывать все query-параметры, кроме указанных.
        * `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-only_uJKZC }}` — учитывать только указанные query-параметры.

        Для режимов `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-all-except_vEGRW }}` и `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-only_uJKZC }}` укажите query-параметры. Чтобы добавить поле, нажмите **{{ ui-key.yacloud.cdn.resources.QueriesField.button_add-query-param_x8JXA }}**. Можно указать не более десяти параметров. Допустимая длина имени — до 30 символов. Используйте латинские буквы, цифры и символ `_`.

  1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [include](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для редактирования ресурсов:

      ```bash
      yc cdn resource update --help
      ```

  1. Получите список всех ресурсов в каталоге по умолчанию:

      ```bash
      yc cdn resource list --format yaml
      ```

     Результат:

      ```text
      - id: s0me1dkfjq********
        folder_id: s0mef01der7p********
        cname: testexample.com
        created_at: "2022-01-19T09:23:57.921365Z"
        updated_at: "2022-01-19T10:55:30.305141Z"
        active: true
        options:
          edge_cache_settings:
            enabled: true
            default_value: "345600"
          cache_http_headers:
            enabled: true
            value:
            - content-type
            - content-length
            - connection
            - server
            - date
            - test
          stale:
            enabled: true
            value:
            - error
            - updating
          allowed_http_methods:
            value:
            - GET
            - POST
            - HEAD
            - OPTIONS
        origin_group_id: "89783"
        origin_group_name: My origins group
        origin_protocol: HTTP
        ssl_certificate:
          type: DONT_USE
          status: READY
      ```

  1. Чтобы изменить время жизни кеша, выполните:

      ```bash
      yc cdn resource update <идентификатор_ресурса> \
        --cache-expiration-time <время> \
        --browser-cache-expiration-time <время> \
        --ignore-cookie true \
        --ignore-query-string
      ```

      Где:

      * `--cache-expiration-time` — время жизни кеша в секундах.
      * `--browser-cache-expiration-time` — время жизни кеша браузера в секундах.
      * `--ignore-cookie` со значением `true` включает игнорирование Cookie.
      * `--ignore-query-string` включает игнорирование Query-параметров.

      С помощью CLI можно настроить учет всех query-параметров или игнорирование всех query-параметров. Чтобы учитывать только указанные параметры или все параметры, кроме указанных, используйте консоль управления или API.

      Подробнее о команде `yc cdn resource update` в [справочнике CLI](../../../cli/cli-ref/cdn/cli-ref/resource/update.md).

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле параметры создаваемого CDN-ресурса `yandex_cdn_resource`:

      ```hcl
      resource "yandex_cdn_resource" "my_resource" {
        cname               = "cdn1.yandex-example.ru"
        active              = false
        origin_protocol     = "https"
        secondary_hostnames = ["cdn-example-1.yandex.ru", "cdn-example-2.yandex.ru"]
        origin_group_id     = yandex_cdn_origin_group.my_group.id
        options {
          edge_cache_settings    = "345600"
          browser_cache_settings = "1800"
          ignore_cookie          = true
          ignore_query_params    = false
        }
      }
      ```

      Где:

      * `cname` — основное доменное имя для раздачи контента. Обязательный параметр.
      * `active` — флаг, указывающий на доступ к контенту для конечных пользователей. `true` — контент из CDN будет доступен клиентам. Необязательный параметр, значение по умолчанию: `true`.
      * `origin_protocol` — протокол для источников. Необязательный параметр, значение по умолчанию: `http`.
      * `secondary_hostnames` — дополнительные доменные имена. Необязательный параметр.
      * `origin_group_id` — идентификатор [группы источников](../../concepts/origins.md). Обязательный параметр. Используйте идентификатор из описания группы источников в ресурсе `yandex_cdn_origin_group`.
      * Блок `options` содержит дополнительные параметры CDN-ресурсов:
         * `browser_cache_settings` — время жизни кеша в браузере в секундах. Необязательный параметр, значение по умолчанию: `0`.
         * `edge_cache_settings` — время жизни кеша для кодов ответа в секундах. Необязательный параметр, значение по умолчанию: `345600`.
         * `ignore_query_params` — игнорировать query-параметры. Необязательный параметр, значение по умолчанию: `false`.
         * `ignore_cookie` — игнорировать cookie. Необязательный параметр, значение по умолчанию: `false`.

      С помощью {{ TF }} можно настроить учет всех query-параметров или игнорирование всех query-параметров. Чтобы учитывать только указанные параметры или все параметры, кроме указанных, используйте консоль управления или API.

      Подробнее о параметрах `yandex_cdn_resource` в {{ TF }} в [документации провайдера]({{ tf-provider-resources-link }}/cdn_resource).

  1. В командной строке перейдите в папку, где расположен конфигурационный файл {{ TF }}.

  1. Проверьте конфигурацию командой:
     ```
     terraform validate
     ```

     Если конфигурация является корректной, появится сообщение:

     ```
     Success! The configuration is valid.
     ```

  1. Выполните команду:
     ```
     terraform plan
     ```

     В терминале будет выведен список ресурсов с параметрами. На этом этапе изменения не будут внесены. Если в конфигурации есть ошибки, {{ TF }} на них укажет.

  1. Примените изменения конфигурации:
     ```
     terraform apply
     ```

  1. Подтвердите изменения: введите в терминал слово `yes` и нажмите **Enter**.

     Проверить изменение CDN-ресурса можно в [консоли управления]({{ link-console-main }}) или с помощью команды [CLI](../../../cli/quickstart.md):

     ```
     yc cdn resource list
     ```

- API {#api}

    Воспользуйтесь методом REST API [update](../../api-ref/Resource/update.md) для ресурса [Resource](../../api-ref/Resource/index.md) или вызовом gRPC API [ResourceService/Update](../../api-ref/grpc/Resource/update.md).

    Чтобы настроить кеширование query-параметров, в объекте `options.queryParamsOptions` передайте только одно из полей и задайте для него `enabled: true`:

    * `ignoreQueryString` со значением `value: true` — не учитывать query-параметры в ключе кеша, со значением `value: false` — учитывать все query-параметры;
    * `queryParamsWhitelist` — учитывать только query-параметры, перечисленные в `value`;
    * `queryParamsBlacklist` — учитывать все query-параметры, кроме перечисленных в `value`.

    В gRPC API этим полям соответствуют `ignore_query_string`, `query_params_whitelist` и `query_params_blacklist` в объекте `options.query_params_options`.

{% endlist %}

{% include [configuration-validation-note](../../../_includes/cdn/configuration-validation-note.md) %}

{% include [after-changes-tip](../../../_includes/cdn/after-changes-tip.md) %}
