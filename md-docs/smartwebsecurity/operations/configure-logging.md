[Документация Yandex Cloud](../../index.md) > [Yandex Smart Web Security](../index.md) > [Пошаговые инструкции](index.md) > Настроить логи через Smart Web Security

# Настроить логирование через Smart Web Security

Логи профиля безопасности содержат подробные результаты проверки запросов правилами профиля, WAF и ARL. Можно выбирать типы правил и вердикты для записи. Логи прокси-сервера содержат HTTP-запросы его балансировщика с результатами проверки Smart Web Security, как и при [логировании через Application Load Balancer](configure-logging-alb.md).

Для записи логов Smart Web Security используются:

* [Monium Logs](../../monium/logs/quickstart-resources.md) — для логов профилей безопасности, прокси-серверов и L7-балансировщиков Application Load Balancer. Логи содержат информацию об HTTP-запросах и сработавших правилах, включая WAF и ARL.
* [Audit Trails](../../audit-trails/index.md) — для сбора аудитных событий Smart Web Security. Это записи о событиях безопасности и действиях с ресурсами.

## Логи аудита {#audit-events}

В Audit Trails есть два типа событий:

* [Уровня конфигурации](../at-ref.md#control-plane-events) — действия, связанные с конфигурированием ресурсов Yandex Cloud. Например, создание или удаление профиля безопасности.
* [Уровня сервисов](../at-ref.md#data-plane-events) — действия, которые происходят с ресурсами внутри сервисов Yandex Cloud. Например, срабатывание правила из профиля WAF.

Записывать события можно в бакет Object Storage, проект Monium или поток данных Data Streams.

## Логи HTTP-запросов и применения правил {#requests-logging}

Логи HTTP-запросов можно записывать в Monium Logs через профиль безопасности Smart Web Security, прокси-сервер или L7-балансировщик Application Load Balancer. Логирование через профиль безопасности предоставляет больше возможностей для анализа сработавших правил.

Логи поступают в [проект каталога](*monium-folder-project), в котором находится соответствующий ресурс.

Логи профилей безопасности и прокси-серверов доступны в интерфейсах Smart Web Security и Monium. [Посмотреть логи L7-балансировщика](../../application-load-balancer/operations/application-load-balancer-get-logs.md) можно на вкладке **Логи** в Application Load Balancer или в интерфейсе Monium.

Анализ логов позволяет настраивать и отслеживать работу Smart Web Security:

* Тестировать работу правил безопасности, WAF и ARL в режиме **Только логирование** (dry run). В этом режиме запросы пользователей не блокируются, но в логи записывается информация о срабатывании правил.
* Просматривать количество заблокированных и пропущенных запросов, оценивать и корректировать работу правил.
* Просматривать подробную информацию о запросе, выявлять ложноположительные срабатывания.

В некоторых случаях сервис может блокировать трафик при атаках. В логах для таких блокировок будет указана отметка [сервисного правила](../concepts/rules.md#service-rule): `sws_service_rule`.

## Работа с логами {#configure-logging}

Чтобы начать работать с логами Smart Web Security:

1. [Включите и настройте запись логов](#enable-logging).
1. [Посмотрите и отфильтруйте логи](#view-logs).

### Включить логирование {#enable-logging}

Включить логирование можно при создании [профиля безопасности](profile-create.md) или [прокси-сервера](proxy-create.md), а также при их редактировании.

Запись и хранение логов в Monium Logs [тарифицируются](../../monium/pricing.md).

{% note info %}

Для настройки логирования нужна роль [smart-web-security.editor](../security/index.md#smart-web-security-editor) на [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder) с профилем безопасности или прокси-сервером.

{% endnote %}

{% list tabs group=sws-log-source %}

- Профиль безопасности {#security-profile}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится профиль Smart Web Security.
  1. [Перейдите](https://console.yandex.cloud/link/smartwebsecurity) в сервис **Smart Web Security**.
  1. На панели слева выберите ![image](../../_assets/smartwebsecurity/profiles.svg) **Профили безопасности**.
  1. В строке с нужным профилем нажмите ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. Включите **Запись логов**.
  1. В поле **Записывать логи в** выберите **Monium**.
  1. Настройте фильтры логов:

     1. В блоке **Логировать запросы для правил** выберите типы правил:
     
        * **Базовые правила**.
        * **Smart Protection**.
        * **Web Application Firewall**.
        * **Advanced Rate Limiter**.
     
     1. В блоке **Логировать запросы с вердиктом** выберите вердикты:
     
        * **Разрешено (ALLOW)**.
        * **Заблокировано (DENY)**.
        * **Направлено на проверку** — **CAPTCHA** или **JS-проверка**.
     
     1. Для запросов с вердиктом `ALLOW` укажите долю пропускаемых логов в поле **Сколько не записывать логов с вердиктом ALLOW**: `0%` — записывать все, `100%` — не записывать.

  1. Нажмите **Сохранить**.

  Чтобы отключить логирование, выключите **Запись логов** в той же форме и сохраните изменения.

- Прокси-сервер {#proxy-server}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог с прокси-сервером.
  1. [Перейдите](https://console.yandex.cloud/link/smartwebsecurity) в сервис **Smart Web Security**.
  1. На панели слева выберите ![image](../../_assets/smartwebsecurity/domain-protection-icon.svg) **Защита доменов**.
  1. Откройте страницу прокси-сервера и вверху нажмите ![pencil](../../_assets/console-icons/pencil.svg) **Редактировать**.

     Чтобы открыть форму редактирования из списка прокси-серверов, в строке с нужным сервером нажмите ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите **Редактировать**.

  1. Включите **Запись логов**.
  1. (Опционально) Чтобы уменьшить объем логов, создайте правило отбрасывания:

      1. Нажмите **Добавить правило** в блоке **Правила отбрасывания логов**.
      1. Выберите **HTTP-коды** или **Классы HTTP-кодов**, для которых нужно сократить запись логов.
      1. Укажите **Долю отбрасываемых логов** для выбранных кодов: от `0%` (сохранять все подходящие записи) до `100%` (отбрасывать все подходящие записи).

      Для других HTTP-кодов добавьте отдельные правила.

  1. Нажмите **Сохранить**.

  Чтобы отключить логирование, выключите **Запись логов** в той же форме и сохраните изменения.

- Аудитные события {#audit-trails}

  Настройте запись событий Smart Web Security через Audit Trails в [бакет](../../storage/concepts/bucket.md) Object Storage. Перед созданием трейла [подготовьте бакет и сервисный аккаунт](../../audit-trails/operations/create-trail.md#before-you-begin).

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится профиль Smart Web Security.
  1. [Перейдите](https://console.yandex.cloud/link/audit-trails) в сервис **Audit Trails**.
  1. Нажмите **Создать трейл**.
  1. В поле **Приёмник логов** выберите **Object Storage**.
  1. В поле **Бакет** выберите подготовленный бакет.
  1. Отключите **Сбор логов с управляющего слоя**.
  1. В блоке **Сбор логов со слоя данных** очистите список и выберите сервис **Smart Web Security**.
  1. В блоке **Сервисный аккаунт** выберите подготовленный аккаунт с ролями [storage.uploader](../../storage/security/index.md#storage-uploader) на бакет и [audit-trails.viewer](../../audit-trails/security/index.md#at-viewer) на каталог с профилем безопасности.
  1. В блоке **Общая информация** введите имя трейла, например `trail-sws`.
  1. Нажмите **Создать**.

  Трейл настроен на сбор событий Smart Web Security уровня сервисов в текущем каталоге. События уровня конфигурации записываться не будут.

  Другие способы включения записи событий описаны в разделе [Создание трейла для загрузки аудитных логов](../../audit-trails/operations/create-trail.md).

  События `WafMatchedRule`, `WafMatchedExclusionRule` и `ArlMatchedRequest` формируются при соответствующих срабатываниях независимо от настроек логирования профиля.

  Чтобы передавать подробные события `SWSMatchedRequest` в Audit Trails, включите логирование в профиле и выберите выход `AUDIT_TRAILS`:

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится профиль Smart Web Security.
  1. [Перейдите](https://console.yandex.cloud/link/smartwebsecurity) в сервис **Smart Web Security**.
  1. На панели слева выберите ![image](../../_assets/smartwebsecurity/profiles.svg) **Профили безопасности**.
  1. В строке с нужным профилем безопасности нажмите ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. Включите **Запись логов**.
  1. В поле **Записывать логи в** выберите **Audit Trails**.
  1. Настройте фильтры логов:

     1. В блоке **Логировать запросы для правил** выберите типы правил:
     
        * **Базовые правила**.
        * **Smart Protection**.
        * **Web Application Firewall**.
        * **Advanced Rate Limiter**.
     
     1. В блоке **Логировать запросы с вердиктом** выберите вердикты:
     
        * **Разрешено (ALLOW)**.
        * **Заблокировано (DENY)**.
        * **Направлено на проверку** — **CAPTCHA** или **JS-проверка**.
     
     1. Для запросов с вердиктом `ALLOW` укажите долю пропускаемых логов в поле **Сколько не записывать логов с вердиктом ALLOW**: `0%` — записывать все, `100%` — не записывать.

  1. Нажмите **Сохранить**.

  Таким образом можно настроить передачу событий `SWSMatchedRequest` только из отдельных профилей безопасности или только по отдельным правилам и вердиктам.

{% endlist %}

### Просмотреть логи {#view-logs}

{% list tabs group=instructions %}

- Интерфейс Smart Web Security {#console}

  Для просмотра логов нужна роль [monium.logs.reader](../../monium/security/index.md#monium-logs-reader) на каталог с профилем безопасности или прокси-сервером.

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог с профилем безопасности или прокси-сервером.
  1. [Перейдите](https://console.yandex.cloud/link/smartwebsecurity) в сервис **Smart Web Security**.
  1. Откройте логи нужного ресурса:

     * **Профиль безопасности** — на панели слева выберите ![receipt](../../_assets/console-icons/receipt.svg) **Логи**. В поле **Профиль безопасности** выберите нужный профиль. По умолчанию отображаются логи всех профилей каталога.
     * **Прокси-сервер** — на панели слева выберите ![image](../../_assets/smartwebsecurity/domain-protection-icon.svg) **Защита доменов**, откройте нужный прокси-сервер и перейдите на вкладку **Логи**.

     В запросе уже заданы метки `project` и `service`. Для прокси-сервера также задана метка `resource_id` с идентификатором его балансировщика.

  1. Задайте период поиска логов.
  1. При необходимости добавьте условия фильтрации в строке запроса.

     Для ввода запроса в текстовом режиме нажмите ![code](../../_assets/console-icons/code.svg) и используйте [язык запросов Monium](../../monium/logs/query.md). Сохраните метки, выбранные по умолчанию.

  1. Нажмите **Выполнить запрос**. Чтобы посмотреть содержимое записи, разверните ее.

  Чтобы продолжить работу с логами прокси-сервера в Monium, на вкладке **Логи** нажмите **Открыть в Monium** над строкой запроса.

- Monium {#monium}

  Для просмотра логов нужна роль [monium.logs.reader](../../monium/security/index.md#monium-logs-reader) на каталог с профилем безопасности или прокси-сервером.

  1. Откройте [Monium](https://monium.yandex.cloud).
  1. На панели слева выберите ![compass](../../_assets/console-icons/compass.svg) **Обзор** → **Логи**.
  1. Задайте период поиска логов.
  1. В строке запроса для метки `project` выберите [проект каталога](*monium-folder-project) с профилем безопасности или прокси-сервером.
  1. Выберите значение метки `service` в зависимости от типа логов. Чтобы просмотреть логи конкретного ресурса, добавьте фильтр:

     #|
     || **Тип логов** | **Значение `service`** | **Фильтр для ресурса** ||
     || Профиль безопасности | `__smartwebsecurity__` | `security_profile_id` — [идентификатор профиля безопасности](profile-get.md). ||
     || Прокси-сервер | `__application-load-balancer__` | `resource_id` — идентификатор балансировщика прокси-сервера. ||
     |#

     Для прокси-сервера откройте его страницу в консоли Smart Web Security и на вкладке **Обзор** скопируйте **Идентификатор** из блока **Балансировщик нагрузки**.

     Запрос можно составить в режиме токенов или ввести на [языке запросов Monium](../../monium/logs/query.md). Для ввода запроса в текстовом режиме нажмите ![code](../../_assets/console-icons/code.svg).

  1. Нажмите **Выполнить запрос**. Чтобы посмотреть содержимое записи, разверните ее.

  Подробнее о работе с логами — в разделе [«Поиск и анализ логов»](../../monium/logs/logs-explorer.md).

- Audit Trails {#at}

  Для просмотра логов нужна роль [storage.viewer](../../storage/security/index.md#storage-viewer) на бакет.

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог с бакетом.
  1. [Перейдите](https://console.yandex.cloud/link/storage) в сервис **Object Storage**.
  1. Выберите бакет, указанный в настройках трейла.
  1. На вкладке **Объекты** найдите файлы за нужную дату. [Путь к файлу](../../audit-trails/concepts/format-data-plane.md#log-file-name) содержит идентификатор трейла и дату записи.
  1. [Скачайте](../../storage/operations/objects/download.md) нужный JSON-файл и откройте его в текстовом редакторе.

  Каждый файл содержит массив событий. Чтобы найти определенное [событие Smart Web Security](../at-ref.md#data-plane-events), ищите значение поля `event_type` в формате `yandex.cloud.audit.smartwebsecurity.<имя_события>`.

{% endlist %}

## Примеры фильтров для логов профилей безопасности {#filtration}

Примеры подходят для поиска логов профиля безопасности в интерфейсах Smart Web Security и Monium. Введите запрос в текстовом режиме на [языке запросов Monium](../../monium/logs/query.md). Укажите идентификаторы каталога и профиля безопасности. Метки указываются без префикса `labels.`, а поля метаинформации — с префиксом `meta.`. Поля описаны в разделе [Логирование](../concepts/logging.md).

В [логах прокси-сервера](configure-logging-alb.md#dry-run-filters) проверяйте поле `meta.smartwebsecurity.dry_run_matched_rule.dry_run`: тестовый вердикт может быть `ALLOW`, а блок может присутствовать и при значении `false`.

Поля `meta.dry_run_matched_rule_*` записываются для тестовых вердиктов `DENY`, `CAPTCHA`, `JS_CHALLENGE` и `COOKIE_CHALLENGE`. При тестовом `ALLOW` эти поля отсутствуют, хотя запись о запросе может присутствовать. Итоговый `ALLOW` может сочетаться с тестовым `DENY`.

### Фильтры для активных правил {#active-rule-filters}

Ниже приведены примеры запросов:

* Запросы, заблокированные базовыми правилами с определенными [условиями](../concepts/conditions.md):

  ```text
  {
    project="folder__<идентификатор_каталога>",
    service="__smartwebsecurity__",
    security_profile_id="<идентификатор_профиля>",
    module_type="RULE_CONDITION",
    meta.matched_rule_verdict="DENY"
  }
  ```

* Запросы, направленные на капчу правилами [Smart Protection](../concepts/rules.md#smart-protection-rules):

  ```text
  {
    project="folder__<идентификатор_каталога>",
    service="__smartwebsecurity__",
    security_profile_id="<идентификатор_профиля>",
    module_type="SMART_PROTECTION",
    meta.matched_rule_verdict="CAPTCHA"
  }
  ```

* Запросы, направленные на JS-проверку правилами Smart Protection:

  ```text
  {
    project="folder__<идентификатор_каталога>",
    service="__smartwebsecurity__",
    security_profile_id="<идентификатор_профиля>",
    module_type="SMART_PROTECTION",
    meta.matched_rule_verdict="JS_CHALLENGE"
  }
  ```

* Запросы, заблокированные правилами [WAF](../concepts/waf.md):

  ```text
  {
    project="folder__<идентификатор_каталога>",
    service="__smartwebsecurity__",
    security_profile_id="<идентификатор_профиля>",
    module_type="WAF",
    meta.matched_rule_verdict="DENY"
  }
  ```

* Запросы, заблокированные правилами профиля [ARL](../concepts/arl.md):

  ```text
  {
    project="folder__<идентификатор_каталога>",
    service="__smartwebsecurity__",
    security_profile_id="<идентификатор_профиля>",
    meta.arl_verdict="DENY"
  }
  ```

* Запросы, заблокированные конкретным правилом ARL `arl-rule-1`:

  ```text
  {
    project="folder__<идентификатор_каталога>",
    service="__smartwebsecurity__",
    security_profile_id="<идентификатор_профиля>",
    meta.arl_verdict="DENY",
    meta.arl_applied_quota_name="arl-rule-1"
  }
  ```

### Фильтры для правил в режиме логирования {#dry-run-filters}

Чтобы найти запросы, которые правило Smart Protection направило бы на JS-проверку, используйте фильтр:

```text
{
    project="folder__<идентификатор_каталога>",
    service="__smartwebsecurity__",
    security_profile_id="<идентификатор_профиля>",
    meta.dry_run_matched_rule_type="SMART_PROTECTION",
    meta.dry_run_matched_rule_verdict="JS_CHALLENGE"
}
```

[*monium-folder-project]: Для каждого каталога Yandex Cloud автоматически создается проект Monium с идентификатором `folder__<идентификатор_каталога>`. По умолчанию выбран проект текущего каталога. [Идентификатор каталога](../../resource-manager/operations/folder/get-id.md) можно скопировать в консоли управления или получить с помощью CLI.