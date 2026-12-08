Отключите [интеграцию группы ВМ с {{ alb-name }}](../../../compute/concepts/instance-groups/balancers.md#settings-alb):

1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится группа ВМ.
1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. На панели слева выберите ![image](../../../_assets/console-icons/layers-3-diagonal.svg) **{{ ui-key.yacloud.compute.instance-groups_hx3kX }}**.
1. Выберите группу ВМ и нажмите **{{ ui-key.yacloud.common.edit }}**.
1. В блоке **{{ ui-key.yacloud.compute.groups.create.section_alb }}** отключите опцию **{{ ui-key.yacloud.compute.groups.create.field_target-group-attached }}**.
1. Нажмите **{{ ui-key.yacloud.compute.groups.create.button_edit }}**.

Дождитесь завершения обновления группы ВМ и автоматического удаления ее целевой группы {{ alb-name }}. Не удаляйте эту целевую группу вручную.
