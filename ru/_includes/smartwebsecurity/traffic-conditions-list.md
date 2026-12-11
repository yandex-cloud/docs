* `{{ ui-key.yacloud.component.condition-column.condition_name-ip-range }}` — IP-адрес, диапазон адресов, регион адресов или [список адресов](../../smartwebsecurity/concepts/lists.md);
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