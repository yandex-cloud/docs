[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > [Пошаговые инструкции](../index.md) > Базы данных и аналитика > Managed OpenSearch > Подключиться к кластеру

# Подключиться к кластеру OpenSearch

Перед подключением [проверьте готовность кластера](create-cluster.md#check). Клиенту нужен сетевой доступ к выбранному HTTPS-адресу и учетные данные OpenSearch.

## Учетные данные {#credentials}

Если при создании не задан `spec.adminCredentialsSecretRef.name`, учетные данные администратора находятся в Secret `<имя_кластера>-admin-password`. Иначе используйте Secret, указанный в этом поле.

Пользователь с правом чтения Secret может получить имя и пароль командами:

```bash
kubectl get secret <имя_секрета> -n <пространство_имен> \
  -o jsonpath='{.data.username}' | base64 --decode
kubectl get secret <имя_секрета> -n <пространство_имен> \
  -o jsonpath='{.data.password}' | base64 --decode
```

## Внутренний доступ {#internal}

1. Получите адрес из состояния кластера:

   ```bash
   kubectl get oscluster <имя_кластера> -n <пространство_имен> \
     -o jsonpath='{.status.endpoint.internal}'
   ```

   Внутренний адрес доступен из сети Kubernetes. Если вы запускаете клиент снаружи, используйте [внешний доступ](#external) или согласованное с администратором подключение к сети кластера.

1. Сохраните CA-сертификат внутреннего подключения:

   ```bash
   kubectl get secret <имя_кластера>-http-cert -n <пространство_имен> \
     -o jsonpath='{.data.ca\.crt}' | base64 --decode > opensearch-internal-ca.crt
   ```

1. Выполните запрос из сети, где доступен внутренний адрес. Подставьте адрес из первого шага:

   ```bash
   curl --cacert opensearch-internal-ca.crt \
     --user '<имя_пользователя>' \
     '<HTTPS-адрес_из_status.endpoint.internal>'
   ```

   `curl` запросит пароль интерактивно. В ответе должны появиться сведения о кластере и версии OpenSearch.

## Внешний доступ {#external}

1. [Измените кластер](edit-cluster.md), установив `spec.publicAccess: true`.
1. Дождитесь появления внешнего адреса:

   ```bash
   kubectl get oscluster <имя_кластера> -n <пространство_имен> \
     -o jsonpath='{.status.endpoint.external}'
   ```

1. Подставьте полученный HTTPS-адрес в команду:

   ```bash
   curl --user '<имя_пользователя>' '<HTTPS-адрес_из_status.endpoint.external>'
   ```

   Если сертификату внешнего адреса не доверяет ваша система, получите соответствующий CA у администратора и добавьте `--cacert <файл_CA>`. Имя TLS Secret внешнего подключения указано в `status.appliedPublicAccess.tlsSecretName`. Если Secret содержит `ca.crt`, CA можно получить из этого ключа. Внутренний CA из `<имя_кластера>-http-cert` не заменяет CA внешнего подключения.

Для внешнего подключения должны быть доступны DNS-имя и HTTPS-порт опубликованного адреса. Если адрес отсутствует, посмотрите причины в `status.conditions`.