---
title: Начало работы с управляемыми сертификатами в {{ certificate-manager-full-name }}
description: Добавьте управляемый сертификат от Let's Encrypt или НУЦ Минцифры в {{ certificate-manager-name }} и настройте доступ по HTTPS к статическому сайту в {{ objstorage-name }}.
alternate:
  - href: ru/certificate-manager/quickstart/index.md
    type: text/markdown
    title: Markdown version
---

# Как начать работать с {{ certificate-manager-name }}

{{ certificate-manager-full-name }} позволяет получить TLS-сертификат у провайдера или загрузить собственный. TLS-сертификаты используют при установлении защищенных соединений, чтобы проверить подлинность сервера или клиента. Такие соединения защищают данные от чтения посторонними и подмены. Их используют для доступа к сайтам и API, а также для обмена данными между внутренними компонентами сервиса.

Полученный через сервис сертификат называется [управляемым](../concepts/managed-certificate.md): {{ certificate-manager-name }} запрашивает его выпуск и обновление у провайдера, а вы при необходимости подтверждаете права на домен. Загруженный сертификат называется [пользовательским](../concepts/imported-certificate.md): вы самостоятельно следите за сроком его действия и обновляете его.

В этой инструкции вы разместите тестовую страницу из примера или файлы своего статического сайта в {{ objstorage-full-name }}, получите управляемый сертификат от [Let's Encrypt](https://letsencrypt.org/) или [НУЦ Минцифры](https://nuc.voskhod.ru/) и настроите [доступ к сайту по HTTPS](../../storage/operations/hosting/certificate.md).

{% note info %}

Для выполнения инструкции понадобятся домен не ниже третьего уровня и доступ к управлению его DNS-записями. Имя такого домена состоит как минимум из трех частей, разделенных точками. Например, `www.example.com`. Регистрация домена в инструкцию не входит.

{% endnote %}

## Подготовка к работе {#before-you-begin}

На этом этапе вы подготовите облако к работе, разместите файлы сайта в бакете {{ objstorage-name }} и настроите домен для доступа к сайту.

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. Войдите в [консоль управления]({{ link-console-main }}). Если вы впервые работаете с {{ yandex-cloud }}, [пройдите регистрацию и создайте облако](../../console/quickstart/console.md).

    1. В сервисе [{{ billing-name }}]({{ link-console-billing }}) убедитесь, что к вашему облаку привязан платежный аккаунт в статусе `ACTIVE` или `TRIAL_ACTIVE`.

       Если аккаунта нет, [создайте его](../../billing/quickstart/index.md). При необходимости [привяжите облако к платежному аккаунту](../../billing/operations/pin-cloud.md).

    1. Подготовьте публичный бакет в {{ objstorage-name }} с тем же именем, что и домен. Если бакета нет, создайте его:

        1. В [консоли управления]({{ link-console-main }}) выберите каталог для [бакета](../../storage/concepts/bucket.md). Например, каталог `default`, который создается автоматически при первом входе в консоль.
        1. [Перейдите]({{ link-console-main }}/link/storage) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_storage }}**.
        1. Нажмите кнопку **{{ ui-key.yacloud.storage.buckets.button_create }}**.
        1. Введите имя бакета, в точности совпадающее с именем домена, например `www.example.com`.
        1. В полях **{{ ui-key.yacloud.storage.bucket.settings.field_access-read }}** и **{{ ui-key.yacloud.storage.bucket.settings.field_access-list }}** выберите `{{ ui-key.yacloud.storage.bucket.settings.access_value_public }}`.
        1. В качестве [класса хранилища](../../storage/concepts/storage-class.md) по умолчанию выберите стандартное хранилище. Оно подходит для файлов сайта, к которым часто обращаются.
        1. Нажмите кнопку **{{ ui-key.yacloud.storage.buckets.create.button_create }}**.

       Для существующего бакета [проверьте публичный доступ](../../storage/operations/buckets/bucket-availability.md) к объектам и их списку.

    1. Если у вас нет своего сайта, создайте на компьютере файл `index.html` в кодировке UTF-8 с содержимым:

        ```html
        <!doctype html>
        <html lang="ru">
        <head>
          <meta charset="utf-8">
          <title>Тестовый сайт</title>
        </head>
        <body>
          <h1>Тестовый сайт</h1>
          <p>Страница для проверки доступа по HTTPS.</p>
        </body>
        </html>
        ```

    1. Загрузите созданный `index.html` или файлы вашего статического сайта в бакет:

        1. Откройте бакет с именем домена и перейдите на вкладку **{{ ui-key.yacloud.storage.bucket.switch_files }}**.
        1. Нажмите **{{ ui-key.yacloud.storage.bucket.button_empty-create }}**. Если в бакете уже есть объекты, нажмите **{{ ui-key.yacloud.storage.bucket.button_upload }}**.
        1. Выберите файл `index.html` или файлы из корневой папки вашего сайта и нажмите **Открыть**.
        1. Нажмите кнопку **{{ ui-key.yacloud.storage.button_upload }}**.

       Файл главной страницы разместите в корне бакета. Если у сайта есть папки, создайте их в бакете и загрузите в них файлы, сохранив структуру сайта.

    1. [Настройте](../../storage/operations/hosting/setup.md) хостинг в бакете:

        1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится бакет.
        1. [Перейдите]({{ link-console-main }}/link/storage) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_storage }}**.
        1. На вкладке ![box](../../_assets/console-icons/box.svg) **{{ ui-key.yacloud.storage.switch_buckets }}** нажмите на бакет с именем домена.
        1. На панели слева выберите ![wrench](../../_assets/console-icons/wrench.svg) **{{ ui-key.yacloud.storage.bucket.switch_settings }}**.
        1. Откройте вкладку **{{ ui-key.yacloud.storage.bucket.switch_website }}**.
        1. Выберите режим `{{ ui-key.yacloud.storage.bucket.website.switch_hosting }}` и в поле **{{ ui-key.yacloud.storage.bucket.website.field_index }}** укажите `index.html` или имя файла главной страницы вашего сайта.
        1. Нажмите кнопку **{{ ui-key.yacloud.storage.bucket.website.button_save }}**.

    1. [Настройте](../../storage/operations/hosting/own-domain.md) алиас для бакета у своего провайдера [DNS](../../glossary/dns.md) или на собственном DNS-сервере.

        Алиас — это DNS-запись типа `CNAME`, которая связывает ваш домен с адресом сайта в бакете. Она позволяет открывать сайт по вашему домену.

        Например, для домена `www.example.com` необходимо добавить запись:

        ```text
        www.example.com CNAME www.example.com.{{ s3-web-host }}
        ```

        Дождитесь обновления DNS-записей и проверьте, что сайт открывается по адресу `http://www.example.com`, заменив домен на свой.

