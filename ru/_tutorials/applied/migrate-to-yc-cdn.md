# Миграция в {{ cdn-full-name }} из стороннего CDN-провайдера

Если ваш динамический сайт использует сторонний CDN-ресурс для предоставления пользователям доступа к статическому контенту, вы можете бесшовно перейти на использование {{ cdn-full-name }}. В данном руководстве описаны шаги, которые позволят выполнить такой переход, сохранив доступность вашего контента на протяжении всего процесса перехода.

## Схема решения {#solution-overview}

![cdn-migration-tutorial](../../_assets/cdn/cdn-migration-tutorial.svg)

Для бесшовного перехода вы создадите в {{ cdn-full-name }} новый [CDN-ресурс](../../cdn/concepts/resource.md), использующий тот же [источник](../../cdn/concepts/origins.md), который использует сторонний CDN-ресурс. Для нового CDN-ресурса вы создадите новый поддомен, а для домена второго уровня и всех его поддоменов третьего уровня выпустите один [TLS-сертификат](../../certificate-manager/concepts/managed-certificate.md) в {{ certificate-manager-full-name }}.

Убедившись в работоспособности нового CDN-ресурса, на вашем динамическом сайте вы перенастроите ссылки на статический контент, перенаправив их на новый CDN-ресурс. Затем вы удалите сторонний CDN-ресурс, добавив использовавшееся им доменное имя как дополнительное в CDN-ресурс {{ cdn-full-name }}.

В процессе перехода со стороннего CDN-ресурса на CDN-ресурс в {{ cdn-name }} будет обеспечена непрерывная доступность статического контента для вашего динамического сайта.

Чтобы перенести CDN-ресурс в {{ cdn-full-name }}:

