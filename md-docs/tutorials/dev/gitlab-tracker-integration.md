[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > [Разработка и тестирование](index.md) > Интеграция GitLab с Трекер

# Интеграция GitLab с Яндекс Трекер

# Интеграция GitLab с Яндекс Трекер


В [задачах Трекер](https://yandex.ru/support/tracker/ru/working-with-issues) можно автоматически добавлять ссылки на [мерж-реквесты](https://docs.gitlab.com/ee/user/project/merge_requests/) из GitLab, указывая [ключ](https://yandex.ru/support/tracker/ru/quick-start/glossary#rus-k) нужной задачи в названии или описании нового мерж-реквеста. Ссылки будут размещаться в разделе [Связи с внешними приложениями](https://yandex.ru/support/tracker/ru/external-links).

Дополнительно можно включить автоматическое создание комментариев в задаче с информацией о мерж-реквестах. Автоматическое комментирование доступно только для [Yandex Managed Service for GitLab](../../managed-gitlab/index.md).

Чтобы настроить интеграцию с GitLab в Трекер:

1. [Подключите Яндекс Трекер](#enable-tracker).
1. [Создайте инстанс GitLab](#create-gitlab).
1. [(Опционально) Создайте проект GitLab](#create-project).
1. [Создайте хук для интеграции](#create-hook).
1. [Протестируйте хук](#test-hook).
1. [Проверьте результат](#check-result).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Перед началом работы {#before-you-begin}

Зарегистрируйтесь в Yandex Cloud и создайте [платежный аккаунт](../../billing/concepts/billing-account.md):
1. Перейдите в [консоль управления](https://console.yandex.cloud), затем войдите в Yandex Cloud или зарегистрируйтесь.
1. На странице **[Yandex Cloud Billing](https://center.yandex.cloud/billing/accounts)** убедитесь, что у вас подключен платежный аккаунт, и он находится в [статусе](../../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../billing/quickstart/index.md) и [привяжите](../../billing/operations/pin-cloud.md) к нему облако.

Если у вас есть активный платежный аккаунт, вы можете создать или выбрать [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет работать ваша инфраструктура, на [странице облака](https://console.yandex.cloud/cloud).

[Подробнее об облаках и каталогах](../../resource-manager/concepts/resources-hierarchy.md).

### Необходимые платные ресурсы {#paid-resources}

* Стоимость GitLab зависит от того, где он развернут:
  * Инстанс Managed Service for GitLab: вычислительные ресурсы, объем хранимых данных и резервных копий ([тарифы Yandex Managed Service for GitLab](../../managed-gitlab/pricing.md)).
  * Виртуальная машина с GitLab:
    * Вычислительные ресурсы и хранилище ([тарифы Yandex Compute Cloud](../../compute/pricing.md)).
    * Публичный IP-адрес ВМ ([тарифы Yandex Virtual Private Cloud](../../vpc/pricing.md#prices-public-ip)).
* Исходящий трафик из Yandex Cloud в интернет ([тарифы Yandex Virtual Private Cloud](../../vpc/pricing.md#prices-traffic)).
* Яндекс Трекер ([тарифы](https://yandex.ru/support/tracker/ru/enable-tracker#step-2)).

## Подключите Яндекс Трекер {#enable-tracker}

[Подключите Трекер](https://yandex.ru/support/tracker/ru/enable-tracker) к вашей организации, если еще не сделали этого.

## Создайте инстанс GitLab {#create-gitlab}

Создайте [инстанс Managed Service for GitLab](../../managed-gitlab/concepts/index.md#instance) или [виртуальную машину](../../compute/concepts/vm.md) с [образом](../../compute/concepts/image.md) GitLab. Для работы хука инстансу GitLab нужен исходящий доступ к `api.tracker.yandex.net` по HTTPS.

{% list tabs group=gl_installation %}

- Инстанс Managed Service for GitLab {#instance-mgl}

    [Создайте инстанс](../../managed-gitlab/quickstart.md#instance-create) Managed Service for GitLab и [активируйте его](../../managed-gitlab/quickstart.md#configure-mgl).

- ВМ с образом GitLab {#gl-image-vm}

    Запустите GitLab на ВМ с [публичным IP-адресом](../../vpc/concepts/address.md#public-addresses). Для подключения по SSH разрешите входящий трафик на TCP-порт `22` с публичного IP-адреса вашего компьютера.

    Для входа по HTTPS вам понадобится доменное имя с доступом к настройкам DNS. Для выпуска и продления сертификата Let's Encrypt разрешите входящие подключения из интернета на TCP-порты `80` и `443`.

    1. [Перейдите](https://console.yandex.cloud/link/compute) в сервис **Compute Cloud**.
    1. На панели слева выберите ![image](../../_assets/console-icons/server.svg) **Виртуальные машины**.
    1. Нажмите кнопку **Создать виртуальную машину**.
    1. В блоке **Образ загрузочного диска** перейдите на вкладку **Marketplace**. В поле **Поиск продукта** введите `GitLab` и выберите публичный образ [GitLab](https://yandex.cloud/ru/marketplace/products/yc/gitlab).
    1. В блоке **Расположение** выберите [зону доступности](../../overview/concepts/geo-scope.md), в которой будет находиться ВМ. Если вы не знаете, какая зона доступности вам нужна, оставьте выбранную по умолчанию.
    1. В блоке **Вычислительные ресурсы** перейдите на вкладку `Своя конфигурация` и укажите необходимую [платформу](../../compute/concepts/vm-platforms.md), количество vCPU и объем RAM:
    
        * **Платформа** — `Intel Ice Lake`.
        * **vCPU** — `8`.
        * **Гарантированная доля vCPU** — `100%`.
        * **RAM** — `16 ГБ`.
    
    1. В блоке **Сетевые настройки**:
        
        * В поле **Подсеть** выберите сеть и подсеть, к которым нужно подключить ВМ. Если нужной [сети](../../vpc/concepts/network.md#network) или [подсети](../../vpc/concepts/network.md#subnet) еще нет, [создайте их](../../vpc/operations/subnet-create.md).
        * В поле **Публичный IP-адрес** оставьте значение `Автоматически`, чтобы назначить ВМ случайный внешний IP-адрес из пула Yandex Cloud, или выберите статический адрес из списка, если вы зарезервировали его заранее.
    
    1. В блоке **Доступ** выберите вариант **SSH-ключ** и укажите данные для доступа на ВМ:
    
        * В поле **Логин** введите имя пользователя. Не используйте имя `root` или другие имена, зарезервированные ОС. Для выполнения операций, требующих прав суперпользователя, используйте команду `sudo`.
        * В поле **SSH-ключ** выберите SSH-ключ, сохраненный в вашем профиле [пользователя организации](../../organization/concepts/membership.md).
          
          Если в вашем профиле нет сохраненных SSH-ключей или вы хотите добавить новый ключ:
          
          1. Нажмите кнопку **Добавить ключ**.
          1. Задайте имя SSH-ключа.
          1. Выберите вариант:
          
              * `Ввести вручную` — вставьте содержимое открытого [SSH](../../glossary/ssh-keygen.md)-ключа. Пару SSH-ключей необходимо [создать](../../compute/operations/vm-connect/ssh.md#creating-ssh-keys) самостоятельно.
              * `Загрузить из файла` — загрузите открытую часть SSH-ключа. Пару SSH-ключей необходимо создать самостоятельно.
              * `Сгенерировать ключ` — автоматическое создание пары SSH-ключей.
              
                При добавлении сгенерированного SSH-ключа будет создан и загружен архив с парой ключей. В ОС на базе Linux или macOS распакуйте архив в папку `/home/<имя_пользователя>/.ssh`. В ОС Windows распакуйте архив в папку `C:\Users\<имя_пользователя>\.ssh`. Дополнительно вводить открытый ключ в консоли управления не требуется.
          
          1. Нажмите кнопку **Добавить**.
          
          SSH-ключ будет добавлен в ваш профиль пользователя организации. Если в организации [отключена](../../organization/operations/os-login-access.md) возможность добавления пользователями SSH-ключей в свои профили, добавленный открытый SSH-ключ будет сохранен только в профиле пользователя внутри создаваемого ресурса.
    
    1. В блоке **Общая информация** задайте имя ВМ: `ci-tutorial-gitlab`.
    1. Нажмите кнопку **Создать ВМ**.
    
    Создание ВМ может занять несколько минут. Когда ВМ перейдет в статус `RUNNING` и запустится GitLab, настройте его.

{% endlist %}

## (Опционально) Создайте проект GitLab {#create-project}

Для [проверки интеграции](#check-result) понадобится проект с репозиторием. Если у вас уже есть такой проект, создавать новый не нужно.

{% list tabs group=gl_installation %}

- Инстанс Managed Service for GitLab {#instance-mgl}

    1. Авторизуйтесь в веб-интерфейсе [инстанса Managed Service for GitLab](../../managed-gitlab/concepts/index.md#instance).
    1. На верхней панели нажмите ![image](../../_assets/console-icons/plus.svg) **Create new** и выберите **New project/repository**.
    1. Нажмите кнопку **Create blank project**.
    1. Заполните поля:
        * **Project name** — укажите имя проекта.
        * **Project URL** — выберите пространство имен для проекта.
    1. Убедитесь, что включена опция **Initialize repository with a README**.
    1. Нажмите кнопку **Create project**.

- ВМ с образом GitLab {#gl-image-vm}

    1. [Перейдите](https://console.yandex.cloud/link/compute) в сервис Yandex Compute Cloud.
    1. Выберите созданную [ВМ](../../compute/concepts/vm.md) и скопируйте ее [публичный IP-адрес](../../vpc/concepts/address.md#public-addresses).
    1. [Настройте доступ по HTTPS](../testing/ci-for-snapshots.md#https) и войдите в веб-интерфейс GitLab с логином `root`.

        {% cut "Как войти по HTTP без доменного имени" %}

        Чтобы не передавать пароль и OAuth-токен по открытому соединению через интернет, используйте локальную переадресацию порта через SSH.

        1. [Подключитесь к ВМ по SSH](../../compute/operations/vm-connect/ssh.md#vm-connect). В команде подключения после `ssh` добавьте параметры `-o ExitOnForwardFailure=yes -L 127.0.0.1:8080:127.0.0.1:80`. Не закрывайте SSH-соединение до конца работы с GitLab.
        1. Получите начальный пароль администратора из строки `Password`:

            ```bash
            sudo cat /etc/gitlab/initial_root_password
            ```

            Если файл уже удален, [сбросьте пароль администратора](https://docs.gitlab.com/security/reset_user_password/#reset-the-root-password).

        1. На своем компьютере откройте в браузере `http://127.0.0.1:8080` и войдите с логином `root` и полученным паролем.
        1. [Смените пароль администратора](https://docs.gitlab.com/user/profile/user_passwords/#change-your-password) и войдите повторно.

        {% endcut %}

    1. Если откроются страницы **Create your first project** и **Set up your profile**, нажмите **Skip** на каждой из них.
    1. На верхней панели нажмите ![image](../../_assets/console-icons/plus.svg) **Create new** и выберите **New project/repository**.
    1. Нажмите кнопку **Create blank project**.
    1. Укажите имя проекта и выберите пространство имен в поле **Project URL**.
    1. Убедитесь, что включена опция **Initialize repository with a README**.
    1. Нажмите кнопку **Create project**.

{% endlist %}

## Создайте хук для интеграции {#create-hook}

### Создайте хук для интеграции {#create-hook}

Чтобы привязывать мерж-реквесты из GitLab к задачам в Трекер, создайте хук:

1. Создайте в своей организации технический аккаунт, от имени которого GitLab будет отправлять запросы к API сервиса Трекер.
1. Для технического аккаунта [получите OAuth-токен](https://yandex.ru/support/tracker/ru/api/access-oauth) с правами `tracker:read` и `tracker:write`.

    {% note warning %}

    Убедитесь, что у технического аккаунта есть [права на редактирование задач](https://yandex.ru/support/tracker/ru/manager/queue-access) в нужной очереди.

    {% endnote %}

1. Проверьте наличие доступа к API с помощью [запроса информации о текущем пользователе](https://yandex.ru/support/tracker/ru/api/users/get-user-info).
1. Выберите, для каких проектов настроить интеграцию. [Системный хук](https://docs.gitlab.com/administration/system_hooks/#optional-triggers) также отправляет данные о создании пользователей и групп. Чтобы передавать только события мерж-реквестов, настройте хук для отдельного проекта.

    Откройте инстанс GitLab и перейдите к настройкам хука:
    * Для включения интеграции на весь [инстанс GitLab](../../managed-gitlab/concepts/index.md) (требуются права администратора GitLab):
        1. В правом верхнем углу нажмите ![image](../../_assets/console-icons/wrench.svg) **Admin**.
        1. На панели слева выберите ![image](../../_assets/console-icons/logo-webhook.svg) **System hooks**.
    * Для включения интеграции на отдельный проект (нужна роль `Maintainer` или `Owner` в проекте):
        1. Перейдите в необходимый проект.
        1. На панели слева выберите ![image](../../_assets/console-icons/gear.svg) **Settings** → **Webhooks**.
1. Нажмите кнопку **Add new webhook**.
1. Укажите параметры хука:
    * **URL** — `https://api.tracker.yandex.net/v3/system/gitlab/receive?comments=true&<тип_организации>=<идентификатор_организации>`.

        Где:

        * `comments=true` — включает автоматическое создание комментариев в задаче со ссылкой и информацией о мерж-реквестах. Если вы не используете Managed Service for GitLab или комментарии не нужны, удалите из URL `comments=true&`.
        * `<тип_организации>` — может принимать следующие значения:

            * `x_cloud_org_id` — если тип вашей организации Yandex Identity Hub.
            * `x_org_id` — если тип вашей организации Яндекс 360 для бизнеса.

        * `<идентификатор_организации>` — идентификатор организации на [странице организаций Трекер](https://tracker.yandex.ru/admin/orgs).

    * **Secret token** — OAuth-токен технического аккаунта в формате `OAuth <содержимое_токена>`.
    * В блоке **Trigger** включите **Merge request events** и выключите остальные опции.
    * В блоке **SSL verification** включите опцию **Enable SSL verification**.
1. Нажмите кнопку **Add webhook**.

На странице **System hooks** (**Webhooks** для отдельного проекта) отобразится созданный хук и его параметры.

## Протестируйте хук {#test-hook}

### Протестируйте хук {#test-hook}

При тестировании хука проекта GitLab отправит в сервис Трекер данные последнего мерж-реквеста этого проекта. Для системного хука GitLab выберет последний мерж-реквест среди всех ваших проектов.

Если мерж-реквестов еще нет или вы хотите проверить интеграцию на новом мерж-реквесте, [перейдите к проверке результата](#check-result).

1. На странице **System hooks** (**Webhooks** для отдельного проекта) нажмите кнопку **Test** ![image](../../_assets/console-icons/chevron-down.svg).
1. В раскрывающемся списке выберите пункт **Merge request events**.

Тестовый запрос должен вернуть ответ `Hook executed successfully: HTTP 204`.

## Проверьте результат {#check-result}

1. [Создайте задачу](https://yandex.ru/support/tracker/ru/user/create-ticket) в очереди, доступной техническому аккаунту.
1. В проекте GitLab [измените файл](https://docs.gitlab.com/user/project/repository/web_editor/#edit-a-file), например `README.md`, и сохраните изменения в новой ветке.
1. [Создайте мерж-реквест](https://docs.gitlab.com/ee/user/project/merge_requests/creating_merge_requests.html) в GitLab и укажите в его названии или описании [ключ задачи](https://yandex.ru/support/tracker/ru/quick-start/glossary#rus-k).
1. Убедитесь, что в задаче Трекер в разделе [Связи с внешними приложениями](https://yandex.ru/support/tracker/ru/external-links) появилась ссылка на мерж-реквест из GitLab.

    Если вы использовали Managed Service for GitLab и включили автоматическое комментирование при [создании хука](#create-hook), то в задаче появится комментарий со ссылкой на мерж-реквест и информацией о нем.

## Удалите созданные ресурсы {#clear-out}

Удалите ресурсы, которые вы больше не будете использовать, чтобы за них не списывалась плата:

1. Если вы привязали доменное имя к ВМ, удалите созданную DNS-запись.
1. [Удалите инстанс Managed Service for GitLab](../../managed-gitlab/operations/instance/instance-delete.md) или [созданную ВМ с образом GitLab](../../compute/operations/vm-control/vm-delete.md).
1. Если вы зарезервировали публичный статический IP-адрес для ВМ, освободите и [удалите его](../../vpc/operations/address-delete.md).