# Интеграция {{ GL }} с {{ tracker-full-name }}


В [задачах {{ tracker-name }}](https://yandex.ru/support/tracker/{{ lang }}/working-with-issues) можно автоматически добавлять ссылки на [мерж-реквесты]({{ gl.docs }}/ee/user/project/merge_requests/) из {{ GL }}, указывая [ключ]({{ link-tracker-cloudless }}quick-start/glossary#rus-k) нужной задачи в названии или описании нового мерж-реквеста. Ссылки будут размещаться в разделе [Связи с внешними приложениями](https://yandex.ru/support/tracker/{{ lang }}/external-links).

Дополнительно можно включить автоматическое создание комментариев в задаче с информацией о мерж-реквестах. Автоматическое комментирование доступно только для [{{ mgl-full-name }}](../../managed-gitlab/).

Чтобы настроить интеграцию с {{ GL }} в {{ tracker-name }}:

1. [Подключите {{ tracker-full-name }}](#enable-tracker).
1. [Создайте инстанс {{ GL }}](#create-gitlab).
1. [(Опционально) Создайте проект {{ GL }}](#create-project).
1. [Создайте хук для интеграции](#create-hook).
1. [Протестируйте хук](#test-hook).
1. [Проверьте результат](#check-result).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}

### Необходимые платные ресурсы {#paid-resources}

* Стоимость {{ GL }} зависит от того, где он развернут:
  * Инстанс {{ mgl-name }}: вычислительные ресурсы, объем хранимых данных и резервных копий ([тарифы {{ mgl-full-name }}](../../managed-gitlab/pricing.md)).
  * Виртуальная машина с {{ GL }}:
    * Вычислительные ресурсы и хранилище ([тарифы {{ compute-full-name }}](../../compute/pricing.md)).
    * Публичный IP-адрес ВМ ([тарифы {{ vpc-full-name }}](../../vpc/pricing.md#prices-public-ip)).
* Исходящий трафик из {{ yandex-cloud }} в интернет ([тарифы {{ vpc-full-name }}](../../vpc/pricing.md#prices-traffic)).
* {{ tracker-full-name }} ([тарифы](https://yandex.ru/support/tracker/{{ lang }}/enable-tracker#step-2)).

## Подключите {{ tracker-full-name }} {#enable-tracker}

[Подключите {{ tracker-name }}](https://yandex.ru/support/tracker/{{ lang }}/enable-tracker) к вашей организации, если еще не сделали этого.

## Создайте инстанс {{ GL }} {#create-gitlab}

Создайте [инстанс {{ mgl-name }}](../../managed-gitlab/concepts/index.md#instance) или [виртуальную машину](../../compute/concepts/vm.md) с [образом](../../compute/concepts/image.md) {{ GL }}. Для работы хука инстансу {{ GL }} нужен исходящий доступ к `api.tracker.yandex.net` по HTTPS.

{% list tabs group=gl_installation %}

- Инстанс {{ mgl-name }} {#instance-mgl}

    [Создайте инстанс](../../managed-gitlab/quickstart.md#instance-create) {{ mgl-name }} и [активируйте его](../../managed-gitlab/quickstart.md#configure-mgl).

- ВМ с образом {{ GL }} {#gl-image-vm}

    Запустите {{ GL }} на ВМ с [публичным IP-адресом](../../vpc/concepts/address.md#public-addresses). Для подключения по SSH разрешите входящий трафик на TCP-порт `{{ port-ssh }}` с публичного IP-адреса вашего компьютера.

    Для входа по HTTPS вам понадобится доменное имя с доступом к настройкам DNS. Для выпуска и продления сертификата Let's Encrypt разрешите входящие подключения из интернета на TCP-порты `{{ port-http }}` и `{{ port-https }}`.

    {% include [create-gitlab](../../_includes/managed-gitlab/create.md) %}

{% endlist %}

## (Опционально) Создайте проект {{ GL }} {#create-project}

Для [проверки интеграции](#check-result) понадобится проект с репозиторием. Если у вас уже есть такой проект, создавать новый не нужно.

{% list tabs group=gl_installation %}

- Инстанс {{ mgl-name }} {#instance-mgl}

    1. Авторизуйтесь в веб-интерфейсе [инстанса {{ mgl-name }}](../../managed-gitlab/concepts/index.md#instance).
    1. На верхней панели нажмите ![image](../../_assets/console-icons/plus.svg) **Create new** и выберите **New project/repository**.
    1. Нажмите кнопку **Create blank project**.
    1. Заполните поля:
        * **Project name** — укажите имя проекта.
        * **Project URL** — выберите пространство имен для проекта.
    1. Убедитесь, что включена опция **Initialize repository with a README**.
    1. Нажмите кнопку **Create project**.

- ВМ с образом {{ GL }} {#gl-image-vm}

    1. [Перейдите]({{ link-console-main }}/link/compute) в сервис {{ compute-full-name }}.
    1. Выберите созданную [ВМ](../../compute/concepts/vm.md) и скопируйте ее [публичный IP-адрес](../../vpc/concepts/address.md#public-addresses).
    1. [Настройте доступ по HTTPS](../../tutorials/testing/ci-for-snapshots.md#https) и войдите в веб-интерфейс {{ GL }} с логином `root`.

        {% cut "Как войти по HTTP без доменного имени" %}

        Чтобы не передавать пароль и OAuth-токен по открытому соединению через интернет, используйте локальную переадресацию порта через SSH.

        1. [Подключитесь к ВМ по SSH](../../compute/operations/vm-connect/ssh.md#vm-connect). В команде подключения после `ssh` добавьте параметры `-o ExitOnForwardFailure=yes -L 127.0.0.1:8080:127.0.0.1:80`. Не закрывайте SSH-соединение до конца работы с {{ GL }}.
        1. Получите начальный пароль администратора из строки `Password`:

            ```bash
            sudo cat /etc/gitlab/initial_root_password
            ```

            Если файл уже удален, [сбросьте пароль администратора]({{ gl.docs }}/security/reset_user_password/#reset-the-root-password).

        1. На своем компьютере откройте в браузере `http://127.0.0.1:8080` и войдите с логином `root` и полученным паролем.
        1. [Смените пароль администратора]({{ gl.docs }}/user/profile/user_passwords/#change-your-password) и войдите повторно.

        {% endcut %}

    1. Если откроются страницы **Create your first project** и **Set up your profile**, нажмите **Skip** на каждой из них.
    1. На верхней панели нажмите ![image](../../_assets/console-icons/plus.svg) **Create new** и выберите **New project/repository**.
    1. Нажмите кнопку **Create blank project**.
    1. Укажите имя проекта и выберите пространство имен в поле **Project URL**.
    1. Убедитесь, что включена опция **Initialize repository with a README**.
    1. Нажмите кнопку **Create project**.

{% endlist %}

## Создайте хук для интеграции {#create-hook}

{% include notitle [create hook](../../_includes/managed-gitlab/create-hook.md) %}

## Протестируйте хук {#test-hook}

{% include notitle [test hook](../../_includes/managed-gitlab/test-hook.md) %}

## Проверьте результат {#check-result}

1. [Создайте задачу](https://yandex.ru/support/tracker/{{ lang }}/user/create-ticket) в очереди, доступной техническому аккаунту.
1. В проекте {{ GL }} [измените файл]({{ gl.docs }}/user/project/repository/web_editor/#edit-a-file), например `README.md`, и сохраните изменения в новой ветке.
1. [Создайте мерж-реквест]({{ gl.docs }}/ee/user/project/merge_requests/creating_merge_requests.html) в {{ GL }} и укажите в его названии или описании [ключ задачи]({{ link-tracker-cloudless }}quick-start/glossary#rus-k).
1. Убедитесь, что в задаче {{ tracker-name }} в разделе [Связи с внешними приложениями](https://yandex.ru/support/tracker/{{ lang }}/external-links) появилась ссылка на мерж-реквест из {{ GL }}.

    Если вы использовали {{ mgl-name }} и включили автоматическое комментирование при [создании хука](#create-hook), то в задаче появится комментарий со ссылкой на мерж-реквест и информацией о нем.

## Удалите созданные ресурсы {#clear-out}

Удалите ресурсы, которые вы больше не будете использовать, чтобы за них не списывалась плата:

1. Если вы привязали доменное имя к ВМ, удалите созданную DNS-запись.
1. [Удалите инстанс {{ mgl-name }}](../../managed-gitlab/operations/instance/instance-delete.md) или [созданную ВМ с образом {{ GL }}](../../compute/operations/vm-control/vm-delete.md).
1. Если вы зарезервировали публичный статический IP-адрес для ВМ, освободите и [удалите его](../../vpc/operations/address-delete.md).
