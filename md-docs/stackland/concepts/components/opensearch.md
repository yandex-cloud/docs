[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > Концепции > [Компоненты](overview.md) > Managed OpenSearch

# Managed OpenSearch

Managed OpenSearch позволяет создавать кластеры OpenSearch для поиска и анализа данных, изменять их конфигурацию, создавать резервные копии и восстанавливать данные в новый кластер.

Для управления используются ресурсы Kubernetes:

* `ManagedOpensearchConfig` из группы `stackland.yandex.cloud/v1alpha1` — включение и настройки компонента на уровне платформы.
* `OSCluster` из группы `opensearch.stackland.yandex.cloud/v1alpha1` — кластер в пространстве имен проекта.
* `OSBackup` из той же группы — резервная копия кластера.
* `OpenSearchImageCatalog` — каталог доступных версий OpenSearch и дополнительных плагинов.

## Включение компонента {#configuration}

По умолчанию компонент выключен. Администратор платформы может включить его командой:

```bash
kubectl patch managedopensearchconfig main --type=merge \
  -p '{"spec":{"enabled":true}}'
```

Настройки задаются в `ManagedOpensearchConfig/main`:

* `spec.enabled` — включает или выключает компонент.
* `spec.settings.monitoring.enabled` — включает мониторинг, по умолчанию `true`.
* `spec.settings.monitoring.indexMetrics` — включает подробные метрики по индексам, по умолчанию `false`.
* `spec.settings.operator.resources` — запросы и лимиты ресурсов оператора Stackland.
* `spec.settings.upstreamOperator.resources` — запросы и лимиты ресурсов оператора OpenSearch.
* `spec.settings.clusterResourceDefaults` — ресурсы по умолчанию для пулов `managerNodes`, `dataNodes` и служебных подов `bootstrap`, `initHelper`, `securityConfigUpdateJob`.

Явные значения `resources` в `OSCluster` имеют приоритет над настройками по умолчанию. Сохраненная конфигурация существующего кластера не меняется при изменении ресурсов по умолчанию.

## Топология {#topology}

Поддерживаются два режима:

* **Раздельный** — три управляющих узла и от двух до десяти узлов данных. В `spec` заданы оба блока: `managerNodes` и `dataNodes`.
* **Совмещенный** — ровно три узла, каждый из которых хранит данные и выполняет управляющие функции. Блок `managerNodes` отсутствует, `dataNodes.replicas` равен `3`.

Режим выбирается при создании и впоследствии не меняется. Для каждого пула задаются класс и размер диска, запросы и лимиты CPU и памяти. Размер диска указывается для каждого узла пула.

## Версии и плагины {#versions-and-plugins}

Поддерживаются версии OpenSearch `2.19.2`, `3.0.0` и `3.8.0`. Доступные в установке версии и плагины опубликованы в каталоге:

```bash
kubectl get opensearchimagecatalog opensearch -o yaml
```

Версию задают в `OSCluster.spec.version`, дополнительные плагины — в `spec.plugins`. Выбирайте плагины из `spec.images[].plugins` записи каталога для выбранной версии. При настройке резервного копирования или восстановления оператор автоматически добавляет `repository-s3`.

Поддерживаются обновления с `2.19.2` до `3.0.0` или `3.8.0`, а также с `3.0.0` до `3.8.0`. Понижение версии не поддерживается. Плагин `transport-nio` несовместим с `3.0.0` и `3.8.0`: при обновлении его нужно убрать из списка плагинов.

## Состояние кластера {#status}

Поле `status.phase` показывает общее состояние:

* `Unknown` — состояние еще не определено.
* `Updating` — создание кластера или применение изменений.
* `Running` — кластер работает.
* `Degraded` — кластер работает с ограничениями.
* `Failed` — ошибка.
* `Terminating` — удаление.

Подробности находятся в `status.conditions`: поля `type`, `status`, `reason` и `message` описывают готовность и причины ошибок. Условие `Ready=True` должно относиться к текущему поколению конфигурации: его `observedGeneration` совпадает с `metadata.generation`. Ход операции отражается в `status.activeOperation`.

Состояние хранилища резервных копий показано отдельно в `status.backupStorage.conditions`. Оно не совпадает с верхнеуровневым условием `StorageReady`, которое относится к дискам кластера.

## Инструкции {#operations}

* [Создать кластер](../../operations/opensearch/create-cluster.md).
* [Изменить настройки кластера](../../operations/opensearch/edit-cluster.md).
* [Подключиться к кластеру](../../operations/opensearch/connect.md).
* [Управлять резервными копиями](../../operations/opensearch/backups.md).
* [Восстановить кластер](../../operations/opensearch/recover-copy.md).
* [Удалить кластер](../../operations/opensearch/delete-cluster.md).