{% endlist %}

## Создание запроса на получение сертификата {#request-certificate}

Запрос — это заявка на выпуск сертификата для вашего домена. {{ certificate-manager-name }} передаст ее выбранному провайдеру, который выпустит сертификат после проверки прав на домен.

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится бакет.
    1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
    1. Нажмите **{{ ui-key.yacloud.certificate-manager.button_empty-action }}** и выберите **Управляемый сертификат**.
    1. Введите имя сертификата, например `example-com-cert`.
    1. В поле **Провайдер** выберите **Let's Encrypt** или **НУЦ Минцифры**.

       Сертификаты НУЦ поддерживаются в Яндекс Браузере без дополнительной настройки. В других браузерах может потребоваться [установка сертификатов НУЦ](../concepts/managed-certificate.md#browser-support).

    1. В поле **{{ ui-key.yacloud.certificate-manager.request.field_domains }}** укажите домен сайта, например `www.example.com`.
    1. Выберите [тип проверки](../concepts/challenges.md) прав на домен `{{ ui-key.yacloud.certificate-manager.request.challenge-type_label_http }}`.
    1. Нажмите кнопку **{{ ui-key.yacloud.certificate-manager.request.button_request }}**.

{% endlist %}

## Прохождение проверки прав на домен {#validate}

Проверка подтверждает, что вы управляете доменом. Она нужна, чтобы сертификат для вашего домена не получил посторонний. В этом сценарии вы разместите в бакете проверочный файл, а провайдер проверит его содержимое по HTTP на вашем домене.

### Создание файла для проверки {#create-file}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. Выберите в списке нужный сертификат со статусом `Validating` и нажмите на него.
  1. В блоке **{{ ui-key.yacloud.certificate-manager.overview.section_challenges }}**:

      1. Скопируйте ссылку из поля **{{ ui-key.yacloud.certificate-manager.overview.challenge_label_http-url }}**. Последняя часть ссылки после `/` — имя проверочного файла, например `rG1Mm1bJ...`.
      1. Создайте на компьютере файл с этим именем без расширения. Скопируйте в него значение поля **{{ ui-key.yacloud.certificate-manager.overview.challenge_label_http-content }}** и сохраните файл.

{% endlist %}

### Загрузка файла и проверка {#upload-and-check}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storage) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_storage }}**.
  1. На вкладке ![box](../../_assets/console-icons/box.svg) **{{ ui-key.yacloud.storage.switch_buckets }}** нажмите на бакет с именем домена.
  1. Нажмите ![folder](../../_assets/console-icons/folder.svg) **{{ ui-key.yacloud.storage.bucket.button_create }}** и создайте папку `.well-known`.
  1. В `.well-known` создайте папку `acme-challenge`.
  1. В `acme-challenge` нажмите ![arrow](../../_assets/console-icons/arrow-up-from-line.svg) **{{ ui-key.yacloud.storage.button_upload }}**.
  1. В открывшемся окне выберите созданный проверочный файл и нажмите **Открыть**.
  1. Нажмите кнопку **{{ ui-key.yacloud.storage.button_upload }}**.
  1. Дождитесь изменения статуса сертификата на `Issued`.

     Чтобы посмотреть ход проверки, откройте страницу сертификата и напротив поля **{{ ui-key.yacloud.certificate-manager.overview.general_label_validation }}** нажмите ![receipt](../../_assets/console-icons/receipt.svg) **{{ ui-key.yacloud.certificate-manager.overview.button_validation_show-logs }}**.

  1. Перейдите в папку `acme-challenge`.
  1. Нажмите ![image](../../_assets/options.svg) справа от файла и выберите ![trash](../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.
  1. Подтвердите удаление.

- AWS CLI {#cli}

  1. Установите и настройте AWS CLI по [инструкции](../../storage/tools/aws-cli.md#before-you-begin).
  1. Загрузите файл в бакет так, чтобы он располагался в папке `.well-known/acme-challenge`:

      ```bash
      aws --endpoint-url=https://{{ s3-storage-host }} \
        s3 cp <имя_файла> s3://<имя_бакета>/.well-known/acme-challenge/<имя_файла>
      ```

  1. Дождитесь изменения статуса сертификата на `Issued`.
  1. Удалите созданный файл из бакета:

      ```bash
      aws --endpoint-url=https://{{ s3-storage-host }} \
         s3 rm s3://<имя_бакета>/.well-known/acme-challenge/<имя_файла>
      ```

{% endlist %}

{% note warning %}

{{ certificate-manager-name }} автоматически запускает [обновление сертификата](../concepts/managed-certificate.md#renew), но проверка прав на домен может потребовать вашего участия. Для Let's Encrypt в этом сценарии проверка [проходит автоматически](../concepts/challenges.md#auto-s3), пока домен указывает на бакет, а сертификат подключен к нему для HTTPS.

{% endnote %}

## Настройка доступа по HTTPS к статическому сайту {#hosting-certificate}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/storage) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_storage }}**.
    1. На вкладке ![box](../../_assets/console-icons/box.svg) **{{ ui-key.yacloud.storage.switch_buckets }}** нажмите на бакет с именем домена.
    1. Перейдите на вкладку **{{ ui-key.yacloud.storage.bucket.switch_security }}**.
    1. Выберите раздел **{{ ui-key.yacloud.storage.bucket.switch_https }}**.
    1. Нажмите кнопку **{{ ui-key.yacloud.storage.bucket.https.button_action-configure }}**.
    1. В поле **{{ ui-key.yacloud.storage.bucket.https.field_source }}** выберите `{{ ui-key.yacloud.storage.bucket.https.value_method-certificate-manager }}`.
    1. В поле **{{ ui-key.yacloud.storage.bucket.https.field_certificate-manager }}** выберите сертификат в появившемся списке.
    1. Нажмите кнопку **{{ ui-key.yacloud.storage.bucket.https.button_save }}**.

       Доступ по HTTPS появится в течение 30 минут.

    1. Откройте в браузере адрес `https://<ваш_домен>`, например `https://www.example.com`. Убедитесь, что отображается ваш сайт. Если вы использовали пример `index.html`, на странице будет заголовок «Тестовый сайт».

{% endlist %}

## Результат {#result}

Теперь ваш сайт в {{ objstorage-name }} доступен по HTTPS на собственном домене. Для защиты соединения используется управляемый сертификат из {{ certificate-manager-name }}.

Сертификаты из {{ certificate-manager-name }} можно использовать и в других сценариях:

* [{{ alb-name }}](../concepts/services.md#alb) — доступ по HTTPS к приложениям через балансировщик нагрузки.
* [{{ api-gw-name }}](../concepts/services.md#api-gw) — доступ к API по HTTPS на собственном домене.
* [{{ cdn-name }}](../concepts/services.md#cdn) — доставка файлов сайта по HTTPS через распределенную сеть серверов.

#### Полезные ссылки {#see-also}

* [{#T}](../concepts/managed-certificate.md)
* [{#T}](../concepts/challenges.md)
* [{#T}](../../storage/operations/hosting/certificate.md)
* [{#T}](../../architecture/static-website-in-yc.md)
