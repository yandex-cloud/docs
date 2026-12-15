[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Подготовить лицензию

# Подготовить лицензию

Перед запуском компонентов Stackland проверяет лицензию. Пока проверка не завершилась успешно, консоль и остальные компоненты не устанавливаются. Успешное завершение команды Helm само по себе не означает готовность платформы.

## Выберите способ лицензирования {#source}

Получите у поставщика один из вариантов:

* Файл `licenseKey` с лицензионным ключом в base64. Передавайте содержимое файла без декодирования; режим online или offline определяется по ключу.
* Адрес существующего внешнего License Server в формате `host:port` и требования к подключению к нему.

Для ключа License Server разворачивается в кластере и хранит данные в PostgreSQL:

| Область работы | База для License Server |
| --- | --- |
| Cluster | Компонент Managed PostgreSQL включается автоматически, если внешняя база не задана |
| Namespaced | Нужно заранее подготовить внешнюю PostgreSQL |

При использовании внешнего License Server локальный License Server и его база не устанавливаются. Для online-ключа обеспечьте необходимый сетевой доступ к `api.cloud.yandex.net`.

В values можно заполнить **только один** лицензионный вход:

| Параметр | Значение |
| --- | --- |
| `licenseServer.license` | Содержимое `licenseKey`; передается флагом `--set-file` |
| `licenseServer.licenseSecretRef.name` | Имя существующего Secret с ключом `license` |
| `licenseServer.external.endpoint` | Адрес внешнего License Server |

В [основном примере установки](install.md#install) используется файл `licenseKey`. Если выбран другой вариант, уберите из команды флаг `--set-file licenseServer.license=...` и добавьте соответствующий блок в values.

Для существующего Secret:

```yaml
licenseServer:
  licenseSecretRef:
    name: license-bundle
    namespace: stackland-install
```

Secret должен существовать до установки и содержать исходный файл в ключе `license`. Чтобы подготовить его, выполните:

```bash
kubectl create namespace stackland-install --dry-run=client -o yaml | kubectl apply -f -
kubectl -n stackland-install create secret generic license-bundle \
  --from-file=license=<path-to-licenseKey> --dry-run=client -o yaml | kubectl apply -f -
```

Для внешнего сервера:

```yaml
licenseServer:
  external:
    endpoint: licenseserver.example.com:443
```

Замените адрес на выданный поставщиком и проверьте доступность сервера из кластера.

## Подготовьте внешнюю PostgreSQL {#external-database}

Этот шаг обязателен для namespaced с локальным License Server и необязателен для cluster.

1. Подготовьте базу, например `licenseserver`, и пользователя, которому разрешено создавать таблицы в ее схеме `public`. Права `SUPERUSER`, `CREATEDB` и `CREATEROLE` не нужны. База и пользователь должны существовать заранее.
1. Разрешите сетевой доступ к PostgreSQL из подов component-manager и License Server. Подготовьте TLS на сервере и публичный сертификат его CA.
1. Создайте namespace и Secret с ключами `username` и `password`. В примере пароль вводится без отображения и без записи в историю команд:

   ```bash
   kubectl create namespace stackland-install --dry-run=client -o yaml | kubectl apply -f -
   umask 077
   STACKLAND_DB_PASSWORD_FILE="$(mktemp)"
   read -r -s -p 'Database password: ' STACKLAND_DB_PASSWORD
   printf '\n'
   printf '%s' "$STACKLAND_DB_PASSWORD" > "$STACKLAND_DB_PASSWORD_FILE"
   unset STACKLAND_DB_PASSWORD
   kubectl -n stackland-install create secret generic license-server-external-db \
     --from-literal=username=licenseserver \
     --from-file=password="$STACKLAND_DB_PASSWORD_FILE" \
     --dry-run=client -o yaml | kubectl apply -f -
   rm -- "$STACKLAND_DB_PASSWORD_FILE"
   unset STACKLAND_DB_PASSWORD_FILE
   kubectl -n stackland-install create secret generic license-server-external-db-ca \
     --from-file=ca.crt=<path-to-postgresql-ca.pem> \
     --dry-run=client -o yaml | kubectl apply -f -
   ```

1. Добавьте в values настройки подключения:

   ```yaml
   components:
     license-server:
       enabled: true
       settings:
         externalDatabase:
           host: <postgresql-host>
           port: 5432
           database: licenseserver
           sslMode: verify-full
           credentialsSecretRef:
             name: license-server-external-db
             namespace: stackland-install
           caSecretRef:
             name: license-server-external-db-ca
             namespace: stackland-install
   ```

Замените хост, пользователя и имя базы своими значениями. Оба Secret должны находиться в `stackland-install`. В режиме `verify-full` проверяются CA и соответствие имени сервера сертификату. Имя в `host` должно присутствовать в сертификате PostgreSQL.

Эти настройки задайте до первоначальной установки. Helm values задают начальную конфигурацию компонентов; для уже созданного `LicenseServerConfig/main` настройки меняют в самом ресурсе. Смена источника базы у включенного License Server не поддерживается.

## Проверьте результат {#verify}

После [запуска установки](install.md#install) проверьте условие лицензирования:

```bash
kubectl get platformconfigs.stackland.yandex.cloud main \
  -o jsonpath='{.status.conditions[?(@.type=="LicenseGatePassed")]}{"\n"}'
```

| Статус и причина | Действие |
| --- | --- |
| `False`, `WaitingForLicense` | Проверьте наличие Secret и ключа `license` |
| `False`, `Blocked` | Прочитайте `message`: ключ не прошел проверку либо не подготовлена необходимая зависимость |
| `True`, `Passed` | Проверка завершена; дождитесь готовности компонентов |

Если ключ передается через values, чарт создает `stackland-install/license-bundle` только при отсутствии этого Secret. Повторный запуск Helm не заменяет его содержимое. Для исправления ключа до завершения установки обновите Secret командой `kubectl create secret ... --dry-run=client -o yaml | kubectl apply -f -`, приведенной выше.

После изменения Secret проверка подхватит новое значение без перезапуска component-manager. Для локального License Server также дождитесь фазы `Ready`:

```bash
kubectl wait licenseserverconfig/main \
  --for=jsonpath='{.status.phase}'=Ready --timeout=30m
kubectl get licenseserverconfig main
```

Значения `Server Ready` и `DB Ready` должны быть `true`. При внешнем License Server локальный компонент не создается: проверяйте `LicenseGatePassed` и готовность базовых компонентов.

## Замените лицензионный ключ {#replace-key}

Для локального License Server получите новый ключ того же режима, online или offline, и сохраните его в файл без декодирования base64. Обновите существующий Secret; для Secret по умолчанию выполните:

```bash
kubectl -n stackland-install create secret generic license-bundle \
  --from-file=license=<path-to-new-licenseKey> \
  --dry-run=client -o yaml | kubectl apply -f -
```

Если при установке использован `licenseServer.licenseSecretRef`, укажите имя и namespace этого Secret. Изменение `licenseServer.license` в Helm values существующий Secret не заменяет.

Component Manager подхватит изменение и обновит поды локального License Server. Дождитесь появления нового пода и завершения его запуска:

```bash
kubectl -n stackland-license-server get pods \
  -l app.kubernetes.io/instance=license-server
kubectl -n stackland-license-server rollout status deployment/license-server --timeout=10m
kubectl get licenseserverconfig main
```

Проверьте, что под создан после обновления Secret, `LicenseServerConfig` вернулся в фазу `Ready`, а `Server Ready` и `DB Ready` равны `true`. При ошибке прочитайте `status` и события ресурса. Проверка уже завершившегося rollout до обработки Secret не подтверждает применение нового ключа.

Если offline-бандл уже применен через API License Server, изменение Secret не заменяет этот бандл: порядок замены согласуйте с администратором License Server. Для смены режима online/offline также нужны изменения настроек `LicenseServerConfig`; описанная процедура меняет только ключ в существующем режиме. При внешнем License Server замену выполняет администратор этого сервера.