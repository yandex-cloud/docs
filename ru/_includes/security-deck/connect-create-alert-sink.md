{% note info %}

Для создания приемника алертов у вас должна быть роль [security-deck.admin](../../security-deck/security/index.md#security-deck-admin) или одна из ролей [resource-manager.admin](../../iam/roles-reference.md#resource-manager-admin), [resource-manager.editor](../../iam/roles-reference.md#resource-manager-editor) на каталог или облако.

{% endnote %}

1. [Создайте](../../resource-manager/operations/folder/create.md) отдельный каталог в выбранном облаке.
1. [Назначьте](../../iam/operations/roles/grant.md) роль `editor` на этот каталог только аналитикам центра мониторинга и реагирования на инциденты информационной безопасности ([SOC](../../security/standarts.md#incident-resp), Security Operations Center) и сотрудникам службы безопасности.
1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
1. На панели слева выберите ![alerts](../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![list-check](../../_assets/security-deck/alert-sinks.svg) **Приёмники**.
1. Чтобы создать приемник алертов, нажмите **{{ ui-key.yacloud_org.security-center.alerts.sink.action_create }}**.
1. В открывшемся окне:
   * Введите имя приемника и при необходимости описание.
   * В поле **{{ ui-key.yacloud.common.folder }}** выберите созданный ранее каталог.
   * Нажмите **{{ ui-key.yacloud_org.security-center.alerts.sink.action_create }}**.
1. Сохраните идентификатор созданного приемника — он понадобится на следующем шаге.