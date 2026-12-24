---
title: Как начать работать с {{ cdn-full-name }}
description: Следуя данной инструкции, вы сможете использовать сервис {{ cdn-full-name }}, чтобы создать и настроить CDN-ресурс с бакетом {{ objstorage-full-name }} в качестве источника.
alternate:
  - href: ru/cdn/quickstart/bucket.md
    type: text/markdown
    title: Markdown version
---

# Создание CDN-ресурса с источником-бакетом {{ objstorage-full-name }}

{% include [create-other-resources](../../_includes/cdn/create-other-resources-note.md) %}

Настройте раздачу контента через CDN с [бакетом](../../storage/concepts/bucket.md) {{ objstorage-name }} в качестве источника:

1. [Создайте CDN-ресурс](#create-cdn-resource).
1. [Настройте CNAME для вашего домена](#setup-cname).
1. [Проверьте работу CDN](#check-cdn-working).

## Перед началом работы {#before-you-begin}

1. Убедитесь, что у вас есть доменное имя и доступ к настройкам [DNS](../../glossary/dns.md) на сайте компании, которая предоставляет вам услуги DNS-хостинга. Обычно это компания-регистратор вашего домена.
1. Перейдите в [консоль управления]({{ link-console-main }}), затем войдите в {{ yandex-cloud }} или зарегистрируйтесь, если вы еще не зарегистрированы.
1. Если у вас еще нет каталога, [создайте](../../resource-manager/operations/folder/create.md) его.

    {% cut "Подробнее о создании каталога" %}

    {% include [create-folder](../../_includes/create-folder.md) %}

    {% endcut %}

1. Если у вас еще нет бакета {{ objstorage-name }}:

   1. [Создайте бакет](../../storage/operations/buckets/create.md).
   1. [Откройте публичный доступ](../../storage/operations/buckets/bucket-availability.md) к объектам в бакете и их списку.
   1. [Загрузите контент](../../storage/operations/objects/upload.md) в бакет.

   {% include [bucket-website-hosting-tip](../../_includes/cdn/bucket-website-hosting-tip.md) %}

## Создайте CDN-ресурс {#create-cdn-resource}

1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}**.
1. На вкладке ![image](../../_assets/console-icons/nodes-right.svg) **{{ ui-key.yacloud.cdn.label_resources-list }}** нажмите кнопку **{{ ui-key.yacloud.cdn.button_resource-create }}**.

    {% include [configuration-validation-note](../../_includes/cdn/configuration-validation-note.md) %}

1. В разделе **{{ ui-key.yacloud.cdn.value_stepper-main-settings }}** задайте основные настройки CDN-ресурса:
   * В блоке **{{ ui-key.yacloud.cdn.label_resource-content }}**:
      * Включите **{{ ui-key.yacloud.cdn.label_access }}**.
      * В поле **{{ ui-key.yacloud.cdn.label_content-query-type }}** выберите `{{ ui-key.yacloud.cdn.value_query-type-one-origin }}`.
      * В поле **{{ ui-key.yacloud.cdn.label_source-type }}** выберите `{{ ui-key.yacloud.cdn.label_bucket }}`.
      * В поле **{{ ui-key.yacloud.cdn.label_bucket }}** выберите бакет, созданный в {{ objstorage-name }}.
      * В поле **{{ ui-key.yacloud.cdn.label_protocol }}** выберите `{{ ui-key.yacloud.common.label_http }}`.
      * В поле **{{ ui-key.yacloud.cdn.label_host-header }}** выберите `{{ ui-key.yacloud.cdn.value_host-header-custom }}`.
      * В поле **{{ ui-key.yacloud.cdn.label_custom-host-header }}** укажите доменное имя из [URL бакета](../../storage/concepts/bucket.md#bucket-url) в формате `<имя_бакета>.{{ s3-storage-host }}`. Схему (`http` или `https`) указывать не нужно. Например:

         ```
         my-bucket.{{ s3-storage-host }}
         ```

         {% note warning %}

         Если настроен неверный заголовок `Host`, {{ objstorage-name }} будет отвечать на запросы CDN-сервера ошибками.

         {% endnote %}

      * В поле **{{ ui-key.yacloud.cdn.label_personal-domain }}** укажите основное доменное имя, которое будете использовать в ссылках с сайта на контент, размещенный в CDN. Например: `cdn.example.com`.

         {% note alert %}

         Основное доменное имя для раздачи контента невозможно изменить после создания CDN-ресурса.

         {% endnote %}

   * В блоке **{{ ui-key.yacloud.cdn.label_additional }}** в поле **{{ ui-key.yacloud.cdn.label_certificate-type }}** выберите `{{ ui-key.yacloud.cdn.value_do-not-use }}`.

   * В блоке **{{ ui-key.yacloud.cdn.label_resource-security }}** в поле **{{ ui-key.yacloud.cdn.label_redirect }}** выберите `{{ ui-key.yacloud.cdn.value_do-not-use }}`.

1. Нажмите **{{ ui-key.yacloud.common.continue }}**.
1. На шаге **{{ ui-key.yacloud.cdn.label_resource-cache }}** оставьте настройки по умолчанию и нажмите **{{ ui-key.yacloud.common.continue }}**.
1. На шаге **{{ ui-key.yacloud.cdn.label_resource-http-headers }}** оставьте настройки по умолчанию и нажмите **{{ ui-key.yacloud.cdn.button_wizard-create }}**.
1. На шаге **{{ ui-key.yacloud.common.label_additionally }}** оставьте настройки по умолчанию и нажмите **{{ ui-key.yacloud.common.continue }}**. При необходимости вы сможете изменить эти настройки позднее.

{% include [create-resource-time](../../_includes/cdn/create-resource-time.md) %}

{% include [content-prefetch-quickstart-tip](../../_includes/cdn/content-prefetch-quickstart-tip.md) %}

## Настройте CNAME для вашего домена {#setup-cname}

{% include [quickstart-setup-resource-cname](../../_includes/cdn/quickstart-setup-resource-cname.md) %}

## Проверьте работу CDN {#check-cdn-working}

{% include [quickstart-check-cdn-working](../../_includes/cdn/quickstart-check-cdn-working.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](./server.md)
* [{#T}](../concepts/index.md)
* [{#T}](../../storage/operations/buckets/create.md)
* [Вебинар: как с помощью Cloud CDN разгрузить высоконагруженную инфраструктуру](https://yandex.cloud/ru/events/1489?utm_source=docs&utm_medium=yandex&utm_campaign=infra&utm_content=vebinar&utm_term=cdns3)
