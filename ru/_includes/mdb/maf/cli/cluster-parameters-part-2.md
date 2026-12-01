* `--security-group-ids` — список идентификаторов [групп безопасности](../../../../managed-airflow/concepts/network.md#security-groups).
* `--webserver`, `--scheduler`, `--worker`, `--triggerer`, `--dag-processor` — конфигурация [компонентов](../../../../managed-airflow/concepts/index.md#components) {{ maf-name }}:

    * `count` — количество экземпляров в кластере для веб-сервера, планировщика, DAG-процессора и Triggerer.
    * `min-count`, `max-count` — минимальное и максимальное количество экземпляров в кластере для воркера.
    * `resource-preset-id` — [идентификатор вычислительных ресурсов](../../../../managed-airflow/concepts/instance-types.md) веб-сервера, планировщика, DAG-процессора, воркера и службы Triggerer. Возможные значения:

        * `c1-m2` — 1 vCPU, 2 ГБ RAM.
        * `c1-m4` — 1 vCPU, 4 ГБ RAM.
        * `c2-m4` — 2 vCPU, 4 ГБ RAM.
        * `c2-m8` — 2 vCPU, 8 ГБ RAM.
        * `c4-m8` — 4 vCPU, 8 ГБ RAM.
        * `c4-m16` — 4 vCPU, 16 ГБ RAM.
        * `c8-m16` — 8 vCPU, 16 ГБ RAM.
        * `c8-m32` — 8 vCPU, 32 ГБ RAM.

    {% include notitle [dag-processor](../dag-processor.md) %}

* `--deb-packages`, `--pip-packages` — списки deb- и pip-пакетов, которые позволяют установить в кластер дополнительные библиотеки и приложения для запуска DAG-файлов.

    При необходимости задайте ограничения на версии устанавливаемых пакетов, например:

    ```hcl
    --pip-packages "pandas==2.0.2,scikit-learn>=1.0.0,clickhouse-driver~=0.2.0"
    ```

    Формат названия пакета и выбор версии определены командой установки: `pip install` — для pip-пакетов, `apt install` — для deb-пакетов.

* Тип и параметры [источника](../../../../managed-airflow/concepts/dag-sources.md) DAG-файлов:

    * `--dags-bucket` — имя бакета.

    * `--gitsync` — параметры подключения к Git-репозиторию. Общие параметры для обоих способов аутентификации:

      * `branch` — имя ветки в репозитории, например `main`.
      * `subpath` — путь к каталогу с DAG-файлами относительно репозитория в формате `/<путь-к-DAG-файлам>`.

      Остальные параметры зависят от способа аутентификации. Выберите один из способов подключения:

      {% list tabs %}

      - SSH-ключ

          Для подключения по SSH укажите:

          * `repo` — адрес репозитория в формате `git@<хост>:<путь_к_репозиторию>.git`.
          * Один из параметров с закрытым SSH-ключом:

              * `ssh-key` — содержимое ключа в одну строчку с символами переноса строки `\n`.
              * `ssh-key-path` — путь к файлу с ключом.

          Например, для подключения с ключом из файла передайте:

          ```bash
          --gitsync repo=git@github.com:<имя_пользователя>/<имя_репозитория>.git,`
                    `branch=main,`
                    `subpath=/dags,`
                    `ssh-key-path=<путь_к_файлу_с_ключом>
          ```

          {% include [git-sync-ssh](../note-git-sync-ssh.md) %}

      - Логин и пароль

          Для подключения по HTTP(S) укажите:

          * `repo` — адрес репозитория в формате `https://<хост>/<путь_к_репозиторию>.git` или `http://<хост>/<путь_к_репозиторию>.git`.
          * `username` — имя пользователя. При использовании токена значение зависит от [сервиса и типа токена](../../../../managed-airflow/concepts/dag-sources.md#git-token).
          * Один из параметров с паролем или токеном доступа:

              * `password` — пароль или токен.
              * `password-path` — путь к файлу с паролем или токеном. Используйте этот параметр, если пароль или токен содержит символы `,`, `{`, `}`, `[` или `]`.

          Например, для подключения по HTTPS с токеном из файла передайте:

          ```bash
          --gitsync repo=https://github.com/<имя_пользователя>/<имя_репозитория>.git,`
                    `branch=main,`
                    `subpath=/dags,`
                    `username=<имя_пользователя>,`
                    `password-path=<путь_к_файлу_с_токеном>
          ```

      {% endlist %}

      {% include [warn-git](../note-git-sync-network.md) %}

    Укажите один из двух параметров: `--dags-bucket` либо `--gitsync`.

* `--maintenance-window` — настройки времени [технического обслуживания](../../../../managed-airflow/concepts/maintenance.md) (в т. ч. для выключенных кластеров), где `type` — тип технического обслуживания:

    {% include [maintenance-window](../../../../_includes/mdb/cli/maintenance-window-description.md) %}

* `--deletion-protection` — включает защиту кластера от непреднамеренного удаления.

    Включенная защита от удаления не помешает подключиться к кластеру вручную и удалить его.

* `--lockbox-secrets-backend` — включает использование секретов в сервисе [{{ lockbox-full-name }}](../../../../lockbox/concepts/index.md) для [хранения конфигурационных данных, переменных и параметров подключений](../../../../managed-airflow/concepts/impersonation.md#lockbox-integration) {{ AF }}.
* `--airflow-config` — [дополнительные свойства {{ AF }}](https://airflow.apache.org/docs/apache-airflow/2.2.4/configurations-ref.html). Задаются в формате `<раздел_конфигурации>.<ключ>=<значение>`, например:

    ```bash
    --airflow-config core.load_examples=False
    ```

* Параметры логирования:

    * `--log-enabled` — включает логирование. Логи, сгенерированные компонентами {{ AF }}, будут отправляться в {{ cloud-logging-full-name }}.
    * `--log-folder-id` — идентификатор каталога. Логи будут записываться в [лог-группу](../../../../logging/migration-to-monium.md) по умолчанию для этого каталога.
    * `--log-group-id` — идентификатор пользовательской лог-группы. Логи будут записываться в нее.

        Укажите один из двух параметров: `--log-folder-id` либо `--log-group-id`.

    * `--log-min-level` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO` (значение по умолчанию), `WARN`, `ERROR` и `FATAL`.
