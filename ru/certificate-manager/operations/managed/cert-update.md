---
title: Как обновить управляемый сертификат в {{ certificate-manager-full-name }}
description: Повторно подтвердите права на домены для обновления управляемого сертификата в {{ certificate-manager-name }}.
alternate:
  - href: ru/certificate-manager/operations/managed/cert-update.md
    type: text/markdown
    title: Markdown version
---

# Обновить управляемый сертификат

{{ certificate-manager-name }} автоматически запускает [обновление управляемого сертификата](../../concepts/managed-certificate.md#renew) до окончания срока действия. Для Let's Encrypt процедура начинается за 30 дней до окончания срока действия. Статус сертификата изменится на `Renewing`.

Для Let's Encrypt повторная проверка не требует вашего участия, если выполнены условия автоматической проверки через [CNAME-записи](../../concepts/challenges.md#auto-cname), [{{ objstorage-name }}](../../concepts/challenges.md#auto-s3) или [перенаправление HTTP-запросов](../../concepts/challenges.md#auto-vs).

Для НУЦ Минцифры и для Let's Encrypt без автоматической проверки повторно подтвердите права на каждый домен. Сначала получите актуальные данные проверки одним из способов:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится сертификат.
  1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. Выберите сертификат в статусе `Renewing` и откройте вкладку **Обзор**.
  1. В блоке **{{ ui-key.yacloud.certificate-manager.overview.section_challenges }}** раскройте каждый домен и скопируйте данные DNS-записи или файла.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды для получения информации о сертификате:

     ```bash
     yc certificate-manager certificate get --help
     ```

  1. Получите информацию о сертификате вместе с данными проверки:

     ```bash
     yc certificate-manager certificate get \
       --id <идентификатор_сертификата> \
       --full
     ```

     Где:

     * `--id` — идентификатор сертификата. Вместо него можно указать имя сертификата в параметре `--name`.
     * `--full` — вывести данные активных проверок прав на домены. Для получения этих данных параметр необходим.

     В списке `challenges` найдите блок `dns_challenge` с типом, именем и значением DNS-записи или блок `http_challenge` с адресом и содержимым файла.

- API {#api}

    Чтобы получить актуальные данные проверки, воспользуйтесь методом REST API [get](../../api-ref/Certificate/get.md) для ресурса [Certificate](../../api-ref/Certificate/index.md) или вызовом gRPC API [CertificateService/Get](../../api-ref/grpc/Certificate/get.md).

    Передайте идентификатор сертификата и параметр `view` со значением `FULL`. Данные проверки будут возвращены в списке `challenges`.

{% endlist %}

Используйте полученные данные, чтобы [повторно подтвердить права на домены](cert-validate.md): обновите значение `TXT`-записи или разместите новый файл на веб-сервере. Для Let's Encrypt также можно настроить [проверку через CNAME](../../concepts/challenges.md#cname), если при создании сертификата выбран тип `DNS`.

После успешной проверки всех доменов сертификат обновится и перейдет в статус `Issued`. Ресурсы [интегрированных сервисов](../../concepts/services.md) получат новую версию автоматически. Если сертификат установлен на вашем сервере, [экспортируйте](cert-get-content.md) и установите новую версию самостоятельно.

Если сертификат перешел в статус `Renewal_failed`, до окончания срока его действия выполните [рекомендации для этого статуса](../../concepts/managed-certificate.md#renew), чтобы избежать перерыва в доступе к ресурсам.

{% note info %}

{% include [checking-domain-rights-cname](../../../_includes/certificate-manager/checking-domain-rights-cname.md) %}

{% endnote %}
