Для создания задания вашему аккаунту нужны роли:

* [managed-spark.user](../../managed-spark/security.md#managed-spark-user) — на кластер или каталог, в котором он находится;
* [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user) — на [сервисный аккаунт](../../iam/concepts/users/service-accounts.md), от имени которого выполняется задание.

Если сервисный аккаунт не указан в настройках задания, задание выполняется от имени сервисного аккаунта кластера. В этом случае роль `iam.serviceAccounts.user` нужна на сервисный аккаунт кластера.

Сервисному аккаунту, от имени которого выполняется задание, [назначьте роли](../../iam/operations/sa/assign-role-for-sa.md) для доступа к ресурсам, с которыми работает задание.

Например, для чтения объектов из {{ objstorage-name }} нужна роль [storage.viewer](../../storage/security/index.md#storage-viewer), а для чтения и записи объектов — [storage.uploader](../../storage/security/index.md#storage-uploader) на нужный бакет или каталог, в котором он находится.

Подробнее об отличиях сервисных аккаунтов задания и кластера читайте в разделе [{#T}](../../managed-spark/concepts/index.md#service-accounts).
