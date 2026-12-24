---
title: Как добавить домен в {{ sws-full-name }}
description: Следуя данной инструкции, вы сможете добавить свой домен для защиты в {{ sws-full-name }}.
alternate:
  - href: ru/smartwebsecurity/operations/domain-create.md
    type: text/markdown
    title: Markdown version
---

# Добавить домен

Если у вас еще нет прокси-сервера, [создайте его](proxy-create.md) и дождитесь статуса `Active`.

Для добавления домена вам понадобятся следующие данные и права доступа.

* Доменное имя веб-приложения, например `example.com`, и доступ к управлению DNS-записями домена.
* IP-адрес и порт каждого целевого ресурса — сервера, на котором работает веб-приложение.
* Для HTTPS-соединения между пользователями и прокси-сервером — TLS-сертификат для домена. Если сертификата еще нет, запросите управляемый сертификат при добавлении домена. Для загрузки пользовательского сертификата подготовьте сертификат и приватный ключ в формате PEM. Поддерживаются сертификаты с ключами RSA-2048 и RSA-4096.
* Собственный корневой сертификат в формате PEM, если он нужен для проверки цепочки сертификатов целевого ресурса при подключении по HTTPS. Домен с таким сертификатом в настройках целевого ресурса [нельзя подключить к приложению SolidWall WAF](../concepts/solidwall-waf.md#requirements).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. На панели слева выберите ![domain-protection-icon](../../_assets/smartwebsecurity/domain-protection-icon.svg) **{{ ui-key.yacloud.smart-web-security.label_domain-protection }}** и выберите прокси-сервер, для которого нужно добавить домен.
  1. Перейдите на вкладку **{{ ui-key.yacloud.smart-web-security.label_domain-protection-domains }}** и нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServer.Domains.createDomain_49MGX }}**.
  1. Введите адрес домена, на котором находится ваше веб-приложение.

      Вы можете добавить [wildcard-домен](https://en.wikipedia.org/wiki/Wildcard_DNS_record), например `*.example.com`. В этом случае будут обрабатываться запросы ко всем поддоменам указанного домена.

  1. (Опционально) Введите описание домена.
  1. Нажмите **{{ ui-key.yacloud.common.continue }}**.

  1. Настройте соединение с пользователями в блоке **{{ ui-key.yacloud.smart-web-security.DomainForm.userConnection_pZ2Fo }}**.

      1. Выберите вариант в поле **{{ ui-key.yacloud.smart-web-security.DomainForm.protocol_pZ2Fo }}**.

          * `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsAndHttp_bpVzd }}` — подключение по HTTPS и HTTP. Этот вариант подходит, например, для перехода с HTTP на HTTPS. По умолчанию прокси-сервер перенаправляет HTTP-запросы на HTTPS. Чтобы принимать запросы по HTTP без перенаправления, снимите флажок **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.redirectHttpToHttps_kuxH2 }}**.
          * `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.https_qWPJb }}` — зашифрованное соединение HTTPS.
          * `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.http_4Dbmc }}` — незашифрованное соединение. Рекомендуем использовать этот вариант только в тестовых целях. Прокси-сервер принимает запросы HTTP/1.1 и отклоняет запросы HTTP/1.0 и HTTP/2.

      1. (Опционально) Разверните блок **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.connectionSettings_7Q85M }}** и измените параметры соединения.

          * **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpPort_awmHv }}** — порт для HTTP, по умолчанию `80`. Поле доступно для вариантов `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsAndHttp_bpVzd }}` и `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.http_4Dbmc }}`.
          * **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsPort_1CDMV }}** — порт для HTTPS, по умолчанию `443`. Поле доступно для вариантов `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsAndHttp_bpVzd }}` и `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.https_qWPJb }}`.
          * **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsVersion_1CDMV }}** — версия HTTP для входящих HTTPS-соединений. Поле доступно для вариантов `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsAndHttp_bpVzd }}` и `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.https_qWPJb }}`.

          Выберите версию HTTPS с учетом того, какие запросы отправляют клиенты.

          #|
          || **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsVersion_1CDMV }}** | **По HTTPS** | **По HTTP без TLS** в режиме `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsAndHttp_bpVzd }}` ||
          || `HTTP/1.1` (по умолчанию) | Принимает HTTP/1.0 и HTTP/1.1, отклоняет HTTP/2. | Принимает только HTTP/1.1. ||
          || `HTTP/2` | Принимает HTTP/1.1 и HTTP/2, отклоняет HTTP/1.0. | Принимает только HTTP/1.1. ||
          |#

          {% note warning %}

          Для поддержки HTTP/1.0 используйте HTTPS и выберите `HTTP/1.1` в поле **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsVersion_1CDMV }}**. При подключении по HTTP без TLS прокси-сервер отклоняет запросы HTTP/1.0 независимо от выбранной версии.

          {% endnote %}

          {% note info %}

          Версию протокола между прокси-сервером и целевым ресурсом выберите отдельно в блоке **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.connectTargetResources_1mGNK }}** на шаге **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.targetResources_hqBQm }}**.

          {% endnote %}

  1. Если вы выбрали `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.https_qWPJb }}` или `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.httpsAndHttp_bpVzd }}`, в блоке **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.certificateSectionTitle_eZzMT }}** выберите сертификат домена.

      Если сертификата нет в [{{ certificate-manager-name }}](../../certificate-manager/index.yaml), загрузите свой сертификат или запросите выпуск управляемого сертификата.

      {% cut "Загрузить свой TLS-сертификат" %}

      1. Нажмите **{{ ui-key.yacloud.common.create }}** и выберите **{{ ui-key.yacloud.certificate-manager.CertificateField.userCertificate_bChXn }}**.
      1. Введите имя сертификата.
      1. (Опционально) Измените описание сертификата.
      1. Снимите или установите флажок **{{ ui-key.yacloud.common.deletion-protection }}**.
      1. (Опционально) Добавьте метки.
      1. Добавьте сертификат, цепочку промежуточных сертификатов при наличии и приватный ключ. Вставьте данные в формате PEM или загрузите файлы.
      1. Нажмите **{{ ui-key.yacloud.certificate-manager.CertificateImportDialog.createCertificate_x7Ww3 }}**.
      1. Выберите загруженный сертификат в форме добавления домена.

      {% endcut %}

      {% cut "Запросить управляемый сертификат" %}

      1. Нажмите **{{ ui-key.yacloud.common.create }}** и выберите **Управляемый сертификат**.
      1. Введите имя сертификата.
      1. (Опционально) Измените описание сертификата.
      1. Снимите или установите флажок **{{ ui-key.yacloud.common.deletion-protection }}**.
      1. (Опционально) Добавьте метки.
      1. Если в форме есть поле **Провайдер**, выберите **Let's Encrypt** или **НУЦ Минцифры**.
      1. (Опционально) Для Let's Encrypt установите флажок **Wildcard-сертификат**, чтобы включить в сертификат поддомены. Для НУЦ Минцифры поддерживаются сертификаты для одного домена без маски на поддомены.
      1. Нажмите **{{ ui-key.yacloud.certificate-manager.RequstCertificateDialog.createCertificate_b5eZg }}**.
      1. [Подтвердите права на домен](../../certificate-manager/operations/managed/cert-validate.md). Пока идет проверка, у сертификата статус `Validating`. Тип записи для публичной DNS-зоны домена зависит от провайдера.

          * Для Let's Encrypt добавьте [CNAME-запись](../../certificate-manager/concepts/challenges.md#cname) с именем и значением из блока **{{ ui-key.yacloud.certificate-manager.CertificateChallengeCard.alertDomainValidationTitle_tssmq }}**. Чтобы посмотреть ход проверки, нажмите **{{ ui-key.yacloud.certificate-manager.overview.button_validation_show-logs }}** в этом блоке.
          * Для НУЦ Минцифры откройте страницу сертификата в {{ certificate-manager-name }} и добавьте TXT-запись с именем и значением из данных проверки.

      1. Дождитесь статуса `Issued`. При необходимости обновите список сертификатов в форме добавления домена и выберите выпущенный сертификат.

      {% endcut %}

  1. Нажмите **{{ ui-key.yacloud.common.continue }}**.
  1. В блоке **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.targetResources_hqBQm }}** задайте настройки целевых ресурсов:

      1. Введите IP-адрес сервера и порт, на котором работает ваше веб-приложение.
      1. (Опционально) Введите комментарий для сервера.
      1. (Опционально) Нажмите **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.addResource_qyJWd }}**, чтобы добавить подключения к дополнительным целевым ресурсам.
      1. (Опционально) Разверните блок **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.connectTargetResources_1mGNK }}**, чтобы задать дополнительные настройки подключения:

          * В поле **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.protocol_q33c8 }}** выберите протокол подключения: `HTTPS` или `HTTP`.
          * (Опционально) Если вы выбрали `HTTPS`, в поле **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.sni_mHMUX }}** укажите доменное имя целевого ресурса, например `origin.example.com`. По имени в расширении [SNI](https://ru.wikipedia.org/wiki/Server_Name_Indication) сервер выбирает TLS-сертификат для нужного домена.
          * Если для HTTPS-соединения с целевым ресурсом нужен собственный корневой сертификат, добавьте его в формате PEM в поле **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.rootCertificate_n2T65 }}**. Домен с заполненным полем нельзя подключить к приложению SolidWall WAF.
          * В поле **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.httpVersion_dssVc }}** выберите `HTTP/2` или `HTTP/1.1`.

  1. Нажмите **{{ ui-key.yacloud.smart-web-security.CreateDomain.createDomain_b2Ykj }}**.

{% endlist %}

После добавления домена настройте защиту и направьте трафик через прокси-сервер.

1. [Подключите к домену](host-connect.md#domain) профиль безопасности. Если у вас еще нет профиля, [создайте его](profile-create.md).
1. [Настройте инфраструктуру](setup-infrastructure.md). В публичной DNS-зоне домена укажите в A-записи публичный IPv4-адрес прокси-сервера. Ограничьте доступ к веб-приложению, чтобы запросы не поступали в обход прокси-сервера.
1. [Проверьте доступность целевых ресурсов](validate-availability.md). Убедитесь, что у каждого ресурса статус **{{ ui-key.yacloud.smart-web-security.DomainTargetStateStatus.statusHealthy_5F2ks }}**.

#### Полезные ссылки {#see-also}

* [{#T}](proxy-create.md)
* [{#T}](profile-create.md)
* [{#T}](setup-infrastructure.md)
* [{#T}](validate-availability.md)
* [{#T}](host-connect.md)
