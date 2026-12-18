---
alternate:
  - href: ru/functions/operations/function/metadata-imdsv2.md
    type: text/markdown
    title: Markdown version
---
# Получить временные AWS-учетные данные сервисного аккаунта по IMDSv2

Сервис метаданных позволяет коду [функции](../../concepts/function.md) получать [IAM-токен](../../../iam/concepts/authorization/iam-token.md) привязанного [сервисного аккаунта](../../../iam/concepts/users/service-accounts.md) и временные AWS-учетные данные. Временные AWS-учетные данные отдаются по протоколу IMDSv2 — для их получения нужен сессионный токен.

Чтобы работать по IMDSv2, [включите опцию](metadata-options.md) `awsV2HttpEndpoint` при [создании версии функции](version-manage.md).

{% include [metadata-imdsv2-usage](../../../_includes/functions/metadata-imdsv2-usage.md) %}
