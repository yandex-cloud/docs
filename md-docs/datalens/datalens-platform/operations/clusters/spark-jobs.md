[Документация Yandex Cloud](../../../../index.md) > [Yandex DataLens](../../../index.md) > [Yandex DataLens Platform](../../index.md) > Кластеры и окружения > Работа с заданиями Spark

# Работа с заданиями Apache Spark™

В DataLens Platform задания Apache Spark™ выполняют код для обработки данных на ресурсах кластера. Разрабатывать и выполнять код можно в VS Code в [рабочем пространстве](../../concepts/workspaces/index.md).

Задания в кластере запускаются через единый API DataLens Platform. Запросы к нему может отправлять AI-агент, задача пайплайна Apache Airflow™ или вы самостоятельно.

Выберите способ запуска [примера](#prepare-code):

* [Сценарий 1. Разработать и выполнить код в VS Code](#run-workspace).
* [Сценарий 2. Запустить задание через AI-агента](#run-agent).
* [Сценарий 3. Запустить задание напрямую через API](#run-job).
* [Сценарий 4. Запустить задание через пайплайн Apache Airflow™](#run-airflow).

Перед запуском в кластере [проверьте права доступа](#job-access). Если задание читает таблицы REST-каталога или использует секрет, настройте [подключение к REST-каталогу](#rest-catalogs) или [чтение секрета](#secrets).

Во всех сценариях используется тестовый файл `hello_world.py`. Пути к нему в примерах:

* В рабочем пространстве — `/home/datalens/workspace/mnt/s3/cloud-environment/spark/hello_world.py`.
* В бакете окружения — `spark/hello_world.py`.
* URI для запуска в кластере — `dlp://<идентификатор_окружения>/spark/hello_world.py`.

{% note warning %}

Если окружением пользуются несколько человек, выберите для своего файла отдельную папку, например `spark/my-project`. Чтобы не перезаписать и не запустить чужой файл, замените `spark/hello_world.py` на свой путь во всех примерах, включая запрос к агенту и DAG-файл.

{% endnote %}

## Пример кода {#prepare-code}

Программа `hello_world.py` создает сессию Apache Spark™, выводит таблицу из пяти строк и завершает сессию.

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("hello-world").getOrCreate()
spark.range(5).show()
spark.stop()
```

В результате вы увидите таблицу со столбцом `id` и значениями от `0` до `4`.

## Сценарий 1. Разработать и выполнить код в VS Code {#run-workspace}

Для этого сценария [создайте рабочее пространство](../workspaces/manage-workspaces.md#create-workspace) в выбранном окружении или используйте существующее. В VS Code можно писать, редактировать и выполнять код Apache Spark™. Код выполняется на ресурсах рабочего пространства.

1. Откройте страницу рабочего пространства из [списка рабочих пространств](../workspaces/manage-workspaces.md#list-workspaces).
1. Если на вкладке **Рабочее пространство** отображается сообщение **У вас нет refresh-токена**, нажмите **Получить токен**. В открывшемся окне снова нажмите **Получить токен**.
1. [Запустите рабочее пространство и откройте IDE](../workspaces/manage-workspaces.md#start-workspace).
1. В проводнике VS Code слева раскройте папки `mnt` → `s3` → `cloud-environment`. В этой папке доступны [файлы бакета окружения](../../concepts/workspaces/index.md#storage). VS Code может показывать эти папки одной строкой: `mnt/s3/cloud-environment`.
1. В папке `cloud-environment` откройте или создайте папку для своего файла. В примере это `spark`. Создайте в ней файл `hello_world.py`, вставьте [код примера](#prepare-code) и сохраните файл. Также можно перетащить в эту папку готовый файл с компьютера.
1. В меню VS Code выберите **Terminal** → **New Terminal**. В нижней панели откроется вкладка **TERMINAL**.
1. Из рабочей папки `/home/datalens/workspace` выполните команду:

   ```bash
   python mnt/s3/cloud-environment/spark/hello_world.py
   ```

В терминале появится таблица со значениями от `0` до `4`. Для остановки выполнения нажмите **Ctrl + C** в терминале.

Сохраненный файл доступен в бакете окружения по пути `spark/hello_world.py`. Этот же файл можно запустить в кластере того же окружения через [AI-агента](#run-agent), [API](#run-job) или [пайплайн](#run-airflow).

## Сценарий 2. Запустить задание через AI-агента {#run-agent}

Агент может загрузить файл с компьютера в бакет окружения, запустить задание в кластере и проверить результат. Для этого опишите задачу в чате с агентом.

### Подготовьте доступ {#before-you-begin}

1. Выберите окружение и кластер Apache Spark™ в нем. Если их еще нет, [создайте окружение](manage-environment.md#create-environment) и [кластер](manage-clusters.md#create-spark-cluster). Дождитесь статуса кластера **Активен**.
1. [Проверьте права](#job-access) учетной записи, от имени которой агент будет загружать файл и запускать задание.
1. Чтобы увидеть вывод задания, до его запуска включите **Запись логов**. Это можно сделать при [создании кластера](manage-clusters.md#create-spark-cluster) или в [настройках существующего кластера](manage-clusters.md#update-cluster). Если у вас нет прав на изменение настроек, попросите администратора включить запись логов.
1. Скопируйте идентификатор организации DataLens:

   1. На панели слева откройте **Настройки сервиса**. Если пункта нет на панели, сначала нажмите **Еще**.
   1. Вверху страницы нажмите стрелку справа от названия организации и скопируйте ее идентификатор.

1. Если вы уже сохранили свой файл в бакете окружения, откройте чат с агентом. Для загрузки с компьютера сохраните [код примера](#prepare-code) в файле `hello_world.py` и откройте AI-агента в папке с файлом.
1. Для настройки агента отправьте ему запрос:

   ```text
   Установи из https://github.com/datalens-tech/datalens-skills
   навыки datalens, datalens-platform и datalens-sdk,
   а также Python SDK DataLens.
   Прочитай эти навыки и следуй им при работе с DataLens Platform.
   Настрой авторизацию в Yandex Cloud. Если подходящий доступ
   уже настроен, используй его.
   Проверь доступ к организации DataLens <идентификатор_организации>.
   ```

   При необходимости завершите вход под своей учетной записью. После установки навыков откройте новый чат с агентом. Если навыки и доступ уже настроены, переходите к запуску. Другие способы подключения описаны в [инструкции по работе с AI-агентами](../../../concepts/ai-agents.md#prepare).

### Поручите запуск агенту {#cluster-launch}

1. Сообщите агенту, где находится файл. Укажите идентификатор организации и имена окружения и кластера. Например:

   ```text
   Используй навыки DataLens Platform и запусти задание Spark.
   Организация DataLens: <идентификатор_организации>.
   Окружение: <имя_окружения>.
   Кластер Spark: <имя_кластера>.

   Найди идентификаторы окружения и кластера по их именам.
   Проверь, что кластер находится в указанном окружении.
   Загрузи файл <полный_путь_к_hello_world.py> с компьютера
   в бакет этого окружения по пути spark/hello_world.py.
   Для запуска используй URI
   dlp://<идентификатор_окружения>/spark/hello_world.py.
   Запусти задание с уникальным именем вида hello-world-<случайный_суффикс>.
   Проверь операцию создания, найди задание по точному имени
   и дождись его завершения.
   Покажи идентификаторы операции и задания, статус и вывод задания.
   ```

   Если имена объектов повторяются, уточните, какие из них использовать. Если вы уже загрузили файл, вместо поручения о загрузке укажите путь к своему файлу, например: «Используй файл `spark/hello_world.py` из бакета выбранного окружения».

1. Проверьте ответ агента. Успешно выполненное задание имеет статус `DONE`. В выводе примера должна появиться таблица со значениями от `0` до `4`. При ошибке попросите агента показать статус и сообщение из логов.

Если вы изменили локальный файл, перед повторным запуском поручите агенту загрузить его заново. Для остановки передайте ему идентификатор задания и имя кластера.

## Сценарий 3. Запустить задание напрямую через API {#run-job}

В этом сценарии вы самостоятельно отправляете запросы к API. Можно использовать файл из бакета окружения или загрузить его с компьютера.

### Подготовьте кластер {#api-cluster}

Выберите существующее окружение и кластер Apache Spark™ или [создайте окружение](manage-environment.md#create-environment) и [кластер](manage-clusters.md#create-spark-cluster). Дождитесь статуса кластера **Активен**. [Проверьте права](#job-access) учетной записи, от имени которой будете отправлять запросы к API.

Чтобы увидеть вывод задания, до его запуска включите **Запись логов**. Это можно сделать при [создании кластера](manage-clusters.md#create-spark-cluster) или в [настройках существующего кластера](manage-clusters.md#update-cluster). Если у вас нет прав на изменение настроек, попросите администратора включить запись логов.

### Подготовьте запросы к API {#api-requests}

1. Скопируйте идентификатор организации DataLens, в которой находятся окружение и кластер:

   1. На панели слева откройте **Настройки сервиса**. Если пункта нет на панели, сначала нажмите **Еще**.
   1. Вверху страницы нажмите стрелку справа от названия организации и скопируйте ее идентификатор.

1. Для запросов к API платформы получите IAM-токен по инструкции [Работа с Public API](../../../operations/api-start.md).

Отправляйте запросы методом `POST` по адресу `https://api.datalens.tech/rpc/<имя_метода>`. Передавайте заголовки:

```http
Authorization: Bearer <IAM-токен>
x-dl-org-id: <идентификатор_организации>
x-dl-api-version: 3
Content-Type: application/json
```

В `x-dl-org-id` указывайте идентификатор организации, в которой находятся окружение и кластер.

В примерах запросов ниже подставьте свой IAM-токен, идентификатор организации и полученные идентификаторы ресурсов. Примеры ответов сокращены, значения идентификаторов приведены условно.

### Получите идентификаторы окружения и кластера {#resource-ids}

1. Вызовите метод [listCloudEnvironments](https://api.datalens.tech/#/CloudEnvironments/post_rpc_listCloudEnvironments). Найдите выбранное окружение по имени и сохраните идентификатор окружения (`id`). Используйте его в `cloudEnvironmentId` при загрузке файла и в URI `dlp://`.

   {% cut "Пример вызова listCloudEnvironments" %}

   Запрос:

   ```bash
   curl --request POST \
     'https://api.datalens.tech/rpc/listCloudEnvironments' \
     --header 'Authorization: Bearer <IAM-токен>' \
     --header 'x-dl-org-id: <идентификатор_организации>' \
     --header 'x-dl-api-version: 3' \
     --header 'Content-Type: application/json' \
     --data '{}'
   ```

   Пример ответа:

   ```json
   {
     "cloudEnvironments": [
       {
         "id": "ecb1a2b3c4d5********",
         "name": "spark-environment",
         "status": "READY"
       }
     ],
     "nextPageToken": ""
   }
   ```

   {% endcut %}

1. Вызовите метод [listSparkClusters](https://api.datalens.tech/#/SparkClusters/post_rpc_listSparkClusters). Найдите нужный кластер Apache Spark™. Идентификатор окружения кластера (`cloudEnvironmentId`) должен совпадать с идентификатором выбранного окружения. Сохраните идентификатор кластера Apache Spark™ (`id`) — его нужно передавать в `clusterId` во всех запросах к заданиям.

   {% cut "Пример вызова listSparkClusters" %}

   Запрос:

   ```bash
   curl --request POST \
     'https://api.datalens.tech/rpc/listSparkClusters' \
     --header 'Authorization: Bearer <IAM-токен>' \
     --header 'x-dl-org-id: <идентификатор_организации>' \
     --header 'x-dl-api-version: 3' \
     --header 'Content-Type: application/json' \
     --data '{}'
   ```

   Пример ответа:

   ```json
   {
     "sparkClusters": [
       {
         "id": "ab1cd********",
         "clusterId": "c9q1a2b3c4d5********",
         "cloudEnvironmentId": "ecb1a2b3c4d5********",
         "name": "spark-cluster",
         "status": "RUNNING"
       }
     ],
     "nextPageToken": ""
   }
   ```

   {% endcut %}

Ответ `listSparkClusters` также содержит идентификатор кластера в облаке (`clusterId`). Для работы с заданиями нужен идентификатор кластера Apache Spark™ (`id`).

### Подготовьте файл в бакете окружения {#upload-files}

Если ваш файл уже в бакете окружения кластера Apache Spark™, пропустите загрузку и [запустите задание через API](#run-api) или [создайте пайплайн Apache Airflow™](#airflow-dag). Если вы [сохранили файл в VS Code](#run-workspace), сначала убедитесь, что рабочее пространство и кластер Apache Spark™ находятся в одном окружении.

#### Загрузка через API {#api}

Для загрузки с компьютера сохраните [код примера](#prepare-code) в файле `hello_world.py`. Выполняйте команды из папки с файлом.

1. Вызовите метод [createBucketUploadUrl](https://api.datalens.tech/#/CloudEnvironmentStorage/post_rpc_createBucketUploadUrl) и укажите:

   * `cloudEnvironmentId` — сохраненный идентификатор окружения кластера.
   * `path` — путь `spark/hello_world.py`.
   * `size` — размер файла в байтах. Укажите его строкой.
   * `contentMd5` — MD5-хеш содержимого файла в формате Base64.

   {% cut "Пример вызова createBucketUploadUrl" %}

   Размер файла в байтах можно получить командой `wc -c < hello_world.py`, а MD5-хеш в формате Base64 — командой `openssl dgst -md5 -binary hello_world.py | openssl base64 -A`.

   Запрос:

   ```bash
   curl --request POST \
     'https://api.datalens.tech/rpc/createBucketUploadUrl' \
     --header 'Authorization: Bearer <IAM-токен>' \
     --header 'x-dl-org-id: <идентификатор_организации>' \
     --header 'x-dl-api-version: 3' \
     --header 'Content-Type: application/json' \
     --data '{
     "cloudEnvironmentId": "<идентификатор_окружения>",
     "path": "spark/hello_world.py",
     "size": "<размер_файла_в_байтах>",
     "contentMd5": "<MD5-хеш_в_Base64>"
   }'
   ```

   Пример ответа:

   ```json
   {
     "url": "<подписанная_ссылка_для_загрузки>"
   }
   ```

   {% endcut %}

1. Отправьте HTTP-запрос `PUT` по ссылке из поля `url` в ответе. Передайте файл в теле запроса, а хеш из `contentMd5` — в заголовке `Content-MD5`.

   {% cut "Пример загрузки файла" %}

   Запрос:

   ```bash
   curl --request PUT \
     '<подписанная_ссылка_для_загрузки>' \
     --header 'Content-MD5: <MD5-хеш_в_Base64>' \
     --upload-file hello_world.py \
     --include
   ```

   При успешной загрузке сервер вернет HTTP-код `200`:

   ```http
   HTTP/1.1 200 OK
   ```

   {% endcut %}

1. Проверьте загрузку методом [listBucketObjects](https://api.datalens.tech/#/CloudEnvironmentStorage/post_rpc_listBucketObjects). В `cloudEnvironmentId` укажите тот же идентификатор окружения, а в `prefix` — `spark/`. В массиве `keys` должен появиться путь `spark/hello_world.py`.

   {% cut "Пример вызова listBucketObjects" %}

   Запрос:

   ```bash
   curl --request POST \
     'https://api.datalens.tech/rpc/listBucketObjects' \
     --header 'Authorization: Bearer <IAM-токен>' \
     --header 'x-dl-org-id: <идентификатор_организации>' \
     --header 'x-dl-api-version: 3' \
     --header 'Content-Type: application/json' \
     --data '{
     "cloudEnvironmentId": "<идентификатор_окружения>",
     "prefix": "spark/"
   }'
   ```

   Пример ответа:

   ```json
   {
     "keys": [
       "spark/hello_world.py"
     ],
     "nextPageToken": ""
   }
   ```

   {% endcut %}

Если вы загрузили файл для пайплайна Apache Airflow™, [вернитесь к созданию DAG-файла](#airflow-dag). Запускать задание вручную через API не нужно.

### Запустите задание {#run-api}

Для запуска в кластере используйте URI вида `dlp://<идентификатор_окружения>/<путь_к_файлу>`. Для нашего примера это `dlp://<идентификатор_окружения>/spark/hello_world.py`.

Для каждого запуска выберите уникальное имя задания. Так вы сможете отличить свой запуск от других, даже если несколько пользователей выполняют один и тот же файл. Например, сгенерируйте имя командой:

```bash
echo "hello-world-$(openssl rand -hex 4)"
```

В примерах ниже замените `hello-world-7b6f2a94` на полученное имя. Используйте одно и то же имя при создании и поиске задания.

Вызовите метод [createSparkApplication](https://api.datalens.tech/#/SparkApplications/post_rpc_createSparkApplication). Передайте в `clusterId` значение `id` из ответа `listSparkClusters`, в `name` — имя задания, а в `pysparkApplication.mainPythonFileUri` — URI файла.

{% cut "Пример вызова createSparkApplication" %}

Запрос:

```bash
curl --request POST \
  'https://api.datalens.tech/rpc/createSparkApplication' \
  --header 'Authorization: Bearer <IAM-токен>' \
  --header 'x-dl-org-id: <идентификатор_организации>' \
  --header 'x-dl-api-version: 3' \
  --header 'Content-Type: application/json' \
  --data '{
  "clusterId": "<идентификатор_кластера_Spark>",
  "name": "hello-world-7b6f2a94",
  "pysparkApplication": {
    "mainPythonFileUri": "dlp://<идентификатор_окружения>/spark/hello_world.py"
  }
}'
```

Пример ответа:

```json
{
  "id": "bic1a2b3c4d5********",
  "done": false
}
```

{% endcut %}

Чтобы подключить [REST-каталог только к отдельному заданию](#rest-catalog-api), добавьте в запрос массив `catalogs`.

В ответе метод вернет операцию создания задания. Сохраните идентификатор операции (`id`) и перейдите к [проверке создания и выполнения задания](#check-job).

### Проверьте создание и выполнение задания {#check-job}

Статус выполнения задания возвращает метод [getSparkApplication](https://api.datalens.tech/#/SparkApplications/post_rpc_getSparkApplication). Метод `getLakehouseOperation` проверяет только операцию создания задания. Чтобы дождаться выполнения кода:

1. Вызовите метод [getLakehouseOperation](https://api.datalens.tech/#/LakehouseOperations/post_rpc_getLakehouseOperation). В `operationId` передайте идентификатор операции из ответа `createSparkApplication`.

   {% cut "Пример вызова getLakehouseOperation" %}

   Запрос:

   ```bash
   curl --request POST \
     'https://api.datalens.tech/rpc/getLakehouseOperation' \
     --header 'Authorization: Bearer <IAM-токен>' \
     --header 'x-dl-org-id: <идентификатор_организации>' \
     --header 'x-dl-api-version: 3' \
     --header 'Content-Type: application/json' \
     --data '{
     "operationId": "<идентификатор_операции>"
   }'
   ```

   Пример ответа после успешного завершения операции:

   ```json
   {
     "id": "bic1a2b3c4d5********",
     "done": true
   }
   ```

   {% endcut %}

   Повторяйте запрос, пока не получите `done: true`. Если в ответе есть `error`, создание завершилось с ошибкой — проверьте сообщение в этом поле. Успешное завершение операции создания еще не означает, что код задания выполнен. Переходите к поиску задания и проверке его статуса.

1. Вызовите метод [listSparkApplications](https://api.datalens.tech/#/SparkApplications/post_rpc_listSparkApplications). В `clusterId` передайте тот же идентификатор кластера, что и при запуске. В массиве `filter` укажите условие `name="<имя_задания>"` с именем из запроса `createSparkApplication`.

   {% cut "Пример вызова listSparkApplications" %}

   Запрос:

   ```bash
   curl --request POST \
     'https://api.datalens.tech/rpc/listSparkApplications' \
     --header 'Authorization: Bearer <IAM-токен>' \
     --header 'x-dl-org-id: <идентификатор_организации>' \
     --header 'x-dl-api-version: 3' \
     --header 'Content-Type: application/json' \
     --data '{
     "clusterId": "<идентификатор_кластера_Spark>",
     "filter": ["name=\"hello-world-7b6f2a94\""]
   }'
   ```

   Пример ответа:

   ```json
   {
     "applications": [
       {
         "id": "c9q6f7g8h9ij********",
         "clusterId": "ab1cd********",
         "name": "hello-world-7b6f2a94",
         "createdBy": "aje1a2b3c4d5********",
         "createdAt": {
           "seconds": "1795683600",
           "nanos": 0
         },
         "status": "DONE"
       }
     ],
     "nextPageToken": ""
   }
   ```

   {% endcut %}

   Убедитесь, что в массиве `applications` одно задание с указанным именем, и сохраните его `id`. Если массив пуст, повторите запрос через несколько секунд. Если найдено несколько заданий, перед выбором `id` сверьте автора (`createdBy`) и время создания (`createdAt`).

1. Вызовите метод [getSparkApplication](https://api.datalens.tech/#/SparkApplications/post_rpc_getSparkApplication). Передайте идентификатор кластера Apache Spark™ (`clusterId`) и идентификатор задания (`applicationId`).

   {% cut "Пример вызова getSparkApplication" %}

   Запрос:

   ```bash
   curl --request POST \
     'https://api.datalens.tech/rpc/getSparkApplication' \
     --header 'Authorization: Bearer <IAM-токен>' \
     --header 'x-dl-org-id: <идентификатор_организации>' \
     --header 'x-dl-api-version: 3' \
     --header 'Content-Type: application/json' \
     --data '{
     "clusterId": "<идентификатор_кластера_Spark>",
     "applicationId": "<идентификатор_задания>"
   }'
   ```

   Пример ответа после успешного выполнения задания:

   ```json
   {
     "id": "c9q6f7g8h9ij********",
     "clusterId": "ab1cd********",
     "name": "hello-world-7b6f2a94",
     "status": "DONE"
   }
   ```

   {% endcut %}

   Повторяйте запрос, пока задание не завершится. Статус `DONE` в поле `status` означает, что оно выполнено успешно, `ERROR` — завершилось с ошибкой, `CANCELLED` — отменено. При статусе `ERROR` проверьте логи.

Статус и параметры задания также можно [просмотреть в интерфейсе](manage-clusters.md#view-jobs).

#### Просмотр логов {#get-logs}

Вызовите метод [listSparkApplicationLog](https://api.datalens.tech/#/SparkApplications/post_rpc_listSparkApplicationLog) и передайте идентификатор кластера Apache Spark™ (`clusterId`) и идентификатор задания (`applicationId`). В поле `content` вы получите фрагмент лога. Для `hello_world.py` в логе появится таблица со столбцом `id` и значениями от `0` до `4`.

Если логи отсутствуют, проверьте, включена ли опция **Запись логов** в [настройках кластера Apache Spark™](manage-clusters.md#update-cluster). Если опция выключена, включите ее или попросите об этом администратора. После включения записи логов запустите задание повторно.

{% cut "Пример вызова listSparkApplicationLog" %}

Запрос:

```bash
curl --request POST \
  'https://api.datalens.tech/rpc/listSparkApplicationLog' \
  --header 'Authorization: Bearer <IAM-токен>' \
  --header 'x-dl-org-id: <идентификатор_организации>' \
  --header 'x-dl-api-version: 3' \
  --header 'Content-Type: application/json' \
  --data '{
  "clusterId": "<идентификатор_кластера_Spark>",
  "applicationId": "<идентификатор_задания>"
}'
```

Пример фрагмента лога в ответе:

```json
{
  "content": "+---+\n| id|\n+---+\n|  0|\n|  1|\n|  2|\n|  3|\n|  4|\n+---+\n\n",
  "nextPageToken": ""
}
```

{% endcut %}

Если в ответе есть непустой `nextPageToken`, передайте его в `pageToken` следующего запроса. Так вы получите следующий фрагмент лога. Следующие страницы списков запрашивайте так же.

#### Отмена задания {#cancel-job}

Чтобы остановить задание, вызовите метод [cancelSparkApplication](https://api.datalens.tech/#/SparkApplications/post_rpc_cancelSparkApplication). Передайте идентификатор кластера Apache Spark™ (`clusterId`) и идентификатор задания (`applicationId`). Дождитесь, пока операция отмены завершится. Затем проверьте статус задания методом `getSparkApplication`.

{% cut "Пример вызова cancelSparkApplication" %}

Запрос:

```bash
curl --request POST \
  'https://api.datalens.tech/rpc/cancelSparkApplication' \
  --header 'Authorization: Bearer <IAM-токен>' \
  --header 'x-dl-org-id: <идентификатор_организации>' \
  --header 'x-dl-api-version: 3' \
  --header 'Content-Type: application/json' \
  --data '{
  "clusterId": "<идентификатор_кластера_Spark>",
  "applicationId": "<идентификатор_выполняющегося_задания>"
}'
```

Пример ответа:

```json
{
  "id": "bic9k8j7h6g5********",
  "done": false
}
```

{% endcut %}

После успешной отмены статус задания изменится на `CANCELLED`.

## Сценарий 4. Запустить задание через пайплайн Apache Airflow™ {#run-airflow}

В этом примере пайплайн вызывает метод [createSparkApplication](https://api.datalens.tech/#/SparkApplications/post_rpc_createSparkApplication) и ждет завершения задания. Файл `hello_world.py` с кодом задания хранится в бакете окружения кластера Apache Spark™, а DAG-файл с описанием пайплайна — в Git-репозитории, подключенном к Apache Airflow™.

### Подготовьте кластеры и файл {#airflow-prepare}

Кластеры Apache Airflow™ и Apache Spark™ могут находиться в разных окружениях. Пайплайн обращается к Apache Spark™ через API.

1. Подготовьте [кластер Apache Spark™](manage-clusters.md#create-spark-cluster) и дождитесь статуса **Активен**.
1. Подготовьте кластер Apache Airflow™ 3 с пакетами Python `requests` и `yandexcloud`. При [создании кластера Apache Airflow™](../airflow/manage-airflow.md#create-cluster) укажите недостающие пакеты в поле **Pip-пакеты** блока **Другие настройки**. Введите каждое название на отдельной строке.
1. [Найдите сервисный аккаунт кластера Apache Airflow™](../airflow/manage-airflow.md#service-account-access) и [предоставьте ему права](#job-access) на запуск задания в кластере Apache Spark™ и чтение файла из бакета окружения этого кластера.
1. Чтобы увидеть вывод `hello_world.py`, до запуска задания включите **Запись логов** в [настройках кластера Apache Spark™](manage-clusters.md#update-cluster). Если у вас нет прав на изменение настроек, попросите об этом администратора.
1. [Скопируйте идентификатор организации](#api-requests) DataLens и [получите идентификаторы окружения и кластера](#resource-ids) Apache Spark™.
1. Если вашего файла еще нет в бакете окружения кластера Apache Spark™, [сохраните его в VS Code](#run-workspace) в рабочем пространстве этого окружения или [загрузите через API](#api).

### Создайте и запустите пайплайн {#airflow-dag}

1. Создайте на компьютере файл `spark_hello_world.py` и скопируйте в него код из примера.

   {% cut "Пример DAG-файла spark_hello_world.py" %}

   ```python
   from datetime import timedelta
   from time import sleep
   from uuid import uuid4

   from airflow.sdk import dag, task

   ORG_ID = "<идентификатор_организации>"
   CLUSTER_ID = "<идентификатор_кластера_spark>"
   ENV_ID = "<идентификатор_окружения_spark>"


   @dag(schedule=None, catchup=False)
   def spark_hello_world():
       @task(retries=0, execution_timeout=timedelta(minutes=15), do_xcom_push=False)
       def run_spark():
           import requests
           import yandexcloud

           sdk = yandexcloud.SDK()
           token = sdk._channels._token_requester.get_token()
           headers = {
               "Authorization": f"Bearer {token}",
               "x-dl-org-id": ORG_ID,
               "x-dl-api-version": "3",
           }

           def rpc(method, **params):
               response = requests.post(
                   "https://api.datalens.tech/rpc/" + method,
                   headers=headers,
                   json=params,
                   timeout=30,
               )
               response.raise_for_status()
               return response.json()

           name = f"hello-world-{uuid4().hex}"
           print(f"Имя задания: {name}")
           operation = rpc(
               "createSparkApplication",
               clusterId=CLUSTER_ID,
               name=name,
               pysparkApplication={
                   "mainPythonFileUri": f"dlp://{ENV_ID}/spark/hello_world.py"
               },
           )
           operation_id = operation["id"]
           print(f"ID операции: {operation_id}")
           while not operation["done"]:
               sleep(5)
               operation = rpc("getLakehouseOperation", operationId=operation_id)
           if operation.get("error"):
               raise RuntimeError(operation["error"]["message"])

           while True:
               page = rpc(
                   "listSparkApplications",
                   clusterId=CLUSTER_ID,
                   filter=[f'name="{name}"'],
               )
               matches = [app for app in page["applications"] if app["name"] == name]
               if len(matches) > 1 or page.get("nextPageToken"):
                   raise RuntimeError(f"Найдено несколько заданий с именем {name}")
               if matches:
                   application_id = matches[0]["id"]
                   break
               sleep(5)

           print(f"ID задания: {application_id}")
           while True:
               application = rpc(
                   "getSparkApplication",
                   clusterId=CLUSTER_ID,
                   applicationId=application_id,
               )
               status = application["status"]
               if status == "DONE":
                   print(f"Задание {application_id} выполнено успешно (DONE)")
                   return
               if status in ("ERROR", "CANCELLED"):
                   raise RuntimeError(f"Задание {application_id}: {status}")
               sleep(10)

       run_spark()


   spark_hello_world_dag = spark_hello_world()
   ```

   {% endcut %}

1. Замените значения в начале файла:

   * `ORG_ID` — идентификатор организации DataLens.
   * `CLUSTER_ID` — идентификатор кластера Apache Spark™ из поля `id` ответа `listSparkClusters`.
   * `ENV_ID` — идентификатор окружения кластера Apache Spark™ из поля `cloudEnvironmentId` того же ответа.

   Если вы сохранили файл по другому пути, замените `spark/hello_world.py` в поле `mainPythonFileUri` на путь к своему файлу в бакете.

   Задача `run_spark` получает IAM-токен сервисного аккаунта Apache Airflow™ при каждом запуске. Сохранять токен в файле не нужно.

1. [Добавьте DAG-файл в репозиторий](../airflow/manage-airflow.md#add-pipeline) и дождитесь синхронизации.
1. В разделе **Оркестратор** [запустите пайплайн](../airflow/manage-airflow.md#run-pipeline) `spark_hello_world` вручную.

### Проверьте результат {#airflow-result}

В Apache Airflow™ откройте [логи задачи](../airflow/manage-airflow.md#view-logs) `run_spark`. При успешном запуске в них появятся имя задания, идентификатор операции создания и идентификатор задания. По этому идентификатору можно [проверить статус задания в интерфейсе](manage-clusters.md#view-jobs).

Задача завершается успешно, когда [getSparkApplication](https://api.datalens.tech/#/SparkApplications/post_rpc_getSparkApplication) возвращает статус `DONE`. Если создать задание не удалось или оно получило статус `ERROR` или `CANCELLED`, задача завершается с ошибкой.

Таблицу со значениями от `0` до `4`, которую выводит `hello_world.py`, можно увидеть в [логах задания Apache Spark™](#get-logs). Чтобы получить логи, укажите идентификатор кластера Apache Spark™ и идентификатор задания из логов `run_spark`.

В примере автоматические повторы отключены, а время выполнения задачи ограничено 15 минутами. Если время истекло, задание в кластере может продолжать работу. Перед повторным запуском [проверьте его статус](#check-job), чтобы не запустить задание дважды.

## Права для запуска задания в кластере {#job-access}

Для работы в DataLens Platform пользователю нужно как минимум право [`Посещение`](../../security/roles.md#service-visitor).

При запуске через AI-агента или напрямую через API проверьте права учетной записи, от имени которой отправляются запросы. При запуске из пайплайна проверьте права [сервисного аккаунта кластера Apache Airflow™](../airflow/manage-airflow.md#service-account-access).

* Для запуска задания и проверки его статуса нужен доступ [`Просмотр`](../../security/roles.md#viewer) к кластеру Apache Spark™. Если у учетной записи уже есть доступ `Просмотр` к коллекции с кластером, отдельно запрашивать доступ к кластеру не нужно.
* Для каждого REST-каталога, подключенного к кластеру или заданию, нужен как минимум [`Ограниченный просмотр`](../../security/roles.md#limited-viewer). Для чтения данных нужен доступ [`Просмотр`](../../security/roles.md#viewer) к таблице.

Администратор объекта может [проверить и настроить доступ](../../security/manage-access.md#set-access) в окне **Права доступа** на вкладке **На объект**. Там же видны права, унаследованные от коллекции.

Для [загрузки файла через API](#api) нужен доступ к бакету окружения кластера Apache Spark™. Проверьте права учетной записи, от имени которой вы или агент загружаете файл. Если у вас есть рабочее пространство в этом окружении, можно [сохранить файл в VS Code](#run-workspace).

В примере с Apache Airflow™ файл загружаете вы. Сервисному аккаунту кластера Apache Airflow™ нужен доступ на чтение этого файла в бакете окружения кластера Apache Spark™.

Если при загрузке или чтении файла не хватает прав, попросите [администратора платформы](../../security/roles.md#service-admin) проверить доступ к окружению. Укажите учетную запись, для которой возникла ошибка, и [идентификатор окружения](#resource-ids) кластера Apache Spark™.

Если при запуске от имени пользователя сервис сообщает об отсутствии refresh-токена, [получите его на странице рабочего пространства](#run-workspace) и повторите запуск.

## Чтение таблиц REST-каталога {#rest-catalogs}

Для чтения таблиц [REST-каталога](../../concepts/rest-catalog/index.md) выберите способ подключения:

* [При создании кластера](manage-clusters.md#create-spark-cluster).
* [На странице готового кластера](manage-clusters.md#rest-catalog-ui).
* При запуске отдельного задания — [через AI-агента](#rest-catalog-agent) или [API](#rest-catalog-api).

REST-каталоги, подключенные к кластеру, автоматически доступны новым заданиям. Повторно указывать их при запуске не требуется. В этом случае переходите к [чтению таблиц из кода](#rest-catalog-code). Чтобы подключить REST-каталог только для отдельного задания, передайте его в массиве `catalogs` метода `createSparkApplication`.

Кластер Apache Spark™ и REST-каталог должны находиться в одном окружении.

[Предоставьте доступ](../rest-catalog/work-with-rest-catalog.md#access-rest-catalog) `Просмотр` к таблице пользователю или сервисному аккаунту, от имени которого запускается задание. При запуске из пайплайна это сервисный аккаунт кластера Apache Airflow™.

### Через AI-агента {#rest-catalog-agent}

Укажите в поручении REST-каталог, пространство имен и таблицу. Попросите агента добавить чтение таблицы в код. Если REST-каталог еще не подключен к кластеру, попросите подключить его к отдельному заданию.

### Через API или пайплайн Apache Airflow™ {#rest-catalog-api}

1. Подготовьте запрос по [правилам работы с API](#api-requests) и вызовите метод [listCatalogs](https://api.datalens.tech/#/RestCatalogs/post_rpc_listCatalogs) с идентификатором окружения кластера:

   ```json
   {
     "cloudEnvironmentId": "<идентификатор_окружения>"
   }
   ```

1. В массиве `restCatalogs` найдите нужный REST-каталог. Сохраните идентификатор REST-каталога (`id`) для параметра `catalogId`, а имя REST-каталога (`name`) используйте для обращения к таблицам из кода.
1. Добавьте массив `catalogs` в запрос `createSparkApplication`. В [примере DAG-файла](#airflow-dag) после строки `name=name,` добавьте строку `catalogs=[{"catalogId": "<идентификатор_каталога>"}],` с таким же отступом.

   {% cut "Пример запроса с REST-каталогом" %}

   ```json
   {
     "clusterId": "<идентификатор_кластера_Spark>",
     "name": "<имя_задания>",
     "catalogs": [
       {
         "catalogId": "<идентификатор_REST-каталога>"
       }
     ],
     "pysparkApplication": {
       "mainPythonFileUri": "dlp://<идентификатор_окружения>/spark/hello_world.py"
     }
   }
   ```

   {% endcut %}

### Добавьте чтение таблицы в код {#rest-catalog-code}

Если код еще не обращается к таблице REST-каталога, перед `spark.stop()` добавьте обращение по имени REST-каталога, пространства имен и таблицы, например:

```python
spark.table("`<имя_rest_каталога>`.`<пространство_имен>`.`<имя_таблицы>`").show()
```

Или выполните SQL-запрос через `spark.sql()`:

```python
spark.sql(
    "SELECT * FROM `<имя_rest_каталога>`.`<пространство_имен>`.`<имя_таблицы>`"
).show()
```

Сохраните изменения в файле и загрузите его в бакет заново. Если вы редактировали файл в папке `cloud-environment` в VS Code, изменения уже доступны в бакете.

## Если заданию нужен секрет {#secrets}

Для загрузки данных из внешней системы может понадобиться пароль или токен доступа, например токен для вызова внешнего API. Храните его в [Yandex Lockbox](../../../../lockbox/index.md) и получайте из кода задания:

1. [Создайте секрет](../../../../lockbox/operations/secret-create.md). Заполните поля:

   * **Тип секрета** — **Пользовательский**.
   * **Ключ** — `api_token`.
   * **Значение** — токен для доступа к внешней системе.

1. Настройте [доступ к секрету](../../../../lockbox/operations/secret-access.md). Назначьте роль [lockbox.payloadViewer](../../../../lockbox/security/index.md#lockbox-payloadViewer) учетной записи, от имени которой запускается задание:

   * При запуске через AI-агента или API — пользователю или сервисному аккаунту, чей IAM-токен используется в запросе `createSparkApplication`.
   * При запуске из Apache Airflow™ по [этой инструкции](#run-airflow) — сервисному аккаунту кластера Apache Airflow™.

   Сервис метаданных внутри задания возвращает IAM-токен этой учетной записи.

1. В коде задания запросите IAM-токен у сервиса метаданных. В примере ниже код автоматически определяет адрес сервиса: читает переменную окружения `YC_METADATA_ADDR` в среде выполнения задания, а если она не задана — использует `169.254.169.254`.

   {% cut "Пример получения IAM-токена на Python" %}

   ```python
   import json
   import os
   import urllib.request

   metadata_host = os.environ.get("YC_METADATA_ADDR", "169.254.169.254")
   token_url = (
       f"http://{metadata_host}/computeMetadata/v1/instance/"
       "service-accounts/default/token"
   )
   request = urllib.request.Request(
       token_url, headers={"Metadata-Flavor": "Google"}
   )
   with urllib.request.urlopen(request, timeout=10) as response:
       iam_token = json.load(response)["access_token"]
   ```

   {% endcut %}

1. Передайте IAM-токен из поля `access_token` ответа сервиса метаданных в заголовке `Authorization` и запросите содержимое секрета через API Yandex Lockbox:

   ```http
   GET https://payload.lockbox.api.cloud.yandex.net/lockbox/v1/secrets/<идентификатор_секрета>/payload
   Authorization: Bearer <access_token>
   ```

1. Найдите в ответе запись с ключом `api_token`. Поле `textValue` этой записи содержит токен для доступа к внешней системе.

   {% cut "Пример ответа с содержимым секрета" %}

   ```json
   {
     "versionId": "e6q1a2b3c4d5********",
     "entries": [
       {
         "key": "api_token",
         "textValue": "<токен_для_доступа_к_внешней_системе>"
       }
     ]
   }
   ```

   {% endcut %}

{% note warning %}

Не сохраняйте пароли и токены в коде задания и не выводите содержимое секрета в лог.

{% endnote %}