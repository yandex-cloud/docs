---
title: Домены и TLS-сертификаты в {{ mgl-full-name }}
description: Узнайте, как выбрать домен для инстанса {{ mgl-name }} и {{ GL }} Pages, какой сертификат подойдет для этих доменов и как его обновить.
alternate:
  - href: ru/managed-gitlab/concepts/domains-and-certificates.md
    type: text/markdown
    title: Markdown version
---

# Домены и TLS-сертификаты

При [создании инстанса](../operations/instance/instance-create.md) вы задаете его имя в домене `.gitlab.yandexcloud.net`, например `my-instance.gitlab.yandexcloud.net`. Для этого _стандартного домена_ {{ mgl-name }} автоматически создает DNS-записи, выпускает и продлевает TLS-сертификат {{ lets-encrypt }}.

Чтобы пользователи открывали {{ GL }} по привычному адресу, например `https://git.example.com`, [подключите свой домен и сертификат](../operations/instance/custom-domain.md). Это можно сделать при создании инстанса или позже.


## Как связаны домены инстанса {#domains}

Когда вы подключаете _свой домен_, стандартное имя инстанса сохраняется. В консоли управления оно называется **{{ ui-key.yacloud.gitlab.field_internal-domain }}**. У своего DNS-провайдера вы создаете [запись CNAME](../../dns/concepts/resource-record.md#cname), которая указывает на это имя. Например, для `git.example.com` значением записи будет `my-instance.gitlab.yandexcloud.net.`.

Браузер открывает инстанс по вашему адресу `git.example.com` и проверяет TLS-сертификат именно для этого имени. Поэтому одной записи в DNS недостаточно. Домен и сертификат нужно также указать в настройках инстанса.

После подключения своего домена используйте для доступа к {{ GL }} ваш адрес `https://git.example.com`. Сертификат для вашего домена не подходит для стандартного имени `my-instance.gitlab.yandexcloud.net`.


## Требования к сертификату {#certificate}

Для своего домена используйте действующий TLS-сертификат из {{ certificate-manager-full-name }}. Сертификат должен находиться в том же каталоге, что и инстанс, и иметь [статус](../../certificate-manager/concepts/index.md#statuses) `Issued`.

Для доступа к содержимому сертификата {{ mgl-name }} использует [сервисный аккаунт](../../iam/concepts/users/service-accounts.md) из того же облака, что и инстанс. Назначьте аккаунту роль [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) на выбранный сертификат в {{ certificate-manager-name }}. Сохраните [права доступа](../security/index.md#required-roles), пока инстанс использует этот сертификат.

Домен должен быть указан в поле Subject Alternative Name (SAN) сертификата явно или с помощью маски. Например, сертификат с маской `*.example.com` подходит для `git.example.com` и `pages.example.com`. Маска действует только на один уровень поддоменов и не распространяется на `example.com` или `pages.git.example.com`.


## Домен {{ GL }} Pages {#pages}

Если вы используете [{{ GL }} Pages](index.md#pages), укажите для сайтов отдельный домен, например `pages.example.com`. Один сертификат должен подходить для обоих имен — `git.example.com` и `pages.example.com`. Для каждого имени нужна своя запись `CNAME`. Обе записи указывают на стандартный домен инстанса.


## Обновление и замена сертификата {#renewal}

Порядок продления зависит от типа сертификата в {{ certificate-manager-name }}:

* Для [управляемого сертификата](../../certificate-manager/concepts/managed-certificate.md#renew) {{ certificate-manager-name }} запускает обновление автоматически. При необходимости [повторно подтвердите права на домены](../../certificate-manager/operations/managed/cert-update.md).
* Для [пользовательского сертификата](../../certificate-manager/concepts/imported-certificate.md#renew) получите новый сертификат в удостоверяющем центре и [загрузите новую версию](../../certificate-manager/operations/import/cert-update.md) до окончания срока действия текущей.

Если идентификатор сертификата остался прежним, повторно выбирать сертификат в настройках инстанса не нужно. {{ mgl-name }} периодически проверяет наличие новой версии сертификата и применяет ее автоматически. Если инстанс остановлен, сервис проверит версию при запуске.

Чтобы использовать сертификат с другим идентификатором, [выберите его в настройках инстанса](../operations/instance/custom-domain.md#configure-existing). Назначьте сервисному аккаунту роль [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) на новый сертификат в {{ certificate-manager-name }}. Если домен остался прежним, менять запись `CNAME` не нужно. После замены прежний сертификат остается в {{ certificate-manager-name }}.
