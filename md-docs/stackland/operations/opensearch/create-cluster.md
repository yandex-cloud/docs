[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > [Пошаговые инструкции](../index.md) > Базы данных и аналитика > Managed OpenSearch > Создать кластер

# Создать кластер OpenSearch

Кластер [OpenSearch](../../concepts/components/opensearch.md) создается в пространстве имен проекта. Для работы через CLI настройте доступ `kubectl` к Stackland и получите права на ресурсы этого пространства имен.

## Подготовка {#prerequisites}

1. Попросите администратора платформы [включить Managed OpenSearch](../../concepts/components/opensearch.md#configuration), если компонент еще выключен, и дождитесь установки компонента.
1. [Создайте проект](../projects/create-project.md) и [пространство имен](../projects/manage-namespaces.md#create-namespace) или выберите существующие.
1. Посмотрите доступные версии и классы хранилища:

   ```bash
   kubectl get opensearchimagecatalog opensearch -o yaml
   kubectl get storageclass
   ```

   Для узлов, на которых запускается OpenSearch, требуется `vm.max_map_count` не меньше `262144`. Штатная конфигурация Stackland устанавливает `1048576`; при собственной конфигурации узлов проверьте это требование с администратором платформы.

## Создание {#create}

1. Сохраните в файл `oscluster.yaml` конфигурацию с тремя управляющими узлами и тремя узлами данных:

   ```yaml
   apiVersion: opensearch.stackland.yandex.cloud/v1alpha1
   kind: OSCluster
   metadata:
     name: search
   spec:
     version: "2.19.2"
     deletionProtection: true
     publicAccess: false
     managerNodes:
       storage:
         size: 20Gi
         storageClassName: stackland-other
       resources:
         requests:
           cpu: "1"
           memory: 2Gi
         limits:
           cpu: "2"
           memory: 4Gi
     dataNodes:
       replicas: 3
       storage:
         size: 200Gi
         storageClassName: stackland-other
       resources:
         requests:
           cpu: "1"
           memory: 2Gi
         limits:
           cpu: "2"
           memory: 4Gi
   ```

   Замените `search` на имя кластера, выберите доступный класс хранилища вместо `stackland-other` и подберите ресурсы под свою нагрузку. Имя должно начинаться с латинской строчной буквы, содержать только строчные буквы, цифры и дефисы, заканчиваться буквой или цифрой и быть не длиннее 53 символов.

   Для [совмещенного режима](../../concepts/components/opensearch.md#topology) удалите блок `managerNodes` и оставьте `dataNodes.replicas: 3`. Тогда будет создано три общих узла.

1. Если нужны [дополнительные плагины](../../concepts/components/opensearch.md#versions-and-plugins), добавьте их в `spec`:

   ```yaml
   plugins:
     - analysis-icu
   ```

1. Примените манифест в выбранном пространстве имен:

   ```bash
   kubectl apply -f oscluster.yaml -n <пространство_имен>
   ```

   В примере учетные данные администратора генерируются автоматически и сохраняются в Secret `search-admin-password`. Чтобы задать собственные учетные данные, заранее создайте в том же пространстве имен Secret типа `Opaque` с ключами `username` и `password`, затем добавьте в `spec` поле `adminCredentialsSecretRef.name` с его именем. Для стандартного администратора используйте имя `admin` и надежный пароль.

## Проверка состояния {#check}

Получите список кластеров и сведения о созданном кластере:

```bash
kubectl get osclusters -n <пространство_имен>
kubectl describe oscluster search -n <пространство_имен>
kubectl get oscluster search -n <пространство_имен> -o yaml
```

Дождитесь `status.phase: Running` и актуального условия `Ready=True`. Успешное применение YAML еще не означает, что кластер готов. При задержке или ошибке проверьте `status.conditions` и `status.activeOperation`.

После создания [подключитесь к кластеру](connect.md) и [настройте резервное копирование](backups.md).

Чтобы посмотреть поды кластера и узлы Kubernetes, на которых они размещены, выполните:

```bash
kubectl get pods -n <пространство_имен> \
  -l opensearch.org/opensearch-cluster=search -o wide
```