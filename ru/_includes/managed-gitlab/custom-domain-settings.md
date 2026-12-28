1. В поле **{{ ui-key.yacloud.gitlab.field_certificate }}** выберите [подготовленный сертификат](../../managed-gitlab/operations/instance/custom-domain.md#before-you-begin).
1. В поле **{{ ui-key.yacloud.gitlab.label_service-account }}** выберите аккаунт с ролью [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) на этот сертификат в {{ certificate-manager-name }}.

   Чтобы создать сервисный аккаунт, в выпадающем списке нажмите **{{ ui-key.yacloud.common.create }}**, [укажите имя и завершите создание](../../iam/operations/sa/create.md#create-sa).

   Если у аккаунта нет доступа к сертификату, нажмите **{{ ui-key.yacloud.shared.iam.action_assign-roles_8vkmR }}**. Консоль назначит роль на выбранный сертификат и повторно проверит доступ. Выдавать роль на весь каталог не нужно.

1. В поле **{{ ui-key.yacloud.gitlab.field_external-url }}** введите имя своего домена, например `git.example.com`, без `https://`, порта, пути и точки в конце.

   Вы также можете выбрать имя из списка **{{ ui-key.yacloud.gitlab.context_certificate-domains }}** под полем. Если в сертификате несколько доменов, нажмите на счетчик рядом с первым именем, например **+1**, чтобы увидеть остальные. Если в сертификате указана маска `*.example.com`, введите полное имя поддомена вручную.
