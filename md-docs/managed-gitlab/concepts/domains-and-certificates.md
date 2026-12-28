[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for GitLab](../index.md) > [Концепции](index.md) > Домены и TLS-сертификаты

# Домены и TLS-сертификаты

При [создании инстанса](../operations/instance/instance-create.md) вы задаете его имя в домене `.gitlab.yandexcloud.net`, например `my-instance.gitlab.yandexcloud.net`. Для этого _стандартного домена_ Managed Service for GitLab автоматически создает DNS-записи, выпускает и продлевает TLS-сертификат Let's Encrypt®.

Чтобы пользователи открывали GitLab по привычному адресу, например `https://git.example.com`, [подключите свой домен и сертификат](../operations/instance/custom-domain.md). Это можно сделать при создании инстанса или позже.


## Как связаны домены инстанса {#domains}

Когда вы подключаете _свой домен_, стандартное имя инстанса сохраняется. В консоли управления оно называется **Внутренний домен**. У своего DNS-провайдера вы создаете [запись CNAME](../../dns/concepts/resource-record.md#cname), которая указывает на это имя. Например, для `git.example.com` значением записи будет `my-instance.gitlab.yandexcloud.net.`.

Браузер открывает инстанс по вашему адресу `git.example.com` и проверяет TLS-сертификат именно для этого имени. Поэтому одной записи в DNS недостаточно. Домен и сертификат нужно также указать в настройках инстанса.

После подключения своего домена используйте для доступа к GitLab ваш адрес `https://git.example.com`. Сертификат для вашего домена не подходит для стандартного имени `my-instance.gitlab.yandexcloud.net`.


## Требования к сертификату {#certificate}

Для своего домена используйте действующий TLS-сертификат из Yandex Certificate Manager. Сертификат должен находиться в том же каталоге, что и инстанс, и иметь [статус](../../certificate-manager/concepts/index.md#statuses) `Issued`.

Для доступа к содержимому сертификата Managed Service for GitLab использует [сервисный аккаунт](../../iam/concepts/users/service-accounts.md) из того же облака, что и инстанс. Назначьте аккаунту роль [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) на выбранный сертификат в Certificate Manager. Сохраните [права доступа](../security/index.md#required-roles), пока инстанс использует этот сертификат.

Домен должен быть указан в поле Subject Alternative Name (SAN) сертификата явно или с помощью маски. Например, сертификат с маской `*.example.com` подходит для `git.example.com` и `pages.example.com`. Маска действует только на один уровень поддоменов и не распространяется на `example.com` или `pages.git.example.com`.


## Домен GitLab Pages {#pages}

Если вы используете [GitLab Pages](index.md#pages), укажите для сайтов отдельный домен, например `pages.example.com`. Один сертификат должен подходить для обоих имен — `git.example.com` и `pages.example.com`. Для каждого имени нужна своя запись `CNAME`. Обе записи указывают на стандартный домен инстанса.


## Обновление и замена сертификата {#renewal}

Порядок продления зависит от типа сертификата в Certificate Manager:

* Для [управляемого сертификата](../../certificate-manager/concepts/managed-certificate.md#renew) Certificate Manager запускает обновление автоматически. При необходимости [повторно подтвердите права на домены](../../certificate-manager/operations/managed/cert-update.md).
* Для [пользовательского сертификата](../../certificate-manager/concepts/imported-certificate.md#renew) получите новый сертификат в удостоверяющем центре и [загрузите новую версию](../../certificate-manager/operations/import/cert-update.md) до окончания срока действия текущей.

Если идентификатор сертификата остался прежним, повторно выбирать сертификат в настройках инстанса не нужно. Managed Service for GitLab периодически проверяет наличие новой версии сертификата и применяет ее автоматически. Если инстанс остановлен, сервис проверит версию при запуске.

Чтобы использовать сертификат с другим идентификатором, [выберите его в настройках инстанса](../operations/instance/custom-domain.md#configure-existing). Назначьте сервисному аккаунту роль [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) на новый сертификат в Certificate Manager. Если домен остался прежним, менять запись `CNAME` не нужно. После замены прежний сертификат остается в Certificate Manager.