Имя события | Описание
--- | ---
`CopyEntriesToWorkbook` | Копирование объекта в [воркбук](../../../datalens/workbooks-collections/index.md). Объект (`Entry`) — общее обозначение для [подключений](../../../datalens/concepts/connection/index.md), [датасетов](../../../datalens/dataset/index.md), [чартов](../../../datalens/concepts/chart/index.md), [дашбордов](../../../datalens/concepts/dashboard.md), [отчетов](../../../datalens/reports/index.md) и папок
`CopyEntry` | Копирование объекта
`CopyTemplate` | Разворачивание продукта
`CopyWorkbook` | Копирование воркбука
`CreateCollection` | Создание [коллекции](../../../datalens/workbooks-collections/index.md)
`CreateColorPalette` | Создание [цветовой палитры](../../../datalens/operations/chart/create-palette.md)
`CreateEmbed` | Создание встраивания
`CreateEmbeddingSecret` | Создание ключа для [встраивания](../../../datalens/security/embedded-objects.md)
`CreateEntityBinding` | Создание привязки [общего объекта](../../../datalens/security/workbooks-access-advanced.md) в воркбуке
`CreateEntry` | Создание объекта
`CreateWorkbook` | Создание воркбука
`DeleteCollections` | Удаление коллекций
`DeleteColorPalette` | Удаление цветовой палитры
`DeleteEmbed` | Удаление встраивания
`DeleteEmbeddingSecret` | Удаление ключа для встраивания
`DeleteEntityBinding` | Удаление привязки общего объекта из воркбука
`DeleteEntry` | Удаление объекта
`DeleteSharedEntry` | Удаление общего объекта
`DeleteWorkbooks` | Удаление одного или нескольких воркбуков
`platform.CreateAirflowCluster` | Создание кластера {{ AF }}
`platform.CreateCloudEnvironment` | Создание облачного окружения
`platform.CreateJob` | Создание задачи
`platform.CreateRestCatalog` | Создание REST-каталога
`platform.CreateRestCatalogNamespace` | Создание пространства имен REST-каталога
`platform.CreateSparkCluster` | Создание кластера {{ SPRK }}
`platform.CreateTrinoCluster` | Создание кластера {{ TR }}
`platform.DeleteAirflowCluster` | Удаление кластера {{ AF }}
`platform.DeleteCloudEnvironment` | Удаление облачного окружения
`platform.DeleteJob` | Удаление задачи
`platform.DeleteRestCatalog` | Удаление REST-каталога
`platform.DeleteRestCatalogNamespace` | Удаление пространства имен REST-каталога
`platform.DeleteSparkCluster` | Удаление кластера {{ SPRK }}
`platform.DeleteTrinoCluster` | Удаление кластера {{ TR }}
`platform.ExecuteJob` | Запуск выполнения задачи
`platform.UpdateCloudEnvironment` | Изменение облачного окружения
`platform.UpdateSparkCluster` | Изменение кластера {{ SPRK }}
`platform.UpdateTrinoCluster` | Изменение кластера {{ TR }}
`DisableBillingInstanceService` | Получение сигнала от {{ billing-name }} о неактивности привязанного к {{ datalens-name }} платежного аккаунта
`DisableFolders` | [Отключение](../../../datalens/settings/navigation.md#disable-folder-navigation) навигации по папкам
`DisableTenantBilling` | Планирование отключения тарифа Business пользователем в начале следующего месяца ^1^
`EnableBillingInstanceService` | Получение сигнала от {{ billing-name }} об активности привязанного к {{ datalens-name }} [платежного аккаунта](../../../billing/concepts/billing-account.md)
`EnableTenantBilling` | Включение пользователем тарифа Business ^1^
`FolderEntryBatchModifyPermissions` | Массовое изменение настроек доступа к папочным объектам
`FolderEntryModifyPermissions` | Изменение настроек доступа к папочным объектам
`MigrateEntriesToWorkbook` | Миграция объектов в воркбук
`MoveCollections` | Перемещение коллекций
`MoveEntry` | Перемещение объекта
`MoveSharedEntry` | Перемещение общего объекта
`MoveWorkbooks` | Перемещение воркбуков
`RenameEntry` | Переименование объекта
`SetDefaultColorPalette` | Настройка цветовой палитры по умолчанию
`SwitchAiAssistantProhibition` | Изменение запрета на использование Нейроаналитика
`SwitchDataExportProhibition` | Изменение запрета на экспорт данных
`SwitchEntriesPublicationStatus` | Изменение статуса публикации объекта
`SwitchPublicationProhibition` | Изменение запрета на публикацию объектов
`SwitchWorkbookFileExportProhibition` | Изменение запрета на экспорт файлов из воркбука
`UpdateCollection` | Изменение коллекции
`UpdateCollectionAccessBindings` | Изменение настроек доступа к коллекции
`UpdateColorPalette` | Изменение цветовой палитры
`UpdateEmbed` | Изменение встраивания
`UpdateEntityBinding` | Редактирование привязки общего объекта в воркбуке
`UpdateEntry` | Изменение объекта
`UpdateSharedEntryAccessBindings` | Изменение настроек доступа к общему объекту
`UpdateTenantAccessBindings` | Изменение прав доступа к инстансу {{ datalens-name }}
`UpdateWorkbook` | Изменение воркбука
`UpdateWorkbookAccessBindings` | Изменение настроек доступа к воркбуку

^1^ С 1 декабря 2025 года события больше не передаются в связи с прекращением действия [тарифа Business](../../../datalens/pricing-changes.md).
