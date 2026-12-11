[Документация Yandex Cloud](../index.md) > [Yandex Identity and Access Management](index.md) > Начало работы > Как управлять доступом к ресурсам

# Как начать работать с IAM

Чтобы начать работу с сервисом IAM, добавьте пользователя в организацию и выдайте ему доступ к ресурсу в одном из ваших облаков. [Подробнее об организациях, ресурсах и пользователях](../overview/roles-and-resources.md).

## Перед началом работы {#before-you-begin}

1. Войдите в [консоль управления](https://console.yandex.cloud). Если вы еще не зарегистрированы, перейдите в консоль управления и следуйте инструкциям.
1. Убедитесь, что у вас есть нужные [роли](concepts/access-control/roles.md):

    1. В консоли управления на панели сверху нажмите ![image](../_assets/console-icons/layout-side-content-left.svg) или ![image](../_assets/console-icons/chevron-down.svg) и выберите нужное облако.
    1. Перейдите на вкладку ![persons-lock](../_assets/console-icons/persons-lock.svg) **Права доступа**.
    1. В строке поиска введите свою учетную запись.
    1. Проверьте, что для вашей учетной записи указаны роли:

        * владельца организации (`organization-manager.organizations.owner`) или администратора организации (`organization-manager.admin`);
        * владельца облака (`resource-manager.clouds.owner`) или администратора облака (`admin`).

1. На странице [**Yandex Cloud Billing**](https://center.yandex.cloud/billing/accounts) убедитесь, что у вас подключен [платежный аккаунт](../billing/concepts/billing-account.md) и он находится в статусе `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../billing/quickstart/index.md).
1. Если пока нет пользователей, которых можно добавить в облако, [создайте новый аккаунт](https://passport.yandex.ru/registration) на Яндексе и предоставьте доступ в облако для этого аккаунта.

## Добавьте пользователей с аккаунтом на Яндексе в организацию и назначьте им роли {#add-organization-member-and-assign-roles}

{% list tabs group=instructions %}

- Консоль управления {#console}
  
    1. [Войдите в аккаунт](https://passport.yandex.ru/auth) администратора облака.
    1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../_assets/console-icons/layout-side-content-left.svg) или ![image](../_assets/console-icons/chevron-down.svg) и выберите нужное облако.
    1. Перейдите на вкладку ![persons-lock](../_assets/console-icons/persons-lock.svg) **Права доступа**.
    1. В правом верхнем углу нажмите на значок ![icon-users](../_assets/console-icons/ellipsis.svg) и выберите **Пригласить пользователей**.
    1. Введите почтовые адреса пользователей, которых вы хотите пригласить в организацию (например, `login@yandex.ru`).

        Приглашения можно отправлять на любые адреса электронной почты. Приглашенный пользователь сможет выбрать нужный аккаунт на Яндексе, когда примет приглашение.

    1. Чтобы отправить приглашения, нажмите **Далее**. Откроется окно для назначения ролей и добавления пользователей в группу.

    1. Чтобы назначить роли на ресурсы:
       
       1. Выберите `Назначить роли`.
       1. В поле **Ресурс** укажите ресурс, на который нужно назначить роль.
       1. Нажмите ![plus](../_assets/console-icons/plus.svg) **Добавить роль** и выберите необходимую роль из списка. Чтобы назначить пользователям несколько ролей на один ресурс, повторите этот шаг.
       1. Чтобы назначить роли на еще один ресурс, нажмите ![plus](../_assets/console-icons/plus.svg) **Добавить ресурс и роль** и повторите предыдущие шаги.

        Например, чтобы у пользователей был доступ к просмотру ресурсов облака в консоли управления, при назначении ролей выберите в поле **Ресурс** нужное облако и укажите роль `resource-manager.viewer`.

        Для управления каталогом, при назначении ролей выберите нужный каталог в поле **Ресурс** и укажите роль `resource-manager.editor`.

    1. Для добавления пользователей в группу:
       
       1. Нажмите `Добавить в группу`.
       1. Выберите [группу](../organization/concepts/groups.md) из выпадающего списка.

    1. Нажмите кнопку **Сохранить**.

{% endlist %}

Пользователь сможет войти в организацию, как только примет приглашение по ссылке из письма и выберет подходящий аккаунт для входа. Для доступа к сервисам, которые подключены к организации, приглашенным пользователям достаточно войти в свой аккаунт на Яндексе.


## Отзовите назначенные роли {#revoke-roles}

Если назначенные роли больше не нужны, отзовите их:

{% list tabs group=instructions %}

- Консоль управления {#console}

    * Чтобы отозвать роль только в каталоге:

        1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../_assets/console-icons/layout-side-content-left.svg) или ![image](../_assets/console-icons/chevron-down.svg) и выберите нужный [каталог](../resource-manager/concepts/resources-hierarchy.md#folder).
        1. Перейдите на вкладку ![persons-lock](../_assets/console-icons/persons-lock.svg) **Права доступа**.
        1. Выберите пользователя в списке и нажмите значок ![image](../_assets/console-icons/ellipsis.svg) напротив имени пользователя.
        1. Нажмите кнопку ![lock-open](../_assets/console-icons/lock-open.svg) **Изменить роли**.
        1. Нажмите значок ![image](../_assets/console-icons/xmark.svg) напротив роли, которую хотите отозвать.
        1. Нажмите кнопку **Сохранить**.

    * Чтобы отозвать роль в облаке:

        1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../_assets/console-icons/layout-side-content-left.svg) или ![image](../_assets/console-icons/chevron-down.svg) и выберите нужное облако.
        1. Перейдите на вкладку ![persons-lock](../_assets/console-icons/persons-lock.svg) **Права доступа**.
        1. Выберите пользователя в списке и нажмите значок ![image](../_assets/console-icons/ellipsis.svg) напротив имени пользователя.
        1. Нажмите кнопку **Изменить роли**.
        1. Нажмите значок ![image](../_assets/console-icons/xmark.svg) напротив роли, которую хотите отозвать.
        1. Нажмите кнопку **Сохранить**.

{% endlist %}

## Что дальше {#what-is-next}

* [Пошаговые инструкции](operations/index.md) помогут вам решить конкретные задачи, возникающие при использовании Identity and Access Management.
* Прочитайте, [как устроено управление доступом в Yandex Cloud](concepts/access-control/index.md).
* Посмотрите [рекомендации по безопасному использованию Yandex Cloud](best-practices/using-iam-securely.md).
* Узнайте, [как начать работать с сервисом Yandex Identity Hub](../organization/quickstart.md).
* Узнайте, [как происходит аутентификация в Yandex Cloud](concepts/authorization/index.md).
* [Научитесь работать с сервисными аккаунтами](quickstart-sa.md).
* Используйте [чеклист безопасности аутентификации и авторизации](../security/domains/iam-checklist.md).
* Посмотрите [ответы на часто задаваемые вопросы](qa/index.md).