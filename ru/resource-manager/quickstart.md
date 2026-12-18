---
alternate:
  - href: ru/resource-manager/quickstart.md
    type: text/markdown
    title: Markdown version
---
# Как начать работать с {{ resmgr-full-name }}

При регистрации в {{ yandex-cloud }} для пользователя будет создано _облако_ — отдельное рабочее пространство, для которого этот пользователь будет назначен владельцем. В облаке будет создан каталог `default` и сеть `default`.

Владелец может создавать в этом облаке новые каталоги и ресурсы, а также управлять правами доступа к ним.

1. Чтобы создать каталог в облаке:

    {% include [create-folder](../_includes/create-folder.md) %}

1. Предоставьте пользователю доступ к созданному каталогу:

    1. В [консоли управления]({{ link-console-main }}) на панели сверху нажмите ![image](../_assets/console-icons/layout-side-content-left.svg) или ![image](../_assets/console-icons/chevron-down.svg) и выберите каталог.
    1. Перейдите на вкладку ![persons-lock](../_assets/console-icons/persons-lock.svg) **{{ ui-key.yacloud.common.resource-acl.label_access-bindings }}**.
    1. Нажмите кнопку ![lock](../_assets/console-icons/lock-open.svg) **{{ ui-key.yacloud.common.resource-acl.button_configure-access }}**.
    1. В открывшемся окне выберите раздел **{{ ui-key.yacloud_components.acl.label.user-accounts }}**.
    1. Выберите пользователя из списка или воспользуйтесь поиском по пользователям.
    1. Нажмите кнопку ![image](../_assets/console-icons/plus.svg) **{{ ui-key.yacloud_components.acl.button.add-role }}**.
    1. Выберите роль `resource-manager.editor`. Эта роль позволяет читать информацию о каталоге, в том числе список прав доступа, редактировать и удалить каталог.
    1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

{% note info %}

Подробнее об управлении ролями читайте в разделе [Роли](../iam/concepts/access-control/roles.md).

{% endnote %}

#### Что дальше {#what-is-next}

* [Назначьте роли на каталог](operations/folder/set-access-bindings.md).
* [Назначьте роли на облако](operations/cloud/set-access-bindings.md).
* [Создайте новое облако](operations/cloud/create.md).