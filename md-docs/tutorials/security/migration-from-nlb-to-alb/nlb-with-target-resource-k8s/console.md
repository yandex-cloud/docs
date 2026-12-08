[Документация Yandex Cloud](../../../../index.md) > [Практические руководства](../../../index.md) > [Безопасность](../../index.md) > [Миграция сервисов с балансировщика NLB на L7-балансировщик ALB для подключения защиты Smart Web Security](../index.md) > [Балансировщик NLB с целевыми ресурсами из кластера Managed Service for Kubernetes](index.md) > Консоль управления

# Миграция сервисов с балансировщика NLB с целевыми ресурсами из кластера Yandex Managed Service for Kubernetes на L7-балансировщик ALB с помощью консоли управления

# Миграция сервисов с балансировщика NLB с целевыми ресурсами из кластера Yandex Managed Service for Kubernetes на L7-балансировщик ALB с помощью консоли управления


Чтобы мигрировать сервис с сетевого балансировщика на L7-балансировщик:

1. [Ознакомьтесь с рекомендациями по миграции сервисов](#recommendations).
1. [Создайте инфраструктуру для миграции](#before-you-begin).
1. [Создайте профиль безопасности Smart Web Security](#create-profile-sws).
1. [Установите Ingress-контроллер Application Load Balancer и создайте ресурсы в кластере Managed Service for Kubernetes](#install-ingress-nginx). На этом этапе вы подключите профиль безопасности Smart Web Security к L7-балансировщику.
1. [Проверьте работу L7-балансировщика](#test).
1. [Мигрируйте пользовательскую нагрузку с сетевого балансировщика на L7-балансировщик](#migration-nlb-to-alb).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).


## Необходимые платные ресурсы {#paid-resources}

* Публичные DNS-запросы и зоны DNS ([тарифы Yandex Cloud DNS](../../../../dns/pricing.md)).
* Мастер Managed Service for Kubernetes ([тарифы Managed Service for Kubernetes](../../../../managed-kubernetes/pricing.md)).
* Узлы кластера Managed Service for Kubernetes: использование вычислительных ресурсов и хранилища ([тарифы Yandex Compute Cloud](../../../../compute/pricing.md)).
* Каждый активный L7-балансировщик: использование вычислительных ресурсов ([тарифы Yandex Application Load Balancer](../../../../application-load-balancer/pricing.md)).
* Публичные IP-адреса ([тарифы Yandex Virtual Private Cloud](../../../../vpc/pricing.md#prices-public-ip)).
* Сервис Smart Web Security: количество запросов к сервису ([тарифы Smart Web Security](../../../../smartwebsecurity/pricing.md)).


## Рекомендации по миграции сервисов {#recommendations}

1. Подключите защиту от DDoS-атак на уровне L3-L4 ([модель OSI](https://ru.wikipedia.org/wiki/Сетевая_модель_OSI)). Она станет дополнением к защите на уровне L7, которую после миграции обеспечит [Yandex Smart Web Security](../../../../smartwebsecurity/index.md).

    Чтобы подключить защиту на уровне L3-L4:

    1. Перед миграцией [зарезервируйте статический публичный IP-адрес с защитой от DDoS-атак](../../../../vpc/operations/enable-ddos-protection.md#enable-on-reservation) и используйте этот адрес для обработчика L7-балансировщика. Если для сетевого балансировщика публичный IP-адрес с защитой уже есть, его можно сохранить при миграции. В противном случае IP-адрес придется поменять на защищенный.

    1. Настройте порог для срабатывания механизмов защиты, который будет соответствовать объему легитимного трафика на защищаемый ресурс. Для настройки такого порога обратитесь в [техническую поддержку](https://center.yandex.cloud/support).

    1. [Задайте](../../../../vpc/operations/adjust-mtu-ddos-protection.md) значение MTU равным `1450` на целевых ресурсах за балансировщиком. Подробнее в разделе [MTU и TCP MSS](../../../../vpc/concepts/mtu-mss.md).

1. Проводите миграцию в часы наименьшей пользовательской нагрузки. Если вы решили сохранить публичный IP-адрес, то во время миграции ваш сервис будет недоступен, пока этот IP-адрес переносится с сетевого балансировщика на L7-балансировщик. Обычно это занимает несколько минут.

1. При использовании L7-балансировщика запросы на бэкенды приходят с IP-адресом источника из диапазона внутренних IP-адресов подсетей, указанных при создании L7-балансировщика. Исходный IP-адрес источника запроса (пользователя) фигурирует в заголовке `X-Forwarded-For`. Если необходимо логировать публичные IP-адреса пользователей на веб-сервере, [измените его конфигурацию](../../../../application-load-balancer/qa.md#client-ip).

1. Перед миграцией определите минимальное количество ресурсных единиц для настройки [автомасштабирования](../../../../application-load-balancer/concepts/application-load-balancer.md#lcu-scaling) в L7-балансировщике.

    Количество ресурсных единиц выберите на основе анализа нагрузки на ваш сервис по следующим показателям:

    * количество запросов в секунду (RPS);
    * количество одновременных активных соединений;
    * количество новых соединений в секунду;
    * объем трафика в секунду.

1. Функциональные возможности балансировщика Application Load Balancer могут отличаться от возможностей, используемых в вашем балансировщике, развернутом в кластере Managed Service for Kubernetes. Ознакомьтесь с описанием [Ingress-контроллера Application Load Balancer](../../../../application-load-balancer/tools/k8s-ingress-controller/index.md) и [принципами его работы](../../../../application-load-balancer/tools/k8s-ingress-controller/principles.md).

1. Настройте проверки состояния бэкендов на балансировщике Application Load Balancer. Благодаря проверкам состояния балансировщик своевременно отслеживает недоступные бэкенды и направляет трафик на другие бэкенды. После обновления приложения трафик будет снова распределен на все бэкенды.

    Подробнее в разделах [Рекомендации по настройке проверок состояния Yandex Application Load Balancer](../../../../application-load-balancer/concepts/best-practices.md) и [Аннотации (metadata.annotations)](../../../../application-load-balancer/k8s-ref/service-for-ingress.md#annotations).

## Создайте инфраструктуру {#before-you-begin}

1. [Создайте подсети](../../../../vpc/operations/subnet-create.md) в трех [зонах доступности](../../../../overview/concepts/geo-scope.md). Эти подсети будут использоваться для L7-балансировщика.

1. Создайте [группы безопасности](../../../../application-load-balancer/tools/k8s-ingress-controller/security-groups.md), которые разрешают L7-балансировщику получать входящий трафик и отправлять его на целевые ресурсы, а также разрешают целевым ресурсам получать входящий трафик от балансировщика.

1. При использовании протокола HTTPS [добавьте TLS-сертификат](../../../../certificate-manager/operations/import/cert-create.md#create-certificate) вашего сервиса в [Yandex Certificate Manager](../../../../certificate-manager/index.md).

1. (Опционально) [Зарезервируйте публичный статический IP-адрес с защитой от DDoS](../../../../vpc/operations/get-static-ip.md) на уровне L3-L4 для L7-балансировщика.

1. Сервисы Managed Service for Kubernetes, которые используются в качестве бэкендов, должны иметь тип `NodePort`. Если ваши сервисы используют другой тип, измените его на `NodePort`. Подробнее об этом типе смотрите в документации [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport).

## Создайте профиль безопасности Smart Web Security {#create-profile-sws}

[Создайте профиль безопасности](../../../../smartwebsecurity/operations/profile-create.md) Smart Web Security, выбрав вариант создания `По преднастроенному шаблону`.

При создании профиля задайте настройки:

* В поле **Действие для базового правила по умолчанию** выберите `Разрешить`.
* Для правила **Smart Protection** включите опцию **Только логирование (dry run)**.

С этими настройками информация о трафике будет логироваться, но к трафику не будут применяться никакие действия. Это позволит снизить риск отключения пользователей из-за проблем в настройке профиля. В дальнейшем вы сможете отключить опцию **Только логирование (dry run)** и настроить правила с запрещающими действиями в профиле безопасности для вашего сценария.

## Установите Ingress-контроллер Application Load Balancer и создайте ресурсы в кластере Managed Service for Kubernetes {#install-ingress-nginx}

{% note tip %}

Вместо ALB Ingress-контроллера и Gateway API рекомендуется использовать новый контроллер [Yandex Cloud Gwin](../../../../application-load-balancer/tools/gwin/index.md).

{% endnote %}

1. [Установите Ingress-контроллер Yandex Application Load Balancer](../../../../managed-kubernetes/operations/applications/alb-ingress-controller.md).

1. Создайте ресурс [IngressClass](../../../../application-load-balancer/k8s-ref/ingress-class.md) для Ingress-контроллера L7-балансировщика:

    1. Создайте YAML-файл, в котором опишите ресурс `IngressClass`.

        Пример ресурса `IngressClass`:

        ```yaml
        apiVersion: networking.k8s.io/v1
        kind: IngressClass
        metadata:
          labels:
            app.kubernetes.io/component: controller
          name: ingress-alb
        spec:
          controller: ingress.alb.yc.io/yc-alb-ingress-controller
        ```

    1. Создайте ресурс `IngressClass` с помощью команды:

        ```bash
        kubectl apply -f <файл_с_ресурсом_IngressClass>
        ```

1. Создайте ресурс `Ingress`:

    1. Ознакомьтесь с описанием [полей и аннотаций ресурса `Ingress`](../../../../managed-kubernetes/alb-ref/ingress.md) и [примером](../../../../managed-kubernetes/tutorials/alb-ingress-controller.md#create-ingress-and-apps).

    1. Создайте YAML-файл, в котором опишите ресурс `Ingress`:

        1. Заполните раздел [annotations](../../../../managed-kubernetes/alb-ref/ingress.md#annotations) для настроек L7-балансировщика:

            * `ingress.alb.yc.io/subnets` — идентификаторы подсетей в трех [зонах доступности](../../../../overview/concepts/geo-scope.md) для узлов L7-балансировщика. Идентификаторы перечисляются через запятую без пробелов.
            * `ingress.alb.yc.io/security-groups` — идентификатор одной или нескольких групп безопасности для L7-балансировщика. Идентификаторы нескольких групп перечисляются через запятую без пробелов.
            * `ingress.alb.yc.io/external-ipv4-address` — зарезервированный ранее статический публичный IP-адрес.
            * `ingress.alb.yc.io/group-name` — имя группы ресурсов `Ingress`. Ресурсы `Ingress` объединяются в группы, каждая из которых обслуживается отдельным экземпляром Application Load Balancer с отдельным публичным IP-адресом.
            * `ingress.alb.yc.io/security-profile-id` — идентификатор созданного ранее профиля безопасности Smart Web Security.

                {% note warning %}

                Профиль безопасности будет привязан к виртуальному хосту L7-балансировщика. Подключение сервиса Smart Web Security невозможно без привязки профиля безопасности к виртуальному хосту L7-балансировщика.

                {% endnote %}

            * `ingress.alb.yc.io/autoscale-min-zone-size` — [минимальное количество ресурсных единиц](../../../../application-load-balancer/concepts/application-load-balancer.md#lcu-scaling-settings) в каждой зоне доступности в соответствии с ожидаемой нагрузкой на ваш сервис.

        1. Для поля `ingressClassName` укажите имя созданного ранее ресурса `IngressClass`.

        1. При использовании протокола HTTPS заполните раздел [tls](../../../../managed-kubernetes/alb-ref/ingress.md#tls):

            * `hosts` — доменное имя вашего сервиса, которому соответствует TLS-сертификат.
            * `secretName` — TLS-сертификат вашего сервиса в Yandex Certificate Manager в формате `yc-certmgr-cert-id-<идентификатор_сертификата>`.

        1. Заполните раздел [rules](../../../../managed-kubernetes/alb-ref/ingress.md#rule) в соответствии с правилами распределения входящего трафика по бэкендам в зависимости от доменного имени (поле `host`) и запрашиваемого ресурса (поле `http.paths`):

            * `host` — имя домена вашего сервиса.
            * `pathType` — тип указания на запрашиваемый ресурс:

                * `Exact` — путь в URI запроса должен совпадать со значением поля `path`.
                * `Prefix` — путь в URI запроса должен начинаться со значения поля `path`.

            * `path` — путь в URI входящего запроса (если тип `Exact`) или его начало (если тип `Prefix`).
            * `backend` — указание на [бэкенд или группу бэкендов](../../../../managed-kubernetes/alb-ref/ingress.md#backend), которые должны обрабатывать запросы с указанным доменным именем и путем в URI. Укажите либо сервис-бэкенд (`service`), либо группу бэкендов (`resource`), но не оба одновременно:

                * `service` — сервис Managed Service for Kubernetes, который должен обрабатывать запросы в качестве бэкенда:

                    * `name` — имя сервиса Managed Service for Kubernetes. Ресурс `Service`, на который указывает это поле, должен быть описан по [конфигурации](../../../../application-load-balancer/k8s-ref/service-for-ingress.md).
                    * `port` — порт сервиса, к которому будет обращаться `Ingress`. Для порта сервиса укажите либо номер (`number`), либо имя (`name`), но не оба одновременно.

                    {% note warning %}

                    Сервисы Managed Service for Kubernetes, используемые в качестве бэкендов, должны иметь тип `NodePort`.

                    {% endnote %}

                * `resource` — указание на группу бэкендов `HttpBackendGroup`, которые должны обрабатывать запросы. Бэкендами в такой группе могут быть сервисы Managed Service for Kubernetes и [бакеты Yandex Object Storage](../../../../storage/concepts/bucket.md). При использовании группы бэкендов доступна расширенная функциональность Application Load Balancer. Также можно указывать относительные веса бэкендов для пропорционального распределения трафика между ними.

                    * `kind` — `HttpBackendGroup`.
                    * `name` — имя группы бэкендов. Оно должно совпадать с именем, указанным в поле `metadata.name` ресурса `HttpBackendGroup`. Ресурс `HttpBackendGroup`, на который указывает это поле, должен быть описан по [конфигурации](../../../../application-load-balancer/k8s-ref/http-backend-group.md).
                    * `apiGroup` — `alb.yc.io`.

        Пример ресурса `Ingress`:

        ```yaml
        apiVersion: networking.k8s.io/v1
        kind: Ingress
        metadata:
          name: <имя_ресурса>
          annotations:
            ingress.alb.yc.io/subnets: <идентификаторы_подсетей_в_трех_зонах_доступности>
            ingress.alb.yc.io/security-groups: <идентификатор_группы_безопасности_L7-балансировщика>
            ingress.alb.yc.io/external-ipv4-address: <статический_публичный_IP-адрес>
            ingress.alb.yc.io/group-name: <имя_группы_ресурсов>
            ingress.alb.yc.io/security-profile-id: <идентификатор_профиля_безопасности_Smart_Web_Security>
            ingress.alb.yc.io/autoscale-min-zone-size: <минимальное_количество_ресурсных_единиц_L7-балансировщика_в_каждой_зоне>
        spec:
          ingressClassName: <имя_ресурса_IngressClass>
          tls:
            - hosts:
                - <имя_домена_сервиса>
              secretName: yc-certmgr-cert-id-<идентификатор_сертификата>
          rules:
            - host: <имя_домена_сервиса>
              http:
                paths:
                - path: /
                  pathType: Prefix
                  backend:
                    service:
                      name: <имя_сервиса_Kubernetes>
                      port:
                        number: <443_или_другой_номер_порта>
        ```

    1. Создайте ресурс `Ingress` с помощью команды:

        ```bash
        kubectl apply -f <файл_с_ресурсом_Ingress>
        ```

1. По конфигурации ресурса `Ingress` будет развернут L7-балансировщик. Дождитесь завершения его создания и привязки к `Ingress` публичного IP-адреса. Этот IP-адрес понадобится для проверки запросов. Посмотреть информацию о ресурсе вы можете с помощью команды:

    ```bash
    kubectl get ingress <имя_ресурса_Ingress> -w
    ```

## Проверьте работу L7-балансировщика {#test}

Протестируйте запрос к сервису через L7-балансировщик. Например, одним из способов:

* В файле `hosts` на рабочей станции добавьте запись `<публичный_IP-адрес_L7-балансировщика> <имя_домена_сервиса>`. Удалите запись после тестирования.
* Выполните запрос с помощью [cURL](https://curl.se/) в зависимости от типа протокола:

    ```bash
    curl http://<имя_домена_сервиса> \
        --resolve <имя_домена_сервиса>:<порт_сервиса>:<публичный_IP-адрес_L7-балансировщика>
    ```

    ```bash
    curl https://<имя_домена_сервиса> \
        --resolve <имя_домена_сервиса>:<порт_сервиса>:<публичный_IP-адрес_L7-балансировщика>
    ```

## Мигрируйте пользовательскую нагрузку с сетевого балансировщика на L7-балансировщик {#migration-nlb-to-alb}

Выберите один из вариантов миграции:

* [Сохранить публичный IP-адрес для вашего сервиса](#save-public-ip).
* [Не сохранять публичный IP-адрес для вашего сервиса](#not-save-public-ip).

### Сохранить публичный IP-адрес для вашего сервиса {#save-public-ip}

1. Если у сетевого балансировщика используется динамический публичный IP-адрес, [сделайте его статическим](../../../../vpc/operations/set-static-ip.md).

1. В сетевом балансировщике [удалите все обработчики](../../../../network-load-balancer/operations/listener-remove.md) для освобождения статического публичного IP-адреса. После этого ваш сервис не будет доступен через сетевой балансировщик.

1. В L7-балансировщике назначьте обработчику публичный IP-адрес, который ранее был у сетевого балансировщика:

    1. Откройте YAML-файл с описанием ресурса `Ingress`.
    1. В разделе `annotations` для поля `ingress.alb.yc.io/external-ipv4-address` укажите публичный IP-адрес, который ранее был у сетевого балансировщика.
    1. Примените изменения с помощью команды:

        ```bash
        kubectl apply -f <файл_с_ресурсом_Ingress>
        ```

1. Дождитесь завершения изменения публичного IP-адреса у ресурса `Ingress`. Посмотреть информацию о ресурсе вы можете с помощью команды:

    ```bash
    kubectl get ingress <имя_ресурса_Ingress> -w
    ```

    После изменения IP-адреса восстановится доступность вашего сервиса через L7-балансировщик.

1. Перейдите в L7-балансировщик:

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится кластер Managed Service for Kubernetes.
    1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
    1. Выберите нужный кластер. 
    1. Перейдите на вкладку **Services и Ingresses**, а затем — на вкладку **Ingresses**. Для вашего `Ingress`-ресурса в столбце **Балансировщик** перейдите по ссылке на L7-балансировщик.
    1. Наблюдайте за пользовательской нагрузкой, поступающей на L7-балансировщик, на графиках [статистики работы балансировщика](../../../../application-load-balancer/operations/application-load-balancer-get-stats.md).

1. Удалите освободившийся статический публичный IP-адрес, который был зарезервирован для L7-балансировщика.

1. (Опционально) После переноса пользовательской нагрузки на L7-балансировщик [удалите сетевой балансировщик](../../../../network-load-balancer/operations/load-balancer-delete.md).

### Не сохранять публичный IP-адрес для вашего сервиса {#not-save-public-ip}

1. Чтобы мигрировать пользовательскую нагрузку с сетевого балансировщика на L7-балансировщик, в DNS-сервисе, обслуживающем публичную зону вашего домена, измените значение A-записи для доменного имени сервиса на публичный IP-адрес L7-балансировщика. Если публичная зона домена была создана в [Yandex Cloud DNS](../../../../dns/index.md), то измените запись [по инструкции](../../../../dns/operations/resource-record-update.md).

    {% note info %}

    Миграция нагрузки может выполняться долго, так как распространение изменений в записи DNS зависит от времени жизни записи (TTL) и количества звеньев цепочки DNS-запросов.

    {% endnote %}

1. По мере распространения изменений в записи DNS наблюдайте за ростом запросов, поступающих на L7-балансировщик:

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится кластер Managed Service for Kubernetes.
    1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
    1. Выберите нужный кластер.
    1. Перейдите на вкладку **Services и Ingresses** и выберите **Ingresses**. Для вашего `Ingress`-ресурса в столбце **Балансировщик** перейдите по ссылке на L7-балансировщик.
    1. Наблюдайте за пользовательской нагрузкой, поступающей на L7-балансировщик, на графиках [статистики работы балансировщика](../../../../application-load-balancer/operations/application-load-balancer-get-stats.md).

1. Наблюдайте за снижением нагрузки на сетевой балансировщик с помощью [метрик балансировщика](../../../../network-load-balancer/metrics.md) `processed_bytes` и `processed_packets`. Для визуализации этих метрик можно [создать дашборд](../../../../monium/operations/dashboard/create.md). Если нагрузка на сетевом балансировщике долгое время отсутствует, то перенос на L7-балансировщик завершен.

1. (Опционально) После переноса пользовательской нагрузки на L7-балансировщик [удалите сетевой балансировщик](../../../../network-load-balancer/operations/load-balancer-delete.md).

## Как удалить созданные ресурсы {#clear-out}

Чтобы перестать платить за созданные ресурсы:

1. Удалите ресурс `Ingress` в кластере Managed Service for Kubernetes с помощью команды:

    ```bash
    kubectl delete ingress <имя_ресурса_Ingress>
    ```

    Вместе с ресурсом `Ingress` будут удалены L7-балансировщик и связанный с ним HTTP-роутер. Профиль безопасности Smart Web Security будет отключен от виртуальных хостов, указанных в ресурсе `Ingress`.

1. Если профиль безопасности Smart Web Security больше не используется, [удалите](../../../../smartwebsecurity/operations/profile-delete.md) его.
1. Если для L7-балансировщика вы зарезервировали отдельный статический IP-адрес, [удалите](../../../../vpc/operations/address-delete.md) его.
1. [Удалите](../../../../vpc/operations/security-group-delete.md) группу безопасности L7-балансировщика.
1. [Удалите](../../../../vpc/operations/subnet-delete.md) созданные для L7-балансировщика подсети.