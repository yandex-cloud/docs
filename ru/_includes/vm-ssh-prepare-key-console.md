1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет [создана](../compute/operations/vm-create/create-linux-vm.md) ВМ.
1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. На панели слева выберите ![image](../_assets/console-icons/server.svg) **{{ ui-key.yacloud.compute.instances_jsoza }}**.
1. Нажмите **{{ ui-key.yacloud.compute.instances.button_create }}**.
1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_access }}** нажмите **{{ ui-key.yacloud.components.ssh-key-select-field.button_add-ssh-key }}**.
1. В открывшемся окне выберите `{{ ui-key.yacloud_components.ssh-key-add-dialog.value_radio-generate }}` и нажмите **{{ ui-key.yacloud.common.add }}**.

    {% include [where-generated-keys](./compute/create/where-generated-keys.md) %}

    {% include [ssh-add-to-org-profile](./compute/create/ssh-add-to-org-profile.md) %}

{% cut "Предупреждение UNPROTECTED PRIVATE KEY FILE" %}
    
В Unix-подобных системах после распаковки закрытого ключа в папку `.ssh` ему назначаются слишком высокие права. Из-за этого при подключении к ВМ возникает предупреждение `UNPROTECTED PRIVATE KEY FILE`. Чтобы сократить права, выполните команду:

```bash
chmod 600 <путь_к_файлу_закрытого_ключа>
```
    
{% endcut %}
    
    