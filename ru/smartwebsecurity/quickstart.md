---
alternate:
  - href: ru/smartwebsecurity/quickstart.md
    type: text/markdown
    title: Markdown version
---
# Как начать работать с {{ sws-full-name }}

{{ sws-name }} защищает веб-приложения от DDoS-атак, ботов и эксплуатации уязвимостей. Основной элемент защиты — профиль безопасности с правилами проверки входящего трафика. Его можно подключить к [домену](*domain), [L7-балансировщику](*l7-balancer) или [API-шлюзу](*api-gateway).

В профиле безопасности есть правила Smart Protection, которые выявляют DDoS-атаки, и капча {{ captcha-name }} для выявления ботов. Дополнительно к профилю безопасности подключают профили Cloud WAF для защиты от эксплуатации уязвимостей и Advanced Rate Limiter (ARL) для ограничения количества запросов за заданный период.

Для защиты крупных и бизнес-критичных приложений доступен SolidWall WAF. Его правила настраивают и сопровождают аналитики сервиса. Чтобы настроить только SolidWall WAF, перейдите к руководству [{#T}](tutorials/solidwall-waf.md).

## Порядок настройки {#steps}

Чтобы настроить защиту:

* [Подготовьте облако к работе](#before-you-begin)
* [Создайте и настройте защищаемый ресурс](#resource-create)
* [Создайте и проверьте профиль безопасности](#security-profile)
* [Подключите профиль безопасности к защищаемому ресурсу](#profile-connect)
* [Посмотрите работу профиля безопасности](#monitoring)
* (Опционально) [Создайте и подключите профиль Cloud WAF](#waf)
* (Опционально) [Создайте и подключите профиль ARL](#arl)

Настраивайте инструменты защиты последовательно. Новые и измененные правила сначала проверяйте в режиме **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** и [анализируйте логи](operations/configure-logging.md).

Если не получается настроить {{ sws-name }}:

* На [тарифах поддержки](../support/pricing.md) «Бизнес» и «Премиум» обратитесь в [поддержку]({{ link-console-support }}).
* В других случаях обратитесь к аккаунт-менеджеру для связи со специалистами сервиса.


## Подготовьте облако к работе {#before-you-begin}

{% include [before-you-begin](../_tutorials/_tutorials_includes/before-you-begin.md) %}


## Создайте и настройте защищаемый ресурс {#resource-create}

{% include [domain-connection-recommendation](../_includes/smartwebsecurity/domain-connection-recommendation.md) %}

{% list tabs group=resources %}

- Домен {#domain}

  Для защиты приложения по доменному имени {{ sws-name }} предоставляет прокси-сервер с балансировкой нагрузки, анализом и маршрутизацией запросов. При создании прокси-сервера автоматически включается [Network Protection](concepts/network-protection.md) — защита от DDoS-атак на уровнях L3–L4.

  На прокси-сервере установлено ограничение MTU для всех пакетов — 1 450 байт.

  {% include [preview-domain](../_includes/smartwebsecurity/preview-domain.md)%}


  ### Подготовьте данные о ресурсе {#domain-info}

  Для подключения домена понадобятся:

    * Адрес домена, на котором работает веб-приложение. У вас должен быть доступ к кабинету управления доменом, чтобы изменить A-запись.
    * IP-адрес сервера, порт и протокол, на котором работает веб-приложение.
    * Для HTTPS — действующий TLS-сертификат для этого домена и соответствующий ему приватный ключ в формате [PEM](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail). Поддерживаются сертификаты с ключами RSA-2048 и RSA-4096.


  ### Создайте прокси-сервер {#create-proxy}

  {% include [roles-for-creating-proxy-notice](../_includes/smartwebsecurity/roles-for-creating-proxy-notice.md)%}

  {% list tabs group=instructions %}

  - Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
    1. На панели слева выберите ![domain-protection-icon](../_assets/smartwebsecurity/domain-protection-icon.svg) **{{ ui-key.yacloud.smart-web-security.label_domain-protection }}**.
    1. Нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServers.createProxyServer_jatYQ }}**.
    1. Введите произвольное имя для прокси-сервера, например, `test-proxy`.
    1. (Опционально) Включите **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.swith-enable-logging_e42nT }}**. Логи будут записываться в {{ monium-logs-name }} в [проект каталога](*monium-folder-project) с прокси-сервером.

       Чтобы уменьшить объем логов, настройте правило отбрасывания:

       1. В блоке **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.discard-rules-title_xn6cP }}** нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.add-rule_fnmLk }}**.
       1. Выберите HTTP-коды или классы HTTP-кодов и укажите, какую долю логов отбрасывать.

    1. Нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServerFormCreate.createServer_sycVk }}**.

        {% include [after-proxy-create](../_includes/smartwebsecurity/after-proxy-create.md) %}

  {% endlist %}


  ### Добавьте домен {#add-domain}

  {% list tabs group=instructions %}

  - Консоль управления {#console}

    1. Перейдите на вкладку **{{ ui-key.yacloud.smart-web-security.label_domain-protection-domains }}** и нажмите **{{ ui-key.yacloud.smart-web-security.ProxyServer.Domains.createDomain_49MGX }}**.
    1. Введите адрес домена, на котором находится ваше веб-приложение, например, `example.com`.
    1. Нажмите **{{ ui-key.yacloud.common.continue }}**.
    1. Выберите тип соединения, которое используется в вашем приложении. Рекомендуем выбрать защищенный протокол `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.https_qWPJb }}`.
    1. Если вы используете сервис [{{ certificate-manager-name }}](../certificate-manager/) и добавляли в него сертификат вашего домена, выберите его из списка.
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

  1. {% include [create-proxy-a-record](../_includes/smartwebsecurity/create-proxy-a-record.md) %}
  1. {% include [limit-traffic-to-yc](../_includes/smartwebsecurity/limit-traffic-to-yc.md) %}


  ### Проверьте статус вашего ресурса {#check-status}

  {% list tabs group=instructions %}

  - Консоль управления {#console}

    {% include [validate-resource-stats](../_includes/smartwebsecurity/validate-resource-stats.md) %}

  {% endlist %}

- L7-балансировщик {#balancer}

  {{ alb-name }} равномерно распределяет входящий трафик между узлами, что позволяет избежать перегрузки и повысить отказоустойчивость. Если у вас еще не настроен L7-балансировщик, вы можете развернуть [тестовую инфраструктуру](tutorials/balancer-with-sws-profile/index.md).

- API-шлюз {#api-gateway}

  API-шлюз — единая точка входа для API различных сервисов, которая позволяет управлять запросами, маршрутизацией, аутентификацией и так далее. Если у вас еще не настроен API-шлюз, вы можете развернуть шлюз с [тестовой спецификацией](../api-gateway/tutorials/api-gw-sws-integration.md).

{% endlist %}


## Создайте и проверьте профиль безопасности {#security-profile}

### Создайте профиль безопасности {#profile-create}

{% include [user-data-to-ml](../_includes/smartwebsecurity/user-data-to-ml.md)%}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находятся защищаемые ресурсы.
  1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. На панели слева выберите ![shield-check](../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. Нажмите **{{ ui-key.yacloud.smart-web-security.action_empty }}** и выберите `{{ ui-key.yacloud.smart-web-security.title_default-template }}`.

      {% include [pre-configured-profile](../_includes/smartwebsecurity/pre-configured-profile.md) %}

      {% include [smart-protection-tip](../_includes/smartwebsecurity/smart-protection-tip.md) %}

  1. Введите имя профиля, например `test-sp1`.
  1. В поле **{{ ui-key.yacloud.smart-web-security.form.label_default-action }}** выберите `{{ ui-key.yacloud.smart-web-security.form.label_action-deny }}`.
  1. (Опционально) Включите или отключите использование информации об HTTP-запросах для улучшения моделей машинного обучения в разделе **{{ ui-key.yacloud.component.disallow-data-processing.title_ml-model-training }}**.
  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

Рекомендации по настройке профиля безопасности приведены в руководстве [{#T}](tutorials/sws-basic-protection.md).


### Проверьте настройки профиля безопасности {#profile-check}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Выберите профиль `test-sp1`, созданный ранее.
  1. Убедитесь, что на вкладке **{{ ui-key.yacloud.smart-web-security.overview.title_security-rules }}** есть правило со следующими параметрами:

      * **{{ ui-key.yacloud.smart-web-security.overview.column_type }}** — `{{ ui-key.yacloud.smart-web-security.overview.label_smart-protection-rule }}`.
      * **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}** — `{{ ui-key.yacloud.smart-web-security.overview.cell_mode-api }}`.
      * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** — `{{ ui-key.yacloud.component.condition-column.condition_full-trafic }}`.

      Это правило отправляет весь трафик, приходящий к защищаемому ресурсу, на автоматическую оценку с помощью алгоритмов машинного обучения и поведенческого анализа. По результатам автоматической оценки:

      * Легитимные запросы направляются к защищаемому ресурсу.
      * Нелегитимные запросы и атаки блокируются.

{% endlist %}


## Подключите профиль безопасности к ресурсу {#profile-connect}

Способ подключения зависит от типа ресурса.

{% list tabs %}

- Домен {#domain}

  Чтобы подключить домен:

  {% include [domain-connect](../_includes/smartwebsecurity/security-profile-domain-connect.md) %}

- L7-балансировщик {#balancer}

  Если балансировщик управляется [Ingress-контроллером](../application-load-balancer/tools/k8s-ingress-controller/index.md) {{ alb-name }}, используйте [аннотацию ресурса Ingress](../application-load-balancer/k8s-ref/ingress.md#annot-security-profile-id).

  Чтобы подключить виртуальный хост:

  {% include [host-connect](../_includes/smartwebsecurity/security-profile-host-connect.md) %}

- API-шлюз {#api-gateway}

  Чтобы подключить API-шлюз:

  {% include [api-gateway-connect](../_includes/smartwebsecurity/security-profile-api-gateway-connect.md) %}

{% endlist %}


## Посмотрите работу профиля безопасности {#monitoring}

{% list tabs group=instructions %}

- Консоль управления {#console}

  {% include [view-metrics](../_includes/smartwebsecurity/view-metrics.md) %}

  Посмотрите [графики](operations/monitoring.md) разрешенных и заблокированных запросов.

{% endlist %}


## Создайте и подключите профиль Cloud WAF {#waf}

Cloud WAF позволяет использовать наборы правил для защиты веб-приложений от множества информационных атак. Рекомендуется настраивать профиль Cloud WAF после того, как будут настроены и протестированы базовые правила и Smart Protection в профиле безопасности.


### Создайте профиль Cloud WAF {#waf-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором вы хотите создать профиль Cloud WAF.
  1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. На панели слева выберите ![image](../_assets/smartwebsecurity/waf.svg) **{{ ui-key.yacloud.smart-web-security.waf.label_profiles }}** и откройте вкладку **{{ ui-key.yacloud.smart-web-security.cloudWafTab_oR48G }}**.
  1. Нажмите **{{ ui-key.yacloud.smart-web-security.WafCreateProfileAction.createWafOrSolidWallProfileButton_6J5WK }}** и выберите **{{ ui-key.yacloud.smart-web-security.cloudWafProfile_4E82H }}**.
  1. Введите имя профиля, например `test-waf-profile-1`.
  1. Включите набор правил, например [OWASP Core Rule Set](https://coreruleset.org/), и последнюю версию набора. Чтобы посмотреть правила в наборе, нажмите на строку с его описанием.
  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}


### Настройте набор правил {#waf-configure-rules}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. На открывшейся обзорной странице профиля Cloud WAF напротив нужного набора нажмите ![image](../_assets/console-icons/gear.svg) **Настроить**.
  1. Установите **{{ ui-key.yacloud.smart-web-security.waf.label_anomaly-threshold }}** — суммарную [аномальность](concepts/waf.md#anomaly) сработавших правил, при которой запрос будет заблокирован, например `{{ ui-key.yacloud.smart-web-security.waf.label_anomaly-medium }}`.

      Рекомендуется начинать с порога аномальности `25` и постепенно снижать его до `5`. Чтобы снизить порог аномальности, отработайте ложные срабатывания WAF на легитимные запросы. Для этого подберите правила из базового набора и настройте [правила-исключения](#create-exclusion). Также для тестирования разных порогов аномальности используйте в профиле безопасности режим **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (dry-run)**.

  1. Установите **{{ ui-key.yacloud.smart-web-security.waf.label_paranoia-level }}**, например `{{ ui-key.yacloud.smart-web-security.waf.label_paranoia-option-1 }}`.

      [Уровень паранойи](concepts/waf.md#paranoia) классифицирует правила по степени агрессивности. Чем выше уровень паранойи, тем лучше уровень защиты, но и больше вероятность ложных срабатываний WAF.

  1. Проверьте включенные в набор правила, при необходимости включите дополнительные или уберите ненужные. При работе с правилами обращайте внимание на значение их аномальности и уровень паранойи.

  Любое правило из набора можно сделать блокирующим. Запрос, соответствующий такому правилу, будет заблокирован независимо от установленного порога аномальности. Чтобы сделать правило блокирующим, нажмите ![image](../_assets/console-icons/ban.svg) справа от него. Если в профиле безопасности включен режим **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (dry-run)**, запросы не будут заблокированы, даже если они соответствуют блокирующим правилам.

{% endlist %}


### Создайте правило-исключение {#create-exclusion}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите на вкладку **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rules }}** и нажмите **{{ ui-key.yacloud.smart-web-security.waf.label_create-exclusion-rule }}**.
  1. Введите имя [правила-исключения](concepts/waf.md#exclusion-rules), например `exception-rule-1`.
  1. В блоке **{{ ui-key.yacloud.smart-web-security.WafProfileExclusionRuleForm.RulesSection.field_exclude-all_gKv9U }}** укажите правила из базового набора, для которых будет срабатывать исключение. Вы можете выбрать `{{ ui-key.yacloud.smart-web-security.waf.value_exclude-all-yes }}` или указать конкретные.
  1. В блоке **Условия применения исключения** выберите область применения правила-исключения. Правило можно применить ко всему запросу или к отдельным частям запроса: `HTTP body`, `Cookie`, `HTTP header`, `Query params`.
  1. В блоке **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}** выберите [условия](concepts/conditions.md) для срабатывания правила-исключения.

      Если оставить поле **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** пустым, правило-исключение будет применено ко всему трафику.

  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}


### Подключите профиль Cloud WAF к профилю безопасности {#waf-connect}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите на вкладку ![image](../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. В списке выберите профиль безопасности, к которому вы хотите подключить профиль Cloud WAF, например `test-sp1`.
  1. Нажмите ![plus-sign](../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Введите имя правила, например `waf-rule-1`.
  1. В поле **{{ ui-key.yacloud.smartcaptcha.field_security-rule_priority }}** задайте приоритет выше, чем у правил Smart Protection: укажите меньшее числовое значение, например `888800`.
  1. (Опционально) Чтобы протестировать профиль Cloud WAF и отработать ложные срабатывания на легитимные запросы, используйте в профиле безопасности режим **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (dry-run)**.
  1. В поле **Тип правила** выберите `{{ ui-key.yacloud.smart-web-security.overview.label_waf-rule }}`.
  1. В поле **{{ ui-key.yacloud.smart-web-security.overview.title_waf-profile }}** выберите `test-waf-profile-1`, созданный ранее.
  1. В поле **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}** выберите `{{ ui-key.yacloud.smart-web-security.overview.cell_mode-full }}`.
  1. При необходимости задайте [условия](concepts/conditions.md) для сопоставления трафика.
  1. Нажмите **{{ ui-key.yacloud.common.add }}**.

{% endlist %}


## Создайте и подключите профиль ARL {#arl}

ARL позволяет устанавливать лимиты на количество запросов к защищаемому ресурсу, чтобы избежать чрезмерной нагрузки.


### Создайте профиль ARL {#arl-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором вы хотите создать профиль ARL.
  1. [Перейдите]({{ link-console-main }}/link/smartwebsecurity) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. Перейдите на вкладку ![image](../_assets/smartwebsecurity/arl.svg) **{{ ui-key.yacloud.smart-web-security.arl.label_profiles }}** и нажмите **{{ ui-key.yacloud.smart-web-security.arl.label_create-profile }}**.
  1. Введите имя профиля, например `test-arl-profile-1`.
  1. При необходимости добавьте описание профиля и метки.
  1. Нажмите **{{ ui-key.yacloud.common.create }}**.

{% endlist %}


### Настройте правила {#arl-configure-rules}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. На открывшейся обзорной странице профиля ARL нажмите ![plus](../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Введите имя правила, например `arl-rule-1`.
  1. В поле **{{ ui-key.yacloud.smartcaptcha.field_security-rule_priority }}** задайте приоритет выполнения правила в рамках профиля ARL, например `1000`.
  1. (Опционально) Чтобы протестировать правило ARL, включите режим **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (Dry run)**. В этом режиме запросы блокироваться не будут.
  1. В блоке **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}** выберите `{{ ui-key.yacloud.component.condition-column.condition_full-trafic }}` или `При условии`.
  1. Чтобы задать [условия на трафик](concepts/conditions.md), в списке **Условия** выберите один или несколько пунктов:

      {% include [traffic-conditions-list](../_includes/smartwebsecurity/traffic-conditions-list.md) %}

  1. В блоке **Подсчет запросов** выберите, как считать запросы для применения лимита:

      * `{{ ui-key.yacloud.smart-web-security.arl.label_rule-without-grouping }}` — общий подсчет запросов, соответствующих условиям правила;
      * `По характеристикам` — группировка запросов по одной или нескольким характеристикам.

      1. Выберите характеристику для группировки:

          * `Request path` — путь запроса;
          * `{{ ui-key.yacloud.component.condition-column.condition_name-httpMethod }}` — метод запроса;
          * `IP адрес` — IP-адрес, с которого пришел запрос;
          * `Регион` — регион, которому принадлежат IP-адреса запросов;
          * `{{ ui-key.yacloud.component.condition-column.condition_name-host }}` — домен, на который пришел запрос;
          * `HTTP cookie` — строка в заголовке cookie;
          * `{{ ui-key.yacloud.component.condition-column.condition_name-header }}` — строка в заголовке HTTP;
          * `Query params` — строка в параметрах запроса.

      1. (Опционально) Включите опцию **Учитывать регистр**, чтобы характеристики с одинаковыми значениями, но в разном регистре попадали в разные группы.

  1. Укажите лимит запросов и выберите промежуток времени, например `1000` запросов за `1` минуту.
  1. {% include [arl-rule-action-over-limit](../_includes/smartwebsecurity/arl-rule-action-over-limit.md) %}
  1. Нажмите **{{ ui-key.yacloud.smart-web-security.arl.label_save-rule }}**.

{% endlist %}


### Подключите профиль ARL к профилю безопасности {#arl-connect}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите на вкладку ![image](../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. В списке выберите профиль безопасности, к которому вы хотите подключить профиль ARL, например `test-sp1`.
  1. Нажмите ![image](../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.smart-web-security.overview.action_edit-profile }}**.
  1. В списке **{{ ui-key.yacloud.smart-web-security.form.label_arl-profile }}** выберите `test-arl-profile-1`, созданный ранее.
  1. Нажмите **{{ ui-key.yacloud.common.save }}**.

{% endlist %}


#### Полезные ссылки {#see-also}

* [{#T}](operations/profile-create.md)
* [{#T}](tutorials/sws-basic-protection.md)

[*l7-balancer]: {% include notitle [l7-balancer](../_popups/application-load-balancer/l7-balancer.md) %}

[*api-gateway]: {% include notitle [api-gateway](../_popups/api-gateway/api-gateway.md) %}

[*domain]: {% include notitle [domain](../_popups/sws/domain.md) %}

[*monium-folder-project]: {% include notitle [folder-project](../_popups/monium/folder-project.md) %}
