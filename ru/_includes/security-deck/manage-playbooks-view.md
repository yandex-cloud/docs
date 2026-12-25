{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![books](../../_assets/console-icons/books.svg) **{{ ui-key.yacloud_org.security-center.label_playbooks }}**.

      Откроется список доступных в [организации](../../organization/concepts/organization.md) плейбуков. Для каждого плейбука в списке отображаются следующие сведения:

      * **{{ ui-key.yacloud_org.security.playbooks.playbooks.caption_title_2JuMx }}**.
      * **{{ ui-key.yacloud_org.security.playbooks.playbooks.caption_vendor_2etdj }}** — тип плейбука: `{{ ui-key.yacloud_org.security.playbooks.playbooks.label_expertise_vendor_hztLH }}` — вендорский плейбук, `Моя организация` — пользовательский плейбук.
      * **{{ ui-key.yacloud_org.security.playbooks.playbooks.caption_version_cSAea }}** — версия плейбука.
      * **{{ ui-key.yacloud_org.security.playbooks.playbooks.caption_filter_f1VPF }}** — условие, при котором плейбук срабатывает на алерт: тип события безопасности, идентификатор правила и т.п.
      * **{{ ui-key.yacloud_org.security.playbooks.playbooks.caption_status_mKr5Z }}** — статус плейбука.
      * **{{ ui-key.yacloud_org.security.playbooks.playbooks.caption_created_at_orPPq }}** — дата и время создания плейбука.
      * **{{ ui-key.yacloud_org.security.playbooks.playbooks.caption_modified_at_tBseq }}** — дата и время последнего изменения плейбука.

  1. Чтобы быстрее найти нужный плейбук, воспользуйтесь фильтрами и поиском в верхней части экрана:

      * **{{ ui-key.yacloud_org.security.playbooks.playbooks.caption_vendor_2etdj }}** — выберите тип плейбуков. По умолчанию — все типы.
      * **{{ ui-key.yacloud_org.security.playbooks.PlaybookListFilters.search_placeholder_8dFfn }}** — начните вводить текст, чтобы найти плейбуки.
      * **{{ ui-key.yacloud_org.security.playbooks.PlaybookListFilters.status_placeholder_fsbu2 }}** — выберите статус плейбуков. По умолчанию — все статусы.

{% endlist %}