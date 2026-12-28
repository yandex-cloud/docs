# Создание тестовых виртуальных машин через {{ GL }} CI


В этом руководстве вы настроите непрерывную интеграцию ([Continuous Integration](/blog/posts/2022/10/ci-cd), CI) в {{ GL }}. При каждой отправке изменений в основную ветку проекта {{ GL }} CI будет создавать [виртуальную машину](../../compute/concepts/vm.md) (ВМ) из [снимка диска](../../compute/concepts/snapshot.md) и проверять, как приложение на ней отвечает на HTTP-запрос.

Чтобы настроить и проверить CI:

1. [Подготовьтесь к работе](#before-you-begin).
1. [Создайте ВМ для тестового приложения](#create-vm).
1. [Подготовьте ВМ с тестовым приложением](#configure-vm).
1. [Проверьте работу тестового приложения](#test-app).
1. [Создайте снимок диска ВМ](#create-snapshot).
1. [Создайте ВМ с {{ GL }}](#create-gitlab-vm).
1. [Настройте {{ GL }}](#configure-gitlab).
1. [Настройте раннер](#configure-runner).
1. [Настройте CI](#configure-ci).
1. [Проверьте работу приложения на ВМ, созданной с помощью CI](#test-new-vm).

После проверки [удалите созданные ресурсы](#clear-out), чтобы за них не начислялась плата.


## Подготовьте облако к работе {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}

Подготовьте инфраструктуру:
1. Выберите отдельный [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder) для тестирования и [узнайте его идентификатор](../../resource-manager/operations/folder/get-id.md). Он понадобится для настройки CI.
1. В этом каталоге выберите или [создайте](../../vpc/quickstart.md) облачную сеть с подсетью. Все ВМ в примере будут подключены к этой подсети. [Узнайте идентификатор подсети](../../vpc/operations/subnet-get-info.md) и ее [зону доступности](../../overview/concepts/geo-scope.md).
1. [Создайте](../../vpc/operations/security-group-create.md) в сети две группы безопасности. В обеих группах разрешите исходящий трафик и входящие подключения по SSH на TCP-порт `22` с публичного IP-адреса вашего компьютера. Добавьте правила для входящего трафика:

   * `ci-app-sg` — разрешите подключения на TCP-порт `80` с IP-адреса вашего компьютера и из диапазона адресов выбранной подсети. [Узнайте идентификатор группы](../../vpc/operations/security-group-get-info.md) для настройки CI.
   * `ci-gitlab-sg` — разрешите подключения из интернета на TCP-порты `80` и `443`. Они нужны для выпуска и продления TLS-сертификата Let's Encrypt.

1. [Создайте сервисный аккаунт](../../iam/operations/sa/create.md) `ci-runner` и [назначьте](../../iam/operations/sa/assign-role-for-sa.md) ему [роли](../../compute/security/index.md#choosing-roles) `compute.editor` и `vpc.publicAdmin` на тестовый каталог. Они позволят раннеру создавать ВМ с публичными IP-адресами из снимков дисков.
1. Подготовьте доменное имя для {{ GL }}, например `gitlab.example.com`. Вам понадобится доступ к управлению DNS-записями домена.


### Необходимые платные ресурсы {#paid-resources}

* Виртуальные машины, диски и хранение снимков дисков ([тарифы {{ compute-full-name }}](../../compute/pricing.md)).
* Публичные IP-адреса ВМ и исходящий трафик из {{ yandex-cloud }} в интернет ([тарифы {{ vpc-full-name }}](../../vpc/pricing.md)).
* Публичная зона DNS и запросы к ней, если вы используете {{ dns-full-name }} ([тарифы {{ dns-name }}](../../dns/pricing.md)).

Каждый запуск задания `build` создает новую ВМ. Она продолжает работать и после завершения теста.


## Создайте виртуальную машину для тестового приложения {#create-vm}

1. Перейдите в [консоль управления]({{ link-console-main }}) и выберите [подготовленный каталог](#before-you-begin).
1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. На панели слева выберите ![image](../../_assets/console-icons/server.svg) **{{ ui-key.yacloud.compute.instances_jsoza }}**.
1. Нажмите кнопку **{{ ui-key.yacloud.compute.instances.button_create }}**.
1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_image }}** выберите публичный образ [Ubuntu 24.04 LTS](/marketplace/products/yc/ubuntu-24-04-lts).
1. В блоке **{{ ui-key.yacloud.k8s.node-groups.create.section_allocation-policy }}** выберите зону доступности подготовленной подсети.
1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_platform }}** перейдите на вкладку **{{ ui-key.yacloud.component.compute.resources.label_tab-custom }}** и укажите параметры:

    * **{{ ui-key.yacloud.component.compute.resources.field_platform }}** — `Intel Ice Lake`.
    * **{{ ui-key.yacloud.component.compute.resources.field_cores }}** — `2`.
    * **{{ ui-key.yacloud.component.compute.resources.field_core-fraction }}** — `20%`.
    * **{{ ui-key.yacloud.component.compute.resources.field_memory }}** — `1 {{ ui-key.yacloud.common.units.label_gigabyte }}`.

1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_network }}** укажите параметры:

   * **{{ ui-key.yacloud.component.compute.network-select.field_subnetwork }}** — подготовленная подсеть.
   * **{{ ui-key.yacloud.component.compute.network-select.field_external }}** — `{{ ui-key.yacloud.component.compute.network-select.switch_auto }}`.
   * **{{ ui-key.yacloud.component.compute.network-select.field_security-groups }}** — `ci-app-sg`.

1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_access }}** выберите **{{ ui-key.yacloud.compute.instance.access-method.label_oslogin-control-ssh-option-title }}** и укажите данные для доступа к ВМ:

    * В поле **{{ ui-key.yacloud.compute.instances.create.field_user }}** введите имя пользователя, который будет создан на виртуальной машине, например `yc-user`.

      {% note alert %}

      Не используйте логин `root` или другие имена, зарезервированные операционной системой. Для выполнения операций, требующих прав суперпользователя, используйте команду `sudo`.

      {% endnote %}

    * {% include [access-ssh-key](../../_includes/compute/create/access-ssh-key.md) %}

1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_base }}** задайте имя ВМ `ci-tutorial-test-app`.
1. Нажмите кнопку **{{ ui-key.yacloud.compute.instances.create.button_create }}**.

Дождитесь, пока ВМ перейдет в статус `RUNNING`.


## Подготовьте виртуальную машину с тестовым приложением {#configure-vm}

Приложение на Python 3 и Flask будет переворачивать каждое слово в строке. Веб-сервер Nginx передаст запросы к приложению через uWSGI.

1. В блоке **{{ ui-key.yacloud.compute.instance.overview.section_network }}** на странице ВМ `ci-tutorial-test-app` найдите публичный IP-адрес.
1. [Подключитесь](../../compute/operations/vm-connect/ssh.md#vm-connect) к ВМ по SSH:

   ```bash
   ssh <логин>@<публичный_ip-адрес_вм>
   ```

1. Обновите список пакетов:

   ```bash
   sudo apt update
   ```

1. Установите Nginx и пакеты для создания виртуального окружения и сборки uWSGI:

   ```bash
   sudo apt-get install -y nginx python3-venv python3-dev build-essential
   ```

1. Создайте директорию для приложения и назначьте себя ее владельцем:

   ```bash
   sudo install -d -o "$USER" /srv/test-app
   ```

1. Перейдите в директорию приложения:

   ```bash
   cd /srv/test-app
   ```

1. Создайте виртуальное окружение:

   ```bash
   python3 -m venv test-venv
   ```

1. Установите Flask и uWSGI в виртуальное окружение:

   ```bash
   test-venv/bin/python -m pip install flask uwsgi
   ```

1. В директории `/srv/test-app` создайте файл `api.py` с кодом приложения:

   ```python
   # api.py
   import json
   from flask import Flask, request, make_response as response

   app = Flask(__name__)

   @app.route("/test/")
   def index():
       text = request.args.get('text')
       json_type = 'application/json'
       json_accepted = json_type in request.headers.get('Accept', '')
       if text:
           words = text.split()
           reversed_words = [word[::-1] for word in words]
           if json_accepted:
               res = response(json.dumps({'text': reversed_words}), 200)
           else:
               res = response(' '.join(reversed_words), 200)
       else:
           res = response('text not found', 501)
       res.headers['Content-Type'] = json_type if json_accepted else 'text/plain'
       return res
   ```

1. В той же директории создайте файл `wsgi.py`, чтобы uWSGI мог загрузить приложение:

   ```python
   # wsgi.py
   from api import app

   if __name__ == "__main__":
       app.run()
   ```

1. В той же директории создайте файл `test-app.ini` с настройками uWSGI:

   ```ini
   #test-app.ini
   [uwsgi]
   module = wsgi:app
   virtualenv = /srv/test-app/test-venv
   need-app = true

   master = true
   processes = 1

   socket = /run/test-app/test-app.sock
   chmod-socket = 660
   vacuum = true

   die-on-term = true
   ```

1. С правами суперпользователя создайте файл `/etc/systemd/system/test-app.service` для запуска uWSGI от имени пользователя `www-data`:

   ```ini
   #/etc/systemd/system/test-app.service
   [Unit]
   Description=uWSGI instance to serve test API
   After=network.target

   [Service]
   User=www-data
   Group=www-data
   WorkingDirectory=/srv/test-app
   RuntimeDirectory=test-app
   Environment="PATH=/srv/test-app/test-venv/bin"
   ExecStart=/srv/test-app/test-venv/bin/uwsgi --ini test-app.ini

   [Install]
   WantedBy=multi-user.target
   ```

1. С правами суперпользователя создайте файл `/etc/nginx/sites-available/test-app.conf` с конфигурацией Nginx:

   ```nginx
   #/etc/nginx/sites-available/test-app.conf
   server {
       listen 80;

       location /test/ {
           include uwsgi_params;
           uwsgi_pass unix:/run/test-app/test-app.sock;
       }
   }
   ```

1. Создайте символическую ссылку, указывающую на конфигурационный файл Nginx `test-app.conf`:

   ```bash
   sudo ln -s /etc/nginx/sites-available/test-app.conf /etc/nginx/sites-enabled/
   ```

1. Удалите символическую ссылку, указывающую на конфигурацию Nginx по умолчанию:

   ```bash
   sudo unlink /etc/nginx/sites-enabled/default
   ```

1. Запустите сервис и включите его автозапуск:

   ```bash
   sudo systemctl enable --now test-app.service
   ```

1. Проверьте конфигурацию Nginx и примените ее, если ошибок нет:

   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```


## Проверьте работу тестового приложения {#test-app}

Откройте в браузере адрес `http://<публичный_ip-адрес_вм>/test/?text=hello_world`. Приложение должно вернуть `dlrow_olleh`. Если ответ отличается, проверьте настройки приложения и Nginx перед созданием снимка.


## Создайте снимок диска виртуальной машины {#create-snapshot}

Из снимка загрузочного диска ВМ `ci-tutorial-test-app` раннер будет создавать ВМ с настроенным приложением.

1. В [консоли управления]({{ link-console-main }}) {{ yandex-cloud }} выберите каталог, в котором создана ВМ.
1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. Найдите ВМ `ci-tutorial-test-app` и выберите ее.
1. Нажмите значок ![ellipsis](../../_assets/console-icons/ellipsis.svg), выберите ![stop](../../_assets/console-icons/stop.svg) **{{ ui-key.yacloud.common.stop }}** и в открывшемся окне подтвердите остановку ВМ.
1. После остановки ВМ выберите вкладку **{{ ui-key.yacloud.compute.storage_uisyT }}**, затем вкладку **{{ ui-key.yacloud.compute.disks_ddfdb }}**.
1. В строке с диском нажмите значок ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.compute.disks.button_action-snapshot }}**.
1. В открывшемся окне введите имя снимка `test-app-snap`.
1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.
1. Дождитесь, пока снимок перейдет в статус `READY`.


## Создайте виртуальную машину с {{ GL }} {#create-gitlab-vm}

На этой ВМ вы развернете {{ GL }} и установите {{ GLR }}. [Раннер]({{ gl.docs }}/ci/runners/) будет выполнять задания CI от имени системного пользователя `gitlab-runner`.

1. В [консоли управления]({{ link-console-main }}) выберите тот же каталог, в котором создали снимок.
1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. На панели слева выберите ![image](../../_assets/console-icons/server.svg) **{{ ui-key.yacloud.compute.instances_jsoza }}**.
1. Нажмите кнопку **{{ ui-key.yacloud.compute.instances.button_create }}**.
1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_image }}** перейдите на вкладку **{{ ui-key.yacloud.compute.instances.create.image_value_marketplace }}**, нажмите кнопку **{{ ui-key.yacloud.compute.instances.create.button_show-all-marketplace-products }}** и выберите образ [{{ GL }}](/marketplace/products/yc/gitlab).
1. В блоке **{{ ui-key.yacloud.k8s.node-groups.create.section_allocation-policy }}** выберите зону доступности подготовленной подсети.
1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_platform }}** перейдите на вкладку **{{ ui-key.yacloud.component.compute.resources.label_tab-custom }}** и укажите параметры:

    * **{{ ui-key.yacloud.component.compute.resources.field_platform }}** — `Intel Ice Lake`.
    * **{{ ui-key.yacloud.component.compute.resources.field_cores }}** — `8`.
    * **{{ ui-key.yacloud.component.compute.resources.field_core-fraction }}** — `100%`.
    * **{{ ui-key.yacloud.component.compute.resources.field_memory }}** — `16 {{ ui-key.yacloud.common.units.label_gigabyte }}`.

