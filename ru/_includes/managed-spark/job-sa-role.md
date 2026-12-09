Для создания задания вашему аккаунту нужны роли:

* [managed-spark.user](../../managed-spark/security.md#managed-spark-user) — на кластер или каталог, в котором он находится;
* [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user) — на [сервисный аккаунт](../../iam/concepts/users/service-accounts.md), от имени которого выполняется задание.

Если сервисный аккаунт не указан в настройках задания, роль `iam.serviceAccounts.user` нужна на сервисный аккаунт кластера.
