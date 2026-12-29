[Документация Yandex Cloud](../index.md) > Yandex Security Deck > Security Deck

# Yandex Security Deck

## Начало работы

 - [Обзор](quickstart-overview.md)

## Пошаговые инструкции

 - [Все инструкции](operations/index.md)

### Окружения Security Deck

 - [Обзор](operations/workspaces/index.md)

 - [Создать окружение](operations/workspaces/create.md)

 - [Посмотреть дашборд и операции с окружением](operations/workspaces/view-dashboard.md)

 - [Изменить окружение](operations/workspaces/update.md)

 - [Настроить права доступа к окружению](operations/workspaces/manage-access.md)

 - [Деактивировать и активировать окружение](operations/workspaces/deactivate-activate.md)

 - [Управлять коннекторами окружения](operations/workspaces/work-with-connectors.md)

 - [Удалить окружение](operations/workspaces/delete.md)

### Алерты

 - [Посмотреть алерты](operations/alerts/view.md)

 - [Работа с алертами](operations/alerts/work.md)

 - [Скачать алерты](operations/alerts/download.md)

 - [Управлять тегами алертов](operations/alerts/tags.md)

 - [Управлять подпиской](operations/alerts/notification.md)

 - [Анализ алертов с помощью AI-ассистента](operations/alerts/ai-analysis.md)

 - [Управлять плейбуками](operations/alerts/manage-playbooks.md)

### Контроль данных (DSPM)

 - [Обзор](operations/dspm/index.md)

 - [Управлять анализом данных](operations/dspm/discovery-mode.md)

 - [Подготовить данные для сканирования](operations/dspm/create-data-source.md)

 - [Создать сканирование](operations/dspm/create-scan.md)

 - [Управлять результатами сканирования](operations/dspm/work-with-results.md)

### Контроль Kubernetes® (KSPM)

 - [Обзор](operations/kspm/index.md)

 - [Системные и технические требования](operations/kspm/requirements.md)

 - [Активировать модуль KSPM](operations/kspm/enable-kspm.md)

 - [Работать с дашбордом](operations/kspm/use-kspm.md)

 - [Посмотреть правила контроля](operations/kspm/view-rules.md)

 - [Проверить соответствие стандартам безопасности](operations/kspm/check-compliance.md)

 - [Управлять исключениями из правил контроля](operations/kspm/manage-exceptions.md)

 - [Управлять режимами работы правил](operations/kspm/manage-rule-modes.md)

 - [Создать пользовательское правило](operations/kspm/create-custom-rule.md)

 - [Редактировать пользовательское правило](operations/kspm/edit-custom-rule.md)

 - [Удалить пользовательское правило](operations/kspm/delete-custom-rule.md)

### Access Analyzer

 - [Обзор](operations/access-analyzer/index.md)

 - [Работа с рекомендациями](operations/access-analyzer/use-recommendations.md)

 - [Диагностика доступов](operations/access-analyzer/analyze-permissions.md)

### Контроль конфигурации (CSPM)

 - [Обзор](operations/cspm/index.md)

 - [Работать с дашбордом](operations/cspm/use-cspm.md)

 - [Посмотреть правила контроля и нарушения](operations/cspm/view-rules.md)

 - [Запустить проверку окружения](operations/cspm/check-environment.md)

 - [Управлять результатами проверок](operations/cspm/work-with-results.md)

 - [Проверить соответствие стандартам безопасности](operations/cspm/check-compliance.md)

 - [Управлять исключениями из правил контроля](operations/cspm/manage-exceptions.md)

 - [Создать пользовательское правило](operations/cspm/create-custom-rule.md)

 - [Редактировать пользовательское правило](operations/cspm/edit-custom-rule.md)

 - [Удалить пользовательское правило](operations/cspm/delete-custom-rule.md)

### Обнаружение угроз (TD)

 - [Обзор](operations/td/index.md)

 - [Посмотреть правила контроля](operations/td/view-rules.md)

 - [Управлять исключениями из правил контроля](operations/td/manage-exceptions.md)

### Управление уязвимостями (VM)

 - [Обзор](operations/vulnerability-management/index.md)

 - [Активировать модуль](operations/vulnerability-management/enable-vulnerability-management.md)

 - [Создать расписание сканирований конечных точек](operations/vulnerability-management/create-scan-job.md)

 - [Управлять расписанием сканирований конечных точек](operations/vulnerability-management/manage-scan-job.md)

 - [Запустить сканирование конечных точек](operations/vulnerability-management/run-scan-job.md)

 - [Посмотреть результаты сканирования конечных точек](operations/vulnerability-management/view-scan-results.md)

 - [Работать с дашбордом](operations/vulnerability-management/use-vulnerability-management.md)

### Пользовательские наборы правил

 - [Обзор](operations/custom-rules-sets/index.md)

 - [Посмотреть список пользовательских наборов правил](operations/custom-rules-sets/view-set.md)

 - [Создать пользовательский набор правил](operations/custom-rules-sets/create-set.md)

 - [Изменить пользовательский набор правил](operations/custom-rules-sets/update-set.md)

 - [Включить или выключить проверку по пользовательскому набору правил](operations/custom-rules-sets/enable-disable-set.md)

 - [Удалить пользовательский набор правил](operations/custom-rules-sets/delete-set.md)

## Практические руководства

 - [Использование внешних политик Kyverno с KSPM](tutorials/kspm-external-kyverno-policies.md)

