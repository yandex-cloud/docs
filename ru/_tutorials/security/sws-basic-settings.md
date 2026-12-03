---
title: Первичная настройка защиты в {{ sws-name }}
description: Руководство помогает с нуля настроить защиту вашего сервиса с помощью {{ sws-full-name }}.
---

# Базовая настройка защиты в {{ sws-name }}

[{{ sws-name }}](../../smartwebsecurity/concepts/index.md) (SWS) защищает веб-ресурсы от интернет-угроз, фильтруя вредоносный трафик.

В этом руководстве вы настроите защиту веб-ресурса с помощью профиля безопасности — центрального элемента SWS. Для индивидуальной настройки защиты к профилю можно подключить несколько инструментов:

* базовые правила для простой фильтрации;
* правила Smart Protection для защиты от DDoS-атак на уровне L7;
* [{{ captcha-name }}](../../smartcaptcha/) для защиты от ботов;
* Web Application Firewall (Cloud WAF) для защиты от эксплуатации уязвимостей;
* Advanced Rate Limiter (ARL) для ограничения количества запросов.

Рекомендуем настраивать инструменты последовательно, начиная с базовых правил и Smart Protection. Каждый инструмент настраивается поэтапно: добавление правил, проверка в реальных условиях и корректировка. Это позволит быстро включить защиту и упростить отслеживание и корректировку правил.

Для проверки и корректировки правил нужен реальный трафик веб-приложения. Поэтому перед началом работы убедитесь, что у вас есть настроенный веб-ресурс в {{ yandex-cloud }} или в другой инфраструктуре.

## Порядок работы {#steps}