1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_network }}** укажите параметры:

   * **{{ ui-key.yacloud.component.compute.network-select.field_subnetwork }}** — та же подсеть, что и у ВМ `ci-tutorial-test-app`.
   * **{{ ui-key.yacloud.component.compute.network-select.field_external }}** — `{{ ui-key.yacloud.component.compute.network-select.switch_auto }}`.
   * **{{ ui-key.yacloud.component.compute.network-select.field_security-groups }}** — `ci-gitlab-sg`.

1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_access }}** выберите **{{ ui-key.yacloud.compute.instance.access-method.label_oslogin-control-ssh-option-title }}** и укажите данные для доступа к ВМ:

    * В поле **{{ ui-key.yacloud.compute.instances.create.field_user }}** введите имя пользователя, который будет создан на виртуальной машине, например `yc-user`.

      {% note alert %}

      Не используйте логин `root` или другие имена, зарезервированные операционной системой. Для выполнения операций, требующих прав суперпользователя, используйте команду `sudo`.

      {% endnote %}

    * {% include [access-ssh-key](../../_includes/compute/create/access-ssh-key.md) %}

1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_base }}** задайте имя ВМ `ci-tutorial-gitlab`.
1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_additional }}** в поле **{{ ui-key.yacloud.compute.instances.create.field_service-account }}** выберите `ci-runner`. Для этого вам нужна роль [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user) на сервисный аккаунт или другая роль с разрешением на его использование.
1. Нажмите кнопку **{{ ui-key.yacloud.compute.instances.create.button_create }}**.
1. Дождитесь, пока ВМ перейдет в статус `RUNNING`, и скопируйте ее публичный IP-адрес.