## Концепции

 - [Обзор](concepts/index.md)

 - [Окружения Security Deck](concepts/workspace.md)

### Алерты в Security Deck

 - [Обзор](concepts/alerts.md)

 - [Плейбуки](concepts/playbook.md)

### Интерфейс соответствия требованиям

 - [Обзор](concepts/standard-compliance/index.md)

 - [Базовые правила безопасности облачной платформы Yandex Cloud](concepts/standard-compliance/yc-security-baseline.md)

 - [Стандарт по защите облачной инфраструктуры Yandex Cloud](concepts/standard-compliance/yc-cloud-security-standard.md)

 - [Стандарт предотвращения атак программ-шифровальщиков](concepts/standard-compliance/ransomware-prevention.md)

 - [Требования стандарта CIS Benchmark™ для Kubernetes](concepts/standard-compliance/cis-kubernetes-benchmark.md)

 - [Стандарт по защите персональных данных пользователей Yandex Cloud](concepts/standard-compliance/yc-personal-data-protection.md)

 - [Стандарт PCI DSS в Yandex Cloud](concepts/standard-compliance/yc-pci-dss.md)

 - [Требования стандарта ГОСТ Р 57580](concepts/standard-compliance/yc-gost-57580.md)

 - [Аудит процессов и приложений](concepts/standard-compliance/inventory-k8s-rules.md)

 - [Стандарт безопасности ИИ-систем в Yandex Cloud](concepts/standard-compliance/aispm.md)

 - [Правила ролевой модели управления доступом в Kubernetes](concepts/standard-compliance/kspm-rbac-rules.md)

 - [Контроль данных (DSPM)](concepts/dspm.md)

 - [Контроль Kubernetes® (KSPM)](concepts/kspm.md)

 - [Access Analyzer](concepts/access-analyzer.md)

 - [Контроль конфигурации (CSPM)](concepts/cspm.md)

 - [Пользовательские правила](concepts/custom-rules.md)

 - [Обнаружение угроз (TD)](concepts/threat-detector.md)

 - [Управление уязвимостями (VM)](concepts/vulnerability-management.md)

 - [Access Transparency](concepts/access-transparency.md)

 - [Портал соответствия требованиям](concepts/compliance.md)

 - [Квоты и лимиты](concepts/limits.md)

## Диагностика ошибок

 - [Обзор](diagnostics/index.md)

 - [Ошибки в работе KSPM](diagnostics/kspm-diagnostics.md)

 - [Ошибки в работе CSPM](diagnostics/cspm-diagnostics.md)

 - [Ошибки в работе DSPM](diagnostics/dspm-diagnostics.md)

 - [Ошибки в работе TD](diagnostics/td-diagnostics.md)

 - [Ошибки в работе VM](diagnostics/vm-diagnostic.md)

## Управление доступом

 - [Общие роли Security Deck](security/index.md)

 - [Роли DSPM](security/dspm-roles.md)

 - [Роли KSPM](security/kspm-roles.md)

 - [Роли Access Analyzer](security/access-analyzer-roles.md)

 - [Роли CSPM](security/cspm-roles.md)

 - [Роли TD](security/td-roles.md)

 - [Роли VM](security/vm-roles.md)

 - [Роли Access Transparency](security/access-transparency-roles.md)

 - [Роли модуля Алерты](security/alerts-roles.md)

 - [Правила тарификации](pricing.md)

## Справочник правил

 - [Обзор](rules-reference/index.md)

 - [Все правила](rules-reference/all.md)

 - [CSPM](rules-reference/cspm.md)

 - [KSPM](rules-reference/kspm.md)

## Справочник API

 - [Аутентификация](api-ref/authentication.md)

### gRPC (англ.)

 - [Overview](api-ref/grpc/index.md)

#### Alert

 - [Overview](api-ref/grpc/Alert/index.md)

 - [List](api-ref/grpc/Alert/list.md)

 - [Get](api-ref/grpc/Alert/get.md)

 - [Update](api-ref/grpc/Alert/update.md)

 - [ListRelatedResources](api-ref/grpc/Alert/listRelatedResources.md)

#### Comment

 - [Overview](api-ref/grpc/Comment/index.md)

 - [List](api-ref/grpc/Comment/list.md)

 - [Create](api-ref/grpc/Comment/create.md)

#### Operation

 - [Overview](api-ref/grpc/Operation/index.md)

 - [Get](api-ref/grpc/Operation/get.md)

 - [Cancel](api-ref/grpc/Operation/cancel.md)

### REST (англ.)

 - [Overview](api-ref/index.md)

#### Alert

 - [Overview](api-ref/Alert/index.md)

 - [List](api-ref/Alert/list.md)

 - [Get](api-ref/Alert/get.md)

 - [Update](api-ref/Alert/update.md)

#### Comment

 - [Overview](api-ref/Comment/index.md)

 - [List](api-ref/Comment/list.md)

 - [Create](api-ref/Comment/create.md)

#### Operation

 - [Overview](api-ref/Operation/index.md)

 - [Get](api-ref/Operation/get.md)

 - [Cancel](api-ref/Operation/cancel.md)

 - [Аудитные логи Audit Trails](at-ref.md)

## Вопросы и ответы

 - [Все вопросы на одной странице](qa/index.md)

 - [История изменений](release-notes.md)