1. Подключение ресурсов к {{ yandex-cloud }}:
   1. [Подготовьте облако к работе](#before-you-begin)
   1. [Создайте защищаемый ресурс](#resource-create) (домен).
   
       Настройка других ресурсов: [Создание L7-балансировщика с профилем безопасности](../../smartwebsecurity/tutorials/balancer-with-sws-profile/index.md) и [Интеграция API-шлюза с {{ sws-name }}](../../api-gateway/tutorials/api-gw-sws-integration.md).

1. [Настройте защиту от DDoS и ботов](#antiddos-antibot-protection):

   1. [Создайте профиль безопасности](#security-profile-create)
   1. [Настройте фильтрацию по спискам адресов](#list-filters)
   1. (Опционально) [Настройте фильтрацию по регионам](#region-filters)
   1. [Настройте разрешающее правило для капчи](#captcha-rule)
   1. [Проверьте порядок выполнения правил](#rules-execution-order)
   1. [Подключите профиль безопасности к ресурсам](#profile-connect)
   1. [Проверьте профиль безопасности в режиме логирования](#test-sp-rules)
   1. [Проверьте профиль безопасности в реальном режиме](#check-sp-rules)

1. [Настройте ограничение нагрузки](#rate-limiter):

   1. [Создайте профиль ARL](#arl-create)
   1. [Настройте правила ARL](#arl-configure-rules)
   1. [Добавьте профиль ARL к профилю безопасности](#arl-add-to-profile)
   1. [Проверьте работу правил ARL](#test-arl-rules)

1. (Опционально) [Настройте Web Application Firewall](#firewall)

   1. [Создайте профиль Cloud WAF](#waf-create)
   1. [Настройте набор правил Yandex Ruleset](#waf-configure-rules)
   1. [Создайте правило-исключение](#create-exclusion)
   1. [Добавьте профиль Cloud WAF к профилю безопасности](#waf-add-to-profile)
   1. [Проверьте работу правил WAF](#test-waf-rules)

## Необходимые платные ресурсы {#paid-resources}

* [Плата за количество запросов](../../smartwebsecurity/pricing.md) в сервис {{ sws-name }}.
* Плата за инфраструктуру [{{ alb-name }}](../../application-load-balancer/pricing.md) или [{{ api-gw-name }}](../../api-gateway/pricing.md) при ее использовании.
* Плата за ресурсы [прокси-сервера](../../smartwebsecurity/pricing.md) при использовании [доменов](../../smartwebsecurity/concepts/domain-protect.md).
* [Плата за запись и хранение логов](../../monium/pricing.md) в {{ monium-logs-name }}.

## Подготовьте облако к работе {#before-you-begin}

{% include [before-you-begin](../../_tutorials/_tutorials_includes/before-you-begin.md) %}

## Создайте защищаемый ресурс {#resource-create}

Профиль безопасности можно подключить к разным типам ресурсов:

* [Домен](*domain) — для защиты сайта или веб-приложения в {{ yandex-cloud }}, в вашей инфраструктуре или на другом хостинге. {{ sws-name }} предоставляет [прокси-сервер](*proxy-server), который балансирует нагрузку, анализирует и маршрутизирует запросы.

  Рекомендуем подключать ресурс по доменному имени. В этом разделе описана настройка такого подключения.

* [Виртуальный хост](../../application-load-balancer/concepts/http-router.md#virtual-host) или [Ingress-контроллер](../../application-load-balancer/tools/k8s-ingress-controller/index.md#smart-web-security) — для защиты ресурсов, использующих {{ alb-full-name }}. Балансировщик равномерно распределяет входящий трафик между узлами, что помогает избежать перегрузки и повысить отказоустойчивость.

  [Создание L7-балансировщика с профилем безопасности](../../smartwebsecurity/tutorials/balancer-with-sws-profile/index.md).

* API-шлюз [{{ api-gw-name }}](../../api-gateway/concepts/index.md) — для защиты API приложений. Шлюз служит единой точкой входа для API различных сервисов и позволяет управлять запросами, маршрутизацией и аутентификацией.

  [Интеграция API-шлюза с {{ sws-name }}](../../api-gateway/tutorials/api-gw-sws-integration.md).

{% include [preview-domain](../../_includes/smartwebsecurity/preview-domain.md)%}

### Подготовьте данные о ресурсе {#domain-info}

Для подключения домена понадобятся:

* Адрес домена, на котором работает веб-приложение. У вас должен быть доступ к кабинету управления доменом, чтобы изменить A-запись.
* IP-адрес сервера, порт и протокол, на котором работает веб-приложение.
* Для HTTPS — действующий TLS-сертификат для этого домена и соответствующий ему приватный ключ в формате [PEM](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail). Поддерживаются сертификаты с ключами RSA-2048 и RSA-4096.

### Создайте прокси-сервер {#create-proxy}

При создании прокси-сервера для домена автоматически включается [Network Protection](../../smartwebsecurity/concepts/network-protection.md) — защита от DDoS-атак на уровнях L3–L4.

На прокси-сервере установлено ограничение MTU для всех пакетов — 1 450 байт.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Убедитесь, что вам [назначены](../../iam/operations/roles/grant.md#cloud-or-folder) роли [smart-web-security.admin](../../smartwebsecurity/security/index.md#smart-web-security-admin), [resource-manager.admin](../../resource-manager/security/index.md#resource-manager-admin) и [iam.serviceAccounts.admin](../../iam/security/index.md#iam-serviceAccounts-admin) на [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором вы создаете прокси-сервер.
  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. На панели слева выберите ![domain-protection-icon](../../_assets/smartwebsecurity/domain-protection-icon.svg) **{{ ui-key.yacloud.smart-web-security.label_domain-protection }}**.
  1. Нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServers.createProxyServer_jatYQ }}**.
  1. Введите произвольное имя для прокси-сервера, например, `test-proxy`.
  1. (Опционально) Включите **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.swith-enable-logging_e42nT }}**. Логи будут записываться в {{ monium-logs-name }} в [проект каталога](*monium-folder-project) с прокси-сервером.

     Чтобы уменьшить объем логов, настройте правило отбрасывания:

     1. В блоке **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.discard-rules-title_xn6cP }}** нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.add-rule_fnmLk }}**.
     1. Выберите HTTP-коды или классы HTTP-кодов и укажите, какую долю логов отбрасывать.

  1. Нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServerFormCreate.createServer_sycVk }}**.

      {% include [after-proxy-create](../../_includes/smartwebsecurity/after-proxy-create.md) %}

{% endlist %}

### Добавьте домен {#add-domain}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите на вкладку **{{ ui-key.yacloud.smart-web-security.label_domain-protection-domains }}** и нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServer.Domains.createDomain_49MGX }}**.
  1. Введите адрес домена, на котором находится ваше веб-приложение, например, `example.com`.
  1. Нажмите **{{ ui-key.yacloud.common.continue }}**.
  1. Выберите тип соединения, которое используется в вашем приложении. Рекомендуем выбрать защищенный протокол `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.https_qWPJb }}`.
  1. Если вы используете сервис [{{ certificate-manager-name }}](../../certificate-manager/) и добавляли в него сертификат вашего домена, выберите его из списка.
  1. Если вы не используете {{ certificate-manager-name }}, нажмите **{{ ui-key.yacloud.common.create }}** → **{{ ui-key.yacloud.certificate-manager.CertificateField.userCertificate_bChXn }}**.
     1. Введите произвольное имя сертификата.
     1. Скопируйте или загрузите файлом приватный ключ, сертификат и цепочку промежуточных сертификатов в формате PEM.
     1. Нажмите **{{ ui-key.yacloud.certificate-manager.CertificateImportDialog.createCertificate_x7Ww3 }}**.
  1. Нажмите **{{ ui-key.yacloud.common.continue }}**.

  1. В блоке **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.targetResources_hqBQm }}** задайте настройки целевых ресурсов:
     1. IP-адрес и порт, на котором работает ваше веб-приложение.
     1. (Опционально) Разверните блок **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.connectTargetResources_1mGNK }}**, чтобы выбрать протокол, на котором работает ваше веб-приложение.
  1. Нажмите **{{ ui-key.yacloud.smart-web-security.CreateDomain.createDomain_b2Ykj }}**.

  После создания домена откроется страница обзора параметров домена. В разделе **{{ ui-key.yacloud.smart-web-security.Domain.Overview.howToActivateProtection_dK3yy }}** скопируйте IP-адрес прокси-сервера, он потребуется на следующем шаге.

{% endlist %}

### Настройте вашу инфраструктуру {#infrastructure-settings}

1. {% include [create-proxy-a-record](../../_includes/smartwebsecurity/create-proxy-a-record.md) %}
1. {% include [limit-traffic-to-yc](../../_includes/smartwebsecurity/limit-traffic-to-yc.md) %}

### Проверьте статус вашего ресурса {#check-status}

{% list tabs group=instructions %}

- Консоль управления {#console}

  {% include [validate-resource-stats](../../_includes/smartwebsecurity/validate-resource-stats.md) %}

{% endlist %}

## Настройте защиту от DDoS и ботов {#antiddos-antibot-protection}

### Создайте профиль безопасности {#security-profile-create}

{% include [setting-by-expert](../../_includes/smartwebsecurity/setting-by-expert.md) %}

В этом руководстве при настройке используется готовый шаблон профиля безопасности.

{% note info %}

Правило WAF включает защиту от DDoS-атак на уровне L7, поэтому отдельное правило Smart Protection не обязательно.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находятся защищаемые ресурсы.
  1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. На панели слева выберите ![shield-check](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. Нажмите **{{ ui-key.yacloud.smart-web-security.action_empty }}** и выберите `{{ ui-key.yacloud.smart-web-security.title_default-template }}`.

      {% include [pre-configured-profile](../../_includes/smartwebsecurity/pre-configured-profile.md) %}

  1. Введите имя профиля, например `site-protection`.

  1. Включите тестовый режим для правила Smart Protection `sp-rule-1`:
     1. Для опции **{{ ui-key.yacloud.smart-web-security.form.label_default-action }}** выберите `{{ ui-key.yacloud.smart-web-security.form.label_action-allow }}`.
     1. Напротив правила `sp-rule-1` нажмите ![image](../../_assets/console-icons/ellipsis.svg) → ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
     1. Включите опцию **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
     1. Нажмите **{{ ui-key.yacloud.common.save-changes }}**.

      {% note info %}

      Правила в режиме **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** записывают результат проверки в логи, но не применяют действие к запросу. Если остальные правила не сработали, применяется базовое правило по умолчанию. На время тестирования задайте ему действие `{{ ui-key.yacloud.smart-web-security.form.label_action-allow }}`, чтобы оно не блокировало трафик.

      Трафик, обработанный правилами в режиме **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**, тарифицируется. Подробнее в разделе [{#T}](../../smartwebsecurity/pricing.md).

      {% endnote %}

  1. (Опционально) Настройте политики безопасности для API-вызовов.

      Если ваш сервис дополнительно обрабатывает запросы к публичному API, настройте отдельное правило Smart Protection с действием `{{ ui-key.yacloud.smart-web-security.overview.cell_mode-api }}`. В отличие от полной защиты, в таком режиме запросы не отправляются в {{ captcha-name }} для дополнительной проверки на автоматизированный трафик. Для этого правила тоже включите режим **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.

     1. Нажмите ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
     1. Введите имя правила, например `api-protection`.
     1. Задайте приоритет выше, чем у правила с полной защитой. Например, `900000`.
     1. Включите опцию **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
     1. Укажите параметры правила:
        * **Тип правила** — `{{ ui-key.yacloud.smart-web-security.overview.label_smart-protection-rule }}`.
        * **Действие** — `{{ ui-key.yacloud.smart-web-security.overview.cell_mode-api }}`.
        * **Трафик** — `При условии`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** — `{{ ui-key.yacloud.component.condition-column.condition_name-requestUri }}`.
        * **Request path** — относительный путь для запросов к API. Например, ваш основной домен — `example.com`, а запросы к API принимаются по адресу `example.com/api`. Тогда в условии выберите `Начинается с` и укажите относительный путь — `/api`.
     1. Нажмите **{{ ui-key.yacloud.common.add }}**.

  1. Включите **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.loggingEnable_6eK2x }}** и настройте логирование для проверки правил:

     1. В поле **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.outputTitle_tw1oT }}** выберите **{{ monium-name }}**.
     1. В блоке **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.rulesSectionTitle_i1Fuw }}** выберите все типы правил.
     1. В блоке **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.requestsSectionTitle_jMc7W }}** выберите все вердикты.
     1. В поле **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.allowPercentageTitle_3334 }}** укажите `0%`, чтобы записывать все разрешенные запросы.

     Логи будут поступать в {{ monium-logs-name }} в [проект каталога](*monium-folder-project) с профилем безопасности.

  1. В разделе **{{ ui-key.yacloud.component.disallow-data-processing.title_ml-model-training }}** оставьте включенным согласие об использовании информации об HTTP-запросах для улучшения моделей машинного обучения. Иначе в сервис {{ sws-name }} не будут поступать данные для расследования инцидентов безопасности.
  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Настройте фильтрацию по спискам адресов {#list-filters}

[Списки адресов](../../smartwebsecurity/concepts/lists.md) помогают оптимизировать проверку трафика, разрешая запросы для заведомо надежных (белых) адресов. Небезопасные или сомнительные адреса можно сразу блокировать или отправлять в {{ captcha-name }}.

В {{ sws-name }} предустановлены списки ненадежных (черных) IP-адресов. Списки белых адресов, например, адреса ваших контрагентов или партнеров, вы добавляете вручную. Также можно добавить собственные списки черных адресов.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Добавьте свои черные и белые списки адресов.

     1. На панели слева выберите ![image](../../_assets/console-icons/files.svg) **{{ ui-key.yacloud.smart-web-security.match-lists.label_match-lists }}**.
     1. Нажмите **{{ ui-key.yacloud.smart-web-security.match-lists.label_create-list }}**.
     1. Введите имя списка, например, `my-partners`, и нажмите **{{ ui-key.yacloud.smart-web-security.match-lists.label_create-match-list }}**.
     1. Нажмите **{{ ui-key.yacloud.smart-web-security.MatchListTable.button_add-to-list_1kKXh }}**.
     1. Введите или загрузите список белых адресов, которые не нуждаются в фильтрации.
     1. Нажмите **{{ ui-key.yacloud.common.save-changes }}**.
     1. При необходимости добавьте список черных адресов.

  1. Настройте правило блокировки по спискам IP-адресов.
     1. На панели слева выберите ![shield-check](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}** и выберите профиль `site-protection`.
     1. Нажмите ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
     1. Введите имя правила, например `block-by-list`.
     1. Задайте **{{ ui-key.yacloud.smart-web-security.overview.column_priority }}** выше, чем у правил Smart Protection. Например, `9100`.
     1. Включите опцию **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
     1. Укажите параметры правила:
        * **{{ ui-key.yacloud.smart-web-security.overview.column_type }}** — `{{ ui-key.yacloud.smart-web-security.overview.label_base-rule }}`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}** — `{{ ui-key.yacloud.smart-web-security.form.label_action-deny }}` или `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-captcha }}`.
        * **Трафик** — `При условии`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** — `{{ ui-key.yacloud.component.condition-column.condition_name-ip-range }}`.
        * **Условия на IP** — `IP принадлежит списку`.
        * Выберите список `is_ddoser` (IP-адреса, которые участвовали в DDoS-атаках). Запросы с этих адресов будут блокироваться.
        * Чтобы добавить еще один список, нажмите **+ или** и выберите список.

          Добавьте предустановленные списки `is_tor` (IP-адреса сети Tor, которая используется для анонимизации трафика), `is_anonymous` (IP-адреса анонимных сетей, которые часто используются для сокрытия личности) и свои черные списки.
       1. Нажмите **{{ ui-key.yacloud.common.add }}**.

  1. Настройте разрешающее правило, которое будет пропускать все запросы с белых IP-адресов.
     1. В профиле `site-protection` нажмите ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
     1. Введите имя правила, например `allow-by-list`.
     1. Задайте **{{ ui-key.yacloud.smart-web-security.overview.column_priority }}** выше, чем у блокирующего правила для черных списков. Например, `9000`.
     1. Включите опцию **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
     1. Укажите параметры правила:
        * **{{ ui-key.yacloud.smart-web-security.overview.column_type }}** — `{{ ui-key.yacloud.smart-web-security.overview.label_base-rule }}`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}** — `{{ ui-key.yacloud.smart-web-security.form.label_action-allow }}`.
        * **Трафик** — `При условии`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** — `{{ ui-key.yacloud.component.condition-column.condition_name-ip-range }}`.
        * **Условия на IP** — `IP принадлежит списку`.
        * Выберите созданные ранее белые списки адресов.
     1. Нажмите **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

### Настройте фильтрацию по регионам {#region-filters}

Если ваш сервис не ожидает трафика из определенных стран, можно настроить политики его обработки. Например, блокировать или отправлять на капчу.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В профиле `site-protection` нажмите ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Введите имя правила, например `block-by-geo`.
  1. Включите опцию **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
  1. Задайте **{{ ui-key.yacloud.smart-web-security.overview.column_priority }}** выше, чем у правил Smart Protection, но ниже, чем у правил по спискам IP-адресов. Например, `9200`.
  1. Укажите параметры правила:
      * **{{ ui-key.yacloud.smart-web-security.overview.column_type }}** — `{{ ui-key.yacloud.smart-web-security.overview.label_base-rule }}`.
      * **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}** — `{{ ui-key.yacloud.smart-web-security.form.label_action-deny }}` или `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-captcha }}`.
      * **Трафик** — `При условии`.
      * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** — `{{ ui-key.yacloud.component.condition-column.condition_name-ip-range }}`.
      * **Условия на IP** — `IP принадлежит региону`.
      * Выберите регион, в котором ваш сервис не работает. Например, `CN`, `US`, `IN`.

         Чтобы добавить еще регион, нажмите **+ или**.

      {% note tip %}

      Если ваш сервис работает только в некоторых регионах, выберите условие `IP не принадлежит региону`. В списке укажите целевой регион, например, `RU`. Трафик из других регионов будет блокироваться.

      Уточнить регион по IP-адресу можно на сайте [ipinfo.io](https://ipinfo.io/) или с помощью [ASN провайдера](https://ru.wikipedia.org/wiki/Автономная_система_(Интернет)).

      {% endnote %}

   1. Нажмите **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

### Настройте разрешающее правило для капчи {#captcha-rule}

Разрешающее правило для {{ captcha-name }} необходимо, когда для базового правила по умолчанию установлено действие `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-deny }}` и запросы отправляются на проверку в {{ captcha-name }}.

1. На панели слева нажмите ![image](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}** и выберите `site-protection`.
1. {% include [allow-captcha](../../_includes/smartwebsecurity/allow-captcha.md) %}

{% include [allow-patch-captcha](../../_includes/smartwebsecurity/allow-patch-captcha.md) %}

### Проверьте порядок выполнения правил {#rules-execution-order}

{% include [waf-priority-rules](../../_includes/smartwebsecurity/waf-priority-rules.md) %}

Подробнее о приоритете правил смотрите в разделе [{#T}](../../smartwebsecurity/concepts/rules.md#rules-order).

### Подключите профиль безопасности к ресурсам {#profile-connect}

{% include [sws-profile-connect](../_tutorials_includes/sws-profile-connect.md) %}

### Проверьте профиль безопасности в режиме логирования {#test-sp-rules}

{% note info %}

Оставьте правила в режиме **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** на несколько дней. Это поможет найти ложные срабатывания, при этом не остановит работу вашего сервиса.

{% endnote %}

Изучите логи профиля `site-protection` в интерфейсе {{ sws-name }} или {{ monium-name }}.

{% list tabs group=instructions %}

- Консоль управления {#console}

  {% include [log-requests](../../_includes/smartwebsecurity/log-requests.md) %}

- {{ monium-name }} {#monium}

  1. Откройте [{{ monium-name }}]({{ link-monium }}).
  1. На панели слева выберите ![compass](../../_assets/console-icons/compass.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.explore }}** → **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.logs.title }}**.
  1. Задайте период поиска логов.
  1. В строке запроса укажите метки:

     * `project` — [проект каталога](*monium-folder-project) с профилем безопасности;
     * `service` = `__smartwebsecurity__`;
     * `security_profile_id` — [идентификатор профиля безопасности](../../smartwebsecurity/operations/profile-get.md) `site-protection`.

  1. Нажмите **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.

{% endlist %}

Для анализа срабатываний используйте [фильтры для правил в режиме логирования](../../smartwebsecurity/operations/configure-logging.md#dry-run-filters).

Подробное описание работы с логами — в разделе [{#T}](../../smartwebsecurity/operations/configure-logging.md).

После тестирования правил внесите необходимые корректировки и снова проверьте их работу в режиме **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.

### Проверьте профиль безопасности в реальном режиме {#check-sp-rules}

Когда вы убедитесь, что правила работают корректно:

  1. Отключите режим **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** для всех правил профиля безопасности.
  1. Назначьте базовому правилу по умолчанию действие `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-deny }}`.

Проверьте работу правил в логах и на графиках мониторинга:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Откройте раздел мониторинга](../../smartwebsecurity/operations/monitoring.md) в {{ sws-name }}.
  1. Посмотрите информацию на графиках:
     * **Denied by Security Profile RPS** — количество входящих запросов в секунду, которые были проверены и заблокированы профилем безопасности.
     * **Redirected to SmartCaptcha RPS** — количество входящих запросов в секунду, направленных в {{ captcha-name }} для дополнительной верификации.
     * **Redirected to JS challenge RPS** — количество входящих запросов в секунду, направленных на [проверку выполнения JavaScript](../../smartwebsecurity/concepts/rules.md#client-checks) на стороне клиента.
     * **Redirected to Cookie challenge RPS** — количество входящих запросов в секунду, направленных на [проверку поддержки cookie](../../smartwebsecurity/concepts/rules.md#client-checks) у клиента.

{% endlist %}

Описание графиков и метрик приведено в разделе [{#T}](../../smartwebsecurity/operations/monitoring.md).

## Настройте ограничение нагрузки {#rate-limiter}

После настройки и тестирования профиля безопасности задайте ограничения для количества запросов. Это сохранит ваш сервис работоспособным при случайных скачках трафика или внезапном увеличении количества запросов при DDoS-атаках.

Ограничение запросов настраивается в профиле Advanced Rate Limiter (ARL). Он работает после профиля безопасности, проверяя только трафик, прошедший первичную проверку. В отличие от правил в профиле безопасности, правила ARL могут срабатывать одновременно. При этом к трафику применяется правило с более высоким приоритетом.

Чтобы задать ограничение запросов, сначала определите типовую нагрузку на ваш сервис. Если вы используете L7-балансировщик, посмотрите в разделе мониторинга {{ sws-name }} график [Inbound total RPS](../../smartwebsecurity/operations/monitoring.md#monitoring-dashboards) — общее количество входящих запросов в секунду. Для лимита запросов устанавливайте значение с небольшим запасом. Можно задать лимит не на весь трафик, а по определенным [условиям](../../smartwebsecurity/concepts/conditions.md). Например, по региону, диапазону IP-адресов или по списку IP-адресов, по адресу запроса и так далее.

### Создайте профиль ARL {#arl-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится профиль безопасности.
  1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. На панели слева выберите ![image](../../_assets/smartwebsecurity/arl.svg) **{{ ui-key.yacloud.smart-web-security.arl.label_profiles }}** и нажмите **{{ ui-key.yacloud.smart-web-security.arl.label_create-profile }}**.
  1. Введите имя профиля, например `arl-site-protection`.
  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Настройте правила ARL {#arl-configure-rules}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. На странице профиля ARL нажмите ![plus-sign](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Введите имя правила, например `arl-rule-1`.
  1. В поле **{{ ui-key.yacloud.smart-web-security.arl.column_rule-priority }}** задайте приоритет выполнения правила, например `1000`.

     Поскольку правила ARL выполняются после всех правил профиля безопасности, этот приоритет действует только на профиль ARL и не пересекается с приоритетом в профиле безопасности.
  1. Включите режим **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (dry run)**.
  1. В блоке **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}** выберите `{{ ui-key.yacloud.component.condition-column.condition_full-trafic }}` или `При условии`.
  1. Чтобы задать [условия на трафик](../../smartwebsecurity/concepts/conditions.md), в списке **Условия** выберите один или несколько пунктов:

      {% include [traffic-conditions-list](../../_includes/smartwebsecurity/traffic-conditions-list.md) %}

  1. В блоке **Подсчет запросов** выберите, как считать запросы для применения лимита:

      * `{{ ui-key.yacloud.smart-web-security.arl.label_rule-without-grouping }}` — общий подсчет запросов, соответствующих условиям правила;
      * `По характеристикам` — группировка запросов по одной или нескольким характеристикам.

      При группировке выберите характеристики. Если нужно различать значения в разном регистре, включите опцию **Учитывать регистр**.

  1. Укажите лимит запросов и выберите промежуток времени, например `1000` запросов за `1` минуту.
  1. Нажмите **{{ ui-key.yacloud.smart-web-security.arl.label_save-rule }}**.

{% endlist %}

### Добавьте профиль ARL к профилю безопасности {#arl-add-to-profile}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. На панели слева выберите ![shield-check](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. Откройте профиль безопасности `site-protection`.
  1. Нажмите ![image](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.smart-web-security.overview.action_edit-profile }}**.
  1. В списке **{{ ui-key.yacloud.smart-web-security.form.label_arl-profile }}** выберите `arl-site-protection`.
  1. Нажмите **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

### Проверьте работу правил ARL {#test-arl-rules}

Проверьте правила ARL с помощью инструмента нагрузочного тестирования с поддержкой HTTP. Убедитесь, что лимиты допускают обычную нагрузку вашего приложения и срабатывают при ее превышении.

{% list tabs group=instructions %}

- Консоль управления или {{ monium-name }} {#console}

  1. [Откройте логи профиля безопасности](#test-sp-rules) `site-protection`.
  1. В текстовом режиме добавьте в селектор запроса условия для поиска правил ARL.

      В примерах не указаны метки проекта, сервиса и ресурса — сохраните их в запросе:

      * Запросы, которые превысили лимит правила `arl-rule-1` в режиме логирования:

        ```text
        meta.dry_run_exceeded_quota_names = "arl-rule-1"
        ```

      * Запросы, заблокированные правилами ARL после отключения режима логирования:

        ```text
        meta.arl_verdict = "DENY"
        ```

  1. Нажмите **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.

{% endlist %}

После отключения режима **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** проверьте работу профиля по логам и графикам мониторинга.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Откройте раздел мониторинга](../../smartwebsecurity/operations/monitoring.md) в {{ sws-name }}.
  1. Посмотрите информацию на графиках:
     * **Allowed by ARL Profile RPS** — количество входящих запросов в секунду, разрешенных профилем ARL.
     * **Denied by ARL Profile RPS** — количество входящих запросов в секунду, превысивших лимит профиля ARL и заблокированных.
     * **Redirected to SmartCaptcha by ARL Profile RPS** — количество входящих запросов в секунду, направленных профилем ARL в {{ captcha-name }} для дополнительной верификации.

{% endlist %}

Описание графиков и метрик приведено в разделе [{#T}](../../smartwebsecurity/operations/monitoring.md#monitoring-dashboards).

## Настройте Web Application Firewall {#firewall}

Web Application Firewall (WAF) защищает от эксплуатации различных уязвимостей веб-приложений и требует тонкой настройки, исходя из особенностей вашего сервиса.

При создании профиля Cloud WAF можно подключить несколько наборов правил. Для быстрого запуска рекомендуется начать с наборов [ML WAF](../../smartwebsecurity/concepts/waf.md#yandex-ml-ruleset) (Yandex Malicious Score) и [Yandex Ruleset](../../smartwebsecurity/concepts/waf.md#yandex-ruleset), они дают минимальное число ложноположительных срабатываний.

Чтобы повысить уровень защиты, используйте дополнительные наборы правил и адаптируйте их к особенностям вашего сервиса.

Любое правило, которое вы считаете критичным для сервиса, можно сделать блокирующим. Тогда запрос, соответствующий этому правилу, будет заблокирован независимо от порога аномальности.

Для устранения ложных срабатываний может потребоваться отключить некоторые правила или создать правила-исключения.

### Создайте профиль Cloud WAF {#waf-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится профиль безопасности.
  1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. На панели слева выберите ![image](../../_assets/smartwebsecurity/waf.svg) **{{ ui-key.yacloud.smart-web-security.waf.label_profiles }}** и откройте вкладку **{{ ui-key.yacloud.smart-web-security.cloudWafTab_oR48G }}**.
  1. Нажмите **{{ ui-key.yacloud.smart-web-security.WafCreateProfileAction.createWafOrSolidWallProfileButton_6J5WK }}** и выберите **{{ ui-key.yacloud.smart-web-security.cloudWafProfile_4E82H }}**.
  1. Введите имя профиля, например `waf-site-protection`.
  1. Включите наборы правил, например ML WAF и Yandex Ruleset. Чтобы посмотреть правила в наборе, нажмите на строку с его описанием.
  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Настройте набор правил Yandex Ruleset {#waf-configure-rules}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. На странице профиля Cloud WAF напротив нужного набора нажмите ![image](../../_assets/console-icons/gear.svg) **Настроить**.
  1. Для каждой группы правил:

      1. Нажмите ![image](../../_assets/console-icons/chevron-down.svg) возле названия группы правил, чтобы раскрыть ее.
      1. Проверьте включенные в набор правила, при необходимости включите дополнительные или уберите ненужные. При работе с правилами обращайте внимание на значение их аномальности.
      1. При необходимости назначьте одно или несколько правил блокирующими, нажав ![image](../../_assets/console-icons/ban.svg) справа от правила. Запрос, соответствующий такому правилу, будет заблокирован независимо от порога аномальности.


{% endlist %}

### Создайте правило-исключение {#create-exclusion}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите на вкладку **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rules }}** и нажмите **{{ ui-key.yacloud.smart-web-security.waf.label_create-exclusion-rule }}**.
  1. Введите имя [правила-исключения](../../smartwebsecurity/concepts/waf.md#exclusion-rules), например `exception-rule-1`.
  1. В блоке **{{ ui-key.yacloud.smart-web-security.WafProfileExclusionRuleForm.RulesSection.field_exclude-all_gKv9U }}** укажите правила из активных наборов, для которых будет срабатывать исключение. Вы можете выбрать `{{ ui-key.yacloud.smart-web-security.waf.value_exclude-all-yes }}` или указать конкретные правила из определенных наборов.
  1. В блоке **Условия применения исключения** выберите область применения правила-исключения. Правило можно применить ко всему запросу или к отдельным частям запроса: `HTTP body`, `Cookie`, `HTTP header`, `Query params`.
  1. В блоке **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}** выберите [условия](../../smartwebsecurity/concepts/conditions.md) для срабатывания правила-исключения.

      Если оставить поле **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** пустым, правило-исключение будет применено ко всему трафику.

  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Добавьте профиль Cloud WAF к профилю безопасности {#waf-add-to-profile}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. На панели слева выберите ![shield-check](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. Откройте профиль безопасности `site-protection`.
  1. Нажмите ![plus-sign](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Введите имя правила, например `waf-rule-1`.
  1. Укажите приоритет выполнения правила выше, чем у правил Smart Protection. Например, `1111`.
  1. Включите опцию **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
  1. Выберите **{{ ui-key.yacloud.smart-web-security.overview.column_type }}** — `{{ ui-key.yacloud.smart-web-security.overview.label_waf-rule }}`.
  1. В списке профилей WAF выберите `waf-site-protection`.
  1. Нажмите **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

### Проверьте работу правил WAF {#test-waf-rules}

{% list tabs group=instructions %}

- Консоль управления или {{ monium-name }} {#console}

  1. [Откройте логи профиля безопасности](#test-sp-rules) `site-protection`.
  1. В текстовом режиме добавьте в селектор запроса условия для поиска правил WAF.

      В примерах не указаны метки проекта, сервиса и ресурса — сохраните их в запросе:

      * Запросы, которые были бы заблокированы профилем `waf-site-protection` в режиме логирования:

        ```text
        meta.dry_run_waf_profile_name = "waf-site-protection", meta.dry_run_matched_rule_verdict = "DENY"
        ```

      * Запросы, заблокированные правилами WAF после отключения режима логирования:

        ```text
        module_type = "WAF", meta.matched_rule_verdict = "DENY"
        ```

  1. Нажмите **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.

{% endlist %}

{% include [waf-tuning-recommendation](../../_includes/smartwebsecurity/waf-tuning-recommendation.md) %}

## Дальнейшая настройка политик безопасности {#further-configuration}

При каждом изменении или добавлении новых правил для профилей безопасности, WAF и ARL включайте режим **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**. Активируйте правило только после того, как логи подтвердят его корректную работу. Это поможет избежать ложных срабатываний и обеспечит стабильную работу вашего веб-приложения.

[*monium-folder-project]: {% include notitle [folder-project](../../_popups/monium/folder-project.md) %}

[*domain]: {% include notitle [domain](../../_popups/sws/domain.md) %}

[*proxy-server]: {% include notitle [proxy-server](../../_popups/sws/proxy-server.md) %}
