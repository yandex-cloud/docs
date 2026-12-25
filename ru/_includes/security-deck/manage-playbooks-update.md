{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![books](../../_assets/console-icons/books.svg) **{{ ui-key.yacloud_org.security-center.label_playbooks }}**.
  1. В строке с нужным плейбуком нажмите значок ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. Измените параметры плейбука.
  1. Сохраните изменения.

      Если плейбук опубликован, изменения сохранятся как черновик. Чтобы применить изменения к новым алертам, опубликуйте плейбук. При повторной публикации номер версии увеличится, а текст рекомендаций в уже созданных алертах не изменится.

{% endlist %}