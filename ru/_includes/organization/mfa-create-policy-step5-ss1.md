Если в течение заданного срока пользователь не настроит дополнительный метод аутентификации, он не сможет самостоятельно пройти аутентификацию в {{ yandex-cloud }}.

Чтобы пользователь, который пропустил установленный срок настройки дополнительного метода аутентификации, смог аутентифицироваться, администратор организации должен [сбросить дату верификации](../../organization/operations/mfa/manage-verification.md#reset-verification-date) этого пользователя. Это запустит заново течение периода времени, который задан в поле **{{ ui-key.yacloud_org.form.mfa-enforcement.caption.creation_time }}** политики MFA.

{% include [mfa-reset-last-verification-roles](./mfa-reset-last-verification-roles.md) %}

{% include [mfa-check-last-verification-notice](./mfa-check-last-verification-notice.md) %}