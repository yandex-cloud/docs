[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Установить Stackland в режиме cluster

# Установить Stackland в режиме cluster

Выберите этот вариант, если нужны Managed PostgreSQL, Managed ClickHouse, Managed Kafka, Managed OpenSearch, Object Storage или интеграция Kubernetes с IAM. Для установки только IAM, Lockbox и консоли в выбранных пространствах имен используйте [основную инструкцию namespaced](install.md).

Перед началом [подготовьте кластер](requirements.md) и [выберите способ лицензирования](licensing.md). Все команды выполняйте с административным kubeconfig целевого кластера.

## Подготовьте параметры {#values}

Создайте файл `stackland-values.yaml`:

```yaml
scope:
  namespaced:
    enabled: false
    namespaces: []
  cluster:
    enabled: true

baseDomain: <base-domain>

registry:
  url: <registry-prefix>
  pullSecret: '{"auths": {}}'

volume:
  storageClass: <storage-class>

ingress:
  controller: <nginx-or-contour>
  className: <ingress-class>
  additionalAnnotations: {}

certManager:
  issuer: <cluster-issuer>
  rootCertificate: ""
  additionalCertificates: []
```

Замените значения:

* `baseDomain` — базовый домен из [проверки DNS](requirements.md#network), без схемы и `*.`.
* `registry.url` — префикс образов из поставки.
* `volume.storageClass` — проверенный класс хранения.
* `ingress.controller` — `nginx` либо `contour`; `className` — имя соответствующего IngressClass.
* `certManager.issuer` — имя готового ClusterIssuer, например `stackland-ca`.

Публичный CA и Docker config будут переданы из файлов флагами `--set-file`. Если дополнительные CA необходимы для соединений компонентов, укажите их PEM-сертификаты в списке `certManager.additionalCertificates`.

В режиме cluster платформа обрабатывает ресурсы во всем кластере; список `scope.namespaced.namespaces` должен оставаться пустым. Для локального License Server без внешней базы компонент Managed PostgreSQL включается автоматически. Если используете внешнюю базу, добавьте [параметры подключения](licensing.md#external-database).

Заранее создайте `stackland-install`:

```bash
kubectl create namespace stackland-install --dry-run=client -o yaml | kubectl apply -f -
```

Остальные служебные пространства имен создает платформа. Пользовательские namespace создавайте перед размещением в них ресурсов.

## Проверьте чарт и конфигурацию {#validate}

Укажите путь к полученному каталогу чарта или архиву `.tgz`, а также к файлу лицензии:

```bash
export STACKLAND_CHART='<path-to-chart>'
export STACKLAND_LICENSE_FILE='<path-to-licenseKey>'
helm show chart "$STACKLAND_CHART"
```

Запишите версию из `appVersion`: с ней нужно сравнивать версии установленных компонентов. Номер из другой инструкции или версии документации не заменяет версию вашей поставки.

Проверьте конфигурацию локально:

```bash
helm lint "$STACKLAND_CHART" \
  --values stackland-values.yaml \
  --set-file certManager.rootCertificate=stackland-root-ca.crt \
  --set-file registry.pullSecret="${STACKLAND_DOCKER_CONFIG}/config.json" \
  --set-file licenseServer.license="$STACKLAND_LICENSE_FILE"

helm template stackland-lite "$STACKLAND_CHART" \
  --namespace stackland \
  --values stackland-values.yaml \
  --set-file certManager.rootCertificate=stackland-root-ca.crt \
  --set-file registry.pullSecret="${STACKLAND_DOCKER_CONFIG}/config.json" \
  --set-file licenseServer.license="$STACKLAND_LICENSE_FILE" > /dev/null
```

Здесь и далее:

* Для анонимного доступа к реестру уберите `--set-file registry.pullSecret=...`, оставив `registry.pullSecret: '{"auths": {}}'` в values.
* Для существующего лицензионного Secret или внешнего License Server уберите `--set-file licenseServer.license=...` и задайте [соответствующий параметр в values](licensing.md#source).

Обе команды должны завершиться без ошибок. Они проверяют шаблоны, но не доступ к образам, лицензию, DNS, хранилище и внешнюю PostgreSQL. Вывод `helm template` может содержать секреты, поэтому в примере он перенаправлен в `/dev/null`.

## Запустите установку {#install}

Установите Helm release `stackland-lite` в namespace `stackland`:

```bash
helm upgrade --install stackland-lite "$STACKLAND_CHART" \
  --namespace stackland \
  --create-namespace \
  --values stackland-values.yaml \
  --set-file certManager.rootCertificate=stackland-root-ca.crt \
  --set-file registry.pullSecret="${STACKLAND_DOCKER_CONFIG}/config.json" \
  --set-file licenseServer.license="$STACKLAND_LICENSE_FILE" \
  --wait \
  --timeout 40m
```

Сохраните values и исходные файлы в защищенном хранилище. Helm сохраняет переданные значения в данных release; ограничьте доступ к ним так же, как к секретам установки.

## Дождитесь готовности {#ready}

В другом терминале проверьте лицензию:

```bash
kubectl get platformconfigs.stackland.yandex.cloud main -o yaml
```

Условие `LicenseGatePassed` должно перейти в `True` с причиной `Passed`. До этого ресурсы `ComponentInstallation` могут отсутствовать. Причины ожидания описаны в [разделе о лицензировании](licensing.md#verify).

Следите за компонентами:

```bash
kubectl get componentinstallations.stackland.yandex.cloud -w
```

Сразу после запуска CRD может еще отсутствовать: в этом случае повторите команду через несколько секунд. Базовые компоненты должны перейти в фазу `Ready` с версией из `appVersion`:

```text
NAME      PHASE   VERSION   MESSAGE
console   Ready   ...       ...
iam       Ready   ...       ...
lockbox   Ready   ...       ...
```

При локальном License Server дождитесь также готовности `license-server` и, если используется его встроенная база, `managed-postgres`. Проверяйте все включенные компоненты, а не только приведенные три строки.

Успешное завершение Helm не означает, что все компоненты уже установлены. Обязательно дождитесь готовности всех включенных компонентов в `ComponentInstallation`. Если установка остановилась, перейдите к [диагностике](troubleshooting.md).

## Проверьте вход в консоль {#console}

Получите адрес консоли и проверьте DNS и TLS:

```bash
STACKLAND_CONSOLE_HOST=$(kubectl -n stackland-console get ingress console \
  -o jsonpath='{.spec.rules[0].host}')
printf 'https://%s\n' "$STACKLAND_CONSOLE_HOST"
curl --fail --show-error --silent --output /dev/null \
  --cacert stackland-root-ca.crt \
  --write-out 'HTTP %{http_code}\n' \
  "https://${STACKLAND_CONSOLE_HOST}"
```

Ожидается HTTP-код `2xx` или `3xx`. Ошибки разрешения имени и доверия сертификату нужно исправить до продолжения.

Получите начальный пароль:

```bash
kubectl -n stackland get secret admin-password \
  -o jsonpath='{.data.password}' | base64 --decode
printf '\n'
```

Откройте полученный URL в браузере и войдите как `admin@stackland`. При первом входе измените начальный пароль, затем сохраните новый пароль в системе управления секретами вашей организации. Secret содержит начальный пароль и не является способом его последующего изменения.

Проверьте, что консоль открывается, вход завершен и доступны каталоги и раздел **Lockbox**. Для базовой установки и работы с административным kubeconfig Kubernetes интеграция с IAM не требуется.

Если в режиме `cluster` планируете выполнять операции Kubernetes API с ID-токеном IAM, включая работу с вкладкой **ClusterAccessBindings**, [настройте аутентификацию Kubernetes и соответствующие права RBAC](kubernetes-access.md). Успешный вход в консоль этого доступа не подтверждает. В режиме `namespaced` такая интеграция не поддерживается; для Kubernetes используйте kubeconfig, предоставленный администратором кластера.

Временный Docker config больше не нужен для выполнения команд в текущем сеансе. После сохранения необходимых данных установки удалите именно созданный ранее временный каталог:

```bash
rm -r -- "${STACKLAND_DOCKER_CONFIG:?}"
unset STACKLAND_DOCKER_CONFIG
```

Этот шаг выполняйте только если создавали временный каталог в разделе [Подготовка доступа к образам](requirements.md#registry).

После проверки базовой установки [включите необходимые дополнительные компоненты](components.md).