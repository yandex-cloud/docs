{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![books](../../_assets/console-icons/books.svg) **{{ ui-key.yacloud_org.security-center.label_playbooks }}**.
  1. В строке с нужным плейбуком нажмите значок ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../_assets/console-icons/trash-bin.svg) **Удалить**.
  1. Подтвердите удаление.

      После удаления плейбук перестанет добавляться в новые алерты и не будет отображаться в списке. Рекомендации, которые уже добавлены в карточки алертов, останутся в истории.

{% endlist %}