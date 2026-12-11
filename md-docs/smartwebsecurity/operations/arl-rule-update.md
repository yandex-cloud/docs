[Документация Yandex Cloud](../../index.md) > [Yandex Smart Web Security](../index.md) > [Пошаговые инструкции](index.md) > Профиль ARL > Изменить правило

# Изменить правило в профиле ARL

В [профиле ARL](../concepts/arl.md) можно изменить только правила ARL. Базовые [правила](../concepts/rules.md), а также правила Smart Protection и WAF [изменяются в профиле безопасности](rule-update.md).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находится профиль ARL.
  1. [Перейдите](https://console.yandex.cloud/link/smartwebsecurity) в сервис **Smart Web Security**.
  1. На панели слева выберите ![image](../../_assets/smartwebsecurity/arl.svg) **Профили ARL**.
  1. Выберите профиль, в котором вы хотите изменить правило.
  1. В строке с нужным правилом нажмите ![options](../../_assets/console-icons/ellipsis.svg) → ![pencil](../../_assets/console-icons/pencil.svg) **Редактировать**. В открывшемся окне:

      1. Измените основные параметры правила:

          * **Имя**.
          * **Описание**.
          * **Приоритет** правила. Чем меньше значение параметра, тем больший приоритет у правила.
          * Настройку опции логирования без применения действия правила (dry run).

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

      1. Измените способ подсчета запросов и характеристики, по которым запросы будут объединяться в группы:

          * `Без группировки` — считать каждый запрос по отдельности.
          * `По характеристикам` — считать группы запросов, объединенных одной или несколькими характеристиками. 
          
              * Выберите характеристику для группировки:
          
                  Автоматическая группировка | Группировка по ключу
                  ---|---
                  `Request path` — путь запроса | `HTTP cookie` —  строка в заголовке cookie
                  `HTTP method` — метод запроса | `HTTP header` — строка в заголовке HTTP
                  `IP-адрес` — IP-адрес, с которого пришел запрос | `Query params` — строка в параметрах запроса.
                  `Регион` — регион, которому принадлежат IP-адреса запросов |
                  `Host` — домен, на который пришел запрос |
          
                  Для группировки по ключу укажите значение ключа.
          
              * (Опционально) Включите опцию `Учитывать регистр`, чтобы характеристики с одинаковыми значениями, но в разном регистре попадали в разные группы.
          
          Задайте лимит запросов или лимит запросов на группу, а также временной интервал (от `1 секунды` до `60 минут`), за который рассчитывать лимит. К запросам сверх лимита применяется выбранное действие.

      1. В блоке **При превышении лимита запросов** выберите действие:
         
         * `Блокировать запросы свыше лимита` (доступно без группировки запросов) — заблокировать все запросы, которые поступят в период, заданный в лимите запросов.
         * `Временно блокировать все запросы` (доступно при группировке запросов) и укажите период времени, в течение которого запросы будут блокироваться.
         * `Показать капчу для запросов свыше лимита` — отправлять на капчу все запросы, которые поступят в период, заданный в лимите запросов. Капчу можно настроить в [профиле безопасности](profile-create.md), к которому подключен профиль ARL.

      1. Выберите или [создайте](template-create.md) шаблон ответа, который будет возвращаться клиенту при срабатывании правила. По умолчанию используется стандартный шаблон Yandex Cloud.
      1. Нажмите **Сохранить правило**.


- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды:

     ```bash
     yc smartwebsecurity advanced-rate-limiter advanced-rate-limiter-profile update --help
     ```

  Параметр `--advanced-rate-limiter-rules` заменяет полный список правил профиля. Перед обновлением получите профиль и сохраните массив `advancedRateLimiterRules` из ответа в файл `rules.json`:
  
  ```bash
  yc smartwebsecurity advanced-rate-limiter advanced-rate-limiter-profile get \
    --id <идентификатор_профиля> \
    --format json
  ```

  1. В файле `rules.json` измените нужное правило. Например, настройте ограничение до десяти POST-запросов к `/api/login` с одного IP-адреса за 60 секунд:

     ```json
     [
       {
         "name": "login-per-ip",
         "priority": 100,
         "description": "Не более десяти запросов к /api/login с одного IP за минуту",
         "dryRun": false,
         "dynamicQuota": {
           "action": "DENY",
           "limit": "10",
           "period": "60",
           "condition": {
             "requestUri": {
               "path": {
                 "exactMatch": "/api/login"
               }
             },
             "httpMethod": {
               "httpMethodMatcher": {
                 "exactMatch": "POST"
               }
             }
           },
           "characteristics": [
             {
               "simpleCharacteristic": {
                 "type": "IP"
               }
             }
           ]
         }
       }
     ]
     ```

     В каждом правиле укажите уникальные `name` и `priority`. Чем меньше значение `priority`, тем выше приоритет правила.
     
     Для `staticQuota` сервис считает все подходящие запросы вместе. Для `dynamicQuota` сервис группирует запросы по характеристикам. Можно указать до трех характеристик: `REQUEST_PATH`, `HTTP_METHOD`, `IP`, `GEO` или `HOST`.
     
     Чтобы проверить правило без блокировки запросов, укажите `"dryRun": true`. Для перевода правила в рабочий режим укажите `"dryRun": false`.

  1. Обновите список правил профиля:

     ```bash
     yc smartwebsecurity advanced-rate-limiter advanced-rate-limiter-profile update \
       --id <идентификатор_профиля> \
       --advanced-rate-limiter-rules "$(cat rules.json)"
     ```

     Где:

     * `--id` — идентификатор профиля ARL.
     * `--advanced-rate-limiter-rules` — полный список правил ARL в формате JSON. Параметр заменяет существующий список правил.


- Terraform {#tf}

  [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
  
  Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
  
  Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../terraform/index.md).

  Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
  
  
  Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../terraform/authentication.md) соответствующим способом.

  Чтобы изменить правило в профиле ARL:

  1. Откройте файл конфигурации Terraform и в описании профиля ARL `yandex_sws_advanced_rate_limiter_profile` измените блок `advanced_rate_limiter_rule` с правилом безопасности.

      ```hcl
      # Профиль ARL

      resource "yandex_sws_advanced_rate_limiter_profile" "arl-profile" {
        name        = "<имя_профиля>"
        description = "<описание_профиля>"


        # Правило 1

        advanced_rate_limiter_rule {
          name        = "<новое_имя_правила>"
          priority    = <новый_приоритет_правила>
          description = "<новое_описание_правила>"
          dry_run     = true

          static_quota {
            action = "DENY"
            limit  = <новый_лимит_правила>
            period = <новый_период_правила>
            condition {
              request_uri {
                path {
                  exact_match = "/api"
                }
              }
            }
          }
        }

        # Правило 2

        advanced_rate_limiter_rule {
          name        = "<имя_правила>"
          priority    = <приоритет_правила>
          description = "<описание_правила>"
          dry_run     = true

          static_quota {
            action = "DENY"
            limit  = <лимит_правила>
            period = <период_правила>
            condition {
              source_ip {
                geo_ip_match {
                  locations = ["ru", "kz"]
                }
              }
            }
          }
        }
      }
      ```

      Подробнее о параметрах ресурса `yandex_sws_advanced_rate_limiter_profile` в [документации провайдера](../../terraform/resources/sws_advanced_rate_limiter_profile.md).

  1. Примените изменения:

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

       Проверить изменение ресурсов можно в [консоли управления](https://console.yandex.cloud).

- API {#api}

  Воспользуйтесь методом REST API [update](../advanced_rate_limiter/api-ref/AdvancedRateLimiterProfile/update.md) для ресурса [AdvancedRateLimiterProfile](../advanced_rate_limiter/api-ref/AdvancedRateLimiterProfile/index.md) или вызовом gRPC API [AdvancedRateLimiterProfile/Update](../advanced_rate_limiter/api-ref/grpc/AdvancedRateLimiterProfile/update.md).

{% endlist %}

#### Полезные ссылки {#see-also}

[Удалить правило из профиля безопасности](rule-delete.md)