# Миграция с {{ prometheus-name }} в {{ monium-full-name }} без простоя

В этом руководстве вы перенесете сбор метрик с собственного {{ prometheus-name }} в [{{ monium-full-name }}](../../monium/overview.md) без простоя мониторинга. Вы настроите защиту от взрыва кардинальности и утечки персональных данных. Также вы подключите поиск новых кодов ошибок по логам и доставку алертов через [{{ sf-full-name }}](../../functions/operations/function/function-create.md), [{{ cns-full-name }}](../../notifications/concepts/topics.md) и [{{ message-queue-full-name }}](../../message-queue/concepts/dlq.md).

## Архитектура решения {#architecture}

Миграция проходит в два этапа: сначала вы запускаете параллельную запись метрик (dual-write), затем отключаете исходный {{ prometheus-name }}. В стенд входят три группы компонентов:

* Приложения и шлюз телеметрии на виртуальной машине {{ compute-name }} (`standard-v3`, Docker Compose):
  * Микросервисы `order-api` и `payment-worker` с OpenTelemetry SDK. Они передают `trace_id` и `span_id` в JSON-логи и содержат эндпоинты для инъекции сбоев (`/fault/latency-500`, `/fault/cardinality-bomb`, `/fault/pii-leak`).
  * Исходный {{ prometheus-name }}, который собирает метрики до переключения.
  * OpenTelemetry Collector (`otel-collector-contrib`) — шлюз телеметрии. Он нормализует пути `/orders/{id}`, ограничивает число меток до 10 при лимите [{{ managed-prometheus-name }}](../../monium/operations/prometheus/index.md#limits-per-endpoint) в 29 меток, отфильтровывает значения `NaN` и `±Inf` и заменяет персональные данные на `[REDACTED]`. Для защиты от кратковременных обрывов связи коллектор буферизует данные в `sending_queue` (для OTLP) и `remote_write_queue` (для Remote Write) и отправляет метрику пульса `otel_collector_heartbeat`.
  * Два независимых приемника метрик с разными контрактами авторизации: OTLP gRPC (`{{ api-host-monium }}:443`) и {{ managed-prometheus-name }} Remote Write (`https://{{ api-host-monitoring-1 }}/prometheus/workspaces/<workspace_id>/api/v1/write`).
* Наблюдаемость и алертинг в {{ monium-name }}:
  * Воркспейс [{{ managed-prometheus-name }}](../../monium/operations/prometheus/index.md) с перенесенными файлами `recording_rules.yml`, `alerting_rules.yml` и `alertmanager.yml`.
  * Корреляция [логов и трейсов](../../monium/traces/operations/traces-logs.md), анализ [критического пути](../../monium/traces/operations/critical-path.md) и [метрика по логам](../../monium/logs/aggregates.md) с агрегацией `uniqueNewfound` за окно в 1 минуту.
  * [Композитный алерт](../../monium/operations/alert/create-composite-alert.md), который объединяет пороговый алерт по ошибкам и всплеск новых кодов ошибок, а также мета-алерт отсутствия данных (Dead Man's Switch) по метрике `otel_collector_heartbeat`. Оба алерта вызывают канал уведомлений [{{ sf-name }}](../../monium/operations/alert/create-channel-function.md).
  * (Опционально) [Дашборд](../../monium/operations/dashboard/create.md) контроля миграции в интерфейсе {{ monium-name }}.
* Гарантированная доставка алертов:
  * Асинхронная функция `prom2monium-alert-router-to-cns` в {{ sf-name }}. Она получает ключи доступа из [{{ lockbox-name }}](../../lockbox/concepts/index.md) и берет идентификатор каталога из переменной окружения `FOLDER_ID`.
  * Топик {{ cns-name }} с атрибутом `SQSServiceAccountId` и логированием доставки в {{ cloud-logging-name }}. Он выполняет веерную рассылку (fan-out) в очередь {{ message-queue-name }} (`prom2monium-sre-alerts-queue`) с очередью недоставленных сообщений (Dead Letter Queue, DLQ) `prom2monium-sre-alerts-dlq` и опциональную SMS-подписку в песочнице {{ cns-short-name }}.

## Перед началом работы {#before-you-begin}

1. Создайте облако и каталог в [консоли управления]({{ link-console-main }}).
1. Скачайте исходный код стенда из [репозитория](https://github.com/Santaniel0/yc-prometheus-monium-cns/tree/v1.0.0) (или [архив проверенной версии](https://github.com/Santaniel0/yc-prometheus-monium-cns/archive/refs/tags/v1.0.0.zip)) и перейдите в каталог проекта.
1. Установите и настройте:
   * [{{ TF }}](../../tutorials/infrastructure-management/terraform-quickstart.md) версии 1.6 или выше;
   * [AWS CLI](../../notifications/operations/topics/topic-create.md#aws-cli) или Python 3.12+ с пакетами `boto3`, `requests`, `PyYAML`;
   * [интерфейс командной строки (CLI)](../../cli/quickstart.md) (утилиту `yc`) для получения IAM-токена (`yc iam create-token`);
   * SSH-ключ для подключения к виртуальной машине {{ compute-name }}.
1. Убедитесь, что у вашей учетной записи есть права администратора каталога и роль `iam.serviceAccounts.user` для назначения сервисных аккаунтов.

### Необходимые платные ресурсы {#paid-resources}

В стоимость поддержки инфраструктуры входят:

* плата за виртуальную машину ([тарифы {{ compute-name }}](../../compute/pricing.md));
* плата за хранение и обработку телеметрии ([тарифы {{ monium-name }}](../../monium/pricing.md));
* плата за хранение и чтение секрета ([тарифы {{ lockbox-name }}](../../lockbox/pricing.md));
* плата за вызовы функции ([тарифы {{ sf-name }}](../../functions/pricing.md));
* плата за отправку уведомлений ([тарифы {{ cns-name }}](../../notifications/pricing.md));
* плата за запросы к очередям ([тарифы {{ message-queue-name }}](../../message-queue/pricing.md)).

После завершения проверки удалите ресурсы по инструкции из раздела [Как удалить созданные ресурсы](#cleanup).

## Подготовка инфраструктуры {#prepare-infrastructure}

### Соберите архив функции и разверните базовую инфраструктуру {#deploy-terraform}

На этом шаге вы развернете сеть, виртуальную машину, очереди, секрет и функцию маршрутизации алертов. Все ресурсы создаются с префиксом `prom2monium-` из переменной `name_prefix`. Конфигурация `infra/main.tf` создает:

* сеть {{ vpc-name }}, подсеть в зоне `ru-central1-a` и группу безопасности с доступом к портам `22`, `8000` и `9090` только с вашего IP-адреса (`admin_cidr`);
* шесть сервисных аккаунтов с минимальными правами:
  * `prom2monium-sa-otel-otlp` — роль `monium.telemetry.writer` и API-ключ со scope `yc.monium.telemetry.write` для OTLP gRPC;
  * `prom2monium-sa-prom-rw` — роль `{{ roles-monitoring-editor }}` и отдельный API-ключ для {{ managed-prometheus-name }} Remote Write;
  * `prom2monium-sa-alert-invoker` — роль `{{ roles-functions-invoker }}` (на функцию `prom2monium-alert-router-to-cns`) и `{{ roles-functions-viewer }}` для канала уведомлений {{ monium-name }};
  * `prom2monium-sa-cns-publisher` — роль `notifications.publisher` на каталог (так как [ролевая модель {{ cns-name }}](../../notifications/security/index.md#roles-list) не поддерживает назначение на отдельный топик), роль `{{ roles-lockbox-payloadviewer }}` на секрет {{ lockbox-name }} и статический ключ доступа;
  * `prom2monium-sa-cns-to-ymq` — роли `ymq.writer` (для доставки из {{ cns-name }} в {{ message-queue-name }}) и `{{ roles-functions-invoker }}` (для блока `async_invocation` функции {{ sf-name }});
  * `prom2monium-sa-ymq-admin` — роли `ymq.admin`, `notifications.admin` и `iam.serviceAccounts.user` (на сервисный аккаунт `prom2monium-sa-cns-to-ymq`) для создания очередей {{ message-queue-name }}, управления топиком {{ cns-name }} с `SQSServiceAccountId` и проверки сообщений;
* секрет {{ lockbox-name }} с ключами `CNS_ACCESS_KEY_ID` и `CNS_SECRET_ACCESS_KEY`;
* очереди {{ message-queue-name }}: `prom2monium-sre-alerts-dlq` и `prom2monium-sre-alerts-queue` с политикой перенаправления `RedrivePolicy` (`maxReceiveCount = 3`);
* функцию `prom2monium-alert-router-to-cns` в {{ sf-name }} с включенным [асинхронным вызовом](../../functions/operations/function/function-invoke-async.md) и `ymq_failure_target` на DLQ;
* виртуальную машину {{ compute-name }} с Docker и Docker Compose (через `cloud-init.yaml`).

{% note warning %}

В переменной `admin_cidr` укажите конкретный доверенный IP-адрес в формате `<ваш-IP>/32`. Не оставляйте `0.0.0.0/0` в продуктивной среде: порт `8000` открывает тестовые эндпоинты инъекции сбоев без аутентификации, а порт `9090` — веб-интерфейс исходного {{ prometheus-name }}. В продакшене используйте VPN, bastion-хост или OS Login.

{% endnote %}

Выполните команды из корня проекта:

```bash
python scripts/package_function.py
cp infra/terraform.tfvars.example infra/terraform.tfvars
# Заполните cloud_id, folder_id, admin_cidr (<ваш-IP>/32) и ssh_public_key в infra/terraform.tfvars
terraform -chdir=infra init
terraform -chdir=infra apply
```

### Создайте топик {{ cns-name }} и подписку на {{ message-queue-name }} {#setup-cns}

На этом шаге вы создадите топик {{ cns-name }} и свяжете его с очередью `prom2monium-sre-alerts-queue`.

{% note warning %}

При создании топика {{ cns-name }} обязательно передайте атрибут `SQSServiceAccountId` с идентификатором сервисного аккаунта `prom2monium-sa-cns-to-ymq` (роль `ymq.writer`). Без этого атрибута {{ cns-name }} не сможет отправлять сообщения в {{ message-queue-name }}. При создании подписки с протоколом `sqs` в параметре `--notification-endpoint` указывайте URL очереди, а не ARN.

{% endnote %}

{% list tabs %}

- AWS CLI {#cns-aws-cli}

  1. Экспортируйте статический ключ сервисного аккаунта `prom2monium-sa-ymq-admin` и создайте топик с привязкой `prom2monium-sa-cns-to-ymq`:

     ```bash
     export AWS_ACCESS_KEY_ID=$(terraform -chdir=infra output -raw ymq_provisioner_access_key)
     export AWS_SECRET_ACCESS_KEY=$(terraform -chdir=infra output -raw ymq_provisioner_secret_key)
     export SA_CNS_TO_YMQ=$(terraform -chdir=infra output -raw sa_cns_to_ymq_id)
     export YMQ_QUEUE_URL=$(terraform -chdir=infra output -raw ymq_queue_url)

     aws sns create-topic \
       --endpoint-url https://{{ cns-host }}/ \
       --region {{ region-id }} \
       --name prom2monium-sre-alerts \
       --attributes "{\"SQSServiceAccountId\":\"${SA_CNS_TO_YMQ}\"}"
     ```

  1. Подпишите очередь {{ message-queue-name }} на созданный топик:

     ```bash
     export CNS_TOPIC_ARN=<ARN_созданного_топика>

     aws sns subscribe \
       --endpoint-url https://{{ cns-host }}/ \
       --region {{ region-id }} \
       --topic-arn "${CNS_TOPIC_ARN}" \
       --protocol sqs \
       --notification-endpoint "${YMQ_QUEUE_URL}"
     ```

  1. (Опционально) Включите [логирование доставки](../../notifications/operations/configure-logging.md) и добавьте тестовый номер телефона из [песочницы SMS](../../notifications/operations/sms/test-number-create.md):

     ```bash
     aws sns subscribe \
       --endpoint-url https://{{ cns-host }}/ \
       --region {{ region-id }} \
       --topic-arn "${CNS_TOPIC_ARN}" \
       --protocol sms \
       --notification-endpoint "+79991112233"
     ```

- Python-скрипт {#cns-python}

  ```bash
  export AWS_ACCESS_KEY_ID=$(terraform -chdir=infra output -raw ymq_provisioner_access_key)
  export AWS_SECRET_ACCESS_KEY=$(terraform -chdir=infra output -raw ymq_provisioner_secret_key)

  python scripts/setup_cns.py \
    --topic-name prom2monium-sre-alerts \
    --sqs-service-account-id "$(terraform -chdir=infra output -raw sa_cns_to_ymq_id)" \
    --ymq-queue-url "$(terraform -chdir=infra output -raw ymq_queue_url)"
  ```

{% endlist %}

Скопируйте полученный `TopicArn`, укажите его в `cns_topic_arn` в файле `infra/terraform.tfvars` и обновите переменную окружения функции:

```bash
terraform -chdir=infra apply
```

### Создайте воркспейс {{ managed-prometheus-name }} и запустите параллельную запись {#start-dual-write}

На этом шаге вы подготовите приемник метрик в {{ monium-name }} и запустите стенд с OpenTelemetry Collector на виртуальной машине.

1. Откройте [{{ monium-name }}]({{ link-monium }}), выберите слева **Поставка и хранение** → **Prometheus** и нажмите **Создать воркспейс**. Скопируйте идентификатор воркспейса (`PROM_WORKSPACE_ID`).
1. Получите API-ключи из выводов {{ TF }} на локальной машине:

   ```bash
   terraform -chdir=infra output -raw otel_otlp_api_key
   terraform -chdir=infra output -raw prom_remote_write_api_key
   ```

1. Скопируйте директории `docker-compose/` и `rules/` на виртуальную машину:

   ```bash
   export VM_IP=$(terraform -chdir=infra output -raw vm_public_ip)
   scp -r docker-compose rules yc-user@${VM_IP}:/opt/prom2monium/
   ```

1. Подключитесь к ВМ по SSH и скопируйте шаблон `.env.example` в `/opt/prom2monium/docker-compose/.env`. Укажите `MONIUM_PROJECT` (`folder__<идентификатор_каталога>`, например `folder__{{ folder-id-example }}`), `MONIUM_API_KEY`, `PROM_WORKSPACE_ID` и `PROM_RW_API_KEY`. Значения `MONIUM_CLUSTER`, `MONIUM_SERVICE` и `OTEL_CONFIG_FILE=otel-collector-hardened.yaml` можно оставить по умолчанию. Ограничьте права на файл с ключами и запустите стенд:

   ```bash
   cd /opt/prom2monium/docker-compose
   chmod 0600 /opt/prom2monium/docker-compose/.env
   docker compose up -d --build
   docker compose ps
   ```

OpenTelemetry Collector (`otel-collector-hardened.yaml`) начинает параллельно отправлять телеметрию в два приемника:

* OTLP gRPC (`{{ api-host-monium }}:443`) — сжатие `zstd`, заголовки `Authorization: Api-Key ...` (ключ со scope `yc.monium.telemetry.write`), `x-monium-project: folder__<идентификатор_каталога>`, `x-monium-cluster` и `x-monium-service`. Подробнее см. в разделах [Настройка OTel Collector](../../monium/collector/opentelemetry.md) и [Особенности OTLP](../../monium/collector/otlp-protocol.md).
* {{ managed-prometheus-name }} Remote Write (`https://{{ api-host-monitoring-1 }}/prometheus/workspaces/<workspace_id>/api/v1/write`) — заголовок `Authorization: Bearer ...` от сервисного аккаунта `prom2monium-sa-prom-rw` (`{{ roles-monitoring-editor }}`) и параметр `resource_to_telemetry_conversion.enabled: false`. Подробнее см. в разделе [Запись метрик через Remote API](../../monium/operations/prometheus/ingestion/remote-write.md).

## Перенос правил, метрик по логам и алертинга {#configure-alerting}

### Перенесите правила {{ prometheus-name }} и конфигурацию Alertmanager {#upload-rules}

Чтобы сохранить существующие правила агрегации и оповещений, загрузите их в воркспейс {{ managed-prometheus-name }} через REST API.

{% note warning %}

Перед загрузкой `alertmanager.yml` создайте в каталоге хотя бы один базовый канал уведомлений Email или Telegram с именем `sre-email-channel` ([инструкция](../../monium/operations/alert/create-channel.md)). Встроенный Alertmanager в {{ managed-prometheus-name }} поддерживает только Email, Telegram, SMS и Push. Остальные типы получателей он игнорирует. Если в файле нет ни одного канала из вашего каталога, API отклонит запрос `PUT .../extensions/v1/alertmanager`. Подробнее см. в разделе [Правила алертинга](../../monium/operations/prometheus/alerting-rules.md#alert-manager-create).

{% endnote %}

Загрузите `rules/recording_rules.yml`, `rules/alerting_rules.yml` и `rules/alertmanager.yml` через REST API в формате Base64:

```bash
export YC_IAM_TOKEN=$(yc iam create-token)
python scripts/upload_prom_rules.py \
  --action upload \
  --workspace-id "${PROM_WORKSPACE_ID}"
```

Проверьте в интерфейсе {{ monium-name }} (**Поставка и хранение** → **Prometheus** → ваш воркспейс → вкладки **Правила** и **Алерты**), что правила `checkout_recording_rules` и `checkout_alerting_rules` загружены без ошибок.

### Настройте метрику по логам {#configure-logs-to-metrics}

Создайте [метрику по логам](../../monium/logs/aggregates.md#quick-start), чтобы автоматически выявлять новые коды ошибок `payment-worker`:

1. В [{{ monium-name }}]({{ link-monium }}) откройте **Поставка и хранение** → **Метрики по логам** и нажмите **Создать**.
1. В блоке **Селектор логов** укажите фильтр по каталогу и сервису:

   ```text
   {project="folder__<идентификатор_каталога>", service="checkout-gateway", level="ERROR"} | service="payment-worker"
   ```

   Заголовок `x-monium-service` в OTLP-экспортере задает служебную метку `service` (по умолчанию `checkout-gateway`), а имя исходного приложения передается в атрибутах записи лога. Если вы задали `MONIUM_SERVICE=payment-worker`, используйте `{project="folder__<идентификатор_каталога>", service="payment-worker", level="ERROR"}`.

1. В блоке **Правило вычисления** выберите:
   * **Функция агрегации** — `uniqueNewfound`;
   * **Атрибут для агрегации** — `error_code`;
   * **Окно вычисления** — `1 минута`.
1. В блоке **Итоговая метрика** проверьте селектор и задайте имя метрики `payment_new_error_signatures`.
1. Нажмите **Создать**.

### Создайте канал уведомлений {{ sf-name }}, композитный алерт и контроль потери телеметрии {#configure-native-alerts}

На этом шаге вы подключите функцию `prom2monium-alert-router-to-cns` к алертингу {{ monium-name }}, соберете композитный алерт и настроите контроль обрыва телеметрии.

1. Создайте [канал уведомлений с вызовом функции](../../monium/operations/alert/create-channel-function.md):
   * Откройте **Алерты и SLO** → **Способы уведомлений** → **Создать** → **Канал**.
   * Введите имя `sre-cns-router-channel`, выберите тип **Cloud Functions**, укажите функцию `prom2monium-alert-router-to-cns` и сервисный аккаунт `prom2monium-sa-alert-invoker`.
1. Создайте [политику эскалаций](../../monium/operations/alert/create-escalation.md) `sre-cns-escalation` и добавьте в нее канал `sre-cns-router-channel`.
1. Создайте два исходных [пороговых алерта](../../monium/operations/alert/create-alert.md) с меткой `service = "payment-worker"`:
   * `payment-5xx-threshold` — переходит в `Alarm`, когда запрос `{project="folder__<идентификатор_каталога>", service="payment-worker", name="payment_requests_total", status="500"}` превышает порог за окно вычисления 2 минуты.
   * `payment-new-error-signature` — переходит в `Alarm`, когда метрика `payment_new_error_signatures` (`uniqueNewfound`) превышает `0` за окно 2 минуты (прореживание отключено).
1. Создайте [композитный алерт](../../monium/operations/alert/create-composite-alert.md) `payment-composite-degradation`:
   * Выберите оба исходных алерта (`payment-5xx-threshold` и `payment-new-error-signature`).
   * Задайте группировку по селектору меток `service = "payment-worker"`.
   * Включите опцию **Форсировать статус композита в No Data**.
   * Подключите политику эскалаций `sre-cns-escalation`.
1. Создайте мета-алерт отсутствия данных (Dead Man's Switch) `otel-collector-dead-mans-switch`:
   * Запрос метрики: `{project="folder__<идентификатор_каталога>", service="otel-collector", name="otel_collector_heartbeat"}`.
   * Политика отсутствия данных (**Нет данных**): переводить в статус `No Data` при отсутствии точек более 5 минут.
   * Подключите политику эскалаций `sre-cns-escalation`.

## Проверка работы решения {#experiments}

### Сценарий 1. Переключение без простоя, анализ первопричины и доставка в {{ message-queue-name }} {#experiment-1}

1. Запустите генерацию штатного трафика и инъекцию сбоев `payment-worker` с новым кодом ошибки `ERR_GATEWAY_TIMEOUT_V2`:

   ```bash
   python scripts/run_experiments.py exp1-cutover \
     --order-api-url "http://${VM_IP}:8000" \
     --error-code ERR_GATEWAY_TIMEOUT_V2
   ```

1. Сверьте метрики `payment_worker:error_ratio:rate5m` и `payment_worker:latency_ms:avg5m` в исходном {{ prometheus-name }} (`http://${VM_IP}:9090`) и воркспейсе {{ managed-prometheus-name }}. Значения должны совпадать в пределах интервала сбора (15 секунд).
1. Проверьте срабатывание алертов:
   * В {{ managed-prometheus-name }} правило `PaymentWorkerHighErrorRate` переходит в `FIRING`.
   * Метрика `payment_new_error_signatures` (`uniqueNewfound`) фиксирует код ошибки `ERR_GATEWAY_TIMEOUT_V2` в течение 1–3 минут.
   * Композитный алерт `payment-composite-degradation` переходит в `Alarm` и вызывает функцию `prom2monium-alert-router-to-cns`.
1. Проверьте доставку карточки инцидента через {{ cns-name }} в {{ message-queue-name }}:

   ```bash
   export YMQ_ACCESS_KEY_ID=$(terraform -chdir=infra output -raw ymq_provisioner_access_key)
   export YMQ_SECRET_ACCESS_KEY=$(terraform -chdir=infra output -raw ymq_provisioner_secret_key)

   python scripts/run_experiments.py poll-ymq \
     --ymq-queue-url "$(terraform -chdir=infra output -raw ymq_queue_url)"
   ```

   В теле сообщения придет JSON-карточка с полями `alert_id`, `alert_status: "ALARM"`, `idempotency_key` и ссылкой `monium_url`. Ссылка формируется из переменной окружения `FOLDER_ID`.
1. Выполните анализ первопричины: откройте лог с `ERR_GATEWAY_TIMEOUT_V2` в {{ monium-logs-name }}, перейдите по полю `trace_id` в [{{ traces-name }}](../../monium/traces/operations/traces-logs.md) и проверьте задержку `payment-worker` на вкладке **Критический путь** (см. [Анализ критического пути](../../monium/traces/operations/critical-path.md)).
1. Остановите контейнер `legacy-prometheus` (`docker compose stop legacy-prometheus`). Убедитесь, что метрики и алертинг в {{ monium-name }} продолжают работать без перерыва.

### Сценарий 2. Защита от взрыва кардинальности, значений NaN и утечки персональных данных {#experiment-2}

1. Переключите OpenTelemetry Collector на базовую незащищенную конфигурацию (`OTEL_CONFIG_FILE=otel-collector-naive.yaml` в `.env`, затем `docker compose up -d otel-collector`) и запустите инъекцию проблемного трафика:

   ```bash
   python scripts/run_experiments.py exp2-guard --order-api-url "http://${VM_IP}:8000"
   ```

   Проверьте логи коллектора и {{ traces-name }}:
   * серия `order_api_cardinality_bomb` содержит 35 меток (при лимите в 29 меток), сырой UUID в пути `/orders/<uuid>` и значение `NaN`, поэтому экспортер Remote Write фиксирует ошибки отправки;
   * в спане `checkout_pii_test` и в логах видны открытый токен `Bearer sk-live-9988776655`, номер карты `4111-1111-1111-1234` и адрес `alice.sre@example.com`.
1. Верните защищенную конфигурацию (`OTEL_CONFIG_FILE=otel-collector-hardened.yaml`, затем `docker compose up -d otel-collector`) и повторите команду `exp2-guard`.
1. Проверьте результат:
   * процессор `transform/cardinality_guard` нормализует пути к виду `/orders/{id}` и ограничивает число меток до 10 (ниже лимита в 29 меток);
   * фильтр `filter/drop_invalid_metrics` отбрасывает значения `NaN` и `±Inf`;
   * процессор `transform/pii_scrubber` заменяет чувствительные атрибуты в спанах и теле логов на `[REDACTED]` (см. также [Скрытие чувствительных данных](../../monium/traces/operations/sensitive-attributes.md));
   * счетчик ошибок экспорта `otelcol_exporter_send_failed_metric_points` не растет после инициализации хранилища метрик.

### Сценарий 3. Обрыв связи, контроль потери телеметрии и перенаправление в DLQ {#experiment-3}

1. **Кратковременный обрыв сети (15–60 секунд).** На ВМ заблокируйте исходящий трафик на порт `443` к `{{ api-host-monium }}` с помощью `iptables` на 15–60 секунд, затем снимите правило. Убедитесь по логам коллектора, что очередь OTLP-экспортера (`sending_queue`) буферизовала пакеты и доставила их после восстановления связи без потери данных.
1. **Длительный обрыв (более 5 минут).** Заблокируйте доступ коллектора к `{{ api-host-monium }}` более чем на 5 минут или остановите контейнер `otel-collector`. Убедитесь, что мета-алерт `otel-collector-dead-mans-switch` переходит в `No Data` и отправляет карточку инцидента (`alert_status: "NO_DATA"`, `severity: "HIGH"`) через {{ sf-name }} → {{ cns-name }} → {{ message-queue-name }}.
1. **Отказ потребителя {{ message-queue-name }} и проверка DLQ.** Имитируйте сбой обработки сообщения без подтверждения `DeleteMessage` и убедитесь, что {{ message-queue-name }} перенаправляет алерт в `prom2monium-sre-alerts-dlq`:

   ```bash
   python scripts/run_experiments.py exp3-dlq \
     --ymq-queue-url "$(terraform -chdir=infra output -raw ymq_queue_url)" \
     --ymq-dlq-url "$(terraform -chdir=infra output -raw ymq_dlq_url)"
   ```

## Контрольные показатели проверки стенда {#live-results}

Сценарии проверены в изолированном каталоге {{ yandex-cloud }} в зоне `ru-central1-a`. Параметры стенда: ВМ `standard-v3` (2 vCPU, 4 ГБ RAM, диск `network-hdd` 20 ГБ), Docker `29.10.1`, OpenTelemetry Collector `0.114.0` и {{ sf-name }} на Python 3.12.

| Сценарий | Что проверялось | Контрольный результат |
| --- | --- | --- |
| Переключение без простоя и доставка алертов | Отправка телеметрии в {{ monium-name }} (`{{ api-host-monium }}:443`) и маршрутизация алерта {{ sf-name }} → {{ cns-name }} → {{ message-queue-name }} | Цели `order-api` и `payment-worker` доступны в исходном {{ prometheus-name }}. В {{ monium-name }} после инициализации хранилища доставлены 118 точек метрик, 85 спанов и 6 записей логов (0 ошибок по спанам и логам). Функция вернула код `200`, а карточка инцидента со ссылкой `monium_url` поступила в `prom2monium-sre-alerts-queue`. |
| Защита кардинальности, фильтрация `NaN` и маскирование данных | Инъекция 35 меток, значения `NaN` и открытых секретов (`Authorization`, `card_pan`, `email`) с защищенной конфигурацией коллектора | Запросы `/fault/cardinality-bomb` и `/fault/pii-leak` обработаны без ошибок экспорта спанов и логов. Пути нормализованы к виду `/orders/{id}`, чувствительные поля заменены на `[REDACTED]`. |
| Обрыв связи и перенаправление в DLQ | Блокировка исходящего трафика на `{{ api-host-monium }}:443` на 15 секунд и 3 неподтвержденных чтения из {{ message-queue-name }} | После снятия правила `iptables` экспорт восстановился без потерь спанов и логов. После трех попыток чтения (`maxReceiveCount = 3`) карточка инцидента перенесена в `prom2monium-sre-alerts-dlq`. |

## Инженерные заметки {#pitfalls}

* **Атрибут `SQSServiceAccountId` и роль `iam.serviceAccounts.user`.** Топик {{ cns-name }} без атрибута `SQSServiceAccountId` не доставляет сообщения в {{ message-queue-name }}. Сервисному аккаунту доставки нужна роль `ymq.writer` на каталог, а аккаунту для вызова `CreateTopic` — роли `notifications.admin` и `iam.serviceAccounts.user` (на целевой сервисный аккаунт доставки). В параметре `--notification-endpoint` для протокола `sqs` передавайте URL очереди, а не ARN.
* **Формат сообщения {{ cns-name }} → {{ message-queue-name }}.** В отличие от AWS SNS, {{ cns-name }} передает JSON-сообщение в {{ message-queue-name }} напрямую, без внешней обертки `{"TopicArn": ..., "Message": ...}`. Обрабатывайте тело сообщения напрямую и извлекайте поле `Message`, только если оно присутствует.
* **Область действия роли `notifications.publisher`.** [Модель доступа {{ cns-name }}](../../notifications/security/index.md) не поддерживает выдачу прав на отдельный топик — назначайте роль на каталог или облако. В клиенте `boto3` явно задавайте `region_name="{{ region-id }}"` и `endpoint_url="https://{{ cns-host }}/"`.
* **Раздельные контракты авторизации и холодный старт {{ monium-name }}.** Для OTLP gRPC (`{{ api-host-monium }}:443`) используйте роль `monium.telemetry.writer`, заголовок `Authorization: Api-Key ...` со scope `yc.monium.telemetry.write` и заголовок `x-monium-project: folder__<идентификатор_каталога>`. Для Remote Write (`https://{{ api-host-monitoring-1 }}/prometheus/workspaces/<workspace_id>/api/v1/write`) используйте роль `{{ roles-monitoring-editor }}` и `Authorization: Bearer ...`. В новом каталоге первые 60 секунд запись OTLP-метрик может возвращать `NotFound: Metrics storage is not initialized yet, please wait` (трейсы и логи принимаются сразу), затем хранилище инициализируется автоматически.
* **Настройка `otel-collector-contrib` (`0.114.0`).** В экспортере `prometheusremotewrite` настраивайте буфер через параметр `remote_write_queue`. В OTTL-условиях фильтра `filter/drop_invalid_metrics` используйте явные десятичные литералы с точкой (например, `1000000000000.0`) вместо научной нотации. Отключайте `resource_to_telemetry_conversion.enabled` в Remote Write, чтобы не превышать лимит в 29 меток.
* **Роль для `async_invocation` и пустое поле `folderId`.** Сервисному аккаунту из блока `async_invocation` функции {{ sf-name }} помимо `ymq.writer` нужна роль `{{ roles-functions-invoker }}`. По [формату вызова канала {{ sf-name }}](../../monium/operations/alert/create-channel-function.md#function-invoke-payload) поле `folderId` приходит пустым, поэтому передавайте `FOLDER_ID` через переменную окружения функции.
* **Дашборды и загрузка `alertmanager.yml`.** Создавайте дашборды напрямую в интерфейсе {{ monium-name }} (см. [Создание дашборда](../../monium/operations/dashboard/create.md)). Эндпоинт `PUT .../extensions/v1/alertmanager` принимает конфигурацию только после создания хотя бы одного совпадающего базового канала (Email или Telegram) в каталоге.

## Как удалить созданные ресурсы {#cleanup}

Чтобы прекратить списание средств, удалите ресурсы в следующем порядке:

1. Удалите загруженные правила и конфигурацию Alertmanager в {{ managed-prometheus-name }}:

   ```bash
   export YC_IAM_TOKEN=$(yc iam create-token)
   python scripts/upload_prom_rules.py --action cleanup --workspace-id "${PROM_WORKSPACE_ID}"
   ```

1. В интерфейсе [{{ monium-name }}]({{ link-monium }}) удалите созданные алерты (`payment-composite-degradation`, `payment-5xx-threshold`, `payment-new-error-signature`, `otel-collector-dead-mans-switch`), политику эскалаций `sre-cns-escalation`, каналы уведомлений (`sre-cns-router-channel`, `sre-email-channel`), метрику по логам `payment_new_error_signatures`, воркспейс {{ managed-prometheus-name }} и созданный вручную дашборд (если вы его добавляли).
1. Отпишите все эндпоинты и удалите топик {{ cns-name }}:

   ```bash
   export AWS_ACCESS_KEY_ID=$(terraform -chdir=infra output -raw ymq_provisioner_access_key)
   export AWS_SECRET_ACCESS_KEY=$(terraform -chdir=infra output -raw ymq_provisioner_secret_key)

   python scripts/cleanup_cns.py --topic-arn "${CNS_TOPIC_ARN}"
   ```

1. Удалите инфраструктуру {{ TF }} (ВМ, сети, очереди {{ message-queue-name }}, функцию {{ sf-name }}, секрет {{ lockbox-name }} и сервисные аккаунты):

   ```bash
   terraform -chdir=infra destroy
   ```