1. [Подготовьте облако к работе](#before-you-begin).
1. [Добавьте TLS-сертификат в {{ certificate-manager-full-name }}](#issue-certificate).
1. [Создайте CDN-ресурс в {{ cdn-name }}](#setup-resource).
1. [Создайте CNAME-запись поддомена для нового CDN-ресурса](#setup-subdomain).
1. [Перенастройте ваш сайт на использование нового CDN-ресурса](#update-website).
1. [Добавьте дополнительный домен к CDN-ресурсу в {{ cdn-name }}](#add-secondary-domain).

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}

### Доступ к настройкам DNS {#dns-access}

Убедитесь, что у вас есть доступ к настройкам [DNS](../../glossary/dns.md) на сайте компании, которая предоставляет вам услуги DNS-хостинга. Обычно это компания-регистратор вашего домена.

Предполагается, что в вашем личном кабинете DNS-провайдера создана публичная доменная зона, соответствующая вашему доменному имени (например, `example.com.`), и в этой публичной зоне существует [CNAME-запись](../../dns/concepts/resource-record.md#cname) для вашего текущего CDN-поддомена (например, `cdn.example.com`), указывающая на стороннего CDN-провайдера.

### Необходимые платные ресурсы {#paid-resources}

В стоимость поддержки создаваемой CDN-инфраструктуры входит плата за исходящий трафик с CDN-серверов ([тарифы {{ cdn-name }}](../../cdn/pricing.md)).

## Добавьте TLS-сертификат в {{ certificate-manager-full-name }} {#issue-certificate}

Для доступа к CDN-ресурсу по HTTPS в примере используется сертификат Let's Encrypt для двух имен: `example.com` и `*.example.com`. Первое имя соответствует домену сайта, а маска охватывает его поддомены, в том числе `cdn.example.com` и `cdn-new.example.com`. [НУЦ Минцифры](../../certificate-manager/concepts/managed-certificate.md#providers) выпускает сертификаты только для одного доменного имени без маски.

1. Создайте новый TLS-сертификат:

    {% list tabs group=instructions %}

    - Консоль управления {#console}

      1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в который будет добавлен сертификат.
      1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
      1. Нажмите **{{ ui-key.yacloud.certificate-manager.button_empty-action }}** и выберите **Управляемый сертификат**.
      1. Введите имя сертификата `my-cdn-certificate`.
      1. В поле **Провайдер** выберите **Let's Encrypt**.
      1. В поле **{{ ui-key.yacloud.certificate-manager.request.field_domains }}** введите доменное имя сайта и маску для его поддоменов, каждое значение с новой строки. Например, на первой строке укажите `example.com`, на второй — `*.example.com`.
      1. В поле **{{ ui-key.yacloud.certificate-manager.request.field_challenge-type }}** выберите `{{ ui-key.yacloud.certificate-manager.request.challenge-type_label_dns }}`.
      1. Нажмите кнопку **{{ ui-key.yacloud.certificate-manager.request.button_request }}**.

    - CLI {#cli}

      {% include [cli-install](../../_includes/cli-install.md) %}

      {% include [default-catalogue](../../_includes/default-catalogue.md) %}

      1. Посмотрите описание команды CLI для запроса нового сертификата:

          ```bash
          yc certificate-manager certificate request --help
          ```

      1. Запросите сертификат для домена сайта и его поддоменов:

          ```bash
          yc certificate-manager certificate request \
            --name my-cdn-certificate \
            --domains "<доменное_имя_вашего_сайта>,*.<доменное_имя_вашего_сайта>" \
            --challenge dns
          ```

          Где:

          * `--name` — имя сертификата. Необязательный параметр.
          * `--domains` — список доменных имен через запятую, например `"example.com,*.example.com"`. Обязательный параметр.
          * `--challenge` — тип проверки прав на домены. Необязательный параметр. Для сертификата с маской используйте `dns`.

          Результат:

          ```text
          id: fpqba7lpgmp7********
          folder_id: b1gt6g8ht345********
          created_at: "2025-02-09T20:41:05.916923798Z"
          name: my-cdn-certificate
          type: MANAGED
          domains:
            - example.com
            - '*.example.com'
          status: VALIDATING
          updated_at: "2025-02-09T20:41:05.916923798Z"
          ```

          Сохраните идентификатор запрошенного сертификата (значение поля `id`) — он понадобится на последующих шагах.

          Подробнее о команде `yc certificate-manager certificate request` читайте в [справочнике CLI](../../cli/cli-ref/certificate-manager/cli-ref/certificate/request.md).

    {% endlist %}
1. Получите данные для проверки прав на оба доменных имени:

    {% list tabs group=instructions %}

    - Консоль управления {#console}

      1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в который был добавлен [сертификат](../../certificate-manager/concepts/managed-certificate.md).
      1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
      1. В списке сертификатов выберите сертификат, для которого необходимо пройти процедуру проверки.
      1. В открывшемся окне в блоке **{{ ui-key.yacloud.certificate-manager.overview.section_challenges }}** будет указана информация для прохождения процедуры проверки прав.

          На вкладке **CNAME-запись** скопируйте и сохраните значения полей **{{ ui-key.yacloud.certificate-manager.overview.challenge_label_dns-name }}** и **{{ ui-key.yacloud.certificate-manager.overview.challenge_label_value }}**. Они понадобятся для создания CNAME-записи.

    - CLI {#cli}

      {% include [cli-install](../../_includes/cli-install.md) %}

      {% include [default-catalogue](../../_includes/default-catalogue.md) %}

      1. Получите данные CNAME-записей для обоих имен. Для этого выполните команду, указав сохраненный ранее идентификатор сертификата:

          ```bash
          yc certificate-manager certificate get <идентификатор_сертификата> \
            --full \
            --format=json | \
            jq '.challenges[].dns_challenge | select(.type == "CNAME")'
          ```

          Пример записи в выводе:

          ```json
          {
            "name": "_acme-challenge.example.com.",
            "type": "CNAME",
            "value": "fpqba7lpgmp7********.cm.yandexcloud.net."
          }
          ```

          Сохраните значения полей `name` и `value` для типа записи `CNAME`. Они понадобятся для создания CNAME-записи.

          Подробнее о команде `yc certificate-manager certificate get` читайте в [справочнике CLI](../../cli/cli-ref/certificate-manager/cli-ref/certificate/get.md).

    {% endlist %}
1. Создайте проверочную CNAME-запись в публичной DNS-зоне сайта. Для `example.com` и `*.example.com` проверочное имя совпадает — `_acme-challenge.example.com.`. Если сервис показывает для обоих имен одну и ту же CNAME-запись, добавьте ее один раз.

    Если домен вашего сайта делегирован {{ dns-full-name }}, для создания CNAME-записи воспользуйтесь [инструкцией](../../dns/operations/resource-record-create.md). В остальных случаях воспользуйтесь документацией вашего DNS-провайдера или обратитесь в его службу технической поддержки.

    {% note info %}

    {% include [checking-domain-rights-cname](../../_includes/certificate-manager/checking-domain-rights-cname.md) %}

    {% endnote %}

Дождитесь, пока сервис подтвердит права на оба имени и сертификат перейдет в статус `Issued`.

Проверить статус сертификата можно на странице сертификата в [консоли управления]({{ link-console-main }}) либо с помощью команды CLI `yc certificate-manager certificate get <идентификатор_сертификата>`.

## Создайте CDN-ресурс в {{ cdn-name }} {#setup-resource}

В данном разделе приведена инструкция по созданию CDN-ресурса с типом источника `{{ ui-key.yacloud.cdn.value_source-type-url }}`. Если в качестве источника вы используете [бакет](../../storage/concepts/bucket.md) {{ objstorage-full-name }} или [балансировщик](../../application-load-balancer/concepts/application-load-balancer.md) {{ alb-full-name }}, при создании CDN-ресурса воспользуйтесь инструкцией [{#T}](../../cdn/operations/resources/create-resource.md).

Создайте новый CDN-ресурс в {{ cdn-full-name }}:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором вы будете создавать CDN-ресурс.
  1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}**.
  1. Нажмите **{{ ui-key.yacloud.cdn.button_resource-create }}**.
  1. Задайте основные настройки CDN-ресурса:
      * В блоке **{{ ui-key.yacloud.cdn.label_resource-content }}**:
        * Включите **{{ ui-key.yacloud.cdn.label_access }}**.
        * В поле **{{ ui-key.yacloud.cdn.label_content-query-type }}** выберите `{{ ui-key.yacloud.cdn.value_query-type-one-origin }}`.
        * В поле **{{ ui-key.yacloud.cdn.label_source-type }}** выберите `{{ ui-key.yacloud.cdn.value_source-type-url }}`.
        * В поле **{{ ui-key.yacloud.cdn.field_origin }}** укажите доменное имя или публичный IP-адрес вашего источника статического контента.
        * В поле **{{ ui-key.yacloud.cdn.label_protocol }}** выберите протокол, по которому CDN-ресурс будет взаимодействовать с источником. Если вы выбираете варианты `{{ ui-key.yacloud.common.label_https }}` или `{{ ui-key.yacloud.cdn.value_host-header-resend }}`, убедитесь, что ваш источник поддерживает HTTPS.
        * В поле **{{ ui-key.yacloud.cdn.label_personal-domain }}** укажите новое доменное имя, которое вы присвоили вашему новому CDN-ресурсу. Например: `cdn-new.example.com`.
      * В блоке **{{ ui-key.yacloud.cdn.label_additional }}**:
        * В поле **{{ ui-key.yacloud.cdn.label_certificate-type }}** выберите `{{ ui-key.yacloud.cdn.value_certificate-custom }}` и в появившемся списке выберите созданный ранее сертификат, например: `my-cdn-certificate`.
        * Включите опцию **{{ ui-key.yacloud.cdn.sections.FollowRedirectsOptionSection.field_follow-redirects-enabled_6Y5ig }}**.
        * В поле **{{ ui-key.yacloud.cdn.sections.FollowRedirectsOptionSection.field_follow-redirects-codes_kDoT8 }}** выберите коды `301` и `302`.
        * В поле **{{ ui-key.yacloud.cdn.sections.FollowRedirectsOptionSection.field_follow-redirects-use-custom-host_e3yZ7 }}** выберите **{{ ui-key.yacloud.cdn.resources.FollowRedirectsField.option_use-custom-host-from-origin_iirxa }}**.
  1. Нажмите **{{ ui-key.yacloud.common.continue }}**.
  1. На шаге **{{ ui-key.yacloud.cdn.label_resource-cache }}** оставьте настройки по умолчанию и нажмите **{{ ui-key.yacloud.common.continue }}**.
  1. На шаге **{{ ui-key.yacloud.cdn.label_resource-http-headers }}** оставьте настройки по умолчанию и нажмите **{{ ui-key.yacloud.cdn.button_wizard-create }}**.
  1. На шаге **{{ ui-key.yacloud.common.label_additionally }}** оставьте настройки по умолчанию и нажмите **{{ ui-key.yacloud.common.continue }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Если в вашем каталоге еще не активирован CDN-провайдер, активируйте его. Для этого проверьте список активированных провайдеров:

      ```bash
      yc cdn provider list-activated
      ```

      Если команда возвращает пустой список, активируйте провайдера:

      ```bash
      yc cdn provider activate --type ourcdn
      ```

  1. Посмотрите описание команды CLI для создания CDN-ресурса:

      ```bash
      yc cdn resource create --help
      ```

  1. Создайте CDN-ресурс:

      ```bash
      yc cdn resource create <имя_поддомена> \
        --origin-custom-source '<IP-адрес_или_доменное_имя_источника>' \
        --origin-protocol '<протокол_для_источника>' \
        --cert-manager-ssl-cert-id <идентификатор_сертификата>
      ```

      Где:
      * `<имя_поддомена>` — доменное имя, для которого ранее была создана CNAME-запись и которое будет использоваться новым CDN-ресурсом. Например: `cdn-new.example.com`.
      * `--origin-custom-source` — доменное имя или публичный IP-адрес вашего источника статического контента.
      * `--origin-protocol` — протокол, который будет использоваться для взаимодействия CDN-ресурса с источником. Возможные значения:

          * `http` — использовать протокол HTTP.
          * `https` — использовать протокол HTTPS.
          * `match` — использовать тот же протокол (HTTP или HTTPS), который клиент использовал в запросе к CDN.

          Выбирая вариант `https` или `match`, убедитесь, что ваш источник поддерживает HTTPS.
      * `--cert-manager-ssl-cert-id` — идентификатор TLS-сертификата, сохраненный ранее при его создании.

      {% cut "Результат" %}

      ```text
      id: bc8cfqtx2mkx********
      folder_id: b1gt6g8ht345********
      cname: cdn-new.example.com
      created_at: "2025-02-10T07:42:24.920162Z"
      updated_at: "2025-02-10T07:42:24.920187Z"
      active: true
      options:
        edge_cache_settings:
          enabled: true
          default_value: "345600"
        query_params_options:
          ignore_query_string:
            enabled: true
            value: true
        host_options:
          forward_host_header:
            enabled: true
            value: true
        custom_server_name: {}
        ignore_cookie:
          enabled: true
          value: true
      origin_group_id: "352269"
      origin_group_name: Origins for cdn-new.example.com (302798)
      origin_protocol: HTTP
      ssl_certificate:
        type: CM
        status: READY
        data:
          cm:
            id: fpqnetjumkhn********
      provider_type: ourcdn
      provider_cname: xxxxxxxxxxxxxxxx.topology.gslb.yccdn.ru
      tls:
        profile: PROFILE_COMPATIBLE
      ```

      {% endcut %}

      Сохраните идентификатор созданного CDN-ресурса (значение поля `id`) — он понадобится позднее.

      Подробнее о команде `yc cdn resource create` читайте в [справочнике CLI](../../cli/cli-ref/cdn/cli-ref/resource/create.md).

{% endlist %}

{% note warning %}

После создания CDN-ресурса может пройти до 15 минут, прежде чем ресурс фактически заработает.

Прежде чем приступать к следующим шагам, убедитесь, что вновь созданный CDN-ресурс полностью работоспособен.

{% endnote %}

## Создайте CNAME-запись поддомена для нового CDN-ресурса {#setup-subdomain}

Для бесшовного переключения вашего сайта на новый CDN-ресурс вам понадобится новый CDN-поддомен. В публичной доменной зоне, к которой относится доменное имя вашего сайта, создайте CNAME-запись для нового CDN-поддомена, который будет использоваться новым CDN-ресурсом:

* Имя записи: имя нового CDN-поддомена. Например: `cdn-new.example.com.`.
* Тип записи: `CNAME`.
* Значение записи: значение `cname` для нового CDN-ресурса. Вы можете получить его в [консоли управления]({{ link-console-main }}) на странице CDN-ресурса, например `{{ cname-example-yc }}`.

Если домен вашего сайта [делегирован {{ dns-full-name }}](../../dns/concepts/dns-zone.md#public-zones), для создания CNAME-записи воспользуйтесь [инструкцией](../../dns/operations/resource-record-create.md). В остальных случаях воспользуйтесь документацией вашего DNS-провайдера или обратитесь в его службу технической поддержки.

## Перенастройте ваш сайт на использование нового CDN-ресурса {#update-website}

После того как вы создали в {{ cdn-name }} новый CDN-ресурс и убедились в его работоспособности, вы можете переходить к перенастройке вашего сайта и удалению старого CDN-ресурса.

### Перенаправьте ссылки с динамического сайта {#redirect-links}

Перенаправьте на новый CDN-поддомен ссылки на статический контент, которые генерирует ваш динамический сайт. Например, заменив в генерируемых ссылках имя домена с `cdn.example.com` на `cdn-new.example.com`. Это действие должен выполнить администратор вашего динамического сайта.

Произведя все необходимые изменения, убедитесь, что ссылки на статический контент, генерируемые вашим сайтом, работают, а контент — доступен. Также убедитесь, что на старом CDN-ресурсе прекратился исходящий трафик: для этого воспользуйтесь инструментами статистики и мониторинга стороннего CDN-провайдера.

На этом этапе ваш динамический сайт полностью перешел на использование {{ cdn-full-name }}.

### Измените CNAME-запись исходного CDN-поддомена {#update-cname}

Чтобы исходный CDN-поддомен вашего сайта продолжил работать на новом CDN-ресурсе {{ cdn-name }}, замените значение ресурсной CNAME-записи исходного поддомена на значение, полученное ранее:

* Имя записи: имя исходного CDN-поддомена. Например: `cdn.example.com.`.
* Тип записи: `CNAME`.
* Значение записи: значение `cname` для нового CDN-ресурса. Вы можете получить его в [консоли управления]({{ link-console-main }}) на странице CDN-ресурса, например `{{ cname-example-yc }}`.

Если домен вашего сайта делегирован {{ dns-full-name }}, для изменения CNAME-записи воспользуйтесь [инструкцией](../../dns/operations/resource-record-update.md). В остальных случаях воспользуйтесь документацией вашего DNS-провайдера или обратитесь в его службу технической поддержки.

### Удалите сторонний CDN-ресурс {#delete-resource}

Убедившись, что исходный CDN-ресурс у стороннего CDN-провайдера перестал генерировать исходящий трафик, удалите этот CDN-ресурс. Для этого воспользуйтесь документацией стороннего CDN-провайдера или обратитесь в его службу технической поддержки.

## Добавьте дополнительный домен к CDN-ресурсу в {{ cdn-name }} {#add-secondary-domain}

После удаления стороннего CDN-ресурса, использовавшего исходный CDN-поддомен, вы можете добавить этот освободившийся поддомен к вашему новому CDN-ресурсу в {{ cdn-name }} в качестве дополнительного домена. Для этого:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором расположен ваш CDN-ресурс.
  1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}**.
  1. В строке с созданным ранее CDN-ресурсом нажмите значок ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В блоке **{{ ui-key.yacloud.cdn.label_resource-content }}** нажмите кнопку ![plus](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.cdn.button_add-domain }}** и в появившемся поле введите доменное имя, оставшееся от прежнего CDN-ресурса. Например: `cdn.example.com`.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для обновления CDN-ресурса:

      ```bash
      yc cdn resource update --help
      ```

  1. Добавьте дополнительный домен к CDN-ресурсу:

      ```bash
      yc cdn resource update <идентификатор_CDN-ресурса> \
        --secondary-hostnames '<прежний_CDN-поддомен>'
      ```

      Где:
      * `<идентификатор_CDN-ресурса>` — сохраненный [ранее](#setup-resource) идентификатор CDN-ресурса {{ cdn-name }}.
      * `--secondary-hostnames` — освободившееся после удаления стороннего CDN-ресурса доменное имя. Например: `cdn.example.com`.

      {% note warning %}

      Команда удалит все дополнительные домены, которые до этого были привязаны к CDN-ресурсу.

      Чтобы привязать дополнительный домен к CDN-ресурсу, уже имеющему привязанные дополнительные домены, укажите в параметре `--secondary-hostnames` через запятую все дополнительные домены, которые должны быть привязаны к ресурсу.

      {% endnote %}

      {% cut "Результат" %}

      ```text
      id: bc845trezddi********
      folder_id: b1gt6g8ht345********
      cname: cdn-new.example.com
      created_at: "2025-01-25T21:47:21.181871Z"
      updated_at: "2025-02-10T17:10:37.511453Z"
      active: true
      options:
        edge_cache_settings:
          enabled: true
          default_value: "345600"
        query_params_options:
          ignore_query_string:
            enabled: true
            value: true
        host_options:
          forward_host_header:
            enabled: true
            value: true
        custom_server_name: {}
        ignore_cookie:
          enabled: true
          value: true
      secondary_hostnames:
        - cdn.example.com
      origin_group_id: "350569"
      origin_group_name: Origins for cdn-new.example.com (301532)
      origin_protocol: HTTP
      ssl_certificate:
        type: CM
        status: READY
      provider_type: ourcdn
      provider_cname: xxxxxxxxxxxxxxxx.topology.gslb.yccdn.ru
      tls:
        profile: PROFILE_COMPATIBLE
      ```

      {% endcut %}

      Подробнее о команде `yc cdn resource update` читайте в [справочнике CLI](../../cli/cli-ref/cdn/cli-ref/resource/update.md).

{% endlist %}

{% include [configuration-validation-note](../../_includes/cdn/configuration-validation-note.md) %}

Обновление настроек CDN-ресурса может занять до 15 минут, после чего ваш новый CDN-ресурс станет доступен по обоим доменным именам: `cdn-new.example.com` и `cdn.example.com`.

#### Полезные ссылки {#see-also}

* [Создание CDN-ресурса](../../cdn/operations/resources/create-resource.md)
* [Добавление сертификата от Let's Encrypt®](../../certificate-manager/operations/managed/cert-create.md)
* [Начало работы с {{ dns-name }}](../../dns/quickstart.md)