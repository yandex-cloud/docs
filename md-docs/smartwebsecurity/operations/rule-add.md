[Документация Yandex Cloud](../../index.md) > [Yandex Smart Web Security](../index.md) > [Пошаговые инструкции](index.md) > Профиль безопасности > Добавить правило

# Добавить правило в профиль безопасности

В [профиле безопасности](../concepts/profiles.md) можно добавить базовые [правила](../concepts/rules.md), а также правила Smart Protection и WAF. Правила ARL [добавляются в профиле ARL](arl-rule-add.md).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находится нужный профиль безопасности.
  1. [Перейдите](https://console.yandex.cloud/link/smartwebsecurity) в сервис **Smart Web Security**.
  1. На панели слева выберите ![shield-check](../../_assets/console-icons/shield-check.svg) **Профили безопасности**.
  1. Выберите профиль, в который вы хотите добавить правило.
  1. Нажмите ![plus-sign](../../_assets/console-icons/plus.svg) **Добавить правило** и в открывшемся окне:

      1. Введите имя правила.
      1. (Опционально) Введите описание.
      1. Задайте приоритет правила. Добавляемое правило будет иметь более высокий приоритет, чем преднастроенные правила.
      
          {% note info %}
          
          Чем меньше значение параметра, тем больший приоритет у правила. Приоритеты преднастроенных правил:
          * базовое правило по умолчанию — `1000000`;
          * правило Smart Protection с защитой API — `999900`.
          
          {% endnote %}
      
          Приоритет правил описан в разделе [Общие принципы работы правил](../concepts/rules.md#rules-order).
      
      1. (Опционально) Включите **Только логирование (dry run)**, чтобы фиксировать информацию о трафике, который соответствует заданным условиям, но не применять к нему никаких действий.
      1. Выберите тип правила:
          * [**Базовое**](../concepts/rules.md#base-rules) — правило, которое по заданным условиям разрешает, запрещает или отправляет трафик в [Yandex SmartCaptcha](../../smartcaptcha/index.md).
          * [**Smart Protection**](../concepts/rules.md#smart-protection-rules) — правило, которое отправляет трафик на автоматический анализ с помощью алгоритмов машинного обучения и поведенческого анализа. В режиме полной защиты подозрительные запросы отправляются на [дополнительную проверку](../concepts/rules.md#client-checks), которую автоматически выбирает Smart Protection.
          * [**Web Application Firewall**](../concepts/rules.md#waf-rules) — правило, которое подключает набор правил из профиля WAF.
      
              Для правила WAF выберите или [создайте профиль Cloud WAF](waf-profile-create.md).
      1. Выберите [режимы защиты](../concepts/profiles.md#protection-mode), в которых будет действовать правило:
      
          * **Все режимы** (по умолчанию).
          * **«Повышенная защита» и «Под атакой»**.
          * **«Под атакой»**.
      
      1. Выберите [действие](../concepts/rules.md#rule-action):
          * Для базового правила: 
            * `Запретить`;
            * `Разрешить`;
            * `Показать капчу` — будет показана капча, выбранная в профиле безопасности.
            
          
          * Для правила Smart Protection или WAF:
      
            * `Полная защита` — подозрительные запросы отправляются на [дополнительную проверку](../concepts/rules.md#client-checks), которую автоматически выбирает Smart Protection.
            * `Защита API` — после проверки подозрительные запросы блокируются.
      
      1. (Опционально) Выберите или [создайте](template-create.md) шаблон ответа, который будет возвращаться клиенту при срабатывании правила. По умолчанию используется стандартный шаблон Yandex Cloud.
      1. В блоке **Условия на трафик** определите трафик, для анализа которого будет использоваться правило:
         * `Весь трафик` — правило будет использоваться для анализа всего трафика.
         * `При условии` — правило будет использоваться для анализа трафика, заданного в поле **Условия**:
         
             * `IP` — IP-адрес, диапазон адресов, регион адресов или [список адресов](../concepts/lists.md);
             * `HTTP header` — строка в заголовке HTTP;
             * `Request URI` — путь запроса;
             * `Host` — домен, на который пришел запрос;
             * `HTTP method` — метод запроса;
             * `Cookie` — строка в заголовке cookie.
             * `Запрос к статическому ресурсу` — запросы к статическим ресурсам (`Да`) или к другим ресурсам (`Нет`).
             * `Bot name` — имена легитимных ботов, принадлежащих различным компаниям и сервисам.
             * `Bot category` — категории верифицированных ботов по их назначению или характеру действий.
             * `Verified bot` — фильтрация по признаку верификации бота (`Да` или `Нет`).
             * `Bot score` — фильтрация по уровню роботизированности запроса: от `0` (самый низкий уровень, человек) до `100` (самый высокий уровень, бот).
             * `FingerPrint` — [отпечаток](../concepts/botes.md#fingerprint) SSL/TLS‑соединения.
         
             Вы можете задать несколько условий. Для этого в поле **Условия** выберите все необходимые типы условий.
         
             Вы также можете задать несколько условий одного типа. Для этого в секции с нужным условием нажмите ![plus-sign](../../_assets/console-icons/plus.svg) **и** или ![plus-sign](../../_assets/console-icons/plus.svg) **или**.
         
             Чтобы удалить условие, нажмите ![options](../../_assets/console-icons/trash-bin.svg).
      
      1. Нажмите кнопку **Добавить**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Чтобы посмотреть список имеющихся профилей безопасности в каталоге по умолчанию, выполните команду:

      ```bash
      yc smartwebsecurity security-profile list
      ```
      
      Результат:
      
      ```text
      +----------------------+-------------------+---------------------+----------------+------------+-------------+
      |          ID          |       NAME        |       CREATED       | DEFAULT ACTION | CAPTCHA ID | RULES COUNT |
      +----------------------+-------------------+---------------------+----------------+------------+-------------+
      | fev3s055oq64******** | my-new-profile    | 2024-08-05 06:57:18 | DENY           |            |           1 |
      | fevlqk8vei9p******** | my-sample-profile | 2024-08-05 06:57:28 | DENY           |            |           2 |
      +----------------------+-------------------+---------------------+----------------+------------+-------------+
      ```

  1. Обновите профиль безопасности, применив к нему [YAML](https://ru.wikipedia.org/wiki/YAML)-конфигурацию, содержащую описание как уже имеющихся, так и новых правил безопасности, которые необходимы для профиля:

      1. Чтобы получить YAML-конфигурацию уже имеющихся в профиле правил безопасности, выполните команду, указав имя или идентификатор профиля безопасности:

          ```bash
          yc smartwebsecurity security-profile get <имя_или_идентификатор_профиля_безопасности>
          ```
          
          {% cut "Результат:" %}
          
          ```yaml
          id: fev450d61ucv********
          folder_id: b1gt6g8ht345********
          cloud_id: b1gia87mbaom********
          labels:
            label1: value1
            label2: value2
          name: my-new-profile
          description: my description
          default_action: DENY
          security_rules:
            - name: rule-condition-deny
              priority: "11111"
              dry_run: true
              rule_condition:
                action: DENY
                condition:
                  authority:
                    authorities:
                      - exact_match: example.com
                      - exact_match: example.net
                  http_method:
                    http_methods:
                      - exact_match: GET
                      - exact_match: POST
                  request_uri:
                    path:
                      prefix_match: /search
                    queries:
                      - key: firstname
                        value:
                          pire_regex_match: .ivan.
                      - key: lastname
                        value:
                          pire_regex_not_match: .petr.
                  headers:
                    - name: User-Agent
                      value:
                        pire_regex_match: .curl.
                    - name: Referer
                      value:
                        pire_regex_not_match: .bot.
                  source_ip:
                    ip_ranges_match:
                      ip_ranges:
                        - 1.2.33.44
                        - 2.3.4.56
                    ip_ranges_not_match:
                      ip_ranges:
                        - 8.8.0.0/16
                        - 10::1234:1abc:1/64
                    geo_ip_match:
                      locations:
                        - ru
                        - es
                    geo_ip_not_match:
                      locations:
                        - us
                        - fm
                        - gb
              description: My first security rule. This rule it's just example to show possibilities of configuration.
          created_at: "2024-08-05T17:54:48.898624Z"
          ```
          
          {% endcut %}

      1. Скопируйте в любой текстовый редактор и сохраните в файл текущую конфигурацию правил (содержимое блока `security_rules`), добавив в нее новые правила, например:

          {% cut "security-rules.yaml" %}
          
          ```yaml
          - name: rule-condition-deny
            description: My first security rule. This rule it's just example to show possibilities of configuration.
            priority: "11111"
            dry_run: true
            rule_condition:
              action: DENY
              condition:
                authority:
                  authorities:
                    - exact_match: example.com
                    - exact_match: example.net
                http_method:
                  http_methods:
                    - exact_match: GET
                    - exact_match: POST
                request_uri:
                  path:
                    prefix_match: /search
                  queries:
                    - key: firstname
                      value:
                        pire_regex_match: .ivan.
                    - key: lastname
                      value:
                        pire_regex_not_match: .petr.
                headers:
                  - name: User-Agent
                    value:
                      pire_regex_match: .curl.
                  - name: Referer
                    value:
                      pire_regex_not_match: .bot.
                source_ip:
                  ip_ranges_match:
                    ip_ranges:
                      - 1.2.33.44
                      - 2.3.4.56
                  ip_ranges_not_match:
                    ip_ranges:
                      - 8.8.0.0/16
                      - 10::1234:1abc:1/64
                  geo_ip_match:
                    locations:
                      - ru
                      - es
                  geo_ip_not_match:
                    locations:
                      - us
                      - fm
                      - gb
          - name: rule-condition-allow
            description: Let's show how to whitelist IP.
            priority: "2"
            rule_condition:
              action: ALLOW
              condition:
                source_ip:
                  ip_ranges_match:
                    ip_ranges:
                      - 44.44.44.44-44.44.44.45
                      - 44.44.44.77
          - name: smart-protection-full
            description: Enable smart protection. Allow to show captcha on /search prefix.
            priority: "11"
            smart_protection:
              mode: FULL
              condition:
                request_uri:
                  path:
                    prefix_match: /search
          - name: smart-protection-api
            description: Enable smart protection with mode API. We are not expect to see captcha on /api prefix.
            priority: "10"
            smart_protection:
              mode: API
              condition:
                request_uri:
                  path:
                    prefix_match: /api
          ```
          
          Где: `priority` — [приоритет](../concepts/rules.md#rules-order) правила.
          
          {% endcut %}

          {% note alert %}
            
          При изменении правил в профиле безопасности все существующие правила будут удалены. Поэтому YAML-файл с изменениями должен содержать полный набор правил, который будет действовать в профиле безопасности.
            
          {% endnote %}

      1. Чтобы внести изменения в профиль безопасности, выполните команду, указав имя или идентификатор профиля:

          ```bash
          yc smartwebsecurity security-profile update <имя_или_идентификатор_профиля_безопасности> \
              --security-rules-file <путь_к_файлу_с_правилами_безопасности>
          ```

          Где `--security-rules-file` — путь к [YAML](https://ru.wikipedia.org/wiki/YAML)-файлу с описанием правил безопасности.

          {% cut "Результат:" %}
          
          ```yaml
          id: fevr4g3121vn********
          folder_id: b1g07hj5r6i4********
          cloud_id: b1gia87mbaom********
          name: my-sws-profile
          default_action: ALLOW
          security_rules:
            - name: rule-condition-deny
              description: My first security rule. This rule it's just example to show possibilities of configuration.
              priority: "11111"
              dry_run: true
              rule_condition:
                action: DENY
                condition:
                  authority:
                    authorities:
                      - exact_match: example.com
                      - exact_match: example.net
                  http_method:
                    http_methods:
                      - exact_match: GET
                      - exact_match: POST
                  request_uri:
                    path:
                      prefix_match: /search
                    queries:
                      - key: firstname
                        value:
                          pire_regex_match: .ivan.
                      - key: lastname
                        value:
                          pire_regex_not_match: .petr.
                  headers:
                    - name: User-Agent
                      value:
                        pire_regex_match: .curl.
                    - name: Referer
                      value:
                        pire_regex_not_match: .bot.
                  source_ip:
                    ip_ranges_match:
                      ip_ranges:
                        - 1.2.33.44
                        - 2.3.4.56
                    ip_ranges_not_match:
                      ip_ranges:
                        - 8.8.0.0/16
                        - 10::1234:1abc:1/64
                    geo_ip_match:
                      locations:
                        - ru
                        - es
                    geo_ip_not_match:
                      locations:
                        - us
                        - fm
                        - gb
            - name: rule-condition-allow
              description: Let's show how to whitelist IP.
              priority: "2"
              rule_condition:
                action: ALLOW
                condition:
                  source_ip:
                    ip_ranges_match:
                      ip_ranges:
                        - 44.44.44.44-44.44.44.45
                        - 44.44.44.77
            - name: smart-protection-full
              description: Enable smart protection. Allow to show captcha on /search prefix.
              priority: "11"
              smart_protection:
                mode: FULL
                condition:
                  request_uri:
                    path:
                      prefix_match: /search
            - name: smart-protection-api
              description: Enable smart protection with mode API. We are not expect to see captcha on /api prefix.
              priority: "10"
              smart_protection:
                mode: API
                condition:
                  request_uri:
                    path:
                      prefix_match: /api
          created_at: "2024-07-27T20:37:36.389730Z"
          ```
          
          {% endcut %}

  Подробнее о команде `yc smartwebsecurity security-profile update` в [справочнике CLI](../../cli/cli-ref/smartwebsecurity/cli-ref/security-profile/update.md).

- Terraform {#tf}

  [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
  
  Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
  
  Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../terraform/index.md).

  Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
  
  
  Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../terraform/authentication.md) соответствующим способом.

  1. Откройте файл конфигурации Terraform и измените фрагмент с описанием профиля безопасности `yandex_sws_security_profile`: добавьте блок `security_rule` c правилом безопасности.

      ```hcl
      resource "yandex_sws_security_profile" "demo-profile-simple" {
        name                             = "<имя_профиля_безопасности>"
        default_action                   = "DENY"
        captcha_id                       = "<идентификатор_капчи>"
        advanced_rate_limiter_profile_id = "<идентификатор_ARL_профиля>"

        # Правило Smart Protection
        security_rule {
          name     = "smart-protection"
          priority = 99999

          smart_protection {
            mode = "API"
          }
        }

        #Базовое правило
        security_rule {
          name = "base-rule-geo"
          priority = 100000
          rule_condition {
            action = "ALLOW"
            condition {
              source_ip {
                geo_ip_match {
                  locations = ["ru", "kz"]
                }
              }
            }
          }
        }

        # Правило c WAF профилем
        security_rule {
          name     = "waf"
          priority = 88888

          waf {
            mode           = "API"
            waf_profile_id = "<идентификатор_WAF_профиля>"
          }
        }
      }
      ```

      Подробнее о параметрах ресурса `yandex_sws_security_profile` в [документации провайдера](../../terraform/resources/sws_security_profile.md).

  1. Создайте ресурсы:

      1. В терминале перейдите в директорию с конфигурационным файлом.
      1. Проверьте корректность конфигурации с помощью команды:
      
         ```bash
         terraform validate
         ```
      
         Если конфигурация является корректной, появится сообщение:
      
         ```bash
         Success! The configuration is valid.
         ```
      
      1. Выполните команду:
      
         ```bash
         terraform plan
         ```
      
         В терминале будет выведен список планируемых изменений: ресурсы и/или выходные переменные. На этом этапе изменения не будут внесены. Если в конфигурации есть ошибки, Terraform на них укажет.
      1. Примените изменения конфигурации:
      
         ```bash
         terraform apply
         ```
      
      1. Подтвердите изменения: введите в терминале слово `yes` и нажмите **Enter**.

  Проверить изменение ресурсов можно в [консоли управления](https://console.yandex.cloud) или с помощью команды [CLI](../../cli/index.md):

  ```bash
  yc smartwebsecurity security-profile get <идентификатор_профиля_безопасности>
  ```

- API {#api}

  Воспользуйтесь методом REST API [update](../api-ref/SecurityProfile/update.md) для ресурса [SecurityProfile](../api-ref/SecurityProfile/index.md) или вызовом gRPC API [SecurityProfileService/Update](../api-ref/grpc/SecurityProfile/update.md).

{% endlist %}

Если для базового правила по умолчанию установлено действие `Запретить` и запросы отправляются на проверку в SmartCaptcha, [добавьте](captcha-rule.md) разрешающее правило. Приоритет правил описан в разделе [Общие принципы работы правил](../concepts/rules.md#rules-order).

#### Полезные ссылки {#see-also}

* [Изменить правило в профиле безопасности](rule-update.md)
* [Удалить правило из профиля безопасности](rule-delete.md)
* [Правило для Yandex SmartCaptcha](captcha-rule.md)