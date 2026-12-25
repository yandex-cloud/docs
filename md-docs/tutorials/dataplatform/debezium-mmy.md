[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > [Построение Data Platform](index.md) > Apache Kafka® > Поставка данных с помощью Debezium > Поставка данных из Managed Service for MySQL® в Managed Service for Apache Kafka®

# Поставка данных из Yandex Managed Service for MySQL® в Yandex Managed Service for Apache Kafka® с помощью Debezium

# Поставка данных из Yandex Managed Service for MySQL® в Yandex Managed Service for Apache Kafka® с помощью Debezium

Вы можете отслеживать изменения данных в Yandex Managed Service for MySQL® и отправлять их в Yandex Managed Service for Apache Kafka® с помощью технологии Change Data Capture (CDC).

Из этой статьи вы узнаете, как создать в Yandex Cloud виртуальную машину и настроить на ней [Debezium](https://debezium.io/documentation/reference/index.html) — программное обеспечение, используемое для CDC.


## Перед началом работы {#before-you-begin}

Зарегистрируйтесь в Yandex Cloud и создайте [платежный аккаунт](../../billing/concepts/billing-account.md):
1. Перейдите в [консоль управления](https://console.yandex.cloud), затем войдите в Yandex Cloud или зарегистрируйтесь.
1. На странице **[Yandex Cloud Billing](https://center.yandex.cloud/billing/accounts)** убедитесь, что у вас подключен платежный аккаунт, и он находится в [статусе](../../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../billing/quickstart/index.md) и [привяжите](../../billing/operations/pin-cloud.md) к нему облако.

Если у вас есть активный платежный аккаунт, вы можете создать или выбрать [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет работать ваша инфраструктура, на [странице облака](https://console.yandex.cloud/cloud).

[Подробнее об облаках и каталогах](../../resource-manager/concepts/resources-hierarchy.md).

### Необходимые платные ресурсы {#paid-resources}

* Кластер Managed Service for Apache Kafka®: использование выделенных хостам вычислительных ресурсов и объем хранилища ([тарифы Managed Service for Apache Kafka®](../../managed-kafka/pricing.md)).
* Кластер Managed Service for MySQL®: использование выделенных хостам вычислительных ресурсов, объем хранилища и резервных копий ([тарифы Managed Service for MySQL®](../../managed-mysql/pricing.md)).
* Публичные IP-адреса, если для хостов кластеров включен публичный доступ ([тарифы Yandex Virtual Private Cloud](../../vpc/pricing.md)).
* Виртуальная машина: использование вычислительных ресурсов, хранилища, публичного IP-адреса и операционной системы ([тарифы Yandex Compute Cloud](../../compute/pricing.md)).


## Подготовьте инфраструктуру {#prepare-infrastructure}


{% note info %}

Публичный доступ к хостам кластера нужен, если вы планируете подключаться к кластеру через интернет. Этот вариант подключения более простой, и его рекомендуется использовать для прохождения руководства. К хостам без публичного доступа тоже можно подключиться, но только с виртуальных машин Yandex Cloud, расположенных в той же облачной сети, что и кластер.

{% endnote %}


1. [Создайте _кластер-источник_](../../managed-mysql/operations/cluster-create.md) со следующими настройками:

    
    * с хостами в публичном доступе;


    * с базой данных `db1`;
    * с пользователем `user1`.

1. [Создайте _кластер-приемник_ Managed Service for Apache Kafka®](../../managed-kafka/operations/cluster-create.md) любой подходящей конфигурации с хостами в публичном доступе.

1. [Создайте виртуальную машину](../../compute/operations/vm-create/create-linux-vm.md) с [Ubuntu 20.04](https://yandex.cloud/ru/marketplace/products/yc/ubuntu-20-04-lts) и публичным IP-адресом.


1. Если вы используете группы безопасности, настройте их так, чтобы к кластерам можно было подключаться с созданной виртуальной машины, а к ней — по [SSH](../../glossary/ssh-keygen.md) с доверенных IP-адресов:

    * [Настройка групп безопасности кластера Managed Service for Apache Kafka®](../../managed-kafka/operations/connect/index.md#configuring-security-groups).
    * [Настройка групп безопасности кластера Managed Service for MySQL®](../../managed-mysql/operations/connect/index.md#configure-security-groups).


1. [Подключитесь к виртуальной машине по SSH](../../compute/operations/vm-connect/ssh.md#vm-connect) и выполните ее предварительную настройку:

    1. Установите зависимости:

        ```bash
        sudo apt update && \
        sudo apt install kafkacat openjdk-17-jre mysql-client wget curl openssl --yes
        ```

        Убедитесь, что можете с ее помощью [подключиться к кластеру-приемнику Managed Service for Apache Kafka® через SSL](../../managed-kafka/operations/connect/clients.md#bash-zsh).

    1. Создайте директорию для Apache Kafka®:

        ```bash
        sudo mkdir -p /opt/kafka/
        ```

    1. Скачайте и распакуйте в эту директорию архив с исполняемыми файлами Apache Kafka®. Например, для загрузки и распаковки Apache Kafka® версии 4.4.0 выполните команду:

        ```bash
        wget https://archive.apache.org/dist/kafka/4.4.0/kafka_2.13-4.4.0.tgz && \
        sudo tar xf kafka_2.13-4.4.0.tgz --strip 1 --directory /opt/kafka/
        ```

        Актуальную версию Apache Kafka® уточняйте на [странице загрузок проекта](https://kafka.apache.org/community/downloads/).

   1. Установите сертификаты на виртуальную машину и убедитесь в доступности кластеров:

      ```bash
      sudo mkdir -p /usr/local/share/ca-certificates/Yandex/ && \
      sudo wget "https://storage.yandexcloud.net/cloud-certs/CA.pem" \
        --output-document /usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt && \
      sudo chmod 0655 /usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt
      ```

        * [Managed Service for Apache Kafka®](../../managed-kafka/operations/connect/clients.md) (используйте утилиту `kafkacat` после создания пользователя и топика в разделе [Подготовьте кластер-приемник](#prepare-target)).
        * [Managed Service for MySQL®](../../managed-mysql/operations/connect/index.md#get-ssl-cert) (используйте утилиту `mysql`).

    1. Создайте директорию, в которой будут храниться файлы, необходимые для работы коннектора Debezium:

        ```bash
        sudo mkdir -p /etc/debezium/plugins/
        ```
    
    1. Чтобы коннектор Debezium мог подключаться к хостам-брокерам Managed Service for Apache Kafka®, добавьте SSL-сертификат в защищенное хранилище сертификатов Java (Java Key Store):

      Введите и запомните пароль хранилища длиной не менее шести символов. При вводе пароль не отображается:

      ```bash
      read -s -p "Пароль хранилища: " STORE_PASSWORD; echo
      ```

    {% list tabs group=operating_system %}

    - Linux (Bash) {#linux}

        ```bash
        awk '/-----BEGIN CERTIFICATE-----/ {n++} n {print > "YandexCA-" n ".crt"}' \
        < /usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt

        for cert in YandexCA-*.crt; do
        alias=$(
            openssl x509 -noout -text -in "${cert}" |
            perl -ne 'next unless /Subject:/; s/.*(CN=|CN = )//; print'
        )

        year=$(openssl x509 -noout -enddate -in "${cert}" | awk '{print $(NF-1)}')

        echo "Importing ${alias}-${year}"

        if sudo keytool -importcert \
            -alias "${alias}-${year}" \
            -file "${cert}" \
            -keystore /etc/debezium/keystore.jks \
            -storepass "$STORE_PASSWORD" \
            -noprompt; then
            rm "${cert}"
        else
            echo "Не удалось импортировать ${cert}. Проверьте ошибку."
            break
        fi
        done

        sudo chmod 0600 /etc/debezium/keystore.jks
        ```

    - macOS (Zsh) {#macos}
    
        ```bash     
        split -p "-----BEGIN CERTIFICATE-----" \
        /usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt \
        YandexCA-

        for cert in YandexCA-*.crt; do
        alias=$(
            openssl x509 -noout -text -in "${cert}" |
            perl -ne 'next unless /Subject:/; s/.*(CN=|CN = )//; print'
        )

        year=$(openssl x509 -noout -enddate -in "${cert}" | awk '{print $(NF-1)}')

        echo "Importing ${alias}-${year}"

        keytool -importcert \
                -alias "${alias}-${year}" \
                -file "${cert}" \
                -keystore /etc/debezium/keystore.jks \
                -storepass "$STORE_PASSWORD" \
                -noprompt

        rm "${cert}"
        done

        chmod 0600 /etc/debezium/keystore.jks
        ```

    {% endlist %}

    Где `-storepass` — пароль хранилища сертификатов. Пароль должен содержать не менее 6 символов.

## Подготовка кластера-источника {#prepare-source}

1. [Назначьте пользователю](../../managed-mysql/operations/cluster-users.md#update-settings) `user1` глобальные привилегии `REPLICATION CLIENT` и `REPLICATION SLAVE`.

1. [Подключитесь к базе данных](../../managed-mysql/operations/connect/index.md) `db1` от имени пользователя `user1`.

1. Наполните базу тестовыми данными. В качестве примера используется простая таблица, содержащая информацию с некоторых датчиков автомобиля.

    1. Создайте таблицу:

        ```sql
        CREATE TABLE measurements (
          `device_id` VARCHAR(32) PRIMARY KEY NOT NULL,
          `datetime` TIMESTAMP NOT NULL,
          `latitude` REAL NOT NULL,
          `longitude` REAL NOT NULL,
          `altitude` REAL NOT NULL,
          `speed` REAL NOT NULL,
          `battery_voltage` REAL,
          `cabin_temperature` REAL NOT NULL,
          `fuel_level` REAL
        );
        ```

    1. Наполните таблицу данными:

        ```sql
        INSERT INTO measurements VALUES
          ('iv9a94th6rzt********', '2020-06-05 17:27:00', 55.70329032, 37.65472196,  427.5,    0, 23.5, 17, NULL),
          ('rhibbh3y08qm********', '2020-06-06 09:49:54', 55.71294467, 37.66542005, 429.13, 55.5, NULL, 18, 32),
          ('iv9a94th678t********', '2020-06-07 15:00:10', 55.70985913, 37.62141918,  417.0, 15.7, 10.3, 17, NULL);
        ```

## Настройте коннектор Debezium {#setup-debezium}

1. Подключитесь к виртуальной машине по SSH.

1. Скачайте и распакуйте актуальный [Debezium-коннектор](https://debezium.io/releases/) в директорию `/etc/debezium/plugins/`.

    Актуальную версию коннектора уточняйте на [странице проекта](https://debezium.io/releases/). Ниже приведены команды для версии `3.7.0.Final`.

    ```bash
    VERSION="3.7.0.Final"
    wget https://repo1.maven.org/maven2/io/debezium/debezium-connector-mysql/${VERSION}/debezium-connector-mysql-${VERSION}-plugin.tar.gz && \
    sudo tar -xzvf debezium-connector-mysql-${VERSION}-plugin.tar.gz -C /etc/debezium/plugins/
    ```

1. Создайте файл `/etc/debezium/mdb-connector.properties` с настройками коннектора Debezium для подключения к кластеру-источнику:

    ```ini
    name=debezium-mmy
    connector.class=io.debezium.connector.mysql.MySqlConnector
    tasks.max=1
    database.hostname=c-<идентификатор_кластера>.rw.mdb.yandexcloud.net
    database.port=3306
    database.user=user1
    database.password=<пароль_пользователя_user1>
    database.server.id=<уникальный_идентификатор_реплики>
    database.include.list=db1
    table.include.list=db1.measurements
    topic.prefix=mmy
    database.ssl.mode=verify_identity
    database.ssl.truststore=/etc/debezium/keystore.jks
    database.ssl.truststore.password=<пароль_JKS>
    heartbeat.interval.ms=15000
    topic.heartbeat.prefix=__debezium-heartbeat

    snapshot.mode=no_data
    snapshot.locking.mode=none
    include.schema.changes=false
    schema.history.internal.kafka.topic=dbhistory.mmy
    schema.history.internal.kafka.bootstrap.servers=<FQDN_хоста-брокера_1>:9091,...,<FQDN_хоста-брокера_N>:9091

    # Producer settings
    schema.history.internal.producer.security.protocol=SASL_SSL
    schema.history.internal.producer.ssl.truststore.location=/etc/debezium/keystore.jks
    schema.history.internal.producer.ssl.truststore.password=<пароль_JKS>
    schema.history.internal.producer.sasl.mechanism=SCRAM-SHA-512
    schema.history.internal.producer.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="debezium" password="<пароль_пользователя_debezium>";

    # Consumer settings
    schema.history.internal.consumer.security.protocol=SASL_SSL
    schema.history.internal.consumer.ssl.truststore.location=/etc/debezium/keystore.jks
    schema.history.internal.consumer.ssl.truststore.password=<пароль_JKS>
    schema.history.internal.consumer.sasl.mechanism=SCRAM-SHA-512
    schema.history.internal.consumer.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="debezium" password="<пароль_пользователя_debezium>";
    ```

    Где:

    * `name` — логическое имя коннектора Debezium. Используется для внутренних нужд коннектора.
    * `database.hostname` — [особый FQDN](../../managed-mysql/operations/connect/fqdn.md#fqdn-master) для подключения к хосту-мастеру кластера-источника.

        Идентификатор кластера можно получить со [списком кластеров в каталоге](../../managed-mysql/operations/cluster-list.md#list-clusters).

    * `database.user` и `database.password` — имя и пароль пользователя MySQL®.
    * `database.server.id` — уникальный идентификатор реплики в формате `server_id` MySQL®. Задайте целое число, которое не совпадает с идентификаторами других реплик кластера.
    * `database.include.list` — имя базы данных MySQL®, изменения в которой должен отслеживать коннектор.
    * `topic.prefix` — префикс, который [Debezium будет использовать](#prepare-target) при формировании имен топиков для отправки сообщений.
    * `table.include.list` — имена таблиц, для которых Debezium должен отслеживать изменения. Укажите полные имена, включающие в себя имя базы данных (`db1`). [Debezium будет использовать](#prepare-target) значения настроек из этого поля при выборе топика для отправки сообщений.
    * `database.ssl.mode` — режим проверки TLS-соединения с кластером-источником. Значение `verify_identity` проверяет сертификат и имя хоста сервера.
    * `database.ssl.truststore` и `database.ssl.truststore.password` — путь к JKS-хранилищу сертификатов и пароль к нему. Java-клиенту требуется отдельное хранилище: успешное подключение утилиты `mysql` с PEM-сертификатом не гарантирует доверия JDBC.
    * `heartbeat.interval.ms` и `topic.heartbeat.prefix` — настройки heartbeat, [необходимые для работы](https://debezium.io/documentation/reference/connectors/mysql.html#mysql-property-heartbeat-interval-ms) Debezium.
    * `snapshot.mode` — режим начального снимка. Значение `no_data` снимает схему данных, но не генерирует события для существующих строк: после запуска коннектор читает только новые изменения из binlog.
    * `snapshot.locking.mode` — режим блокировки таблиц при снимке. Значение `none` не требует привилегий `RELOAD` и `FLUSH_TABLES`, но во время снимка нельзя изменять схему данных.
    * `schema.history.internal.kafka.topic` — имя служебного топика, используемого коннектором для отправки уведомлений об изменениях в схеме данных кластера-источника.


    Файл содержит пароли. Ограничьте к нему доступ:

    ```bash
    sudo chmod 0600 /etc/debezium/mdb-connector.properties
    ```

## Подготовьте кластер-приемник {#prepare-target}

1. [Создайте топик](../../managed-kafka/operations/cluster-topics.md#create-topic), в который будут помещаться данные, поступающие от кластера-источника:

    * **Имя** — `mmy.db1.measurements`.

        Имена топиков для данных [конструируются](https://debezium.io/documentation/reference/connectors/mysql.html#mysql-topic-names) по принципу `<префикс_топиков>.<имя_БД>.<имя_таблицы>`.

        Согласно [файлу настроек коннектора Debezium](#setup-debezium):

        * Префикс топиков `mmy` указан в параметре `topic.prefix`.
        * Имя базы данных `db1` указано вместе с именем таблицы `measurements` в параметре `table.include.list`.

    Если необходимо отслеживать изменения в нескольких таблицах, создайте для каждой из них отдельный топик.

1. Создайте служебный топик для отслеживания состояния коннектора:
    * **Имя** — `__debezium-heartbeat.mmy`.

        Имена служебных топиков [конструируются](https://debezium.io/documentation/reference/connectors/mysql.html#mysql-property-heartbeat-topics-prefix) по принципу `<префикс_для_heartbeat>.<префикс_топиков>`.

        Согласно [файлу настроек коннектора Debezium](#setup-debezium):
        * Префикс `__debezium-heartbeat` указан в параметре `topic.heartbeat.prefix`.
        * Префикс топиков `mmy` указан в параметре `topic.prefix`.

    * **Политика очистки лога** — `Compact`.

    Чтобы создать топик с именем, начинающимся с `_`, используйте Kafka Admin API:

    1. [Создайте пользователя](../../managed-kafka/operations/cluster-accounts.md#create-account) для управления топиком и назначьте ему роль `ACCESS_ROLE_TOPIC_ADMIN` на префикс `__debezium-heartbeat*`.

    1. Создайте на виртуальной машине файл `/etc/debezium/heartbeat-admin.properties` с настройками этого пользователя:

        ```ini
        security.protocol=SASL_SSL
        sasl.mechanism=SCRAM-SHA-512
        ssl.truststore.location=/etc/debezium/keystore.jks
        ssl.truststore.password=<пароль_JKS>
        sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="<имя_администратора>" password="<пароль_администратора>";
        ```

        Ограничьте доступ к файлу:

        ```bash
        sudo chmod 0600 /etc/debezium/heartbeat-admin.properties
        ```

    1. Создайте топик, указав FQDN брокеров:

        ```bash
        sudo /opt/kafka/bin/kafka-topics.sh \
            --bootstrap-server <FQDN_хоста-брокера_1>:9091,...,<FQDN_хоста-брокера_N>:9091 \
            --command-config /etc/debezium/heartbeat-admin.properties \
            --create \
            --topic __debezium-heartbeat.mmy \
            --partitions 1 \
            --replication-factor 1 \
            --config cleanup.policy=compact
        ```


1. Создайте служебный топик для отслеживания изменений в схеме формата данных:

    * **Имя** — `dbhistory.mmy`.
    * **Политика очистки лога** — `Delete`.
    * **Количество разделов** — `1`.
    * Неограниченное хранение по времени и размеру: `retention.ms=-1` и `retention.bytes=-1`.

    История схем необходима для восстановления коннектора. Следите за заполнением диска и проверьте эффективные параметры топика.

1. [Создайте пользователя](../../managed-kafka/operations/cluster-accounts.md#create-account) с именем `debezium`.

1. [Выдайте пользователю `debezium` права](../../managed-kafka/operations/cluster-accounts.md#grant-permission) `ACCESS_ROLE_CONSUMER` и `ACCESS_ROLE_PRODUCER` на созданные топики.

    {% note warning %}

    Если вы создали heartbeat-топик через отдельного пользователя с ролью `TOPIC_ADMIN`, выдайте права пользователю `debezium` на этот топик после его создания.

    {% endnote %}

## Запустите коннектор Debezium {#run-connector}

1. Создайте файл с настройками воркера Debezium:

    `/etc/debezium/worker.conf`

    ```ini
    # AdminAPI connect properties
    bootstrap.servers=<FQDN_хоста-брокера_1>:9091,...,<FQDN_хоста-брокера_N>:9091
    sasl.mechanism=SCRAM-SHA-512
    security.protocol=SASL_SSL
    ssl.truststore.location=/etc/debezium/keystore.jks
    ssl.truststore.password=<пароль_JKS>
    sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="debezium" password="<пароль_пользователя_debezium>";

    # Producer connect properties
    producer.sasl.mechanism=SCRAM-SHA-512
    producer.security.protocol=SASL_SSL
    producer.ssl.truststore.location=/etc/debezium/keystore.jks
    producer.ssl.truststore.password=<пароль_JKS>
    producer.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="debezium" password="<пароль_пользователя_debezium>";

    # Worker properties
    listeners=http://127.0.0.1:8083
    plugin.path=/etc/debezium/plugins/
    key.converter=org.apache.kafka.connect.json.JsonConverter
    value.converter=org.apache.kafka.connect.json.JsonConverter
    key.converter.schemas.enable=true
    value.converter.schemas.enable=true
    offset.storage.file.filename=/etc/debezium/worker.offset
    ```

    Файл содержит пароли. Ограничьте доступ к нему:

    ```bash
    sudo chmod 0600 /etc/debezium/worker.conf
    ```

    В примере REST API слушает только локальный интерфейс ВМ. Если на ВМ работает другой standalone-воркер, используйте отдельные REST-порт и файл offsets; не перезаписывайте его конфигурацию.

1. В отдельном терминале запустите коннектор:

    ```bash
    sudo /opt/kafka/bin/connect-standalone.sh \
        /etc/debezium/worker.conf \
        /etc/debezium/mdb-connector.properties
    ```

    На виртуальной машине проверьте состояние коннектора и его задачи:

    ```bash
    curl -s http://127.0.0.1:8083/connectors/debezium-mmy/status
    ```

    Оба статуса должны быть `RUNNING`. При ошибке изучите журнал воркера. Статус сам по себе не подтверждает доставку данных.

## Проверьте работоспособность Debezium {#verify-debezium}

1. В отдельном терминале запустите утилиту `kafkacat` в режиме потребителя:

    ```bash
    kafkacat \
        -C \
        -b <FQDN_хоста-брокера_1>:9091,...,<FQDN_хоста-брокера_N>:9091 \
        -t mmy.db1.measurements \
        -X security.protocol=SASL_SSL \
        -X sasl.mechanism=SCRAM-SHA-512 \
        -X sasl.username=debezium \
        -X sasl.password="<пароль_пользователя_debezium>" \
        -X ssl.ca.location=/usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt \
        -Z \
        -K:
    ```

    Будет выведена схема формата данных таблицы `db1.measurements` и данные о добавленных в нее ранее строках после изменений в таблице.

1. [Подключитесь к кластеру-источнику](../../managed-mysql/operations/connect/index.md) и добавьте еще одну строку в таблицу `measurements`:

    ```sql
    INSERT INTO measurements VALUES ('iv7b74th678t********', '2020-06-08 17:45:00', 53.70987913, 36.62549834, 378.0, 20.5, 5.3, 20, NULL);
    ```

1. Убедитесь, что в терминале с запущенной утилитой `kafkacat` отобразились сведения о добавленной строке.

    {% cut "Пример фрагмента сообщения" %}

    ```json
    {
    "schema": {
        ...
    },
    "payload": {
        "before": null,
        "after": {
            "device_id": "iv7b74th678t********",
            "datetime": 1591629900000000,
            "latitude": 53.70987913,
            "longitude": 36.62549834,
            "altitude": 378.0,
            "speed": 20.5,
            "battery_voltage": 5.3,
            "cabin_temperature": 20.0,
            "fuel_level": null
        },
        "source": {
            "version": "3.7.0.Final",
            "connector": "mysql",
            "name": "mmy",
            "ts_ms": 1628245046882,
            "snapshot": "false",
            "db": "db1",
            "sequence": null,
            "table": "measurements",
            "server_id": 1234567890,
            "gtid": null,
            "file": "binlog.000001",
            "pos": 12345,
            "row": 0,
            "thread": 1234
        },
        "op": "c",
        "ts_ms": 1628245046893,
        "transaction": null
      }
    }
    ```
    
    {% endcut %}

## Удалите созданные ресурсы {#clear-out}

Удалите ресурсы, которые вы больше не будете использовать, чтобы за них не списывалась плата:

1. [Удалите виртуальную машину](../../compute/operations/vm-control/vm-delete.md).

    
    Если вы зарезервировали для виртуальной машины публичный статический IP-адрес, освободите и [удалите его](../../vpc/operations/address-delete.md).


1. Удалите кластеры:

    * [Managed Service for Apache Kafka®](../../managed-kafka/operations/cluster-delete.md).
    * [Managed Service for MySQL®](../../managed-mysql/operations/cluster-delete.md).