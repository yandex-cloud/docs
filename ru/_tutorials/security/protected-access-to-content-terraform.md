# Организация защищенного доступа к контенту в {{ cdn-name }} с помощью {{ TF }}

Чтобы настроить защищенный доступ к контенту в {{ cdn-name }}:

1. [Подготовьте облако к работе](#before-you-begin).
1. [Делегируйте домен сервису {{ dns-name }}](#delegate-domain).
1. [Создайте инфраструктуру](#deploy).
1. [Проверьте экранирование источников](#enable-shielding).
1. [Опубликуйте сайт на веб-сервере](#publish-website).
1. [Проверьте работу защищенного доступа к файлам](#check).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Подготовьте облако к работе {#before-you-begin}

{% include [before-you-begin](../../_tutorials/_tutorials_includes/before-you-begin.md) %}


### Необходимые платные ресурсы {#paid-resources}

{% include [paid-resources](../_tutorials_includes/protected-access-to-content/paid-resources.md) %}

При создании CDN-ресурса {{ TF }} включает [экранирование источников](../../cdn/concepts/origins-shielding.md). За это отвечает параметр `shielding = "1"` в конфигурационном файле `yc-cdn-secure-token.tf`.

{% include [cdn-payment-warning](../../_includes/cdn/cdn-payment-warning.md) %}


## Делегируйте домен сервису {{ dns-name }} {#delegate-domain}

{% include [delegate-domain](../_tutorials_includes/protected-access-to-content/delegate-domain.md) %}


## Создайте инфраструктуру {#deploy}

{% include [terraform-definition](../_tutorials_includes/terraform-definition.md) %}

Для создания инфраструктуры с помощью {{ TF }}:

1. [Установите {{ TF }}](../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform), [получите данные для аутентификации](../../tutorials/infrastructure-management/terraform-quickstart.md#get-credentials) и укажите источник для установки провайдера {{ yandex-cloud }} (раздел [{#T}](../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider), шаг 1).
1. Подготовьте файлы с описанием инфраструктуры:

    {% list tabs group=infrastructure_description %}

    - Готовая конфигурация {#ready}

      1. Клонируйте репозиторий с конфигурационными файлами.

          ```bash
          git clone https://github.com/yandex-cloud-examples/yc-cdn-protected-access
          ```

      1. Перейдите в директорию с репозиторием. В ней должны появиться файлы:

          * `yc-cdn-secure-token.tf` — конфигурация создаваемой инфраструктуры.
          * `yc-cdn-secure-token.auto.tfvars` — файл с пользовательскими данными.
          * `index.html` и `image.png` — файлы для загрузки в бакет. Для них задайте `index_file_path = "index.html"` и `content_file_path = "image.png"`.

    - Вручную {#manual}

      1. Подготовьте файлы для загрузки в бакет:

          {% include [prepare-files](../_tutorials_includes/protected-access-to-content/prepare-files.md) %}

      1. Создайте папку для конфигурационных файлов.
      1. Создайте в папке:

          1. Конфигурационный файл `yc-cdn-secure-token.tf`:

              {% cut "yc-cdn-secure-token.tf" %}

              {% include [config](../_tutorials_includes/protected-access-to-content/config.md) %}

              {% endcut %}

          1. Файл с пользовательскими данными `yc-cdn-secure-token.auto.tfvars`:

              {% cut "yc-cdn-secure-token.auto.tfvars" %}

              ```hcl
              folder_id         = "<идентификатор_каталога>"
              ssh_key_path      = "<путь_к_файлу_с_публичным_SSH-ключом>"
              index_file_path   = "<имя_файла_с_главной_страницей_сайта>"
              content_file_path = "<имя_файла_с_контентом_для_загрузки_в_бакет>"
              domain_name       = "<имя_домена>"
              subdomain_name    = "<префикс_поддомена_для_CDN-ресурса>"
              bucket_name       = "<имя_бакета>"
              secure_key        = "<секретный_ключ>"
              ```

              {% endcut %}

    {% endlist %}

    Подробнее о параметрах используемых ресурсов в {{ TF }} читайте в документации провайдера:

    * [Сервисный аккаунт](../../iam/concepts/users/service-accounts.md) — [yandex_iam_service_account]({{ tf-provider-resources-link }}/iam_service_account).
    * [Роль](../../iam/concepts/access-control/roles.md) сервисному аккаунту — [yandex_resourcemanager_folder_iam_member]({{ tf-provider-resources-link }}/resourcemanager_folder_iam_member).
    * [Статический ключ доступа](../../iam/concepts/authorization/access-key.md) — [yandex_iam_service_account_static_access_key]({{ tf-provider-resources-link }}/iam_service_account_static_access_key).
    * [Сеть](../../vpc/concepts/network.md#network) — [yandex_vpc_network]({{ tf-provider-resources-link }}/vpc_network).
    * [Подсеть](../../vpc/concepts/network.md#subnet) — [yandex_vpc_subnet]({{ tf-provider-resources-link }}/vpc_subnet).
    * [Группа безопасности](../../vpc/concepts/security-groups.md) — [yandex_vpc_security_group]({{ tf-provider-resources-link }}/vpc_security_group).
    * [Загрузочный диск](../../compute/concepts/disk.md) — [yandex_compute_disk]({{ tf-provider-resources-link }}/compute_disk).
    * [Виртуальная машина](../../compute/concepts/vm.md) — [yandex_compute_instance]({{ tf-provider-resources-link }}/compute_instance).
    * [DNS-зона](../../dns/concepts/dns-zone.md) — [yandex_dns_zone]({{ tf-provider-resources-link }}/dns_zone).
    * [Ресурсная запись DNS](../../dns/concepts/resource-record.md) — [yandex_dns_recordset]({{ tf-provider-resources-link }}/dns_recordset).
    * [TLS-сертификат](../../certificate-manager/concepts/managed-certificate.md) — [yandex_cm_certificate]({{ tf-provider-resources-link }}/cm_certificate).
    * [Бакет](../../storage/concepts/bucket.md) — [yandex_storage_bucket]({{ tf-provider-resources-link }}/storage_bucket).
    * [Права доступа к бакету](../../storage/operations/buckets/iam-access.md) — [yandex_storage_bucket_iam_binding]({{ tf-provider-resources-link }}/storage_bucket_iam_binding).
    * [Объект](../../storage/concepts/object.md) — [yandex_storage_object]({{ tf-provider-resources-link }}/storage_object).
    * [Политика доступа](../../storage/concepts/policy.md) — [yandex_storage_bucket_policy]({{ tf-provider-resources-link }}/storage_bucket_policy).
    * [Группа источников](../../cdn/concepts/origins.md#groups) — [yandex_cdn_origin_group]({{ tf-provider-resources-link }}/cdn_origin_group).
    * [CDN-ресурс](../../cdn/concepts/resource.md) — [yandex_cdn_resource]({{ tf-provider-resources-link }}/cdn_resource).

1. В файле `yc-cdn-secure-token.auto.tfvars` задайте пользовательские параметры:

    * `folder_id` — [идентификатор каталога](../../resource-manager/operations/folder/get-id.md).
    * `ssh_key_path` — путь к файлу с открытым [SSH-ключом](../../glossary/ssh-keygen.md) для аутентификации пользователя на ВМ. Подробнее в разделе [{#T}](../../compute/operations/vm-connect/ssh.md#creating-ssh-keys).
    * `index_file_path` — путь к файлу с главной страницей сайта. Указывайте относительный путь или имя файла (например, `index.html`) из директории с конфигурационными файлами: это значение используется и как путь к файлу, и как [ключ объекта](../../storage/concepts/object.md#key) в бакете.
    * `content_file_path` — путь к файлу с контентом для загрузки в бакет. Указывайте относительный путь или имя файла (например, `content.jpg`) из директории с конфигурационными файлами: это значение используется и как путь к файлу, и как [ключ объекта](../../storage/concepts/object.md#key) в бакете.
    * `domain_name` — имя вашего домена, например `example.com`.
    * `subdomain_name` — префикс поддомена для CDN-ресурса, например `cdn`.
    * `bucket_name` — уникальное [имя](../../storage/concepts/bucket.md#naming) нового бакета без точек, например `cdn-source-bucket`.
    * `secure_key` — секретный ключ. Произвольная строка длиной от 6 до 32 символов. Необходим, чтобы ограничить доступ к ресурсу с помощью [защищенных токенов](../../cdn/concepts/secure-tokens.md).

1. Убедитесь, что у вас есть права [настраивать публичный доступ](../../storage/operations/buckets/bucket-availability.md) и [назначать роли на бакет](../../storage/operations/buckets/iam-access.md) от имени учетной записи, с которой вы запускаете {{ TF }}.

    Для [хостинга статического сайта](../../storage/operations/hosting/setup.md) {{ TF }} открывает публичный доступ на чтение объектов и их списка в пустом бакете. До загрузки файлов {{ TF }} применяет [политику доступа](../../storage/concepts/policy.md). Она разрешает чтение с IP-адресов экранирующих серверов {{ cdn-name }} и сохраняет доступ из консоли управления.

    Для работы с бакетом, его политикой и файлами {{ TF }} использует один статический ключ сервисного аккаунта. Аккаунт получает роль `storage.editor` на каталог и [роль](../../storage/operations/buckets/policy.md#apply-policy) `storage.configurer` на бакет.

    В правиле `allow-terraform` указан идентификатор этого аккаунта. Правило разрешает все действия S3 в пределах его прав {{ iam-name }} и действует только на бакет и два объекта из конфигурации. Без него повторная команда `terraform plan` или удаление ресурсов могут завершиться ошибкой `AccessDenied`.

1. В директории с конфигурационными файлами выполните `terraform init`, чтобы установить провайдер.
1. Создайте ресурсы:

    {% include [terraform-validate-plan-apply](../_tutorials_includes/terraform-validate-plan-apply.md) %}

    **Решение проблем** {#troubleshooting}

    {% list tabs accordion %}

    - Ошибка валидации CDN-ресурса

      {{ cdn-name }} [проверяет конфигурацию CDN-ресурса](../../cdn/concepts/resource.md#configuration-validation) перед применением. Если команда `terraform apply` завершилась с ошибкой `FailedPrecondition` и сообщением `resource version has not passed config validation`, проверьте состояние ресурса перед повторным запуском.

      1. В [консоли управления]({{ link-console-main }}/link/cdn) откройте CDN-ресурс. Дождитесь окончания проверки и убедитесь, что конфигурация применена без ошибок, а [экранирование источников](#enable-shielding) включено.

      1. Выполните `terraform plan`, чтобы узнать, какие ресурсы осталось создать или изменить.

      1. Если CDN-ресурс настроен верно и {{ TF }} предлагает заменить его только из-за метки `tainted`, снимите метку командой `terraform untaint yandex_cdn_resource.my-resource`. Команда изменит только состояние {{ TF }}. Снова выполните `terraform plan` и убедитесь, что {{ TF }} больше не предлагает заменить CDN-ресурс.

      Если {{ TF }} успел сохранить выходное значение `cdn_validation_notice`, команда `terraform output cdn_validation_notice` выведет эту инструкцию на английском языке.

    - Ошибка при первом чтении политики бакета

      При первом чтении политики бакета провайдер может вернуть пустую строку, даже если политика уже применена. В этом случае команда `terraform apply` завершится с ошибкой `Provider produced inconsistent result after apply` для ресурса `yandex_storage_bucket_policy.cdn-access-policy`. В сообщении об ошибке для поля `.policy` указано `cty.StringVal("")`.

      1. В консоли управления [просмотрите политику доступа](../../storage/operations/buckets/policy.md#view-policy) и сравните ее с правилами в файле `yc-cdn-secure-token.tf`. Проверьте, есть ли в бакете объекты.

      1. Если в бакете есть объекты, а политика отсутствует или отличается от заданной, [закройте публичный доступ](../../storage/operations/buckets/bucket-availability.md) к объектам и их списку. Затем [восстановите правила](../../storage/operations/buckets/policy.md#apply-policy).

      1. Выполните `terraform plan`. Если политика совпадает с заданной и {{ TF }} предлагает заменить ее только из-за метки `tainted`, снимите метку командой `terraform untaint yandex_storage_bucket_policy.cdn-access-policy`. Снова выполните `terraform plan`.

      1. Если остались ресурсы, которые нужно создать или изменить, повторите `terraform apply` и проверьте план перед подтверждением. Подтверждайте замену политики только для пустого бакета. При замене {{ TF }} сначала удаляет политику, и файлы могут стать общедоступными.

    {% endlist %}

{% include [content-through-signed-links](../_tutorials_includes/protected-access-to-content/content-through-signed-links.md) %}


## Проверьте экранирование источников {#enable-shielding}

1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором создали ресурсы.
1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}** и выберите CDN-ресурс.
1. На вкладке **{{ ui-key.yacloud.cdn.label_shielding }}** убедитесь, что статус экранирования — `Active`.

{% include [after-changes-tip](../../_includes/cdn/after-changes-tip.md) %}


## Опубликуйте сайт на веб-сервере {#publish-website}

Если вы используете изображение `image.png` из готовой конфигурации, в коде генератора ссылок присвойте переменной `$path` значение `/image.png`.

{% include [publish-website](../_tutorials_includes/protected-access-to-content/publish-website.md) %}


## Проверьте работу защищенного доступа к файлам {#check}

{% include [check](../_tutorials_includes/protected-access-to-content/check.md) %}


## Как удалить созданные ресурсы {#clear-out}

Не удаляйте политику доступа вручную. Пока в бакете есть файлы, без политики их можно скачать по прямым ссылкам.

1. Убедитесь, что в бакете остались только объекты из конфигурации. Если вы загружали другие файлы, сохраните нужные данные и [удалите](../../storage/operations/objects/delete.md) эти файлы из бакета.
1. В директории с конфигурационными файлами выполните `terraform plan -destroy`. Убедитесь, что в плане только ресурсы, которые вы хотите удалить.
1. Выполните `terraform destroy`, проверьте план и подтвердите удаление. {{ TF }} сначала удалит оба объекта, затем политику доступа и сам бакет.
