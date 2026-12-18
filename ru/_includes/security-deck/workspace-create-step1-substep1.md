В блоке **{{ ui-key.yacloud_org.security.workspaces.WorkspaceGeneralParamsForm.alert_sink_title_pvDBG }}** выберите нужный [приемник алертов](../../security-deck/concepts/workspace.md#alert-sinks), в который будут выгружаться все [алерты](../../security-deck/concepts/alerts.md), сгенерированные в окружении.

{% note tip %}

Вы можете пропустить создание приемника алертов. Для этого нажмите **{{ ui-key.yacloud_org.security.workspaces.WorkspaceOnboardingForm.createAndContinue_1yfFr }}**.
Приемник с именем `default` будет создан автоматически.

{% endnote %}

При необходимости создайте новый приемник алертов. Для этого нажмите кнопку **{{ ui-key.yacloud_org.security-center.alerts.sink.action_create }}**. В открывшемся окне укажите имя и параметры приемника и нажмите **{{ ui-key.yacloud_org.common.create }}**.