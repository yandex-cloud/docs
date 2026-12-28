1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать [инстанс {{ GL }}](../../managed-gitlab/concepts/index.md#instance).
1. [Перейдите]({{ link-console-main }}/link/managed-gitlab) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-gitlab }}**.
1. Нажмите кнопку **{{ ui-key.yacloud.gitlab.button_create-instance }}**.
1. В верхней части страницы:

   1. Введите имя инстанса. Оно должно быть уникальным в рамках {{ yandex-cloud }}.

      {% include [name-format](../name-format.md) %}

   1. (Опционально) Введите описание инстанса.
   1. (Опционально) Добавьте [метки](../../resource-manager/concepts/labels.md) для разделения инстансов на логические группы.
   1. (Опционально) Установите защиту инстанса от случайного удаления пользователем.

1. В блоке **{{ ui-key.yacloud.gitlab.label_configuration-section }}**:

   1. Выберите [тип инстанса](../../managed-gitlab/concepts/index.md#config). После создания инстанса можно [изменить его тип](../../managed-gitlab/operations/instance/instance-update.md) на более производительный.
   1. Укажите [зону доступности](../../overview/concepts/geo-scope.md). После создания инстанса изменить его зону доступности невозможно.
   1. Укажите [подсеть](../../vpc/concepts/network.md#subnet), в которой будет размещен инстанс. Технические ограничения {{ yandex-cloud }} временно не позволяют выбрать подсеть с диапазоном адресов `192.168.0.0/24`.
   1. Выберите [группу безопасности](../../vpc/concepts/security-groups.md) или создайте новую:

      1. Нажмите кнопку **{{ ui-key.yacloud.component.network-subnet-select.button_create-security-group }}**.
      1. Введите имя и описание группы безопасности. Правила для группы безопасности вы сможете добавить позже в сервисе **{{ vpc-name }}**.
      1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

      {% include [sg-notes](sg-notes.md) %}

   1. Выберите размер [диска](../../compute/concepts/disk.md). После создания инстанса размер его диска [можно увеличить](../../managed-gitlab/operations/instance/instance-update.md).
   1. Настройте [домен и сертификат](../../managed-gitlab/concepts/domains-and-certificates.md) инстанса:

      * Для стандартного домена в поле **{{ ui-key.yacloud.gitlab.field_certificate }}** оставьте значение `{{ ui-key.yacloud.gitlab.field_certificate-placeholder }}`. В поле **{{ ui-key.yacloud.gitlab.field_domain-prefix }}** введите только первую часть имени. Например, для `my-instance.gitlab.yandexcloud.net` укажите `my-instance`.

      * Чтобы [подключить свой домен](../../managed-gitlab/operations/instance/custom-domain.md#configure), выберите сертификат и сервисный аккаунт с ролью [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) на этот сертификат в {{ certificate-manager-name }}. Укажите внешний домен из сертификата. В поле **{{ ui-key.yacloud.gitlab.field_internal-domain }}** введите первую часть стандартного имени инстанса. Если вы используете [{{ GL }} Pages](../../managed-gitlab/concepts/domains-and-certificates.md#pages), укажите также домен сайтов.

      К первой части стандартного имени в обоих случаях применяются одни и те же требования:

      {% include [domain-name-format](domain-name-format.md) %}

   1. (Опционально) Включите [правила ревью кода](../../managed-gitlab/concepts/approval-rules.md). Для этого выберите подходящую конфигурацию правил ревью.

      {% include [note-approval-rules-pricing](note-approval-rules-pricing.md) %}

1. В блоке **{{ ui-key.yacloud.gitlab.label_backup-section }}** задайте срок хранения автоматических резервных копий в днях и выберите время начала резервного копирования.
1. В блоке **{{ ui-key.yacloud.gitlab.label_admin-section }}** укажите:
   * **{{ ui-key.yacloud.gitlab.field_admin-email }}** — адрес электронной почты администратора инстанса {{ GL }}. На этот адрес придет письмо со ссылкой для создания пароля.
   * **{{ ui-key.yacloud.gitlab.field_admin-login }}** — логин администратора.
1. (Опционально) В блоке **{{ ui-key.yacloud.gitlab.components.InstanceForm.SourceCraftIntegrationSection.section_title }}** включите опцию **{{ ui-key.yacloud.gitlab.components.InstanceForm.SourceCraftIntegrationSection.field_enable }}**, чтобы настроить [интеграцию с {{ src-name }} Security](../../managed-gitlab/concepts/sourcecraft-security.md).

   {% include [sourcecraft-security-instance-note](sourcecraft-security-instance-note.md) %}

1. (Опционально) В блоке **{{ ui-key.yacloud.gitlab.label_additional-section }}** включите удаление образов без тегов. Настройка влияет на свободное место на диске инстанса.
1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.
1. Дождитесь успешного завершения операции и перехода инстанса в статус **Running**.
