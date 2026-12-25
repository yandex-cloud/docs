{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![books](../../_assets/console-icons/books.svg) **{{ ui-key.yacloud_org.security-center.label_playbooks }}**.
  1. В открывшемся списке в строке с нужным активным плейбуком нажмите значок ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите ![circle-xmark](../../_assets/console-icons/circle-xmark.svg) **{{ ui-key.yacloud_org.security.playbooks.usePlaybookActions.action_disable_arRPQ }}**.
  1. В открывшемся окне подтвердите выключение плейбука.

{% endlist %}

После выключения плейбук перестанет добавляться в новые алерты. При этом в существующих алертах этот плейбук останется.