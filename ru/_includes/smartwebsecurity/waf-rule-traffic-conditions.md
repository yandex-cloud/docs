В блоке **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}** определите трафик, для анализа которого будет использоваться правило:
* `{{ ui-key.yacloud.component.condition-column.condition_full-trafic }}` — правило будет использоваться для анализа всего трафика.
* `При условии` — правило будет использоваться для анализа трафика, заданного в поле **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}**:
    * `{{ ui-key.yacloud.component.condition-column.condition_name-ip-range }}` — IP-адрес, диапазон адресов или регион IP-адресов;
    * `{{ ui-key.yacloud.component.condition-column.condition_name-header }}` — строка в заголовке HTTP;
    * `{{ ui-key.yacloud.component.condition-column.condition_name-requestUri }}` — путь запроса;
    * `{{ ui-key.yacloud.component.condition-column.condition_name-host }}` — домен, на который пришел запрос;
    * `{{ ui-key.yacloud.component.condition-column.condition_name-httpMethod }}` — метод запроса;
    * `{{ ui-key.yacloud.component.condition-column.condition_name-cookie }}` — строка в заголовке cookie.
    * `Запрос к статическому ресурсу` — запросы к статическим ресурсам (`Да`) или к другим ресурсам (`Нет`).
    * `Bot name` — имена легитимных ботов, принадлежащих различным компаниям и сервисам.
    * `Bot category` — категории верифицированных ботов по их назначению или характеру действий.
    * `Verified bot` — фильтрация по признаку верификации бота (`Да` или `Нет`).
    * `Bot score` — фильтрация по уровню роботизированности запроса: от `0` (самый низкий уровень, человек) до `100` (самый высокий уровень, бот).
    * `FingerPrint` — [отпечаток](../../smartwebsecurity/concepts/botes.md#fingerprint) SSL/TLS‑соединения.

    Вы можете задать несколько условий одного типа. Для этого в поле **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** выберите все необходимые типы условий.

    Вы также можете задать одновременно несколько условий одного типа. Для этого в секции с нужным условием нажмите кнопку ![plus-sign](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.component.condition-column.condition_and }}** или ![plus-sign](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.component.condition-column.condition_or }}**.

    Чтобы удалить условие, нажмите ![options](../../_assets/console-icons/trash-bin.svg).