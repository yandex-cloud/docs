---
title: История изменений в {{ sd-full-name }}
description: В разделе представлена история изменений сервиса {{ sd-name }}.
alternate:
  - href: ru/security-deck/release-notes.md
    type: text/markdown
    title: Markdown version
---

# История изменений в {{ sd-full-name }}

## Октябрь–ноябрь 2026 {#october-november-2026}

* В модуле [{{ kspm-name }}](./concepts/kspm.md):
  * реализован новый [набор правил](./concepts/standard-compliance/kspm-rbac-rules.md) для контроля корректности настройки ролей доступа (Role-Based Access Control) в кластерах {{ k8s }};
  * появилась поддержка [внешних политик Kyverno](./tutorials/kspm-external-kyverno-policies.md), которые можно использовать вместе с правилами контроля безопасности модуля.
* В модуле [{{ cspm-name }}](./concepts/cspm.md) обновился интерфейс, в котором можно [отслеживать](./operations/cspm/use-cspm.md) алерты, правила с нарушениями и ошибки модуля, а также [запускать](./operations/cspm/check-environment.md) проверку окружения и [скачивать](./operations/cspm/work-with-results.md) отчеты с результатами проверок.
* [Регулярные сканирования](./concepts/dspm.md#scanning) в модуле [{{ dspm-name }}](./concepts/dspm.md) теперь доступны только в режиме [просмотра](./operations/dspm/work-with-results.md#view) результатов сканирования и [скачивания](./operations/dspm/work-with-results.md#download) отчетов о сканировании.

## Сентябрь 2026 {#september-2026}

* Запущен модуль [{{ access-analyzer-name}}](./concepts/access-analyzer.md), с помощью которого можно провести анализ прав доступа пользователей и сервисных аккаунтов. Модуль находится на стадии [Preview](../overview/concepts/launch-stages.md).
* В модуле [{{ cspm-name }}](./concepts/cspm.md):
  * появился новый [стандарт безопасности ИИ-систем](./concepts/standard-compliance/aispm.md) в {{ yandex-cloud }} и правила контроля безопасности ИИ-систем;
  * теперь можно создавать [пользовательские правила](./concepts/custom-rules.md#cspm-rules) безопасности на основе базовых стандартных правил.
* В модуле [{{ kspm-name }}](./concepts/kspm.md) теперь можно создавать [пользовательские правила](./concepts/custom-rules.md#kspm-rules) безопасности на основе собственных политик безопасности.
* Появилась возможность создавать [пользовательские наборы правил](./operations/custom-rules-sets/index.md) — собственные стандарты безопасности — в модулях {{ cspm-name }}, {{ kspm-name }} и {{ td-full-name }}.
* В модуле [{{ vuln-man-name }}](./concepts/vulnerability-management.md) реализовано [сканирование конечных точек](./concepts/vulnerability-management.md#endpoint-vulnerability-scanning) приложений и сервисов на уязвимости.
* В модуле [{{ dspm-name }}](./concepts/dspm.md) появилась возможность [сканировать](./operations/dspm/create-data-source.md) файлы с общим доступом в {{ yandex-360 }}.
* В алертах реализованы:
  * [подписки](./operations/alerts/notification.md) на получение уведомлений об алертах и комментариях к ним;
  * [добавление тегов](./operations/alerts/tags.md) для упрощения поиска по алертам;
  * [скачивание](./operations/alerts/download.md) алертов в виде файла в формате JSON.

## Август 2026 {#august-2026}

* В модуле [{{ cspm-name }}](./concepts/cspm.md) обновился список правил проверки инфраструктуры на соответствие стандартам безопасности. Новые правила регламентируют [информирование](./rules-reference/cspm.md#leaked-secrets-detection) администратора о компрометации секретов облака, наличие [политик безопасности](./rules-reference/cspm.md#cis) кластеров Kubernetes, [реагирование](./rules-reference/cspm.md#audit-trails-reactions) на события безопасности.
* В модуле [{{ kspm-name }}](./concepts/kspm.md) реализованы [правила инвентаризации](./concepts/standard-compliance/inventory-k8s-rules.md), с помощью которых можно собрать информацию и выполнить аудит операционной системы рабочих узлов Kubernetes.
* В модуле [{{ vuln-man-name }}](./concepts/vulnerability-management.md) реализована настройка, позволяющая сканировать только [актуальные версии образов](./operations/vulnerability-management/enable-vulnerability-management.md).
* Модуль [{{ dspm-name }}](./concepts/dspm.md) интегрировался с сервисом {{ objstorage-full-name }}. Бакеты теперь можно [сканировать](../storage/operations/buckets/sensitive-data-search.md) в интерфейсе {{ objstorage-name }}, [просматривать](../storage/operations/buckets/sensitive-data-search.md#view) результаты сканирований и [скачивать](../storage/operations/buckets/sensitive-data-search.md#download) их.

## Июль 2026 {#july-2026}

* В модулях [{{ cspm-name }}](./concepts/cspm.md), [{{ kspm-name }}](./concepts/kspm.md) и [{{ td-full-name }}](./concepts/threat-detector.md) теперь можно [настраивать отображение и сортировку правил](./operations/cspm/view-rules.md#general-info) контроля безопасности.
* Появилась [возможность](./operations/alerts/view.md) фильтровать алерты по расширенному набору атрибутов.
* Использование модуля [{{ vuln-man-name }}](./concepts/vulnerability-management.md) перешло в платное потребление. Подробнее в [правилах тарификации](pricing.md#modules-rules).
* В модуле [{{ kspm-name }}](./concepts/kspm.md) реализован [блокирующий режим](./operations/kspm/manage-rule-modes.md) для правил типа `admission`, который позволяет запрещать развертывание нагрузок, нарушающих политики безопасности.
* В модуле [{{ cspm-name }}](./concepts/cspm.md) появился новый [набор правил](./concepts/standard-compliance/ransomware-prevention.md) для снижения рисков атак программ-шифровальщиков (ransomware) и пополнился список правил проверки инфраструктуры на соответствие стандартам безопасности. Новые правила регламентируют [парольную политику](./rules-reference/cspm.md#pci-dss) и контроль [исходящего доступа в интернет](./rules-reference/cspm.md#check-outgoing-internet-connection).
* В модуле [{{ dspm-name }}](./concepts/dspm.md):
  * теперь можно подключать [пользовательские словари](./concepts/dspm.md#custom-dictionaries) для поиска специфичных чувствительных данных;
  * появились [подписки](pricing.md#starter-rules) с фиксированной стоимостью, которую можно оформить вместо оплаты фактического потребления ресурсов;
  * реализовано [непрерывное сканирование изменений](./concepts/dspm.md#change-scaning) для отслеживания появления и изменения чувствительных данных.

## Июнь 2026 {#june-2026}

* Сервис {{ sd-full-name }} перешел на стадию [General Availability](../overview/concepts/launch-stages.md). Модули [Threat Detection](./concepts/threat-detector.md) и Vulnerability Manager и AI-ассистент остаются на стадии [Preview](../overview/concepts/launch-stages.md)
* В модуле [{{ cspm-name }}](./concepts/cspm.md) появились новые правила проверки инфраструктуры на соответствие стандартам безопасности. Новые правила регламентируют использование [MFA](./rules-reference/cspm.md#userpool-mfa), [ротацию ключей](./rules-reference/cspm.md#sa-key-rotation), использование [учетных записей Яндекс ID](./rules-reference/cspm.md#yid-organization), отслеживание даты [последней аутентификации сервисных аккаунтов](./rules-reference/cspm.md#unused-service-account) и последнего использования [ключей доступа](./rules-reference/cspm.md#unused-key).
* В модуле [{{ kspm-name }}](./concepts/kspm.md): 
  * в [исключениях](./operations/kspm/manage-exceptions.md) теперь можно исключить ресурсы из проверки по типу, имени нагрузки и меткам;
  * реализованы режимы работы правил типа admission;
  * поддержана новая версия {{ k8s }}®.
* Появилась [возможность](./operations/alerts/work.md#update-batch) изменять статус, назначать ответственных и менять критичность сразу для нескольких алертов.
* При создании окружения создается приемник алертов по умолчанию, если пользователь не создает свой приемник алертов. 
* Реализована возможность [активировать и деактивировать окружения](./operations/workspaces/index.md) {{ sd-name }}.

## Май 2026 {#may-2026}

* В модуле [{{ cspm-name }}](./concepts/cspm.md) появился новый [набор правил](./concepts/standard-compliance/yc-gost-57580.md) на соответствие стандарту ГОСТ Р 57580 — национальному стандарту безопасности банковских и финансовых операций. 
* В модуле [{{ dspm-name }}](./concepts/dspm.md) появилась возможность создавать [области сканирования](./operations/dspm/create-data-source.md#change-scaning) из результатов предварительного анализа и непрерывно [отслеживать](./concepts/dspm.md#change-scaning) области на предмет появления или изменения чувствительных данных.  
* Расширилась тарифная сетка — теперь вы можете приобрести ежемесячную [подписку](pricing.md#starter-rules) на модули [{{ cspm-name }}](./concepts/cspm.md) и [Threat Detection](./concepts/threat-detector.md).
* Все [ошибки](./diagnostics/index.md) модулей теперь отображаются в общем интерфейсе ошибок.
* Функциональность поиска чувствительных данных на дисках {{ yandex-360 }} с помощью модуля [{{ dspm-name }}](./concepts/dspm.md) стала доступна всем пользователям. Ранее функциональность была доступна только по запросу.

## Апрель 2026 {#april-2026}

* Запущен [{{ td-full-name }}](./concepts/threat-detector.md) (TD). Модуль находится на стадии [Preview](../overview/concepts/launch-stages.md) и доступен только по запросу.
* В модуле [{{ cspm-name }}](./concepts/cspm.md) появились новые правила проверки инфраструктуры на соответствие стандартам безопасности. Новые правила регламентируют [мониторинг событий безопасности](./rules-reference/cspm.md#gitlab-audited) инстанса {{ mgl-name }} и управление учетными данными пользователей.
* Появилась возможность вручную [запустить проверку](./operations/cspm/check-environment.md) инфраструктуры на соответствие стандартам безопасности в модуле [{{ cspm-name }}](./concepts/cspm.md).
* Стало возможным [просматривать и скачивать](./operations/dspm/discovery-mode.md) результаты предварительного анализа в модуле [{{ dspm-name }}](./concepts/dspm.md).
* На странице алертов от модулей [{{ cspm-name }}](./concepts/cspm.md) и [{{ kspm-name }}](./concepts/kspm.md) теперь можно [исключить ресурс](./operations/alerts/work.md#create-exception) из проверки на соответствие требованиям.

## Март 2026 {#march-2026}
* Запущен модуль [{{ vuln-man-name }}(VM)](./concepts/vulnerability-management.md). Модуль находится на стадии [Preview](../overview/concepts/launch-stages.md) и доступен только по запросу.
* В модуле [{{ dspm-name }}](./concepts/dspm.md) появилась возможность предварительного [анализа данных](./concepts/dspm.md#discovery-mode), хранящихся в бакетах {{ objstorage-name }} в пределах окружения.
* Алерты теперь можно [группировать](./operations/alerts/view.md#search) по типу и фильтровать по новым атрибутам.
* В модуле [{{ kspm-name }}](./concepts/kspm.md) в [исключениях](./operations/kspm/manage-exceptions.md) теперь можно указать объекты через поиск по пространству имен.
* В модуле [{{ cspm-name }}](./concepts/cspm.md) появились новые правила проверки инфраструктуры на соответствие стандартам безопасности. Новые правила регламентируют [назначение](./rules-reference/cspm.md#check-privileged-roles) привилегированных ролей, [защиту](./rules-reference/cspm.md#l3) от DDoS-атак на сетевом уровне, [доступ](./rules-reference/cspm.md#access) сервисных аккаунтов к кластерам {{ k8s }}® и избыточные роли сервисных аккаунтов на уровне [организации](./rules-reference/cspm.md#sa-privileges-org-roles) и [сервиса](./rules-reference/cspm.md#sa-privileges-service-roles).

## Февраль 2026 {#february-2026}

* Модули [{{ dspm-name }}](./concepts/dspm.md), [{{ cspm-name }}](./concepts/cspm.md), [{{ kspm-name }}](./concepts/kspm.md) и AI-ассистент стали доступны на стадии [Preview](../overview/concepts/launch-stages.md).
* С 2 февраля 2025 года использование модуля [{{ kspm-name }}](./concepts/kspm.md) тарифицируется в соответствии с [правилами тарификации](pricing.md#modules-rules).
* В модуле [{{ cspm-name }}](./concepts/cspm.md) поддержаны новые [стандарты безопасности](./concepts/cspm.md#standards) — PCI DSS (Payment Card Industry Data Security Standard) и Требования ФСТЭК (Приказ № 21) для защиты персональных данных. 
* В модуле [{{ cspm-name }}](./concepts/cspm.md) реализованы новые правила соответствия всем поддержанным в модуле стандартам безопасности.

## Январь 2026 {#january-2026}

* Реализован [API](./api-ref/Alert/index.md) для работы с алертами.

## IV квартал 2025 {#q4-2025}

* Добавлена поддержка дисков [{{ yandex-360 }}](https://360.yandex.ru/) как [источника сканирования](./operations/dspm/create-data-source.md) в {{ dspm-name }}.
* Сканирование изображений в модуле [{{ dspm-name }}](./concepts/dspm.md) теперь тарифицируется в соответствии с [правилами тарификации](pricing.md#modules-rules).
* Добавлен [интерфейс проверки соответствия требованиям](./concepts/standard-compliance/index.md).

## III квартал 2025 {#q3-2025}

* Запущены модули [{{ kspm-name }}](./concepts/kspm.md) и [{{ cspm-name }}](./concepts/cspm.md).
* Модули {{ kspm-name }} и {{ cspm-name }} теперь доступны в качестве источников данных для [алертов](./concepts/alerts.md).
* Добавлена возможность [создать окружение {{ sd-name }}](./operations/workspaces/index.md) — контейнер, который содержит настройки и ресурсы модулей, перечень контролируемых ресурсов, параметры контроля и другие настройки.
* Добавлен AI-ассистент.
* Для модуля [{{ dspm-name }}](./concepts/dspm.md) появились возможности [частичного сканирования](./operations/dspm/create-scan.md) и [сканирования по изображениям](./operations/dspm/create-scan.md).
