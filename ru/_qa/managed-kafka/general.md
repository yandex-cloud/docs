#### Как обеспечить высокую доступность кластера? {#cluster-fault-tolerance}

Выполните все [условия высокой доступности](../../managed-kafka/concepts/ha-cluster.md).

#### Что делать, если я получаю ошибку вида "disk size must be at least ... according to topics partitions number and replication factor, but size is ..."? {#disk-size}

Ошибка вызвана тем, что сегменты логов ваших топиков занимают больше места, чем есть в хранилище брокеров. Подробнее о расчете необходимого места смотрите в разделе [{#T}](../../managed-kafka/concepts/storage.md#minimal-storage-size).

Для решения проблемы можно [увеличить размер дискового хранилища](../../managed-kafka/operations/storage-space.md#change-disk-size) или уменьшить размер сегмента для [топиков](../../managed-kafka/operations/cluster-topics.md#update-topic) или [всего кластера](../../managed-kafka/operations/cluster-update.md#change-kafka-settings).

{% include [logs](../logs.md) %}

{% include [log-duration](../../_includes/mdb/log-duration-qa.md) %}

#### Как мне перенести кластер в другую сеть? {#move-cluster}

Перенести кластер {{ mkf-name }} в другую сеть невозможно.


Альтернативное решение:

1. Создайте новый кластер аналогичной конфигурации в нужной сети.
1. Перенесите топики исходного кластера в новый кластер [с помощью MirrorMaker](../../managed-kafka/tutorials/kafka-connectors.md#kf-mirrormaker).


#### Как настроить алерт, который срабатывает при заполнении определенного процента дискового пространства? {#disk-space-percentage}

[Создайте алерт](../../managed-kafka/operations/monitoring.md#monitoring-integration) с метрикой `disk.used_bytes` в {{ monium-full-name }}. Метрика показывает размер использованного дискового пространства в кластере {{ mkf-name }}.

Для `disk.used_bytes` используются пороги для оповещения. Их рекомендуемые значения:

* `{{ ui-key.yacloud.dashboard.monium.statusAlarm }}` — 90% дискового пространства.
* `{{ ui-key.yacloud.dashboard.monium.statusWarning }}` — 80% дискового пространства.

Значения порогов задаются только в байтах. Например, рекомендуемые значения для диска размером в 100 ГБ:

* `{{ ui-key.yacloud.dashboard.monium.statusAlarm }}` — `96636764160` байт (90%).
* `{{ ui-key.yacloud.dashboard.monium.statusWarning }}` — `85899345920` байт (80%).

#### Почему кластер работает медленно, хотя вычислительные ресурсы использованы не до предела? {#throttling}

{% include [throttling](../throttling.md) %}

Чтобы увеличить максимальные значения IOPS и bandwidth и снизить вероятность троттлинга, [расширьте размер хранилища](../../managed-kafka/operations/storage-space.md#change-disk-size).

#### Можно ли подключиться к хостам кластера по SSH или получить на хостах права суперпользователя? {#connect-ssh}

{% include [connect-via-ssh](../../_includes/mdb/connect-via-ssh.md) %}

#### Можно ли управлять кластером с помощью скриптов из дистрибутива {{ KF }}? {#script-apache-kafka}

Да, можно, но с ограничениями.

Подробнее о том, какие виды API доступны в кластере и какие для них есть ограничения, смотрите в разделе [{#T}](../../managed-kafka/concepts/available-apis.md).

Пример использования скриптов смотрите в разделе [{#T}](../../managed-kafka/operations/connect/clients.md).

#### Что делать, если возникает ошибка kafkacat: command not found? {#kafkacat-not-found}

На Ubuntu 24.04 и выше команда `kafkacat` не работает, используйте вместо нее команду `kcat`.

#### Что делать, если возникает ошибка аутентификации при подключении через kafkacat? {#kafkacat-authentication-error}

Текст ошибки:

```text
SASL authentication error: Authentication failed during authentication due to invalid credentials with SASL mechanism SCRAM-SHA-512
```

Ошибка возникает при попытке подключиться через `kafkacat` к кластеру с версией {{ KF }} 4.0 и выше. Утилита `kafkacat` устарела и не работает с новыми версиями. Если ваш кластер с версией {{ KF }} 4.0 или выше, используйте утилиту [kafkactl](../../managed-kafka/operations/connect/clients.md#kafkactl).

#### Как устранить ошибку `Failed authentication with /`? {#failed-authentication}

В журналах работы кластера {{ mkf-full-name }} появляются ошибки:

```
{
 hostname: "[rc1c-sjg**************.mdb.yandexcloud.net](http://rc1c-sjg**************.mdb.yandexcloud.net/)",
 message: "\[SocketServer listenerType=ZK_BROKER, nodeId=1\]
 Failed authentication with /10..X.X (channelId=10.X.X.X:9091-10.X.X.Y:43598-3694)
 (SSL handshake failed) (org.apache.kafka.common.network.Selector)",
 origin: "kafka_server",
 severity: "INFO"
 }
```

Наблюдаемые ошибки указывают на проблемы подключения со стороны приложения. Проверьте параметры и логи приложения, запущенного на хосте `10.Х.Х.Х`, на наличие ошибок.

Наиболее популярные причины проблемы могут быть в неправильно указанном протоколе, сертификате или секретах для авторизации в кластере {{ KF }}. Например, ошибка `SSL handshake failed` указывает на проблемы с сертификатами SSL или TLS.

#### Будет ли доступен Karapace во время технического обслуживания? {#karapace-maintenance}

{% include [karapace-maintenance](../../_includes/mdb/mkf/karapace-maintenance.md) %}

#### Эндпоинт Karapace постоянный или меняется в зависимости от брокера? {#karapace-endpoint}

{% include [karapace](../../_includes/mdb/mkf/karapace.md) %}

#### Какую часть работы по управлению и сопровождению баз данных берет на себя {{ mkf-short-name }}? {#services}

{% include [responsibilities-link](../../_includes/mdb/responsibilities-link.md) %}

#### Как отслеживать процесс чтения топиков? {#process-read-topic}

Если потребители читают сообщения медленнее, чем производители записывают их в топик, накапливается отставание. Для каждого раздела оно рассчитывается как разница между текущим смещением раздела топика и смещением группы потребителей.

* Если отставание увеличивается, то скорость чтения сообщений ниже скорости их записи. Это может указывать на проблемы с производительностью потребителей.
* Если в топик поступают новые сообщения, но отставание не уменьшается и зафиксированное смещение не изменяется, потребители могут быть неработоспособны.

Если непрочитанные сообщения будут удалены из топика в соответствии с настройками хранения, потребители не смогут их получить.

Отслеживать процесс чтения можно несколькими способами:

* Создайте в {{ monium-full-name }} график [метрики](../../managed-kafka/metrics.md) `kafka_group_topic_partition_lag`.
* Используйте инструмент командной строки `kafka-consumer-groups.sh`, который поставляется вместе с дистрибутивом {{ KF }}. Предварительно [настройте подключение](../../managed-kafka/operations/connect/clients.md#with-ssl) к кластеру.

  Чтобы получить список групп потребителей, выполните команду:

  ```bash
  <путь_к_директории_Apache_Kafka>/bin/kafka-consumer-groups.sh \
    --command-config <путь_к_файлу_с_параметрами_подключения> \
    --bootstrap-server <FQDN_брокера>:9091 \
    --list
  ```

  Чтобы посмотреть сведения о группе потребителей, выполните команду:

  ```bash
  <путь_к_директории_Apache_Kafka>/bin/kafka-consumer-groups.sh \
    --command-config <путь_к_файлу_с_параметрами_подключения> \
    --bootstrap-server <FQDN_брокера>:9091 \
    --group <имя_группы_потребителей> \
    --describe
  ```

  Отставание для каждого раздела топика отображается в поле `LAG`.

* Используйте встроенный веб-интерфейс {{ kafka-ui }}, который позволяет отслеживать состояние групп потребителей. Подробнее о его возможностях в разделе [{#T}](../../managed-kafka/concepts/kafka-ui.md).

#### Как отследить потерю сообщений в топике {{ KF }}? {#lost-messages}

Если в топике используется политика очистки лога `Delete` с малым временем жизни сегмента, сообщения могут удаляться раньше, чем их прочитает [группа потребителей](../../managed-kafka/concepts/producers-consumers.md#consumer-groups). Отследить потерю сообщений можно с помощью [метрик](../../managed-kafka/metrics.md) сервиса {{ mkf-name }}, поставляемых в [{{ monium-name }}](../../monium/metrics/overview.md).

Чтобы отследить потерю сообщений:

1. Используя [{{ monium-full-name }}]({{ link-monium }}), [отобразите на одном графике](../../monium/metrics/metric-explorer.md#add-graph) метрики `kafka_group_topic_partition_offset` и `kafka_log_Log_LogStartOffset`. В каждом запросе укажите `project = folder__<идентификатор_каталога>` для каталога с кластером {{ mkf-name }} и `cluster = default`. Для обеих метрик выберите один и тот же хост, топик и раздел. Дополнительно задайте метки:
   * Для `kafka_group_topic_partition_offset` укажите метки:
       * `service = __managed-kafka__`,
       * `name = kafka_group_topic_partition_offset`,
       * `host = <fqdn_хоста>`,
       * `topic = <имя_топика>`,
       * `partition = <номер_раздела>`,
       * `group = <имя_группы_потребителей>`.
   * Для `kafka_log_Log_LogStartOffset` укажите метки:
       * `service = __managed-kafka__`,
       * `name = kafka_log_Log_LogStartOffset`,
       * `host = <fqdn_хоста>`,
       * `topic = <имя_топика>`,
       * `partition = <номер_раздела>`.
1. Подождите, пока в топик будет записано достаточно сообщений для анализа.
1. Перейдите в [{{ monium-full-name }}]({{ link-monium }}) и проанализируйте поведение созданных ранее метрик:
   * Если значение `kafka_group_topic_partition_offset` не меньше `kafka_log_Log_LogStartOffset` на всем периоде наблюдения, выбранные метрики не указывают на потерю сообщений из-за удаления сегментов.
   * Если есть моменты времени, когда значение `kafka_group_topic_partition_offset` становится меньше `kafka_log_Log_LogStartOffset`, это указывает на потерю сообщений.

Подробнее в разделе [{#T}](../../managed-kafka/tutorials/retention-policy.md).

#### Какой размер блока используется на дисках кластера? {#block-size}

{% include [disk-block-size](../../_includes/mdb/disk-block-size.md) %}

#### Какая версия коннектора MirrorMaker поддерживается в {{ mkf-short-name }}? {#mirrormaker-version}

В сервисе {{ mkf-name }} поддержан **MirrorMaker** версии 2.
