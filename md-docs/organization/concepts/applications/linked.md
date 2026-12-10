[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > Концепции > [Приложения](index.md) > Приложения-ссылки

# Приложения-ссылки

{% note info %}

Функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md). Чтобы получить доступ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support) или к вашему аккаунт-менеджеру.

{% endnote %}

С помощью _приложений-ссылок_ в Yandex Identity Hub администратор [организации](../organization.md) может добавлять ссылки на важные корпоративные ресурсы в [раздел «Приложения»](https://myaccount.yandex.cloud/apps) на портале «Мой аккаунт» пользователей.

Для этого нужные пользователи или [группы пользователей](../groups.md) должны быть явно [добавлены](../../operations/applications/linked-create.md#users-and-groups) в приложение-ссылку, а в настройках приложения должна быть включена опция **Видимость приложения**.

Приложения-ссылки не реализуют [технологии единого входа](../../../glossary/sso.md) (SSO) и нужны, чтобы доступные пользователям ресурсы всегда были у них под рукой на [портале «Мой аккаунт»](../my-account.md).

Управлять приложениями-ссылками может пользователь, которому назначена [роль](../../security/index.md#organization-manager-editor) `organization-manager.editor` или выше.

#### Полезные ссылки {#see-also}

* [Создать приложение-ссылку в Yandex Identity Hub](../../operations/applications/linked-create.md)
* [Изменить приложение-ссылку в Yandex Identity Hub](../../operations/applications/linked-update.md)
* [Настроить доступ к приложению-ссылке в Yandex Identity Hub](../../operations/applications/linked-set-access-bindings.md)
* [Получить информацию о приложении-ссылке в Yandex Identity Hub](../../operations/applications/linked-get.md)
* [Деактивировать и удалить приложение-ссылку в Yandex Identity Hub](../../operations/applications/linked-deactivate-remove.md)