## Настройте {{ GL }} {#configure-gitlab}
### Настройте доступ по HTTPS {#https}

1. Создайте A-запись для доменного имени {{ GL }} у своего DNS-провайдера. Укажите в ней публичный IP-адрес ВМ `ci-tutorial-gitlab`. Если используете {{ dns-name }}, следуйте [инструкции](../../dns/operations/resource-record-create.md). Дождитесь, пока доменное имя начнет разрешаться в этот IP-адрес.
1. [Подключитесь](../../compute/operations/vm-connect/ssh.md#vm-connect) к ВМ `ci-tutorial-gitlab` по SSH. Дождитесь окончания первоначальной настройки {{ GL }}.
1. Откройте файл `/etc/gitlab/gitlab.rb` с правами суперпользователя. Укажите в параметре `external_url` адрес своего сервера с протоколом HTTPS. Замените `gitlab.example.com` своим доменным именем здесь и далее.

   ```ruby
   external_url 'https://gitlab.example.com'
   letsencrypt['enable'] = true
   ```

1. Чтобы {{ GL }} [получил TLS-сертификат Let's Encrypt]({{ gl.docs }}/omnibus/settings/ssl/#enable-the-lets-encrypt-integration), примените настройки:

   ```bash
   sudo gitlab-ctl reconfigure
   ```

1. Получите начальный пароль администратора из строки `Password`:

   ```bash
   sudo cat /etc/gitlab/initial_root_password
   ```

   Если файл уже удален, [сбросьте пароль администратора]({{ gl.docs }}/security/reset_user_password/#reset-the-root-password).

1. Откройте в браузере `https://gitlab.example.com`, войдите с логином `root` и полученным паролем. [Смените пароль]({{ gl.docs }}/user/profile/user_passwords/#change-your-password) и войдите повторно.


### Создайте проект и раннер {#create-runner}

{% note warning %}

Раннер с исполнителем `shell` выполняет команды из репозитория прямо на ВМ. Задания могут использовать [права сервисного аккаунта ВМ](../../compute/operations/vm-connect/auth-inside-vm.md). Предоставляйте доступ к проекту только доверенным пользователям.

{% endnote %}

1. На верхней панели нажмите ![plus](../../_assets/console-icons/plus.svg) **Create new** и выберите **New project/repository** → **Create blank project**.
1. В поле **Project name** введите `gitlab-test`. Выберите пространство имен для проекта, укажите видимость `Private` и включите **Initialize repository with a README**.
1. Нажмите **Create project**.
1. В меню проекта слева выберите ![gear](../../_assets/console-icons/gear.svg) **Settings** → **CI/CD**.
1. В блоке **Runners** нажмите **Expand**, затем **Create project runner**.
1. Выберите `Linux`. В блоке **Tags** оставьте поле **Tags** пустым и включите **Run untagged jobs**. Это позволит раннеру выполнять задания без тегов из примера ниже.
1. Нажмите **Create runner**. Скопируйте токен аутентификации раннера с префиксом `glrt-`. Он [отображается ограниченное время]({{ gl.docs }}/ci/runners/runners_scope/#create-a-project-runner-with-a-runner-authentication-token).


## Настройте раннер {#configure-runner}

Выполните следующие действия в сеансе SSH на ВМ `ci-tutorial-gitlab`:

1. Скачайте скрипт для подключения [репозитория {{ GLR }}]({{ gl.docs }}/runner/install/linux-repository/):

   ```bash
   curl -fsSL https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh -o runner-repo.sh
   ```

1. Проверьте содержимое скрипта и запустите его:

   ```bash
   sudo bash runner-repo.sh
   ```

1. Установите {{ GLR }} и пакет `python3-pytest` для запуска теста:

   ```bash
   sudo apt-get install -y gitlab-runner python3-pytest
   ```

1. Выполните команду, вставьте скопированный токен раннера и нажмите **Enter**. Ввод не отображается на экране.

   ```bash
   read -rs -p 'Runner token: ' RUNNER_TOKEN
   ```

1. Зарегистрируйте раннер:

   ```bash
   sudo gitlab-runner register --non-interactive \
     --url "https://gitlab.example.com" \
     --token "$RUNNER_TOKEN" \
     --executor shell \
     --description "gitlab test runner"
   ```

   Где:

   * `--non-interactive` — регистрация без дополнительных вопросов.
   * `--url` — адрес вашего сервера {{ GL }}.
   * `--token` — токен аутентификации раннера.
   * `--executor` — исполнитель заданий на ВМ.
   * `--description` — описание раннера.

1. Удалите токен из переменной:

   ```bash
   unset RUNNER_TOKEN
   ```

1. Скачайте скрипт установки {{ yandex-cloud }} CLI:

   ```bash
   curl -fsSL https://{{ s3-storage-host-cli }}{{ yc-install-path }} -o install.sh
   ```

1. Установите CLI в директорию `/opt/yc`:

   ```bash
   sudo bash install.sh -n -i /opt/yc
   ```

1. Создайте для пользователя `gitlab-runner` отдельный профиль CLI. Для аутентификации CLI [использует сервисный аккаунт](../../cli/operations/authentication/service-account.md#vm-auth-as-sa), привязанный к ВМ.

   ```bash
   sudo -u gitlab-runner -H /opt/yc/bin/yc config profile create ci-runner
   ```

1. В проекте {{ GL }} на странице ![gear](../../_assets/console-icons/gear.svg) **Settings** → **CI/CD** в блоке **Runners** убедитесь, что раннер перешел в статус `online`.


### Добавьте функциональный тест {#add-test}

1. Откройте корневую директорию репозитория `gitlab-test`. В строке навигации нажмите ![plus](../../_assets/console-icons/plus.svg) и выберите **New file**.
1. Задайте имя файла `test.py` и вставьте код теста:

   ```python
   import json
   import time
   from urllib.error import URLError
   from urllib.request import urlopen


   def test_reverse_words():
       with open("instance-creation.out", encoding="utf-8") as file:
           hostname = json.load(file)["fqdn"]

       url = f"http://{hostname}/test/?text=hello_world"
       deadline = time.monotonic() + 120
       while True:
           try:
               with urlopen(url, timeout=5) as response:
                   assert response.status == 200
                   assert response.read().decode("utf-8") == "dlrow_olleh"
                   return
           except (URLError, TimeoutError):
               if time.monotonic() >= deadline:
                   raise
               time.sleep(5)
   ```

   Тест получает [внутренний FQDN](../../compute/concepts/network.md#hostname) новой ВМ из файла `instance-creation.out` и отправляет HTTP-запрос. Пока ВМ загружается, тест повторяет запрос через каждые пять секунд в течение двух минут. Для успешного прохождения теста приложение должно вернуть код `200` и строку `dlrow_olleh`.

1. Нажмите **Commit changes**. Укажите сообщение коммита, выберите основную ветку проекта и еще раз нажмите **Commit changes**.


## Настройте CI {#configure-ci}

1. В корневой директории репозитория `gitlab-test` нажмите ![plus](../../_assets/console-icons/plus.svg) и выберите **New file**.
1. Задайте имя файла `.gitlab-ci.yml` и вставьте конфигурацию:

   ```yaml
   workflow:
     rules:
       - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

   stages:
     - build
     - test

   build:
     stage: build
     variables:
       snapshot_name: test-app-snap
       folder_id: "<идентификатор_каталога>"
       subnet_id: "<идентификатор_подсети>"
       zone: "<зона_доступности>"
       security_group_id: "<идентификатор_группы_безопасности>"
     script:
       - export instance_name="ci-tutorial-test-app-$CI_JOB_ID"
       - >-
         /opt/yc/bin/yc compute instance create
         --profile ci-runner
         --endpoint {{ api-host }}:443
         --format json
         --name "$instance_name"
         --folder-id "$folder_id"
         --zone "$zone"
         --platform standard-v3
         --network-interface "subnet-id=$subnet_id,nat-ip-version=ipv4,security-group-ids=$security_group_id"
         --create-boot-disk "name=$instance_name-boot,type=network-ssd,snapshot-name=$snapshot_name,auto-delete=true"
         --memory 2
         --cores 2
         --hostname "$instance_name" > instance-creation.out
     artifacts:
       paths:
         - instance-creation.out
       expire_in: 1 hour

   test_external:
     stage: test
     script:
       - python3 -m pytest test.py --junitxml=report.xml
     artifacts:
       reports:
         junit: report.xml
       expire_in: 1 hour
   ```

1. В блоке `variables` укажите параметры снимка, каталога и сети:

   * `snapshot_name` — имя [снимка загрузочного диска](#create-snapshot). Если вы использовали имя `test-app-snap`, оставьте значение без изменений.
   * `folder_id` — [идентификатор каталога](#before-you-begin) со снимком.
   * `subnet_id` — идентификатор подсети, к которой подключена ВМ с раннером.
   * `zone` — зона доступности этой подсети.
   * `security_group_id` — идентификатор группы безопасности `ci-app-sg`. Она разрешает раннеру подключаться к приложению на TCP-порт `80`.

1. Нажмите **Commit changes**. Укажите сообщение коммита и подтвердите изменения в основной ветке проекта.

После коммита {{ GL }} запустит два задания:

1. `build` создаст ВМ с двумя vCPU и 2 ГБ оперативной памяти. Размер загрузочного диска CLI определит по снимку. Информацию о ВМ задание сохранит в артефакте `instance-creation.out`.
1. `test_external` скачает артефакт, проверит ответ приложения и передаст отчет о тестировании в {{ GL }}.


## Проверьте работу приложения на виртуальной машине, созданной с помощью CI {#test-new-vm}

1. В меню проекта {{ GL }} выберите **Build** → **Pipelines**. Откройте пайплайн для последнего коммита и убедитесь, что оба задания завершились со статусом `Passed`.
1. В [консоли управления]({{ link-console-main }}) выберите тестовый каталог и [перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. Откройте ВМ с именем вида `ci-tutorial-test-app-12345`, где `12345` — идентификатор задания `build`. Скопируйте публичный IP-адрес ВМ.
1. Откройте в браузере адрес `http://<публичный_ip-адрес_вм>/test/?text=hello_world`. Убедитесь, что приложение вернуло `dlrow_olleh`.


## Удалите созданные ресурсы {#clear-out}

Если ресурсы больше не нужны:

1. Удалите A-запись для {{ GL }} у своего DNS-провайдера. Если используете {{ dns-name }}, следуйте [инструкции](../../dns/operations/resource-record-delete.md).
1. [Удалите ВМ](../../compute/operations/vm-control/vm-delete.md) `ci-tutorial-gitlab`, `ci-tutorial-test-app` и все ВМ, созданные заданиями `build`, вместе с их загрузочными дисками. Проверьте, остались ли ВМ после неудачных запусков пайплайна.
1. [Удалите снимок диска](../../compute/operations/snapshot-control/delete.md) `test-app-snap`.
1. [Удалите сервисный аккаунт](../../iam/operations/sa/delete.md) `ci-runner`.
1. [Удалите группы безопасности](../../vpc/operations/security-group-delete.md) `ci-app-sg` и `ci-gitlab-sg`. Если вы создали для тестирования отдельную сеть, удалите ее [подсети](../../vpc/operations/subnet-delete.md), а затем [сеть](../../vpc/operations/network-delete.md).
