[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > [Пошаговые инструкции](../index.md) > DataLens Platform > Включить DataLens Platform

# Включить DataLens Platform

Для работы модуля включите DataCatalog, затем DataLens. Каждый компонент управляется отдельным Config-ресурсом с именем `main`.

{% note warning %}

Если в кластере уже используется прежняя реализация DataLens, согласуйте перенос данных с технической поддержкой до обновления. Автоматический перенос не поддерживается. Подробнее — в разделе [Переход с прежней реализации](../../concepts/components/datalens.md#legacy-installation).

{% endnote %}

## Перед началом работы {#before-you-begin}

1. Убедитесь, что образы обоих компонентов модуля и их зависимостей доступны в реестре, который использует кластер. Для DataCatalog требуется отдельный комплект образов. Подробнее см. в разделе [Загрузить образы DataLens Platform](install-images.md).
1. Проверьте, что кластер располагает [ресурсами для DataCatalog](../../concepts/components/datalens.md#datacatalog-resources) и хранилищем для DataLens. Выберите классы хранилища до первого включения компонентов.
1. Убедитесь, что Certificate Manager, Ingress, Managed Service for PostgreSQL, Managed Service for OpenSearch, Managed Service for ClickHouse®, Managed Service for Apache Kafka®, Object Storage и Identity and Access Management включены и готовы к работе.
1. Включите Lockbox и дождитесь его готовности.
1. Включите Connection Manager и дождитесь значения `Ready` в поле `PHASE` установки `connection-manager-main`:

   ```bash
   kubectl get componentinstallation connection-manager-main
   ```

1. Включите сервер лицензий Stackland с сертификатом CA от Marketplace и примените на нём лицензию DataLens.

## Включить модуль {#enable}

Используйте консоль Stackland или Kubernetes API. Компоненты модуля и их зависимости включаются отдельно.

### Через консоль Stackland {#console}

1. Откройте каталог компонентов и карточку **DataLens Platform**.
1. Перейдите на вкладку **Компоненты**. Кнопка **Включить** на вкладке **Обзор** также открывает эту вкладку.
1. Если требуются другие классы хранилища или число реплик, откройте конфигурацию DataCatalog на вкладке **YAML** и задайте [нужные параметры](../../concepts/components/datalens.md#datacatalog-configuration).
1. Включите DataCatalog переключателем в карточке компонента. Дождитесь готовности установки `datacatalog-main`.
1. Включите DataLens переключателем в его карточке и [проверьте готовность модуля](#check-status).

### Через Kubernetes API {#kubernetes-api}

1. Сохраните [пример конфигурации DataCatalog](../../concepts/components/datalens.md#datacatalog-configuration) в файл `datacatalogconfig.yaml`. При необходимости измените классы хранилища и число реплик. Если конфигурация уже существует, сохраните её действующие настройки и установите `spec.enabled: true`.
1. Примените манифест:

   ```bash
   kubectl apply -f datacatalogconfig.yaml
   ```

1. Дождитесь значения `Ready` в поле `PHASE` установки DataCatalog:

   ```bash
   kubectl get componentinstallation datacatalog-main
   ```

1. Создайте файл `datalensconfig.yaml` со следующим содержимым. Для существующей конфигурации сохраните остальные настройки и установите `spec.enabled: true`.

   ```yaml
   apiVersion: stackland.yandex.cloud/v1alpha1
   kind: DataLensConfig
   metadata:
     name: main
   spec:
     enabled: true
   ```

1. Примените манифест:

   ```bash
   kubectl apply -f datalensconfig.yaml
   ```

## Проверить статус установки {#check-status}

1. Проверьте статус обеих установок:

   ```bash
   kubectl get componentinstallation datacatalog-main datalens-main
   ```

   Дождитесь значения `Ready` в поле `PHASE` обеих установок. Если установка не готова, проверьте поле `MESSAGE`: выключенная зависимость приводит к состоянию `Error`, а включённая, но ещё не готовая — к `Pending`.

1. Проверьте поды в обоих пространствах имён:

   ```bash
   kubectl get pods -n stackland-datacatalog
   kubectl get pods -n stackland-datalens
   ```

   Поды постоянно работающих сервисов должны быть в состоянии `Running`, а их контейнеры — готовы. Завершившиеся служебные Job могут иметь состояние `Completed`.

1. Откройте интерфейс модуля, проверьте вход и [работу каталога метаданных](#integrations).

## Открыть интерфейс DataLens Platform {#open-console}

После завершения установки нажмите **Открыть сервис** в карточке **DataLens Platform** или перейдите по адресу `https://datalens.sys.<домен кластера>`. Вход выполняется через Identity and Access Management.

## Что создаётся при включении {#created-resources}

Ресурсы DataLens размещаются в пространстве имён `stackland-datalens`, а DataCatalog — в `stackland-datacatalog`. Базы данных и другие служебные ресурсы создаются автоматически при включении компонентов.

Для базы данных DataLens настраиваются ежедневные резервные копии в Object Storage. Они хранятся 7 дней, сохраняются как минимум две копии. Для восстановления файловых подключений также сохраняйте резервные копии файловых бакетов и [ключа шифрования подключений](#encryption-key).

## Настроить конфигурацию {#configure}

Чтобы изменить параметры компонента, отредактируйте соответствующий ресурс:

```bash
kubectl edit datalensconfig main
kubectl edit datacatalogconfig main
```

Подробнее о параметрах конфигурации см. в разделе [DataLens Platform](../../concepts/components/datalens.md#configuration).

## Отключить Editor {#disable-chart-editor}

[Editor](../../../datalens/charts/editor/index.md) включён по умолчанию. Чтобы отключить его, задайте в `DataLensConfig/main`:

```yaml
spec:
  settings:
    chartEditorEnabled: false
```

Чтобы снова включить Editor, установите `chartEditorEnabled: true`.

## Отключить импорт и экспорт воркбуков {#disable-workbook-transfer}

Импорт и экспорт включены по умолчанию. Чтобы отключить обе операции, задайте в `DataLensConfig/main`:

```yaml
spec:
  settings:
    workbookTransferEnabled: false
```

При отключении история операций и сохранённые результаты экспорта удаляются. Перед выключением дождитесь завершения активных операций и скачайте нужные результаты. Чтобы снова включить импорт и экспорт, установите `workbookTransferEnabled: true`.

## Настроить нейроаналитика {#ai-analyst}

1. В Stackland Console откройте **Конфигурации** → **Секреты** → **Создать секрет**. Укажите пространство имён `stackland-install` и имя секрета, например `datalens-ai`. Можно выбрать другое пространство имён, к которому у вас есть доступ.
1. Заполните поле содержимого секрета по примеру ниже.

   ```yaml
   endpoint: https://llm.example.org/v1
   modelName: my-model
   token: "<provider-token>"
   modelContextWindowSize: "64000"
   extraHeaders:
     x-folder-id: "example-folder-id"
   providerStream: "false"
   ```

1. В карточке компонента DataLens откройте вкладку **YAML**. Добавьте ссылку в `spec.settings` ресурса `DataLensConfig/main`, сохранив остальные настройки.

   ```yaml
   spec:
     enabled: true
     settings:
       ai:
         secretRef:
           namespace: stackland-install
           name: datalens-ai
   ```

Обязательные ключи Secret — `endpoint`, `modelName` и `token`. Укажите базовый URL OpenAI-совместимого API, доступный серверу DataLens, идентификатор модели и токен провайдера. Клиент добавляет путь `/chat/completions` к базовому URL.

Необязательные ключи Secret

| Параметр | Назначение | По умолчанию |
| --- | --- | --- |
| `modelContextWindowSize` | Размер контекстного окна модели в токенах. | `128000` |
| `extraHeaders` | YAML-словарь дополнительных HTTP-заголовков для запросов к провайдеру. Указывайте только несекретные значения. | Нет |
| `providerStream` | Запрашивать у провайдера потоковый ответ. | `true` |

Чтобы сменить модель или токен, отредактируйте указанный Secret: настройки применяются автоматически. После изменения проверьте ответ нейроаналитика в интерфейсе DataLens. Если он недоступен, проверьте наличие Secret, обязательные параметры и доступность API провайдера. Чтобы отключить нейроаналитика, удалите блок `spec.settings.ai`.

## Настроить генеративный AI в DataCatalog {#datacatalog-ai}

DataCatalog может использовать тот же Secret, что и [нейроаналитик DataLens](#ai-analyst). В Secret должны быть ключи `endpoint`, `modelName`, `token` и `modelContextWindowSize`. Для DataCatalog все четыре ключа обязательны; `modelContextWindowSize` должен содержать положительное целое число токенов. Укажите endpoint OpenAI-совместимого API с суффиксом `/v1`, например `https://llm.example.org/v1`.

Добавьте ссылку на Secret в `DataCatalogConfig/main`, сохранив остальные настройки:

```yaml
spec:
  settings:
    ai:
      secretRef:
        namespace: stackland-install
        name: datalens-ai
```

DataCatalog использует одну модель для генерации обзоров и разметки метаданных. Дополнительные ключи `extraHeaders` и `providerStream` игнорируются. Чтобы сменить модель или токен, отредактируйте указанный Secret: настройки применяются автоматически. Проверьте генерацию обзора в интерфейсе каталога.

Без ссылки на Secret генеративные функции не настраиваются. Удаление ссылки не гарантирует остановку уже запланированных AI-задач. Поиск метаданных доступен без подключения внешней AI-модели.

## Проверить интеграцию с DataCatalog {#integrations}

После включения обоих компонентов интеграция настраивается автоматически.

1. Откройте каталог метаданных в интерфейсе DataLens Platform.
1. Настройте сбор метаданных из нужного источника.
1. Дождитесь загрузки метаданных и убедитесь, что объекты источника находятся поиском.

## Ключ шифрования подключений {#encryption-key}

Для восстановления сохранённых подключений необходим ключ шифрования из Secret `datalens-runtime`.

{% note warning %}

Сохраните резервную копию Secret `datalens-runtime`. Если ключ утерян, восстановите его из резервной копии: с новым ключом сохранённые пароли подключений станут недоступны.

{% endnote %}

## Увеличить том Valkey {#resize-valkey}

Укажите требуемый размер в `spec.settings.redis.storageSize` ресурса `DataLensConfig/main`. Класс хранилища должен поддерживать расширение томов. В группе дисков, где размещён том, должно быть достаточно свободного места. Размер можно только увеличивать. Класс хранилища выбирается при установке.

Проверьте ёмкость тома:

```bash
kubectl -n stackland-datalens get pvc data-redis-persistent-0
```

Увеличение тома не меняет лимит памяти Valkey.

## Загрузка файлов {#files}

DataLens поддерживает загрузку CSV и XLSX. При установке создаются служебные ClickHouse и Keeper для обработки файлов, а также бакеты `stackland-datalens-files` и `stackland-datalens-files-tmp` в Object Storage. Компонент Managed Service for ClickHouse® должен быть включён.

При необходимости укажите параметры ClickHouse и Keeper в том же блоке `settings.files`:

```yaml
files:
  clickhouse:
    storageSize: "5Gi"
    storageClass: ""
    resources:
      requests:
        cpu: "50m"
        memory: "256Mi"
      limits:
        cpu: "2000m"
        memory: "1Gi"
  keeper:
    storageSize: "1Gi"
    storageClass: ""
    resources:
      requests:
        cpu: "10m"
        memory: "64Mi"
      limits:
        cpu: "2000m"
        memory: "192Mi"
```

В примере указаны значения по умолчанию. Если `storageClass` не задан, используется платформенный класс хранилища. Изменяйте настройки через `DataLensConfig`, а не в созданных ресурсах хранилища.

Для загрузки файлов из браузера должен быть доступен адрес `https://storage.<системный домен>` с доверенным TLS-сертификатом.

Сохраняйте резервные копии бакетов и Secrets в пространстве имён `stackland-datalens` вместе с существующим ключом шифрования подключений. Они необходимы для восстановления доступа к сохранённым файловым подключениям.

## Фоновые экспорты {#background-exports}

DataLens поддерживает подготовку CSV- и XLSX-файлов из многостраничных чартов в фоне.

Результаты фоновых экспортов сохраняются в системный бакет и доступны для скачивания в течение суток. Для скачивания результатов в браузере должен быть доступен адрес `https://storage.<системный домен>` с доверенным TLS-сертификатом.