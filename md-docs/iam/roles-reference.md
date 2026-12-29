[Документация Yandex Cloud](../index.md) > [Yandex Identity and Access Management](index.md) > Справочник ролей

# Справочник ролей Yandex Cloud


{% note warning %}

Даже если [операция](../api-design-guide/concepts/about-async.md) с ресурсами [сервисов](../overview/concepts/services.md) Yandex Cloud разрешена [ролью](concepts/access-control/roles.md), ее выполнение может быть заблокировано, если для [организации](../organization/concepts/organization.md), [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) или [каталога](../resource-manager/concepts/resources-hierarchy.md#folder) создана [политика авторизации](concepts/access-control/access-policies.md), запрещающая эту операцию.

{% endnote %}

## Примитивные роли {#primitive-roles}

На диаграмме показано, какие примитивные роли есть в Yandex Cloud и как они наследуют разрешения друг друга. Например, в роль `editor` входят все разрешения роли `viewer`. После диаграммы дано описание каждой роли.

![image](../_assets/iam/security/primitive-roles-hierarchy.svg)

Примитивные роли позволяют пользователям совершать действия во [всех сервисах](../overview/concepts/services.md) Yandex Cloud.

#### auditor {#auditor}

Роль `auditor` предоставляет разрешения на чтение конфигурации и метаданных любых ресурсов Yandex Cloud без возможности доступа к данным.

Например, пользователи с этой ролью могут:
* просматривать информацию о [ресурсе](../resource-manager/concepts/resources-hierarchy.md);
* просматривать метаданные ресурса;
* просматривать список операций с ресурсом.

Роль `auditor` — наиболее безопасная роль, исключающая доступ к данным [сервисов](../overview/concepts/services.md). Роль подходит для пользователей, которым необходим минимальный уровень доступа к ресурсам Yandex Cloud.

#### viewer {#viewer}

Роль `viewer` предоставляет разрешения на чтение информации о любых [ресурсах](../resource-manager/concepts/resources-hierarchy.md) Yandex Cloud.

Включает разрешения, предоставляемые ролью `auditor`.

В отличие от роли `auditor`, роль `viewer` предоставляет доступ к данным [сервисов](../overview/concepts/services.md) в режиме чтения.

#### editor {#editor}

Роль `editor` предоставляет разрешения на управление любыми [ресурсами](../resource-manager/concepts/resources-hierarchy.md) Yandex Cloud, кроме назначения ролей другим пользователям, передачи прав владения [организацией](../organization/concepts/organization.md) и ее удаления, а также удаления [ключей шифрования](../kms/concepts/index.md) Key Management Service.

Например, пользователи с этой ролью могут создавать, изменять и удалять ресурсы.

Включает разрешения, предоставляемые ролью `viewer`.

#### admin {#admin}

Роль `admin` позволяет назначать любые роли, кроме `resource-manager.clouds.owner` и `organization-manager.organizations.owner`, а также предоставляет разрешения на управление любыми [ресурсами](../resource-manager/concepts/resources-hierarchy.md) Yandex Cloud, кроме передачи прав владения [организацией](../organization/concepts/organization.md) и ее удаления.

Прежде чем назначить роль `admin` на организацию, [облако](../resource-manager/concepts/resources-hierarchy.md#cloud) или [платежный аккаунт](../billing/concepts/billing-account.md), ознакомьтесь с информацией о защите [привилегированных аккаунтов](../security/standard/all.md#privileged-users).


Включает разрешения, предоставляемые ролью `editor`.

Вместо примитивных ролей мы рекомендуем использовать роли сервисов. Такой подход позволит более гранулярно управлять доступом и обеспечить соблюдение [принципа минимальных привилегий](../security/standard/all.md#min-privileges).


## Служебные роли {#auxiliary-roles}

#### quota-manager.viewer {#quota-manager-viewer}

Роль `quota-manager.viewer` позволяет просматривать информацию о [квотах](../overview/concepts/quotas-limits.md) сервисов Yandex Cloud и о запросах на увеличение таких квот, а также об [облаках](../resource-manager/concepts/resources-hierarchy.md#cloud).

#### quota-manager.requestOperator {#quota-manager-requestoperator}

Роль `quota-manager.requestOperator` позволяет создавать запросы на новые [квоты](../overview/concepts/quotas-limits.md) для сервисов Yandex Cloud. Это разрешение также входит в роли `admin` и `editor`.


## Сервисы искусственного интеллекта {#ai-services}

#### ai.auditor {#ai-auditor}

Роль `ai.auditor` позволяет просматривать информацию о моделях генерации текста и правилах модерации моделей, о текстовых агентах и каналах публикации текстовых агентов, а также о конфигурациях Responses API, подписках и других сущностях в Yandex AI Studio.

{% cut "Пользователи с этой ролью могут:" %}


* просматривать метаданные [моделей генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models);
* просматривать список [текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents) в каталоге, информацию о них, их версиях и операциях с ними;
* просматривать информацию о [каналах публикации текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents#publication-channels), а также список каналов в каталоге;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текстовым агентам и каналам публикации текстовых агентов;
* просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading) и [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore);
* просматривать метаданные [правил модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей;
* просматривать метаданные своей [подписки](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription);
* просматривать метаданные [профилей рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей и назначенные права доступа к таким профилям;
* просматривать метаданные [рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей и назначенные права доступа к рабочим местам;
* просматривать метаданные [датасетов](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/);
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


{% endcut %}

Включает разрешения, предоставляемые ролями `ai.agentChannels.auditor`, `ai.canvasAgents.auditor`, `ai.assistants.auditor`, `ai.datasets.auditor`, `ai.models.auditor`, `ai.guardrails.auditor`, `ai.subscriptions.auditor`, `ai.workProfiles.auditor` и `ai.workRuntimes.auditor`.

#### ai.viewer {#ai-viewer}

Роль `ai.viewer` позволяет просматривать информацию о моделях генерации текста и правилах модерации моделей, о текстовых агентах и каналах публикации текстовых агентов, а также о конфигурациях Responses API, подписках и других сущностях в Yandex AI Studio.

{% cut "Пользователи с этой ролью могут:" %}


* просматривать информацию о [моделях генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models);
* просматривать список [текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents) в каталоге, информацию о них, их версиях и операциях с ними;
* просматривать информацию о [каналах публикации текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents#publication-channels), а также список каналов в каталоге;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текстовым агентам и каналам публикации текстовых агентов;
* просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt);
* просматривать информацию о загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading) и содержимое таких файлов;
* просматривать информацию о [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore), а также выполнять поиск по таким индексам;
* просматривать информацию о [правилах модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей;
* просматривать информацию о своей [подписке](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription);
* просматривать информацию о [профилях рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей и назначенных правах доступа к таким профилям;
* просматривать информацию о [рабочих местах](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей и назначенных правах доступа к рабочим местам;
* просматривать информацию о [датасетах](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/);
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


{% endcut %}

Включает разрешения, предоставляемые ролями `ai.auditor`, `ai.agentChannels.viewer`, `ai.canvasAgents.viewer`, `ai.assistants.viewer`, `ai.datasets.viewer`, `ai.models.viewer`, `ai.guardrails.viewer`, `ai.subscriptions.viewer`, `ai.workRuntimes.viewer` и `ai.workProfiles.viewer`.

#### ai.editor {#ai-editor}

Роль `ai.editor` позволяет использовать модели Yandex AI Studio, управлять текстовыми агентами, конфигурациями Responses API и другими сущностями в Yandex AI Studio.

{% cut "Пользователи с этой ролью могут:" %}


* просматривать информацию о моделях [генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models), генерации изображений, [векторного представления текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/embeddings#yandexgpt-embeddings) и [классификаторов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/classifier/models) в сервисе Yandex AI Studio, а также использовать такие модели;
* просматривать список [текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents) в каталоге, информацию о них, их версиях и операциях с ними;
* создавать, изменять и удалять текстовых агентов;
* создавать версии текстовых агентов;
* тестировать в интерфейсе тестирования любую версию текстового агента, в том числе не опубликованную в канале: отправлять агенту сообщения и просматривать события выполнения;
* просматривать информацию о [каналах публикации текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents#publication-channels), а также список каналов в каталоге;
* создавать, изменять и удалять каналы публикации текстовых агентов, приостанавливать и возобновлять их работу;
* публиковать версии текстовых агентов в каналах;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текстовым агентам и каналам публикации текстовых агентов;
* просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading), а также загружать, изменять, просматривать и удалять такие файлы;
* просматривать информацию о [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore), создавать, изменять и удалять поисковые индексы, а также выполнять поиск по ним;
* просматривать информацию о [правилах модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей, а также создавать, применять, изменять и удалять такие правила;
* получать список всех [подписок](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription) в облаке;
* просматривать информацию о своей подписке;
* покупать, использовать, изменять и удалять свою подписку;
* сбрасывать окна потребления по любой подписке в облаке;
* просматривать информацию о [профилях рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей и назначенных правах доступа к профилям рабочих мест;
* использовать и изменять профили рабочих мест пользователей;
* просматривать информацию о [рабочих местах](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей и назначенных правах доступа к рабочим местам;
* создавать рабочие места;
* использовать свое рабочее место;
* просматривать информацию о [датасетах](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/), а также создавать, использовать, изменять и удалять их.
* использовать функциональности [распознавания речи](https://aistudio.yandex.ru/docs/ru/speechkit/stt/), [синтеза речи](https://aistudio.yandex.ru/docs/ru/speechkit/tts/), [перевода текста](https://aistudio.yandex.ru/docs/ru/translate/concepts/) и [распознавания текста на изображениях](https://aistudio.yandex.ru/docs/ru/vision/concepts/ocr/) в сервисе Yandex AI Studio;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


{% endcut %}

Включает разрешения, предоставляемые ролями `ai.viewer`, `ai.speechkit-stt.user`, `ai.speechkit-tts.user`, `ai.vision.user`, `ai.translate.user`, `ai.languageModels.user`, `ai.imageGeneration.user`, `ai.agentChannels.editor`, `ai.canvasAgents.editor`, `ai.assistants.editor`, `ai.datasets.editor`, `ai.models.editor`, `ai.guardrails.editor`, `ai.subscriptions.editor`, `ai.workRuntimes.editor` и `ai.workProfiles.editor`.

#### ai.admin {#ai-admin}

Роль `ai.admin` позволяет использовать модели Yandex AI Studio, управлять подписками, текстовыми агентами, конфигурациями Responses API и другими сущностями и доступом к ним в Yandex AI Studio.

{% cut "Пользователи с этой ролью могут:" %}


* просматривать информацию о моделях [генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models), генерации изображений, [векторного представления текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/embeddings#yandexgpt-embeddings) и [классификаторов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/classifier/models) в сервисе Yandex AI Studio, а также использовать такие модели;
* просматривать список [текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents) в каталоге, информацию о них, их версиях и операциях с ними;
* создавать, изменять и удалять текстовых агентов;
* создавать версии текстовых агентов;
* тестировать в интерфейсе тестирования любую версию текстового агента, в том числе не опубликованную в канале: отправлять агенту сообщения и просматривать события выполнения;
* просматривать информацию о [каналах публикации текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents#publication-channels), а также список каналов в каталоге;
* создавать, изменять и удалять каналы публикации текстовых агентов, приостанавливать и возобновлять их работу;
* публиковать версии текстовых агентов в каналах;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текстовым агентам и каналам публикации текстовых агентов, а также изменять такие права доступа;
* просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading), а также загружать, изменять, просматривать и удалять такие файлы;
* просматривать информацию о [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore), создавать, изменять и удалять поисковые индексы, а также выполнять поиск по ним;
* просматривать информацию о [правилах модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей, а также создавать, применять, изменять и удалять такие правила;
* получать список всех [подписок](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription) в облаке и просматривать информацию о них;
* покупать, изменять и удалять подписки, в том числе подписки других пользователей;
* сбрасывать окна потребления по любой подписке в облаке;
* использовать свою подписку;
* просматривать информацию о [профилях рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей;
* просматривать информацию о назначенных правах доступа к профилям рабочих мест пользователей и изменять такие права доступа;
* создавать, использовать, изменять и удалять профили рабочих мест пользователей;
* просматривать информацию о [рабочих местах](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей;
* просматривать информацию о назначенных правах доступа к рабочим местам пользователей и изменять такие права доступа;
* создавать и удалять рабочие места;
* использовать свое рабочее место;
* просматривать информацию о [датасетах](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/), а также создавать, использовать, изменять и удалять их;
* использовать функциональности [распознавания речи](https://aistudio.yandex.ru/docs/ru/speechkit/stt/), [синтеза речи](https://aistudio.yandex.ru/docs/ru/speechkit/tts/), [перевода текста](https://aistudio.yandex.ru/docs/ru/translate/concepts/) и [распознавания текста на изображениях](https://aistudio.yandex.ru/docs/ru/vision/concepts/ocr/) в сервисе Yandex AI Studio;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


{% endcut %}

Включает разрешения, предоставляемые ролями `ai.editor`, `ai.agentChannels.admin`, `ai.canvasAgents.admin`, `ai.assistants.admin`, `ai.datasets.admin`, `ai.models.admin`, `ai.guardrails.admin`, `ai.subscriptions.admin`, `ai.workRuntimes.admin` и `ai.workProfiles.admin`.


## Партнерская программа Yandex Cloud {#partner-program}

#### billing.accounts.owner {#billing-accounts-owner}

Роль `billing.accounts.owner` автоматически выдается при создании платежного аккаунта. Любой пользователь с ролью `billing.accounts.owner` может отозвать эту роль у создателя платежного аккаунта и изменить владельца.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать [коммерческие предложения](../billing/concepts/glossary.md#client-offer);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к платежным аккаунтам и изменять такие права доступа;
* подключать, отключать, изменять тарифный план [технической поддержки](../support/overview.md), а также изменять платежный аккаунт, с которого будет списываться плата по тарифу;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* создавать [экспорт детализации](../billing/operations/get-folder-report.md);
* создавать [уведомления о потреблении](../billing/concepts/budget.md);
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета;
* пополнять лицевой счет с помощью банковской карты;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к платежному аккаунту;
* переименовывать платежные аккаунты;
* изменять контакты плательщика;
* изменять платежные реквизиты;
* [изменять](../billing/operations/pin-card.md#change_card) банковскую карту;
* [изменять](../billing/operations/change-payment-method.md) способ оплаты;
* активировать промокоды;
* активировать [пробный период](../billing/concepts/trial-period.md);
* активировать [платную версию](../getting-started/free-trial/concepts/upgrade-to-paid.md);
* [удалять](../billing/operations/delete-account.md) платежные аккаунты.

{% endcut %}

{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* [создавать](../partner/operations/pin-client.md#client-entry) записи о клиентах ([сабаккаунты](../partner/terms.md#sub-account));
* просматривать список и данные сабаккаунтов, в т.ч. персональные данные;
* обновлять данные записей о сабаккаунтах;
* активировать сабаккаунты;
* приостанавливать работу сабаккаунтов;
* возобновлять работу сабаккаунтов;
* удалять сабаккаунты (до подтверждения клиентом);
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к сабаккаунтам;
* [управлять](../partner/operations/access/partners-account.md) назначенными правами доступа к сабаккаунтам;
* [просматривать](../partner/operations/get-client-stat.md) потребление сервисов клиентами;
* просматривать историю начисления [рибейта](../partner/terms.md#rebate);
* выводить рибейт;
* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* выводить [вознаграждение](../partner/program/referral.md#premium) по реферальной программе;
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок;
* создавать реферальные ссылки;
* активировать реферальные ссылки;
* изменять реферальные ссылки;
* просматривать список [партнерских премий](../partner/portal.md#premium) и информацию о них.

{% endcut %}

Включает разрешения, предоставляемые ролями `billing.accounts.admin` и `billing.accounts.varWithoutDiscounts`.

#### billing.accounts.viewer {#billing-accounts-viewer}

Роль `billing.accounts.viewer` назначается на платежный аккаунт. Позволяет просматривать данные платежного аккаунта, получать информацию о потреблении ресурсов, проверять расходы, выгружать акты сверки и отчетные документы.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов.

{% endcut %}


{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок.

{% endcut %}

#### billing.accounts.accountant {#billing-accounts-accountant}

Роль `billing.accounts.accountant` назначается на платежный аккаунт. Позволяет просматривать данные платежного аккаунта, получать информацию о потреблении ресурсов, проверять расходы, выгружать акты сверки и отчетные документы, создавать новый акт сверки, пополнять лицевой счет с помощью расчетного счета.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета.

{% endcut %}


{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок;
* просматривать историю начисления [рибейта](../partner/terms.md#rebate).

{% endcut %}

Включает разрешения, предоставляемые ролью `billing.accounts.viewer`.

#### billing.accounts.editor {#billing-accounts-editor}

Роль `billing.accounts.editor` назначается на платежный аккаунт. Позволяет получать счета на оплату, активировать промокоды, привязывать облака и сервисы к платежному аккаунту, создавать экспорт детализации, создавать уведомления о потреблении и генерировать акты сверки.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать [коммерческие предложения](../billing/concepts/glossary.md#client-offer);
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* создавать [экспорт детализации](../billing/operations/get-folder-report.md);
* создавать [уведомления о потреблении](../billing/concepts/budget.md);
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к платежному аккаунту;
* переименовывать платежные аккаунты;
* активировать промокоды.

{% endcut %}

{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* просматривать историю начисления [рибейта](../partner/terms.md#rebate);
* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* выводить [вознаграждение](../partner/program/referral.md#premium) по реферальной программе;
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок;
* создавать реферальные ссылки;
* активировать реферальные ссылки;
* изменять реферальные ссылки;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к [сабаккаунтам](../partner/terms.md#sub-account).

{% endcut %}

Включает разрешения, предоставляемые ролью `billing.accounts.viewer`.

#### billing.accounts.varWithoutDiscounts {#billing-accounts-var-without-discounts}

Роль `billing.accounts.varWithoutDiscounts` назначается на платежный аккаунт. Предоставляет партнерским аккаунтам все права администратора, кроме возможности получать информацию о скидках.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к платежным аккаунтам;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* создавать [экспорт детализации](../billing/operations/get-folder-report.md);
* создавать [уведомления о потреблении](../billing/concepts/budget.md);
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к платежному аккаунту;
* переименовывать платежные аккаунты;
* активировать промокоды.

{% endcut %}

{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* [создавать](../partner/operations/pin-client.md#client-entry) записи о клиентах ([сабаккаунты](../partner/terms.md#sub-account));
* просматривать список и данные сабаккаунтов;
* активировать сабаккаунты;
* приостанавливать работу сабаккаунтов;
* возобновлять работу сабаккаунтов;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к сабаккаунтам;
* [управлять](../partner/operations/access/partners-account.md) назначенными правами доступа к сабаккаунтам;
* просматривать историю начисления [рибейта](../partner/terms.md#rebate);
* выводить рибейт;
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* выводить [вознаграждение](../partner/program/referral.md#premium) по реферальной программе;
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* создавать реферальные ссылки;
* активировать реферальные ссылки;
* изменять реферальные ссылки;
* [просматривать](../partner/operations/get-client-stat.md) потребление сервисов клиентами.

{% endcut %}

Включает разрешения, предоставляемые ролью `billing.partners.editor`.

#### billing.accounts.admin {#billing-accounts-admin}

Роль `billing.accounts.admin` назначается на платежный аккаунт и позволяет управлять доступами к платежному аккаунту (кроме роли `billing.accounts.owner`).

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать [коммерческие предложения](../billing/concepts/glossary.md#client-offer);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к платежным аккаунтам и изменять такие права доступа (за исключением назначения и отзыва роли `billing.accounts.owner`);
* подключать, отключать, изменять тарифный план [технической поддержки](../support/overview.md), а также изменять платежный аккаунт, с которого будет списываться плата по тарифу;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* создавать [экспорт детализации](../billing/operations/get-folder-report.md);
* создавать [уведомления о потреблении](../billing/concepts/budget.md);
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к платежному аккаунту;
* переименовывать платежные аккаунты;
* активировать промокоды.

{% endcut %}

{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* [создавать](../partner/operations/pin-client.md#client-entry) записи о клиентах ([сабаккаунты](../partner/terms.md#sub-account));
* просматривать список и данные сабаккаунтов, включая персональные данные;
* активировать сабаккаунты;
* приостанавливать работу сабаккаунтов;
* возобновлять работу сабаккаунтов;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к сабаккаунтам;
* [управлять](../partner/operations/access/partners-account.md) назначенными правами доступа к сабаккаунтам;
* [просматривать](../partner/operations/get-client-stat.md) потребление сервисов клиентами;
* просматривать историю начисления [рибейта](../partner/terms.md#rebate);
* выводить рибейт;
* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* выводить [вознаграждение](../partner/program/referral.md#premium) по реферальной программе;
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок;
* создавать реферальные ссылки;
* активировать реферальные ссылки;
* изменять реферальные ссылки;
* просматривать список [партнерских премий](../partner/portal.md#premium) и информацию о них.

{% endcut %}

Включает разрешения, предоставляемые ролями `billing.accounts.editor`, `billing.accounts.partnerAdmin` и `billing.partners.editor`.

#### billing.accounts.partnerViewer {#billing-accounts-partnerViewer}

Роль `billing.accounts.partnerViewer` назначается на платежный аккаунт и позволяет просматривать данные партнера, за исключением персональных данных.

На партнерском портале Yandex Cloud пользователи с этой ролью могут:
* просматривать список [сабаккаунтов](../partner/terms.md#sub-account) и информацию о них (кроме персональных данных);
* просматривать список [партнерских премий](../partner/terms.md#partner-award);
* просматривать страницу с [инструментами партнера](../partner/program/var-tools.md);
* просматривать список аккаунтов и информацию о них (кроме персональных данных);
* просматривать список контактов и информацию о них (кроме персональных данных);
* просматривать список [партнерских сделок](../partner/terms.md#deal-reg) и информацию о них (кроме персональных данных).

#### billing.accounts.piiPartnerViewer {#billing-accounts-piiPartnerViewer}

Роль `billing.accounts.piiPartnerViewer` назначается на платежный аккаунт и позволяет просматривать данные сабаккаунта и партнера, включая персональные данные.

На партнерском портале Yandex Cloud пользователи с этой ролью могут:
* просматривать информацию о балансе, начислениях и выводе [рибейта](../partner/terms.md#rebate) партнера;
* [просматривать](../partner/operations/get-client-stat.md) детализацию потребления партнера, в т.ч. в его [сабаккаунтах](../partner/terms.md#sub-account);
* просматривать список [партнерских премий](../partner/terms.md#partner-award);
* просматривать страницу с [инструментами партнера](../partner/program/var-tools.md);
* просматривать список аккаунтов и информацию о них, в т.ч. персональные данные;
* просматривать список сабаккаунтов и информацию о них, в т.ч. персональные данные;
* просматривать список контактов и информацию о них, в т.ч. персональные данные;
* просматривать список [партнерских сделок](../partner/terms.md#deal-reg) и информацию о них, в т.ч. персональные данные.

В сервисе Yandex Cloud Billing пользователи с этой ролью могут [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов.

Включает разрешения, предоставляемые ролью `billing.accounts.partnerViewer`.

#### billing.accounts.partnerEditor {#billing-accounts-partnerEditor}

Роль `billing.accounts.partnerEditor` назначается на платежный аккаунт и позволяет управлять аккаунтами, сабаккаунтами, контактами и партнерскими сделками. Роль не предоставляет доступа к персональным данным.

На партнерском портале Yandex Cloud пользователи с этой ролью могут:
* управлять [сабаккаунтами](../partner/terms.md#sub-account) в обход [прав доступа](concepts/access-control/index.md), назначенных на уровне [организации](../organization/concepts/organization.md), за исключением подтверждения права на работу с партнером;
* просматривать список сабаккаунтов и информацию о них (кроме персональных данных);
* создавать новые и обновлять данные в существующих сабаккаунтах, а также приостанавливать и возобновлять работу сабаккаунтов и удалять их;
* просматривать список аккаунтов и информацию о них (кроме персональных данных), изменять информацию об аккаунтах;
* просматривать список контактов и информацию о них (кроме персональных данных), изменять данные контактов;
* просматривать список [партнерских сделок](../partner/terms.md#deal-reg) и информацию о них (кроме персональных данных), а также изменять данные о партнерских сделках;
* просматривать список [партнерских премий](../partner/terms.md#partner-award);
* просматривать страницу с [инструментами партнера](../partner/program/var-tools.md).

Включает разрешения, предоставляемые ролью `billing.accounts.partnerViewer`.

#### billing.accounts.piiPartnerEditor {#billing-accounts-piiPartnerEditor}

Роль `billing.accounts.piiPartnerEditor` назначается на платежный аккаунт и позволяет управлять выводом рибейта партнера, а также просматривать данные сабаккаунтов и партнеров, включая персональные данные.

На партнерском портале Yandex Cloud пользователи с этой ролью могут:
* просматривать информацию о балансе, начислениях и выводе [рибейта](../partner/terms.md#rebate) партнера;
* создавать расходные договоры для рибейтов и выводить начисленный рибейт партнера;
* [просматривать](../partner/operations/get-client-stat.md) детализацию потребления партнера, в т.ч. в его [сабаккаунтах](../partner/terms.md#sub-account);
* просматривать список [партнерских премий](../partner/terms.md#partner-award);
* просматривать страницу с [инструментами партнера](../partner/program/var-tools.md);
* просматривать список аккаунтов и информацию о них, в т.ч. персональные данные;
* просматривать список сабаккаунтов и информацию о них, в т.ч. персональные данные;
* просматривать список контактов и информацию о них, в т.ч. персональные данные;
* просматривать список [партнерских сделок](../partner/terms.md#deal-reg) и информацию о них, в т.ч. персональные данные.

В сервисе Yandex Cloud Billing пользователи с этой ролью могут [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов.

Включает разрешения, предоставляемые ролью `billing.accounts.piiPartnerViewer`.

#### billing.accounts.partnerAdmin {#billing-accounts-partnerAdmin}

Роль `billing.accounts.partnerAdmin` назначается на платежный аккаунт и предоставляет полный доступ ко всем инструментам партнерского портала и всей информации, хранящейся на партнерском портале, включая персональные данные.

На партнерском портале Yandex Cloud пользователи с этой ролью могут:
* управлять [сабаккаунтами](../partner/terms.md#sub-account) в обход [прав доступа](concepts/access-control/index.md), назначенных на уровне [организации](../organization/concepts/organization.md), за исключением подтверждения права на работу с партнером;
* просматривать список сабаккаунтов и информацию о них, включая персональные данные;
* создавать новые и обновлять данные в существующих сабаккаунтах, а также приостанавливать и возобновлять работу сабаккаунтов и удалять их;
* просматривать список аккаунтов и информацию о них, включая персональные данные, изменять информацию об аккаунтах;
* просматривать список контактов и информацию о них, включая персональные данные, изменять данные контактов;
* просматривать список [партнерских сделок](../partner/terms.md#deal-reg) и информацию о них, включая персональные данные, а также изменять данные о партнерских сделках;
* просматривать информацию о балансе, начислениях и выводе [рибейта](../partner/terms.md#rebate) партнера;
* создавать расходные договоры для рибейтов и выводить начисленный рибейт партнера;
* [просматривать](../partner/operations/get-client-stat.md) детализацию потребления партнера, в т.ч. в его сабаккаунтах;
* просматривать список [партнерских премий](../partner/terms.md#partner-award);
* просматривать страницу с [инструментами партнера](../partner/program/var-tools.md).

Включает разрешения, предоставляемые ролями `billing.accounts.partnerEditor` и `billing.accounts.piiPartnerEditor`.

#### billing.usagerecords.admin {#billing-usagerecords-admin}

Роль `billing.usagerecords.admin` назначается на [организацию](../organization/concepts/organization.md), [облако](../resource-manager/concepts/resources-hierarchy.md#cloud) или [каталог](../resource-manager/concepts/resources-hierarchy.md#folder). Позволяет просматривать детализацию потребления ресурсов без доступа к [платежному аккаунту](../billing/concepts/billing-account.md).

Подробнее в [Управление доступом в партнерской программе Yandex Cloud](../partner/security/index.md).


## Apache Hive™ Metastore {#metastore-roles}

#### managed-metastore.maintenanceTask.viewer {#managed-metastore-maintenanceTask-viewer}

Роль `managed-metastore.maintenanceTask.viewer` позволяет просматривать информацию о [кластерах Apache Hive™ Metastore](../metadata-hub/concepts/metastore.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о заданиях на техническое обслуживание таких кластеров, а также о квотах сервисов управляемых баз данных Yandex Cloud.

#### managed-metastore.maintenanceTask.editor {#managed-metastore-maintenanceTask-editor}

Роль `managed-metastore.maintenanceTask.editor` позволяет просматривать информацию о заданиях на техническое обслуживание [кластеров Apache Hive™ Metastore](../metadata-hub/concepts/metastore.md) и изменять такие задания, просматривать информацию о кластерах Apache Hive™ Metastore и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о квотах сервисов управляемых баз данных Yandex Cloud.

Включает разрешения, предоставляемые ролью `managed-metastore.maintenanceTask.viewer`.

#### managed-metastore.auditor {#managed-metastore-auditor}

Роль `managed-metastore.auditor` позволяет просматривать информацию о [кластерах](../metadata-hub/concepts/metastore.md) Apache Hive™ Metastore и квотах сервисов управляемых баз данных Yandex Cloud.

#### managed-metastore.viewer {#managed-metastore-viewer}

Роль `managed-metastore.viewer` позволяет просматривать информацию о кластерах Apache Hive™ Metastore и логи их работы, а также информацию о квотах сервисов управляемых баз данных Yandex Cloud.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../metadata-hub/concepts/metastore.md) Apache Hive™ Metastore;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Apache Hive™ Metastore;
* просматривать информацию о заданиях на техническое обслуживание кластеров Apache Hive™ Metastore;
* просматривать логи кластеров Apache Hive™ Metastore;
* просматривать информацию о квотах сервисов управляемых баз данных Yandex Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `managed-metastore.auditor` и `managed-metastore.maintenanceTask.viewer`.


#### managed-metastore.operator {#managed-metastore-operator}

Роль `managed-metastore.operator` позволяет запускать и останавливать кластеры Apache Hive™ Metastore, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Apache Hive™ Metastore](../metadata-hub/concepts/metastore.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* запускать и останавливать кластеры Apache Hive™ Metastore;
* просматривать информацию о заданиях на техническое обслуживание кластеров Apache Hive™ Metastore и изменять такие задания;
* просматривать информацию о квотах Apache Hive™ Metastore и сервисов управляемых баз данных Yandex Cloud.

Включает разрешения, предоставляемые ролью `managed-metastore.maintenanceTask.editor`.

Роль не предоставляет разрешений на создание, изменение и удаление кластеров, изменение прав доступа к ним, просмотр логов кластеров, импорт и экспорт данных.

Роль можно назначить на отдельный кластер, каталог, облако или организацию. При назначении роли на кластер разрешения действуют в пределах этого кластера.


#### managed-metastore.editor {#managed-metastore-editor}

Роль `managed-metastore.editor` позволяет управлять кластерами Apache Hive™ Metastore, а также просматривать логи их работы и информацию о квотах сервисов управляемых баз данных Yandex Cloud.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../metadata-hub/concepts/metastore.md) Apache Hive™ Metastore, а также создавать, изменять, запускать, останавливать и удалять такие кластеры;
* [экспортировать и импортировать](../metadata-hub/operations/metastore/export-and-import.md) кластеры Apache Hive™ Metastore;
* просматривать логи кластеров Apache Hive™ Metastore;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Apache Hive™ Metastore;
* просматривать информацию о заданиях на техническое обслуживание кластеров Apache Hive™ Metastore и изменять такие задания;
* просматривать информацию о квотах сервисов управляемых баз данных Yandex Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `managed-metastore.viewer` и `managed-metastore.operator`.

Для создания кластеров дополнительно необходима [роль](../vpc/security/index.md#vpc-user) `vpc.user`.

#### managed-metastore.admin {#managed-metastore-admin}

Роль `managed-metastore.admin` позволяет управлять кластерами Apache Hive™ Metastore, а также просматривать логи их работы и информацию о квотах сервисов управляемых баз данных Yandex Cloud.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../metadata-hub/concepts/metastore.md) Apache Hive™ Metastore, а также создавать, изменять, запускать, останавливать и удалять такие кластеры;
* [экспортировать и импортировать](../metadata-hub/operations/metastore/export-and-import.md) кластеры Apache Hive™ Metastore;
* просматривать логи кластеров Apache Hive™ Metastore;
* просматривать информацию о квотах сервисов управляемых баз данных Yandex Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `managed-metastore.editor`.

Для создания кластеров дополнительно необходима [роль](../vpc/security/index.md#vpc-user) `vpc.user`.

#### managed-metastore.integrationProvider {#managed-metastore-integrationProvider}

Роль `managed-metastore.integrationProvider` позволяет кластеру Apache Hive™ Metastore взаимодействовать от имени сервисного аккаунта с пользовательскими ресурсами, необходимыми для работы кластера. Роль назначается сервисному аккаунту, привязанному к кластеру Apache Hive™ Metastore.

Пользователи с этой ролью могут:
* добавлять записи в лог-группы;
* просматривать информацию о лог-группах;
* просматривать информацию о приемниках логов;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ресурсам сервиса Cloud Logging;
* просматривать информацию о выгрузках логов;
* просматривать информацию о [метриках](../monium/concepts/data-model.md#metric) Monium и их [метках](../monium/concepts/data-model.md#label), а также загружать и выгружать метрики;
* просматривать список [дашбордов](../monium/concepts/visualization/dashboard.md) и [виджетов](../monium/concepts/visualization/widget.md) Monium и информацию о них, а также создавать, изменять и удалять дашборды и виджеты;
* просматривать историю [уведомлений](../monium/concepts/alerting/notification-channel.md) Monium;
* просматривать информацию о [квотах](../monium/concepts/limits.md#default-quotas) сервиса Monium;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `logging.writer` и `monitoring.editor`.

Подробнее в [Сервисные роли для работы с метаданными в кластере Apache Hive™ Metastore](../metadata-hub/security/metastore-roles.md).


## Yandex AI Studio {#fm-roles}

#### ai.playground.user {#ai-playground-user}

Роль `ai.playground.user` позволяет создавать запросы в Playground, получать список всех доступных моделей и использовать их в Playground Yandex AI Studio.

{% cut "Пользователи с этой ролью могут:" %}


* просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), а также создавать, использовать, изменять и удалять такие конфигурации;
* просматривать информацию о загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading) и содержимое таких файлов;
* просматривать информацию о [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore), а также выполнять поиск по таким индексам;
* просматривать информацию о [моделях генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models) Yandex AI Studio и использовать такие модели;
* просматривать информацию о моделях генерации изображений Yandex AI Studio и использовать такие модели;
* просматривать информацию о моделях [векторного представления текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/embeddings#yandexgpt-embeddings) Yandex AI Studio и использовать такие модели;
* просматривать информацию о моделях [классификаторов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/classifier/models) Yandex AI Studio и использовать такие модели;
* использовать функциональность [перевода текста](https://aistudio.yandex.ru/docs/ru/translate/concepts/) в Yandex AI Studio;
* использовать функциональность [распознавания текста на изображениях](https://aistudio.yandex.ru/docs/ru/vision/concepts/ocr/) в Yandex AI Studio;
* использовать функциональность [распознавания](https://aistudio.yandex.ru/docs/ru/speechkit/stt/) и [синтеза](https://aistudio.yandex.ru/docs/ru/speechkit/tts/) речи в Yandex AI Studio;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


{% endcut %}

Включает разрешения, предоставляемые ролями `ai.assistants.viewer`, `ai.models.user`, `ai.imageGeneration.user`, `ai.languageModels.user`, `ai.speechkit-stt.user`, `ai.speechkit-tts.user`, `ai.translate.user` и `ai.vision.user`.

Чтобы управлять поисковыми индексами в Playground, дополнительно необходима роль `ai.assistants.editor`.

#### ai.languageModels.user {#languageModels-user}

Роль `ai.languageModels.user` позволяет использовать модели генерации текста, модели [векторного представления текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/embeddings#yandexgpt-embeddings) и [классификаторов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/classifier/models) в сервисе Yandex AI Studio, а также просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса.

#### ai.imageGeneration.user {#imageGeneration-user}

Роль `ai.imageGeneration.user` позволяет использовать модели генерации изображений в сервисе Yandex AI Studio, а также просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса.

#### ai.assistants.auditor {#ai-assistants-auditor}

Роль `ai.assistants.auditor` позволяет просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading) и [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore), о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio, а также об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### ai.assistants.viewer {#ai-assistants-viewer}

Роль `ai.assistants.viewer` позволяет просматривать информацию о конфигурациях Responses API, файлах и поисковых индексах, а также выполнять поиск по таким индексам.

Пользователи с этой ролью могут:


* просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt);
* просматривать информацию о загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading) и содержимое таких файлов;
* просматривать информацию о [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore), а также выполнять поиск по таким индексам;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.assistants.auditor`.

#### ai.assistants.editor {#ai-assistants-editor}

Роль `ai.assistants.editor` позволяет управлять конфигурациями Responses API, файлами и поисковыми индексами.

Пользователи с этой ролью могут:


* просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading), а также загружать, изменять, просматривать и удалять такие файлы;
* просматривать информацию о [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore), создавать, изменять и удалять поисковые индексы, а также выполнять поиск по ним;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.assistants.viewer`.

#### ai.assistants.admin {#ai-assistants-admin}

Роль `ai.assistants.admin` позволяет управлять конфигурациями Responses API, файлами и поисковыми индексами.

Пользователи с этой ролью могут:


* просматривать информацию о [конфигурациях Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о загруженных [файлах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore#file-uploading), а также загружать, изменять, просматривать и удалять такие файлы;
* просматривать информацию о [поисковых индексах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/search/vectorstore), создавать, изменять и удалять поисковые индексы, а также выполнять поиск по ним;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) сервиса Yandex AI Studio;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.assistants.editor`.

#### ai.canvasAgents.auditor {#ai-canvasagents-auditor}

Роль `ai.canvasAgents.auditor` позволяет просматривать метаданные текстовых агентов.

Пользователи с этой ролью могут:


* просматривать список [текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents) в каталоге, информацию о них и их версиях;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текстовым агентам;
* просматривать список асинхронных операций с текстовыми агентами;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### ai.canvasAgents.viewer {#ai-canvasagents-viewer}

Роль `ai.canvasAgents.viewer` позволяет просматривать текстовых агентов.

Пользователи с этой ролью могут:


* просматривать список [текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents) в каталоге, информацию о них и их версиях;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текстовым агентам;
* просматривать список асинхронных операций с текстовыми агентами;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.canvasAgents.auditor`.

#### ai.canvasAgents.editor {#ai-canvasagents-editor}

Роль `ai.canvasAgents.editor` позволяет управлять текстовыми агентами и тестировать их в интерфейсе тестирования.

Пользователи с этой ролью могут:


* просматривать список [текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents) в каталоге, информацию о них, их версиях и операциях с ними;
* создавать, изменять и удалять текстовых агентов;
* создавать версии текстовых агентов;
* тестировать в интерфейсе тестирования любую версию текстового агента, в том числе не опубликованную в канале: отправлять агенту сообщения и просматривать события выполнения;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текстовым агентам;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.canvasAgents.viewer`.

#### ai.canvasAgents.admin {#ai-canvasagents-admin}

Роль `ai.canvasAgents.admin` позволяет управлять текстовыми агентами и правами доступа к ним.

Пользователи с этой ролью могут:


* просматривать список [текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents) в каталоге, информацию о них, их версиях и операциях с ними;
* создавать, изменять и удалять текстовых агентов;
* создавать версии текстовых агентов;
* тестировать в интерфейсе тестирования любую версию текстового агента, в том числе не опубликованную в канале: отправлять агенту сообщения и просматривать события выполнения;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текстовым агентам и изменять такие права доступа;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.canvasAgents.editor`.

#### ai.agentChannels.auditor {#ai-agentchannels-auditor}

Роль `ai.agentChannels.auditor` позволяет просматривать метаданные каналов публикации текстовых агентов.

Пользователи с этой ролью могут:


* просматривать информацию о [каналах публикации текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents#publication-channels), а также список каналов в каталоге;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к каналам публикации текстовых агентов;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### ai.agentChannels.viewer {#ai-agentchannels-viewer}

Роль `ai.agentChannels.viewer` позволяет просматривать каналы публикации текстовых агентов.

Пользователи с этой ролью могут:


* просматривать информацию о [каналах публикации текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents#publication-channels), а также список каналов в каталоге;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к каналам публикации текстовых агентов;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.agentChannels.auditor`.

#### ai.agentChannels.editor {#ai-agentchannels-editor}

Роль `ai.agentChannels.editor` позволяет управлять каналами публикации текстовых агентов и публиковать в них версии агентов.

Пользователи с этой ролью могут:


* просматривать информацию о [каналах публикации текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents#publication-channels) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, изменять и удалять каналы публикации текстовых агентов, приостанавливать и возобновлять их работу;
* публиковать версии текстовых агентов в каналах;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.agentChannels.viewer`.

#### ai.agentChannels.admin {#ai-agentchannels-admin}

Роль `ai.agentChannels.admin` позволяет управлять каналами публикации текстовых агентов и правами доступа к ним.

Пользователи с этой ролью могут:


* просматривать информацию о [каналах публикации текстовых агентов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/agents/text-agents#publication-channels), а также создавать, изменять и удалять каналы публикации текстовых агентов, приостанавливать и возобновлять их работу;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к каналам публикации текстовых агентов и изменять такие права доступа;
* публиковать версии текстовых агентов в каналах;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `ai.agentChannels.editor`.

#### ai.datasets.auditor {#ai-datasets-auditor}

Роль `ai.datasets.auditor` позволяет просматривать метаданные [датасетов](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/).

#### ai.datasets.viewer {#ai-datasets-viewer}

Роль `ai.datasets.viewer` позволяет просматривать информацию о [датасетах](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/).

Включает разрешения, предоставляемые ролью `ai.datasets.auditor`.

#### ai.datasets.user {#ai-datasets-user}

Роль `ai.datasets.user` позволяет просматривать информацию о [датасетах](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/) и использовать их.

Включает разрешения, предоставляемые ролью `ai.datasets.viewer`.

#### ai.datasets.editor {#ai-datasets-editor}

Роль `ai.datasets.editor` позволяет просматривать информацию о [датасетах](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/), а также создавать, использовать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `ai.datasets.user`.

#### ai.datasets.admin {#ai-datasets-admin}

Роль `ai.datasets.admin` позволяет просматривать информацию о [датасетах](https://aistudio.yandex.ru/docs/ru/ai-studio/dataset/api-ref/grpc/), а также создавать, использовать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `ai.datasets.editor`.

#### ai.models.auditor {#ai-models-auditor}

Роль `ai.models.auditor` позволяет просматривать метаданные [моделей генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models) Yandex AI Studio.

#### ai.models.viewer {#ai-models-viewer}

Роль `ai.models.viewer` позволяет просматривать информацию о [моделях генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models) Yandex AI Studio.

Включает разрешения, предоставляемые ролью `ai.models.auditor`.

#### ai.models.user {#ai-models-user}

Роль `ai.models.user` позволяет использовать конфигурации Responses API, обращаться к моделям генерации текста и изображений, векторного представления текста и классификаторов, а также использовать функциональности распознавания и синтеза речи, распознавания текста на изображениях и перевода текста в Yandex AI Studio.

Пользователи с этой ролью могут:


* просматривать информацию о [моделях генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models) Yandex AI Studio;
* использовать [конфигурации Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), а также модели генерации текста и изображений, модели [векторного представления текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/embeddings#yandexgpt-embeddings) и [классификаторов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/classifier/models) в Yandex AI Studio;
* использовать функциональность [перевода текста](https://aistudio.yandex.ru/docs/ru/translate/concepts/) в Yandex AI Studio;
* использовать функциональность [распознавания текста на изображениях](https://aistudio.yandex.ru/docs/ru/vision/concepts/ocr/) в Yandex AI Studio;
* использовать функциональность [распознавания](https://aistudio.yandex.ru/docs/ru/speechkit/stt/) и [синтеза](https://aistudio.yandex.ru/docs/ru/speechkit/tts/) речи в Yandex AI Studio.


Включает разрешения, предоставляемые ролью `ai.models.viewer`.

#### ai.models.editor {#ai-models-editor}

Роль `ai.models.editor` позволяет использовать конфигурации Responses API, обращаться к моделям генерации текста и изображений, векторного представления текста и классификаторов, а также использовать функциональности распознавания и синтеза речи, распознавания текста на изображениях и перевода текста в Yandex AI Studio.

Пользователи с этой ролью могут:


* просматривать информацию о [моделях генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models) Yandex AI Studio;
* использовать [конфигурации Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), а также модели генерации текста и изображений, модели [векторного представления текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/embeddings#yandexgpt-embeddings) и [классификаторов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/classifier/models) в Yandex AI Studio;
* использовать функциональность [перевода текста](https://aistudio.yandex.ru/docs/ru/translate/concepts/) в Yandex AI Studio;
* использовать функциональность [распознавания текста на изображениях](https://aistudio.yandex.ru/docs/ru/vision/concepts/ocr/) в Yandex AI Studio;
* использовать функциональность [распознавания](https://aistudio.yandex.ru/docs/ru/speechkit/stt/) и [синтеза](https://aistudio.yandex.ru/docs/ru/speechkit/tts/) речи в Yandex AI Studio.


Включает разрешения, предоставляемые ролью `ai.models.user`.

#### ai.models.admin {#ai-models-admin}

Роль `ai.models.admin` позволяет использовать конфигурации Responses API, обращаться к моделям генерации текста и изображений, векторного представления текста и классификаторов, а также использовать функциональности распознавания и синтеза речи, распознавания текста на изображениях и перевода текста в Yandex AI Studio.

Пользователи с этой ролью могут:


* просматривать информацию о [моделях генерации текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/generation/models) Yandex AI Studio;
* использовать [конфигурации Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/operations/generation/create-prompt), а также модели генерации текста и изображений, модели [векторного представления текста](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/embeddings#yandexgpt-embeddings) и [классификаторов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/classifier/models) в Yandex AI Studio;
* использовать функциональность [перевода текста](https://aistudio.yandex.ru/docs/ru/translate/concepts/) в Yandex AI Studio;
* использовать функциональность [распознавания текста на изображениях](https://aistudio.yandex.ru/docs/ru/vision/concepts/ocr/) в Yandex AI Studio;
* использовать функциональность [распознавания](https://aistudio.yandex.ru/docs/ru/speechkit/stt/) и [синтеза](https://aistudio.yandex.ru/docs/ru/speechkit/tts/) речи в Yandex AI Studio.


Включает разрешения, предоставляемые ролью `ai.models.editor`.

#### ai.guardrails.auditor {#ai-guardrails-auditor}

Роль `ai.guardrails.auditor` позволяет просматривать метаданные [правил модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей.

#### ai.guardrails.viewer {#ai-guardrails-viewer}

Роль `ai.guardrails.viewer` позволяет просматривать информацию о [правилах модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей.

Включает разрешения, предоставляемые ролью `ai.guardrails.auditor`.

#### ai.guardrails.user {#ai-guardrails-user}

Роль `ai.guardrails.user` позволяет применять [правила модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей и просматривать метаданные таких правил.

#### ai.guardrails.editor {#ai-guardrails-editor}

Роль `ai.guardrails.editor` позволяет просматривать информацию о [правилах модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей, а также создавать, применять, изменять и удалять такие правила.

Включает разрешения, предоставляемые ролями `ai.guardrails.viewer` и `ai.guardrails.user`.

#### ai.guardrails.admin {#ai-guardrails-admin}

Роль `ai.guardrails.admin` позволяет просматривать информацию о [правилах модерации](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/guardrails#rules) моделей, а также создавать, применять, изменять и удалять такие правила.

Включает разрешения, предоставляемые ролью `ai.guardrails.editor`.

#### serverless.mcpGateways.auditor {#serverless-mcpGateways-auditor}

Роль `serverless.mcpGateways.auditor` позволяет просматривать информацию об [MCP-серверах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/mcp-hub/#servers) и назначенных [правах доступа](concepts/access-control/roles.md) к ним, а также о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) на использование MCP-серверов.

#### serverless.mcpGateways.viewer {#serverless-mcpGateways-viewer}

Роль `serverless.mcpGateways.viewer` позволяет просматривать информацию об [MCP-серверах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/mcp-hub/#servers) и назначенных [правах доступа](concepts/access-control/roles.md) к ним, а также о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) на использование MCP-серверов.

Включает разрешения, предоставляемые ролью `serverless.mcpGateways.auditor`.

#### serverless.mcpGateways.invoker {#serverless-mcpGateways-invoker}

Роль `serverless.mcpGateways.invoker` позволяет обращаться к [MCP-серверам](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/mcp-hub/#servers), в том числе через MCP Hub.

#### serverless.mcpGateways.anonymousInvoker {#serverless-mcpGateways-anonymousInvoker}

Роль `serverless.mcpGateways.anonymousInvoker` позволяет обращаться к [MCP-серверам](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/mcp-hub/#servers), в том числе через MCP Hub.

#### serverless.mcpGateways.editor {#serverless-mcpGateways-editor}

Роль `serverless.mcpGateways.editor` позволяет создавать, изменять и удалять [MCP-серверы](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/mcp-hub/#servers), просматривать информацию о них и назначенных [правах доступа](concepts/access-control/roles.md) к ним, а также о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) на использование MCP-серверов.

Включает разрешения, предоставляемые ролью `serverless.mcpGateways.viewer`.

#### serverless.mcpGateways.admin {#serverless-mcpGateways-admin}

Роль `serverless.mcpGateways.admin` позволяет управлять MCP-серверами и доступом к ним.

Пользователи с этой ролью могут:


* просматривать информацию об [MCP-серверах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/mcp-hub/#servers), а также создавать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/roles.md) к MCP-серверам, а также изменять такие права доступа;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits#yandexgpt-quotas) на использование MCP-серверов;
* обращаться через MCP Hub к MCP-серверам, в том числе внешним.


Включает разрешения, предоставляемые ролями `serverless.mcpGateways.editor`, `serverless.mcpGateways.invoker` и `serverless.mcpGateways.anonymousInvoker`.

#### serverless.workflows.auditor {#serverless-workflows-auditor}

Роль `serverless.workflows.auditor` позволяет просматривать информацию о [рабочих процессах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/workflow) и назначенных [правах доступа](concepts/access-control/index.md) к ним, просматривать историю [запусков](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/execution) рабочих процессов, а также информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits) Yandex Workflows.

#### serverless.workflows.viewer {#serverless-workflows-viewer}

Роль `serverless.workflows.viewer` позволяет просматривать информацию о [рабочих процессах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/workflow) и назначенных [правах доступа](concepts/access-control/index.md) к ним, просматривать историю [запусков](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/execution) рабочих процессов, а также информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits) Yandex Workflows.


Включает разрешения, предоставляемые ролью `serverless.workflows.auditor`.

#### serverless.workflows.executor {#serverless-workflows-executor}

Роль `serverless.workflows.executor` позволяет запускать, приостанавливать, возобновлять и останавливать [рабочие процессы](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/workflow) Yandex Workflows.

#### serverless.workflows.editor {#serverless-workflows-editor}

Роль `serverless.workflows.editor` позволяет управлять рабочими процессами.

Пользователи с этой ролью могут:


* просматривать информацию о [рабочих процессах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/workflow) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, изменять и удалять рабочие процессы;
* запускать, приостанавливать, возобновлять и останавливать рабочие процессы;
* просматривать историю [запусков](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/execution) рабочих процессов;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits) Yandex Workflows.


Включает разрешения, предоставляемые ролями `serverless.workflows.viewer` и `serverless.workflows.executor`.

#### serverless.workflows.admin {#serverless-workflows-admin}

Роль `serverless.workflows.admin` позволяет управлять рабочими процессами.

Пользователи с этой ролью могут:


* просматривать информацию о [рабочих процессах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/workflow), а также создавать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к рабочим процессам, а также изменять такие права доступа;
* запускать, приостанавливать, возобновлять и останавливать рабочие процессы;
* просматривать историю [запусков](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/execution) рабочих процессов;
* просматривать информацию о [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits) Yandex Workflows.


Включает разрешения, предоставляемые ролью `serverless.workflows.editor`.

#### ai.subscriptions.auditor {#ai-subscriptions-auditor}

Роль `ai.subscriptions.auditor` позволяет пользователю просматривать метаданные своей [подписки](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription).

#### ai.subscriptions.viewer {#ai-subscriptions-viewer}

Роль `ai.subscriptions.viewer` позволяет пользователю просматривать информацию о своей [подписке](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription).

Включает разрешения, предоставляемые ролью `ai.subscriptions.auditor`.

#### ai.subscriptions.user {#ai-subscriptions-user}

Роль `ai.subscriptions.user` позволяет пользователю просматривать информацию о своей [подписке](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription) и использовать ее.

Включает разрешения, предоставляемые ролью `ai.subscriptions.viewer`.

#### ai.subscriptions.consumer {#ai-subscriptions-consumer}

Роль `ai.subscriptions.consumer` позволяет пользователю просматривать информацию о своей [подписке](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription), использовать ее, а также сбрасывать окна потребления по ней.

Включает разрешения, предоставляемые ролью `ai.subscriptions.user`.

#### ai.subscriptions.editor {#ai-subscriptions-editor}

Роль `ai.subscriptions.editor` позволяет пользователю управлять своей подпиской.

Пользователи с этой ролью могут:

* получать список всех [подписок](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription) в [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о своей подписке;
* покупать, использовать, изменять и удалять свою подписку;
* сбрасывать окна потребления по любой подписке в облаке.

Включает разрешения, предоставляемые ролью `ai.subscriptions.user`.

#### ai.subscriptions.admin {#ai-subscriptions-admin}

Роль `ai.subscriptions.admin` позволяет управлять подписками пользователей в облаке.

Пользователи с этой ролью могут:

* получать список всех [подписок](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/subscription#subscription) в [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и просматривать информацию о них;
* покупать, изменять и удалять подписки, в том числе подписки других пользователей;
* сбрасывать окна потребления по любой подписке в облаке;
* использовать свою подписку.

Включает разрешения, предоставляемые ролью `ai.subscriptions.editor`.

#### ai.workRuntimes.auditor {#ai-workRuntimes-auditor}

Роль `ai.workRuntimes.auditor` позволяет просматривать метаданные [рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей и информацию о назначенных [правах доступа](concepts/access-control/index.md) к рабочим местам.

#### ai.workRuntimes.viewer {#ai-workRuntimes-viewer}

Роль `ai.workRuntimes.viewer` позволяет просматривать информацию о [рабочих местах](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей и назначенных [правах доступа](concepts/access-control/index.md) к рабочим местам.

Включает разрешения, предоставляемые ролью `ai.workRuntimes.auditor`.

#### ai.workRuntimes.user {#ai-workRuntimes-user}

Роль `ai.workRuntimes.user` позволяет пользователю использовать свое рабочее место.

Пользователи с этой ролью могут:

* просматривать информацию о [рабочих местах](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к рабочим местам пользователей;
* использовать свое рабочее место.

Включает разрешения, предоставляемые ролью `ai.workRuntimes.viewer`.

#### ai.workRuntimes.editor {#ai-workRuntimes-editor}

Роль `ai.workRuntimes.editor` позволяет пользователю создавать рабочие места и использовать свое рабочее место.

Пользователи с этой ролью могут:

* просматривать информацию о [рабочих местах](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к рабочим местам пользователей;
* создавать рабочие места;
* использовать свое рабочее место.

Включает разрешения, предоставляемые ролью `ai.workRuntimes.user`.

#### ai.workRuntimes.admin {#ai-workRuntimes-admin}

Роль `ai.workRuntimes.admin` позволяет управлять рабочими местами пользователей и доступом к ним.

Пользователи с этой ролью могут:

* просматривать информацию о [рабочих местах](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#work-runtime) пользователей;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к рабочим местам пользователей и изменять такие права доступа;
* создавать и удалять рабочие места;
* использовать свое рабочее место.

Включает разрешения, предоставляемые ролью `ai.workRuntimes.editor`.

#### ai.workProfiles.auditor {#ai-workProfiles-auditor}

Роль `ai.workProfiles.auditor` позволяет просматривать метаданные [профилей рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей и информацию о назначенных [правах доступа](concepts/access-control/index.md) к таким профилям.

#### ai.workProfiles.viewer {#ai-workProfiles-viewer}

Роль `ai.workProfiles.viewer` позволяет просматривать информацию о [профилях рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей и назначенных [правах доступа](concepts/access-control/index.md) к таким профилям.

Включает разрешения, предоставляемые ролью `ai.workProfiles.auditor`.

#### ai.workProfiles.user {#ai-workProfiles-user}

Роль `ai.workProfiles.user` позволяет использовать профили рабочих мест пользователей.

Пользователи с этой ролью могут:

* просматривать информацию о [профилях рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к профилям рабочих мест пользователей;
* использовать профили рабочих мест пользователей.

Включает разрешения, предоставляемые ролью `ai.workProfiles.viewer`.

#### ai.workProfiles.editor {#ai-workProfiles-editor}

Роль `ai.workProfiles.editor` позволяет использовать и изменять профили рабочих мест пользователей.

Пользователи с этой ролью могут:

* просматривать информацию о [профилях рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к профилям рабочих мест пользователей;
* использовать и изменять профили рабочих мест пользователей.

Включает разрешения, предоставляемые ролью `ai.workProfiles.user`.

#### ai.workProfiles.admin {#ai-workProfiles-admin}

Роль `ai.workProfiles.admin` позволяет управлять профилями рабочих мест пользователей и доступом к ним.

Пользователи с этой ролью могут:

* просматривать информацию о [профилях рабочих мест](https://aistudio.yandex.ru/docs/ru/ai-studio/manage/concepts/#runtime-profile) пользователей;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к профилям рабочих мест пользователей и изменять такие права доступа;
* создавать, использовать, изменять и удалять профили рабочих мест пользователей.

Включает разрешения, предоставляемые ролью `ai.workProfiles.editor`.

#### search-api.webSearch.user {#search-api-webSearch-user}

Роль `search-api.webSearch.user` позволяет выполнять [поисковые запросы](https://aistudio.yandex.ru/docs/ru/search-api/quickstart/) с помощью Yandex Search API, а также просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](https://aistudio.yandex.ru/docs/ru/search-api/concepts/limits#search-api-quotas) Yandex Search API.

Подробнее в [Управление доступом в Yandex AI Studio](https://aistudio.yandex.ru/docs/ru/ai-studio/security/index).


## Yandex API Gateway {#api-gateway-roles}

#### api-gateway.auditor {#api-gateway-auditor}

Роль `api-gateway.auditor` позволяет просматривать список [API-шлюзов](../api-gateway/concepts/index.md) и информацию о назначенных [правах доступа](concepts/access-control/index.md) к ним, а также метаинформацию [каталога](../resource-manager/concepts/resources-hierarchy.md#folder).

#### api-gateway.viewer {#api-gateway-viewer}

Роль `api-gateway.viewer` позволяет просматривать список [API-шлюзов](../api-gateway/concepts/index.md), информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним, а также информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `api-gateway.auditor`.

#### api-gateway.editor {#api-gateway-editor}

Роль `api-gateway.editor` позволяет просматривать информацию об API-шлюзах и управлять ими, а также работать с API WebSocket.

Пользователи с этой ролью могут:
* просматривать список [API-шлюзов](../api-gateway/concepts/index.md), информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним, а также создавать, изменять и удалять API-шлюзы;
* использовать ограничение [скорости обработки запросов](../api-gateway/concepts/extensions/rate-limit.md);
* просматривать информацию о соединениях [WebSocket](../api-gateway/concepts/index.md#websocket) и закрывать их, а также отправлять данные через такие соединения;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `api-gateway.websocketWriter`.

#### api-gateway.websocketWriter {#api-gateway-websocketwriter}

Роль `api-gateway.websocketWriter` позволяет работать с API WebSocket, а также просматривать список API-шлюзов, информацию о них и о назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать информацию о соединениях [WebSocket](../api-gateway/concepts/index.md#websocket) и закрывать их, а также отправлять данные через такие соединения;
* просматривать список [API-шлюзов](../api-gateway/concepts/index.md), информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `api-gateway.viewer`.

#### api-gateway.websocketBroadcaster {#api-gateway-websocketBroadcaster}

Роль `api-gateway.websocketBroadcaster` позволяет отправлять данные через соединения WebSocket, в том числе одновременно нескольким клиентам, а также просматривать список API-шлюзов, информацию о них и о назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать информацию о соединениях [WebSocket](../api-gateway/concepts/index.md#websocket) и закрывать их, а также отправлять данные через соединения WebSocket, в том числе одновременно нескольким клиентам;
* просматривать список [API-шлюзов](../api-gateway/concepts/index.md), информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `api-gateway.websocketWriter`.

#### api-gateway.admin {#api-gateway-admin}

Роль `api-gateway.admin` позволяет управлять API-шлюзами и доступом к ним, просматривать информацию об API-шлюзах, а также работать с API WebSocket.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к API-шлюзам и изменять такие права доступа;
* просматривать список [API-шлюзов](../api-gateway/concepts/index.md) и информацию о них, а также создавать, изменять и удалять API-шлюзы;
* просматривать информацию о соединениях [WebSocket](../api-gateway/concepts/index.md#websocket) и закрывать их, а также отправлять данные через такие соединения;
* использовать ограничение [скорости обработки запросов](../api-gateway/concepts/extensions/rate-limit.md);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `api-gateway.editor`.

Подробнее в [Управление доступом в API Gateway](../api-gateway/security/index.md).


## Yandex Application Load Balancer {#alb-roles}

#### alb.auditor {#alb-auditor}

Роль `alb.auditor` позволяет просматривать информацию о ресурсах и квотах сервиса Application Load Balancer.

Пользователи с этой ролью могут:
* просматривать список [L7-балансировщиков](../application-load-balancer/concepts/application-load-balancer.md) и информацию о них;
* просматривать список [HTTP-роутеров](../application-load-balancer/concepts/http-router.md) и информацию о них;
* просматривать список [виртуальных хостов](../application-load-balancer/concepts/http-router.md#virtual-host) и информацию о них;
* просматривать список [групп бэкендов](../application-load-balancer/concepts/backend-group.md) и информацию о них;
* просматривать список [целевых групп](../application-load-balancer/concepts/target-group.md) и информацию о них;
* просматривать информацию о [квотах](../application-load-balancer/concepts/limits.md#quotas) сервиса Application Load Balancer.

#### alb.viewer {#alb-viewer}

Роль `alb.viewer` позволяет просматривать список ресурсов Application Load Balancer и информацию о них и о квотах сервиса. 

Пользователи с этой ролью могут:
* просматривать список [L7-балансировщиков](../application-load-balancer/concepts/application-load-balancer.md) и информацию о них;
* просматривать список [HTTP-роутеров](../application-load-balancer/concepts/http-router.md) и информацию о них;
* просматривать список [виртуальных хостов](../application-load-balancer/concepts/http-router.md#virtual-host) и информацию о них;
* просматривать список [групп бэкендов](../application-load-balancer/concepts/backend-group.md) и информацию о них;
* просматривать список [целевых групп](../application-load-balancer/concepts/target-group.md) и информацию о них;
* просматривать информацию о [квотах](../application-load-balancer/concepts/limits.md#quotas) сервиса Application Load Balancer.

Включает разрешения, предоставляемые ролью `alb.auditor`.

#### alb.user {#alb-user}

Роль `alb.user` позволяет использовать L7-балансировщики, HTTP-роутеры, группы бэкендов и целевые группы, а также просматривать информацию о ресурсах сервиса Application Load Balancer. 

Пользователи с этой ролью могут:
* просматривать список [L7-балансировщиков](../application-load-balancer/concepts/application-load-balancer.md) и информацию о них, а также использовать L7-балансировщики;
* просматривать список [HTTP-роутеров](../application-load-balancer/concepts/http-router.md) и информацию о них, а также использовать HTTP-роутеры;
* просматривать список [виртуальных хостов](../application-load-balancer/concepts/http-router.md#virtual-host) и информацию о них;
* просматривать список [групп бэкендов](../application-load-balancer/concepts/backend-group.md) и информацию о них, а также использовать группы бэкендов;
* просматривать список [целевых групп](../application-load-balancer/concepts/target-group.md) и информацию о них, а также использовать целевые группы;
* просматривать информацию о [квотах](../application-load-balancer/concepts/limits.md#quotas) сервиса Application Load Balancer.

Роль можно назначить на каталог.

#### alb.editor {#alb-editor}

Роль `alb.editor` позволяет управлять ресурсами сервиса Application Load Balancer и внутренними сетевыми балансировщиками нагрузки, а также просматривать информацию о них и об облачных сетях, подсетях, таблицах маршрутизации, шлюзах, группах безопасности и IP-адресах.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [L7-балансировщиков](../application-load-balancer/concepts/application-load-balancer.md) и информацию о них, а также создавать L7-балансировщики, изменять, удалять и использовать их;
* просматривать список [HTTP-роутеров](../application-load-balancer/concepts/http-router.md) и информацию о них, а также создавать, изменять, удалять и использовать HTTP-роутеры;
* просматривать список [виртуальных хостов](../application-load-balancer/concepts/http-router.md#virtual-host) и информацию о них, а также изменять виртуальные хосты;
* просматривать список [групп бэкендов](../application-load-balancer/concepts/backend-group.md) и информацию о них, а также создавать, изменять, удалять и использовать группы бэкендов;
* просматривать список целевых групп L7-балансировщиков и [сетевых балансировщиков](../network-load-balancer/concepts/target-resources.md) и информацию о них, а также создавать, изменять, удалять и использовать целевые группы;
* просматривать список [сетевых балансировщиков](../network-load-balancer/concepts/index.md) и информацию о них, а также создавать внутренние сетевые балансировщики (в т.ч. с UDP-обработчиком), изменять, удалять, запускать и останавливать их;
* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также использовать облачные сети;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также использовать подсети;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них, а также использовать адреса;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них, а также использовать таблицы маршрутизации;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них, а также использовать группы безопасности;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md) и подключать их к таблицам маршрутизации;
* просматривать информацию об использованных IP-адресах в подсетях, а также создавать [внутренние адреса](../vpc/concepts/address.md#internal-addresses);
* просматривать информацию об операциях с ресурсами сервисов Virtual Private Cloud и Compute Cloud;
* просматривать список операций с ресурсами сервиса Network Load Balancer;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о квотах сервисов [Application Load Balancer](../application-load-balancer/concepts/limits.md#quotas), [Network Load Balancer](../network-load-balancer/concepts/limits.md#load-balancer-quotas) и [Virtual Private Cloud](../vpc/concepts/limits.md#vpc-quotas).

{% endcut %}

Включает разрешения, предоставляемые ролями `load-balancer.privateAdmin` и `vpc.user`.

Для подключения публичного IP-адреса к новому или существующему L7-балансировщику дополнительно необходима [роль](../vpc/security/index.md#vpc-public-admin) `vpc.publicAdmin` на сеть, в которой находится балансировщик.

#### alb.admin {#alb-admin}

Роль `alb.admin` позволяет управлять ресурсами сервиса Application Load Balancer и внутренними сетевыми балансировщиками нагрузки, а также просматривать информацию об облачных сетях, подсетях, таблицах маршрутизации, шлюзах, группах безопасности, IP-адресах и квотах.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [L7-балансировщиков](../application-load-balancer/concepts/application-load-balancer.md) и информацию о них, а также создавать L7-балансировщики, изменять, удалять и использовать их;
* просматривать список [HTTP-роутеров](../application-load-balancer/concepts/http-router.md) и информацию о них, а также создавать, изменять, удалять и использовать HTTP-роутеры;
* просматривать список [виртуальных хостов](../application-load-balancer/concepts/http-router.md#virtual-host) и информацию о них, а также изменять виртуальные хосты;
* просматривать список [групп бэкендов](../application-load-balancer/concepts/backend-group.md) и информацию о них, а также создавать, изменять, удалять и использовать группы бэкендов;
* просматривать список целевых групп L7-балансировщиков и [сетевых балансировщиков](../network-load-balancer/concepts/target-resources.md) и информацию о них, а также создавать, изменять, удалять и использовать целевые группы;
* просматривать список [сетевых балансировщиков](../network-load-balancer/concepts/index.md) и информацию о них, а также создавать внутренние сетевые балансировщики (в т.ч. с UDP-обработчиком), изменять, удалять, запускать и останавливать их;
* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также использовать облачные сети;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также использовать подсети;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них, а также использовать адреса;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них, а также использовать таблицы маршрутизации;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них, а также использовать группы безопасности;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md) и подключать их к таблицам маршрутизации;
* просматривать информацию об использованных IP-адресах в подсетях, а также создавать [внутренние адреса](../vpc/concepts/address.md#internal-addresses);
* просматривать информацию об операциях с ресурсами сервисов Virtual Private Cloud и Compute Cloud;
* просматривать список операций с ресурсами сервиса Network Load Balancer;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о квотах сервисов [Application Load Balancer](../application-load-balancer/concepts/limits.md#quotas), [Network Load Balancer](../network-load-balancer/concepts/limits.md#load-balancer-quotas) и [Virtual Private Cloud](../vpc/concepts/limits.md#vpc-quotas).

{% endcut %}

Включает разрешения, предоставляемые ролью `alb.editor`.

Для подключения публичного IP-адреса к новому или существующему L7-балансировщику дополнительно необходима [роль](../vpc/security/index.md#vpc-public-admin) `vpc.publicAdmin` на сеть, в которой находится балансировщик.

Подробнее в [Управление доступом в Application Load Balancer](../application-load-balancer/security/index.md).


## Yandex Audit Trails {#at-roles}

#### audit-trails.auditor {#at-auditor}

Роль `audit-trails.auditor` позволяет просматривать список [трейлов](../audit-trails/concepts/trail.md) и информацию о них, а также об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](../audit-trails/concepts/limits.md#audit-trails-quotas) сервиса Audit Trails.

#### audit-trails.viewer {#at-viewer}

Роль `audit-trails.viewer` позволяет читать [аудитные логи](../audit-trails/concepts/index.md), а также просматривать список [трейлов](../audit-trails/concepts/trail.md) и информацию о трейлах, [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](../audit-trails/concepts/limits.md#audit-trails-quotas) сервиса Audit Trails.

Включает разрешения, предоставляемые ролью `audit-trails.auditor`.

#### audit-trails.editor {#at-editor}

Роль `audit-trails.editor` позволяет управлять трейлами и читать аудитные логи.

Пользователи с этой ролью могут:
* просматривать список [трейлов](../audit-trails/concepts/trail.md) и информацию о них, а также создавать, изменять и удалять трейлы;
* читать [аудитные логи](../audit-trails/concepts/index.md);
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [квотах](../audit-trails/concepts/limits.md#audit-trails-quotas) сервиса Audit Trails.

Включает разрешения, предоставляемые ролью `audit-trails.viewer`.

#### audit-trails.admin {#at-admin}

Роль `audit-trails.admin` позволяет управлять трейлами и доступом к ним, а также читать аудитные логи.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [трейлам](../audit-trails/concepts/trail.md), а также изменять такие права доступа;
* просматривать список трейлов и информацию о них, а также создавать, изменять и удалять трейлы;
* читать [аудитные логи](../audit-trails/concepts/index.md);
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [квотах](../audit-trails/concepts/limits.md#audit-trails-quotas) сервиса Audit Trails.

Включает разрешения, предоставляемые ролью `audit-trails.editor`.

Подробнее в [Управление доступом Audit Trails](../audit-trails/security/index.md).


## Yandex BareMetal {#baremetal-roles}

#### baremetal.auditor {#baremetal-auditor}

Роль `baremetal.auditor` позволяет просматривать метаданные ресурсов сервиса Yandex BareMetal.

Пользователи с этой ролью могут:
* просматривать информацию о [серверах](../baremetal/concepts/servers.md) BareMetal, в том числе об их [конфигурации](../baremetal/concepts/server-configurations.md);
* просматривать информацию о [приватных подсетях](../baremetal/concepts/private-network.md#private-subnet) и [виртуальных сегментах сети (VRF)](../baremetal/concepts/private-network.md#vrf-segment);
* просматривать информацию о загруженных образах операционных систем серверов BareMetal;
* просматривать информацию о [квотах](../baremetal/concepts/limits.md#baremetal-quotas) сервиса Yandex BareMetal;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### baremetal.viewer {#baremetal-viewer}

Роль `baremetal.viewer` позволяет просматривать информацию о ресурсах сервисаYandex BareMetal.

Пользователи с этой ролью могут:
* просматривать информацию о [серверах](../baremetal/concepts/servers.md) BareMetal, в том числе об их [конфигурации](../baremetal/concepts/server-configurations.md);
* просматривать информацию о [приватных подсетях](../baremetal/concepts/private-network.md#private-subnet) и [виртуальных сегментах сети (VRF)](../baremetal/concepts/private-network.md#vrf-segment);
* просматривать информацию о загруженных образах операционных систем серверов BareMetal;
* просматривать информацию о [квотах](../baremetal/concepts/limits.md#baremetal-quotas) сервиса Yandex BareMetal;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `baremetal.auditor`.

#### baremetal.user {#baremetal-user}

Роль `baremetal.user` позволяет использовать [виртуальные сегменты сети (VRF)](../baremetal/concepts/private-network.md#vrf-segment) и просматривать информацию о ресурсах Yandex BareMetal.

Например, с этой ролью можно использовать VRF при создании [пиринга](../cloud-router/operations/peering-bms-onprem-create.md). Для создания самого пиринга нужны права в Cloud Router.

Пользователи с этой ролью могут просматривать информацию:

* о [серверах](../baremetal/concepts/servers.md) и их [конфигурациях](../baremetal/concepts/server-configurations.md);
* о [приватных подсетях](../baremetal/concepts/private-network.md#private-subnet) и VRF;
* о загруженных образах операционных систем серверов;
* о [квотах](../baremetal/concepts/limits.md#baremetal-quotas) сервиса BareMetal;
* о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `baremetal.viewer`.

#### baremetal.operator {#baremetal-operator}

Роль `baremetal.operator` позволяет работать на серверах BareMetal, а также просматривать информацию о ресурсах сервиса Yandex BareMetal.

Пользователи с этой ролью могут:
* просматривать информацию о [серверах](../baremetal/concepts/servers.md) BareMetal, в том числе об их [конфигурации](../baremetal/concepts/server-configurations.md);
* [использовать KVM-консоль](../baremetal/operations/servers/server-kvm.md) серверов;
* использовать [IPMI](https://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface) для управления питанием серверов — включать, выключать и перезагружать их;
* просматривать информацию о [приватных подсетях](../baremetal/concepts/private-network.md#private-subnet) и [виртуальных сегментах сети (VRF)](../baremetal/concepts/private-network.md#vrf-segment);
* просматривать информацию о загруженных образах операционных систем серверов;
* просматривать информацию о [квотах](../baremetal/concepts/limits.md#baremetal-quotas) сервиса Yandex BareMetal;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `baremetal.viewer`.

#### baremetal.editor {#baremetal-editor}

Роль `baremetal.editor` позволяет управлять серверами BareMetal, приватными подсетями, виртуальными сегментами сети (VRF) и образами операционных систем серверов, а также резервным копированием серверов с помощью сервиса Cloud Backup.

Пользователи с этой ролью могут:
* просматривать информацию о [серверах](../baremetal/concepts/servers.md) BareMetal, в том числе об их [конфигурации](../baremetal/concepts/server-configurations.md);
* арендовать сервера BareMetal и отказываться от их аренды, а также изменять настройки серверов BareMetal;
* просматривать информацию о [приватных подсетях](../baremetal/concepts/private-network.md#private-subnet), а также создавать, изменять и удалять приватные подсети;
* просматривать информацию о [виртуальных сегментах сети (VRF)](../baremetal/concepts/private-network.md#vrf-segment), а также создавать, изменять и удалять VRF;
* просматривать информацию о загруженных образах операционных систем серверов BareMetal, а также загружать, изменять и удалять такие образы;
* переустанавливать операционные системы серверов BareMetal;
* [использовать KVM-консоль](../baremetal/operations/servers/server-kvm.md) серверов;
* использовать [IPMI](https://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface) для управления питанием серверов — включать, выключать и перезагружать их;
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования, а также подключать провайдеров, доступных в Cloud Backup;
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup защищаемых ресурсах, а также подключать и отключать защищаемые ресурсы от сервиса;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним ресурсах;
* привязывать политики резервного копирования к защищаемым ресурсам, а также отвязывать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к политикам резервного копирования;
* просматривать информацию о [квотах](../baremetal/concepts/limits.md#baremetal-quotas) сервиса Yandex BareMetal;
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `baremetal.operator`, `baremetal.user` и `backup.user`.

{% note info %}

Роль `baremetal.editor` включает разрешения роли [backup.user](../backup/security/index.md#backup-user), позволяющие подключать серверы к сервису [Yandex Cloud Backup](../backup/index.md), а также привязывать и отвязывать их от [политик резервного копирования](../backup/concepts/policy.md).

Если вы не планируете подключать ваши ресурсы к Cloud Backup и не хотите предоставлять вашим пользователям такие разрешения, вы можете отключить эти возможности с помощью [политики авторизации](concepts/access-control/access-policies.md#backup-denyActivation) `backup.denyActivation`, назначенной на каталог, облако или организацию. Подробнее о том, как создать политику авторизации, читайте в разделе [Создание политики авторизации для ресурса](operations/access-policies/assign.md).

{% endnote %}

#### baremetal.admin {#baremetal-admin}

Роль `baremetal.admin` позволяет управлять серверами BareMetal, приватными подсетями, виртуальными сегментами сети (VRF) и образами операционных систем серверов, а также резервным копированием серверов с помощью сервиса Cloud Backup.

Пользователи с этой ролью могут:
* просматривать информацию о [серверах](../baremetal/concepts/servers.md) BareMetal, в том числе об их [конфигурации](../baremetal/concepts/server-configurations.md);
* арендовать сервера BareMetal и отказываться от их аренды, а также изменять настройки серверов BareMetal;
* просматривать информацию о [приватных подсетях](../baremetal/concepts/private-network.md#private-subnet), а также создавать, изменять и удалять приватные подсети;
* просматривать информацию о [виртуальных сегментах сети (VRF)](../baremetal/concepts/private-network.md#vrf-segment), а также создавать, изменять и удалять VRF;
* просматривать информацию о загруженных образах операционных систем серверов BareMetal, а также загружать, изменять и удалять такие образы;
* переустанавливать операционные системы серверов BareMetal;
* [использовать KVM-консоль](../baremetal/operations/servers/server-kvm.md) серверов;
* использовать [IPMI](https://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface) для управления питанием серверов — включать, выключать и перезагружать их;
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования, а также подключать провайдеров, доступных в Cloud Backup;
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup защищаемых ресурсах, а также подключать и отключать защищаемые ресурсы от сервиса;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним ресурсах;
* привязывать политики резервного копирования к защищаемым ресурсам, а также отвязывать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к политикам резервного копирования;
* просматривать информацию о [квотах](../baremetal/concepts/limits.md#baremetal-quotas) сервиса Yandex BareMetal;
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `baremetal.editor`.

{% note info %}

Роль `baremetal.admin` включает разрешения роли [backup.user](../backup/security/index.md#backup-user), позволяющие подключать серверы к сервису [Yandex Cloud Backup](../backup/index.md), а также привязывать и отвязывать их от [политик резервного копирования](../backup/concepts/policy.md).

Если вы не планируете подключать ваши ресурсы к Cloud Backup и не хотите предоставлять вашим пользователям такие разрешения, вы можете отключить эти возможности с помощью [политики авторизации](concepts/access-control/access-policies.md#backup-denyActivation) `backup.denyActivation`, назначенной на каталог, облако или организацию. Подробнее о том, как создать политику авторизации, читайте в разделе [Создание политики авторизации для ресурса](operations/access-policies/assign.md).

{% endnote %}

Подробнее в [Управление доступом в Yandex BareMetal](../baremetal/security/index.md).


## Yandex Certificate Manager {#certificate-manager-roles}

#### certificate-manager.auditor {#certificate-manager-auditor}

Роль `certificate-manager.auditor` позволяет просматривать информацию о сертификатах и назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать список [сертификатов](../certificate-manager/concepts/index.md#types) и [зависимых](../certificate-manager/concepts/services.md) ресурсов, а также информацию о сертификатах и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [квотах](../certificate-manager/concepts/limits.md#certificate-manager-quotas) сервиса Certificate Manager.

#### certificate-manager.viewer {#certificate-manager-viewer}

Роль `certificate-manager.viewer` позволяет просматривать информацию о сертификатах и назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать список [сертификатов](../certificate-manager/concepts/index.md#types) и [зависимых](../certificate-manager/concepts/services.md) ресурсов, а также информацию о сертификатах и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [квотах](../certificate-manager/concepts/limits.md#certificate-manager-quotas) сервиса Certificate Manager.

Включает разрешения, предоставляемые ролью `certificate-manager.auditor`.

#### certificate-manager.editor {#certificate-manager-editor}

Роль `certificate-manager.editor` позволяет управлять сертификатами, просматривать информацию о них, о назначенных правах доступа к ним и о квотах сервиса Certificate Manager.

Пользователи с этой ролью могут:
* просматривать список [сертификатов](../certificate-manager/concepts/index.md#types) и [зависимых](../certificate-manager/concepts/services.md) ресурсов, а также информацию о сертификатах и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* добавлять, изменять, обновлять и удалять сертификаты;
* просматривать информацию о [квотах](../certificate-manager/concepts/limits.md#certificate-manager-quotas) сервиса Certificate Manager.

Включает разрешения, предоставляемые ролью `certificate-manager.viewer`.

#### certificate-manager.admin {#certificate-manager-admin}

Роль `certificate-manager.admin` позволяет управлять сертификатами и доступом к ним, а также получать содержимое сертификатов.

Пользователи с этой ролью могут:
* просматривать список [сертификатов](../certificate-manager/concepts/index.md#types) и [зависимых](../certificate-manager/concepts/services.md) ресурсов, а также информацию о сертификатах;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к сертификатам и изменять такие права доступа;
* добавлять, изменять, обновлять и удалять сертификаты;
* получать содержимое сертификатов;
* просматривать информацию о [квотах](../certificate-manager/concepts/limits.md#certificate-manager-quotas) сервиса Certificate Manager;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `certificate-manager.editor`.

#### certificate-manager.certificates.downloader {#certificate-manager-certificates-downloader}

Роль `certificate-manager.certificates.downloader` позволяет просматривать список [сертификатов](../certificate-manager/concepts/index.md#types) и информацию о них, а также получать содержимое сертификатов.

Подробнее в [Управление доступом в Certificate Manager](../certificate-manager/security/index.md).


## Yandex Cloud Apps {#cloud-apps-roles}

#### cloudapps.auditor {#cloudapps-auditor}

Роль `cloudapps.auditor` позволяет просматривать метаданные установленных приложений Cloud Apps.

#### cloudapps.viewer {#cloudapps-viewer}

Роль `cloudapps.viewer` позволяет просматривать информацию об установленных приложениях Cloud Apps.

Включает разрешения, предоставляемые ролью `cloudapps.auditor`.

#### cloudapps.editor {#cloudapps-editor}

Роль `cloudapps.editor` позволяет просматривать информацию об установленных приложениях Cloud Apps, а также создавать, изменять и удалять такие приложения.

Включает разрешения, предоставляемые ролью `cloudapps.viewer`.

#### cloudapps.admin {#cloudapps-admin}

Роль `cloudapps.admin` позволяет просматривать информацию об установленных приложениях Cloud Apps, а также создавать, изменять и удалять такие приложения.

Включает разрешения, предоставляемые ролью `cloudapps.editor`.

Подробнее в [Управление доступом в Yandex Cloud Apps](../cloud-apps/security/index.md).


## Yandex Cloud Backup {#backup-roles}

#### backup.auditor {#backup-auditor}

Роль `backup.auditor` позволяет просматривать информацию о защищаемых ресурсах, подключенных к сервису Cloud Backup, о политиках резервного копирования и квотах сервиса, а также об облаке и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним [ресурсах](../backup/concepts/index.md#protected-resources);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к политикам резервного копирования;
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup ресурсах;
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и его статистику.

Назначить роль `backup.auditor` может пользователь с ролью `admin` в облаке или `backup.admin` в каталоге.

#### backup.viewer {#backup-viewer}

Роль `backup.viewer` позволяет просматривать информацию о защищаемых ресурсах, подключенных к сервису Cloud Backup, о политиках резервного копирования и резервных копиях, а также о квотах сервиса, облаке и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к политикам резервного копирования;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним [ресурсах](../backup/concepts/index.md#protected-resources);
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup ресурсах;
* просматривать информацию о [резервных копиях](../backup/concepts/backup.md);
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и его статистику.

Включает разрешения, предоставляемые ролью `backup.auditor`.

Назначить роль `backup.viewer` может пользователь с ролью `admin` в облаке или `backup.admin` в каталоге.

#### backup.user {#backup-user}

Роль `backup.user` позволяет подключать провайдеров резервного копирования, подключать к Cloud Backup защищаемые ресурсы, привязывать к защищаемым ресурсам политики резервного копирования и отвязывать их, а также просматривать информацию о ресурсах и квотах сервиса, об облаке и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования, а также подключать провайдеров, доступных в Cloud Backup;
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup защищаемых ресурсах, а также подключать и отключать защищаемые ресурсы от сервиса;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним ресурсах;
* привязывать политики резервного копирования к защищаемым ресурсам, а также отвязывать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к политикам резервного копирования;
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и его статистику.

Включает разрешения, предоставляемые ролью `backup.auditor`.

Назначить роль `backup.user` может пользователь с ролью `admin` в облаке или `backup.admin` в каталоге.

#### backup.editor {#backup-editor}

Роль `backup.editor` позволяет управлять подключением защищаемых ресурсов к сервису Cloud Backup, управлять политиками резервного копирования, выполнять резервное копирование и восстанавливать защищаемые ресурсы из резервных копий.

Пользователи с этой ролью могут:
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования, а также подключать провайдеров, доступных в Cloud Backup;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним [ресурсах](../backup/concepts/index.md#protected-resources);
* создавать, изменять и удалять политики резервного копирования, а также привязывать, отвязывать и запускать их на защищаемых ресурсах;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к политикам резервного копирования;
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup ресурсах, а также подключать и отключать ресурсы от сервиса;
* просматривать информацию о [резервных копиях](../backup/concepts/backup.md), а также удалять их и восстанавливать из них ресурсы;
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и его статистику.

Включает разрешения, предоставляемые ролями `backup.viewer` и `backup.user`.

Назначить роль `backup.editor` может пользователь с ролью `admin` в облаке или `backup.admin` в каталоге.

#### backup.admin {#backup-admin}

Роль `backup.admin` позволяет управлять политиками резервного копирования и доступом к ним, управлять подключением защищаемых ресурсов к сервису Cloud Backup, выполнять резервное копирование и восстанавливать защищаемые ресурсы из резервных копий.

Пользователи с этой ролью могут:
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования, а также подключать провайдеров, доступных в Cloud Backup;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним [ресурсах](../backup/concepts/index.md#protected-resources);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к политикам резервного копирования и изменять такие права доступа;
* создавать, изменять и удалять политики резервного копирования, а также привязывать, отвязывать и запускать их на защищаемых ресурсах;
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup ресурсах, а также подключать и отключать ресурсы от сервиса;
* просматривать информацию о [резервных копиях](../backup/concepts/backup.md), а также удалять их и восстанавливать из них ресурсы;
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и его статистику.

Включает разрешения, предоставляемые ролью `backup.editor`.

Назначить роль `backup.admin` может пользователь с ролью `admin` в облаке.

Подробнее в [Управление доступом в Cloud Backup](../backup/security/index.md).


## Yandex Cloud Billing {#billing-roles}

#### billing.accounts.member {#billing-accounts-member}

Роль `billing.accounts.member` автоматически выдается при добавлении пользователя в сервисе. Она необходима для показа выбранного [платежного аккаунта](../billing/concepts/billing-account.md) в списке всех аккаунтов пользователя.

#### billing.accounts.owner {#billing-accounts-owner}

Роль `billing.accounts.owner` автоматически выдается при создании платежного аккаунта. Любой пользователь с ролью `billing.accounts.owner` может отозвать эту роль у создателя платежного аккаунта и изменить владельца.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать [коммерческие предложения](../billing/concepts/glossary.md#client-offer);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к платежным аккаунтам и изменять такие права доступа;
* подключать, отключать, изменять тарифный план [технической поддержки](../support/overview.md), а также изменять платежный аккаунт, с которого будет списываться плата по тарифу;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* создавать [экспорт детализации](../billing/operations/get-folder-report.md);
* создавать [уведомления о потреблении](../billing/concepts/budget.md);
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета;
* пополнять лицевой счет с помощью банковской карты;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к платежному аккаунту;
* переименовывать платежные аккаунты;
* изменять контакты плательщика;
* изменять платежные реквизиты;
* [изменять](../billing/operations/pin-card.md#change_card) банковскую карту;
* [изменять](../billing/operations/change-payment-method.md) способ оплаты;
* активировать промокоды;
* активировать [пробный период](../billing/concepts/trial-period.md);
* активировать [платную версию](../getting-started/free-trial/concepts/upgrade-to-paid.md);
* [удалять](../billing/operations/delete-account.md) платежные аккаунты.

{% endcut %}

{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* [создавать](../partner/operations/pin-client.md#client-entry) записи о клиентах ([сабаккаунты](../partner/terms.md#sub-account));
* просматривать список и данные сабаккаунтов, в т.ч. персональные данные;
* обновлять данные записей о сабаккаунтах;
* активировать сабаккаунты;
* приостанавливать работу сабаккаунтов;
* возобновлять работу сабаккаунтов;
* удалять сабаккаунты (до подтверждения клиентом);
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к сабаккаунтам;
* [управлять](../partner/operations/access/partners-account.md) назначенными правами доступа к сабаккаунтам;
* [просматривать](../partner/operations/get-client-stat.md) потребление сервисов клиентами;
* просматривать историю начисления [рибейта](../partner/terms.md#rebate);
* выводить рибейт;
* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* выводить [вознаграждение](../partner/program/referral.md#premium) по реферальной программе;
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок;
* создавать реферальные ссылки;
* активировать реферальные ссылки;
* изменять реферальные ссылки;
* просматривать список [партнерских премий](../partner/portal.md#premium) и информацию о них.

{% endcut %}

Включает разрешения, предоставляемые ролями `billing.accounts.admin` и `billing.accounts.varWithoutDiscounts`.

#### billing.accounts.viewer {#billing-accounts-viewer}

Роль `billing.accounts.viewer` назначается на платежный аккаунт. Позволяет просматривать данные платежного аккаунта, получать информацию о потреблении ресурсов, проверять расходы, выгружать акты сверки и отчетные документы.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов.

{% endcut %}


{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок.

{% endcut %}

#### billing.accounts.accountant {#billing-accounts-accountant}

Роль `billing.accounts.accountant` назначается на платежный аккаунт. Позволяет просматривать данные платежного аккаунта, получать информацию о потреблении ресурсов, проверять расходы, выгружать акты сверки и отчетные документы, создавать новый акт сверки, пополнять лицевой счет с помощью расчетного счета.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета.

{% endcut %}


{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок;
* просматривать историю начисления [рибейта](../partner/terms.md#rebate).

{% endcut %}

Включает разрешения, предоставляемые ролью `billing.accounts.viewer`.

#### billing.accounts.editor {#billing-accounts-editor}

Роль `billing.accounts.editor` назначается на платежный аккаунт. Позволяет получать счета на оплату, активировать промокоды, привязывать облака и сервисы к платежному аккаунту, создавать экспорт детализации, создавать уведомления о потреблении и генерировать акты сверки.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать [коммерческие предложения](../billing/concepts/glossary.md#client-offer);
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* создавать [экспорт детализации](../billing/operations/get-folder-report.md);
* создавать [уведомления о потреблении](../billing/concepts/budget.md);
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к платежному аккаунту;
* переименовывать платежные аккаунты;
* активировать промокоды.

{% endcut %}

{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* просматривать историю начисления [рибейта](../partner/terms.md#rebate);
* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* выводить [вознаграждение](../partner/program/referral.md#premium) по реферальной программе;
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок;
* создавать реферальные ссылки;
* активировать реферальные ссылки;
* изменять реферальные ссылки;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к [сабаккаунтам](../partner/terms.md#sub-account).

{% endcut %}

Включает разрешения, предоставляемые ролью `billing.accounts.viewer`.

#### billing.accounts.admin {#billing-accounts-admin}

Роль `billing.accounts.admin` назначается на платежный аккаунт и позволяет управлять доступами к платежному аккаунту (кроме роли `billing.accounts.owner`).

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать [коммерческие предложения](../billing/concepts/glossary.md#client-offer);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к платежным аккаунтам и изменять такие права доступа (за исключением назначения и отзыва роли `billing.accounts.owner`);
* подключать, отключать, изменять тарифный план [технической поддержки](../support/overview.md), а также изменять платежный аккаунт, с которого будет списываться плата по тарифу;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* создавать [экспорт детализации](../billing/operations/get-folder-report.md);
* создавать [уведомления о потреблении](../billing/concepts/budget.md);
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к платежному аккаунту;
* переименовывать платежные аккаунты;
* активировать промокоды.

{% endcut %}

{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* [создавать](../partner/operations/pin-client.md#client-entry) записи о клиентах ([сабаккаунты](../partner/terms.md#sub-account));
* просматривать список и данные сабаккаунтов, включая персональные данные;
* активировать сабаккаунты;
* приостанавливать работу сабаккаунтов;
* возобновлять работу сабаккаунтов;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к сабаккаунтам;
* [управлять](../partner/operations/access/partners-account.md) назначенными правами доступа к сабаккаунтам;
* [просматривать](../partner/operations/get-client-stat.md) потребление сервисов клиентами;
* просматривать историю начисления [рибейта](../partner/terms.md#rebate);
* выводить рибейт;
* просматривать присвоенные [специализации](../partner/specializations/index.md);
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* выводить [вознаграждение](../partner/program/referral.md#premium) по реферальной программе;
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* просматривать список реферальных ссылок;
* создавать реферальные ссылки;
* активировать реферальные ссылки;
* изменять реферальные ссылки;
* просматривать список [партнерских премий](../partner/portal.md#premium) и информацию о них.

{% endcut %}

Включает разрешения, предоставляемые ролями `billing.accounts.editor`, `billing.accounts.partnerAdmin` и `billing.partners.editor`.

#### billing.accounts.varWithoutDiscounts {#billing-accounts-var-without-discounts}

Роль `billing.accounts.varWithoutDiscounts` назначается на платежный аккаунт. Предоставляет партнерским аккаунтам все права администратора, кроме возможности получать информацию о скидках.

{% cut "В сервисе Yandex Cloud Billing пользователи с этой ролью могут:" %}

* показывать [платежные аккаунты](../billing/concepts/billing-account.md) в списке всех аккаунтов;
* просматривать данные платежных аккаунтов;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к платежным аккаунтам;
* просматривать и скачивать [отчетные (закрывающие) документы](../billing/payment/documents.md);
* генерировать новые [акты сверки](../billing/concepts/act.md#reconciliation-report);
* просматривать и скачивать сгенерированные акты сверки;
* получать и просматривать уведомления о потреблении;
* проверять расходы;
* [просматривать детализацию](../billing/operations/check-charges.md);
* [выполнять API-запросы](../billing/operations/get-charges-via-api.md) для получения детализации расходов;
* создавать [экспорт детализации](../billing/operations/get-folder-report.md);
* создавать [уведомления о потреблении](../billing/concepts/budget.md);
* пополнять [лицевой счет](../billing/concepts/personal-account.md) с помощью расчетного счета;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к платежному аккаунту;
* переименовывать платежные аккаунты;
* активировать промокоды.

{% endcut %}

{% cut "На партнерском портале Yandex Cloud пользователи с этой ролью могут:" %}

* [создавать](../partner/operations/pin-client.md#client-entry) записи о клиентах ([сабаккаунты](../partner/terms.md#sub-account));
* просматривать список и данные сабаккаунтов;
* активировать сабаккаунты;
* приостанавливать работу сабаккаунтов;
* возобновлять работу сабаккаунтов;
* привязывать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud) к сабаккаунтам;
* [управлять](../partner/operations/access/partners-account.md) назначенными правами доступа к сабаккаунтам;
* просматривать историю начисления [рибейта](../partner/terms.md#rebate);
* выводить рибейт;
* просматривать историю начисления вознаграждений по [реферальной программе](../partner/program/referral.md);
* выводить [вознаграждение](../partner/program/referral.md#premium) по реферальной программе;
* просматривать статус расчетов с [компанией-реферером](../partner/terms.md#referral-partner);
* создавать реферальные ссылки;
* активировать реферальные ссылки;
* изменять реферальные ссылки;
* [просматривать](../partner/operations/get-client-stat.md) потребление сервисов клиентами.

{% endcut %}

Включает разрешения, предоставляемые ролью `billing.partners.editor`.

#### billing.partners.editor {#billing-partners-editor}

Роль `billing.partners.editor` назначается на [платежный аккаунт](../billing/concepts/billing-account.md) и дает право редактировать информацию о [партнере](../partner/program/var.md) и его продуктах в [партнерском каталоге](../partner/program/var-tools.md#catalog).

Подробнее в [Управление доступом в сервисе Yandex Cloud Billing](../billing/security/index.md).


## Yandex Cloud CDN {#cdn-roles}

#### cdn.viewer {#cdn-viewer}

Роль `cdn.viewer` позволяет просматривать информацию о каталоге, [группах источников](../cdn/concepts/origins.md), [CDN-ресурсах](../cdn/concepts/resource.md) и [квотах](../cdn/concepts/limits.md#cdn-quotas) сервиса Cloud CDN.

#### cdn.editor {#cdn-editor}

Роль `cdn.editor` позволяет управлять ресурсами сервиса Cloud CDN, а также просматривать информацию о квотах сервиса и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о [группах источников](../cdn/concepts/origins.md), а также создавать, изменять и удалять их;
* просматривать информацию о [CDN-ресурсах](../cdn/concepts/resource.md), а также создавать, изменять и удалять их;
* управлять [выгрузкой логов](../cdn/concepts/logs.md) запросов к CDN-серверам;
* управлять [экранированием источников](../cdn/concepts/origins-shielding.md);
* просматривать информацию о [квотах](../cdn/concepts/limits.md#cdn-quotas) сервиса Cloud CDN;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `cdn.viewer`.

#### cdn.admin {#cdn-admin}

Роль `cdn.admin` позволяет управлять ресурсами сервиса Cloud CDN, а также просматривать информацию о квотах сервиса и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о [группах источников](../cdn/concepts/origins.md), а также создавать, изменять и удалять их;
* просматривать информацию о [CDN-ресурсах](../cdn/concepts/resource.md), а также создавать, изменять и удалять их;
* управлять [выгрузкой логов](../cdn/concepts/logs.md) запросов к CDN-серверам;
* управлять [экранированием источников](../cdn/concepts/origins-shielding.md);
* просматривать информацию о [квотах](../cdn/concepts/limits.md#cdn-quotas) сервиса Cloud CDN;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `cdn.editor`.

Позже роль получит дополнительные возможности.

Подробнее в [Управление доступом в Cloud CDN](../cdn/security/index.md).


## Yandex Cloud Detection and Response {#ycdr-roles}

#### ycdr.admin {#ycdr-admin}

Роль `ycdr.admin` позволяет просматривать дашборды и управлять ресурсами YCDR в рамках SIEM-инстанса, включая запросы, расследования и датасеты.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о URL-адресах для встраивания дашбордов YCDR;
* просматривать информацию о [расследованиях](../siem/concepts/investigations.md), а также создавать, обновлять, удалять и выполнять расследования;
* просматривать информацию о [датасетах](../siem/concepts/investigations.md#datasets-schema), а также создавать, обновлять и удалять датасеты;
* просматривать информацию о [запросах](../siem/concepts/queries.md), а также создавать, обновлять, удалять и выполнять запросы;
* просматривать информацию об инстансах [Yandex SIEM](../siem/concepts/index.md) и [YCDR](../ycdr/concepts/index.md).

{% endcut %}

Роль должна быть выдана на уровне организации.

Чтобы сервис Yandex Cloud Detection and Response мог обрабатывать алерты из модуля Security Deck Алерты, пользователю также нужно назначить роль `security-deck.editor` на уровне каталога, с которого собираются алерты.

Включает разрешения, предоставляемые ролью `ycem.inspector`.


## Yandex Cloud DNS {#dns-roles}

#### dns.auditor {#dns-auditor}

Роль `dns.auditor` позволяет просматривать информацию о [DNS-зонах](../dns/concepts/dns-zone.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](../dns/concepts/limits.md#cloud-dns-quotas) сервиса Cloud DNS. Роль не дает доступа к [ресурсным записям](../dns/concepts/resource-record.md).

#### dns.viewer {#dns-viewer}

Роль `dns.viewer` позволяет просматривать информацию о [DNS-зонах](../dns/concepts/dns-zone.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [ресурсных записях](../dns/concepts/resource-record.md), а также о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](../dns/concepts/limits.md#cloud-dns-quotas) сервиса Cloud DNS.

Включает разрешения, предоставляемые ролью `dns.auditor`.

#### dns.editor {#dns-editor}

Роль `dns.editor` позволяет управлять DNS-зонами и ресурсными записями, а также просматривать информацию о каталоге и квотах сервиса Cloud DNS.

Пользователи с этой ролью могут:
* просматривать информацию о [DNS-зонах](../dns/concepts/dns-zone.md), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о [ресурсных записях](../dns/concepts/resource-record.md), а также создавать, изменять и удалять их;
* создавать вложенные публичные DNS-зоны;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к DNS-зонам;
* просматривать информацию о [квотах](../dns/concepts/limits.md#cloud-dns-quotas) сервиса Cloud DNS;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `dns.viewer`.

#### dns.firewallUser {#dns-firewallUser}

Роль `dns.firewallUser` позволяет использовать облака, каталоги и облачные сети в качестве ресурсов для DNS-фильтров, а также просматривать информацию о ресурсах и квотах сервиса Cloud DNS.

Пользователи с этой ролью могут:
* просматривать информацию о DNS-фильтрах и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* использовать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоги](../resource-manager/concepts/resources-hierarchy.md#folder) и [облачные сети](../vpc/concepts/network.md#network) в качестве ресурсов для DNS-фильтров;
* просматривать информацию о [DNS-зонах](../dns/concepts/dns-zone.md) и назначенных правах доступа к ним;
* просматривать информацию о [квотах](../dns/concepts/limits.md#cloud-dns-quotas) сервиса Cloud DNS;
* просматривать информацию о каталоге.

Включает разрешения, предоставляемые ролью `dns.auditor`.

#### dns.firewallEditor {#dns-firewallEditor}

Роль `dns.firewallEditor` позволяет управлять DNS-фильтрами и использовать облака, каталоги и облачные сети в качестве ресурсов для них.

Пользователи с этой ролью могут:
* просматривать информацию о DNS-фильтрах и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, изменять и удалять DNS-фильтры;
* использовать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоги](../resource-manager/concepts/resources-hierarchy.md#folder) и [облачные сети](../vpc/concepts/network.md#network) в качестве ресурсов для DNS-фильтров;
* просматривать информацию о [DNS-зонах](../dns/concepts/dns-zone.md) и назначенных правах доступа к ним;
* просматривать информацию о [квотах](../dns/concepts/limits.md#cloud-dns-quotas) сервиса Cloud DNS;
* просматривать информацию о каталоге.

Включает разрешения, предоставляемые ролью `dns.firewallUser`.

#### dns.admin {#dns-admin}

Роль `dns.admin` позволяет управлять ресурсами сервиса Cloud DNS и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [DNS-зонам](../dns/concepts/dns-zone.md) и DNS-фильтрам, а также изменять такие права доступа;
* просматривать информацию о DNS-зонах, а также создавать, использовать, изменять и удалять их;
* создавать вложенные публичные DNS-зоны;
* просматривать информацию о DNS-фильтрах, а также создавать, изменять и удалять их;
* использовать [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоги](../resource-manager/concepts/resources-hierarchy.md#folder) и [облачные сети](../vpc/concepts/network.md#network) в качестве ресурсов для DNS-фильтров;
* просматривать информацию о [ресурсных записях](../dns/concepts/resource-record.md), а также создавать, изменять и удалять их;
* просматривать информацию о [квотах](../dns/concepts/limits.md#cloud-dns-quotas) сервиса Cloud DNS;
* просматривать информацию о каталоге.

Включает разрешения, предоставляемые ролями `dns.editor` и `dns.firewallEditor`.

Подробнее в [Управление доступом в Cloud DNS](../dns/security/index.md).


## Yandex Cloud Functions {#functions-roles}

#### functions.auditor {#functions-auditor}

Роль `functions.auditor` позволяет просматривать информацию о функциях, триггерах и подключениях к управляемым БД.

Пользователи с этой ролью могут:
* просматривать список [функций](../functions/concepts/function.md) и информацию о них;
* просматривать список [триггеров](../functions/concepts/trigger/index.md) и информацию о них;
* просматривать список подключений к БД и информацию о таких подключениях;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ресурсам сервиса Cloud Functions.

#### functions.viewer {#functions-viewer}

Роль `functions.viewer` позволяет просматривать информацию о функциях, триггерах и подключениях к управляемым БД, а также о квотах сервиса Cloud Functions.

Пользователи с этой ролью могут:
* просматривать список [функций](../functions/concepts/function.md) и информацию о них;
* просматривать список [триггеров](../functions/concepts/trigger/index.md) и информацию о них;
* просматривать список подключений к БД и информацию о таких подключениях;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ресурсам сервиса Cloud Functions;
* просматривать информацию о [квотах](../functions/concepts/limits.md#functions-quotas) сервиса Cloud Functions;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `functions.auditor`.

#### functions.functionInvoker {#functions-functionInvoker}

Роль `functions.functionInvoker` позволяет вызывать [функции](../functions/concepts/function.md).

#### functions.editor {#functions-editor}

Роль `functions.editor` позволяет управлять функциями, триггерами, API-шлюзами и подключениями к управляемым БД.

Пользователи с этой ролью могут:
* просматривать список [функций](../functions/concepts/function.md) и информацию о них, а также создавать функции и их [версии](../functions/concepts/function.md#version), изменять, вызывать и удалять функции;
* просматривать переменные [окружения](../functions/concepts/runtime/environment-variables.md) и программный код версий функций;
* просматривать список [триггеров](../functions/concepts/trigger/index.md) и информацию о них, а также создавать, останавливать, запускать, изменять и удалять триггеры;
* просматривать список подключений к базам данных и информацию о таких подключениях, а также создавать, изменять и удалять подключения к БД и подключаться к БД из функций;
* создавать, изменять и удалять [API-шлюзы](../api-gateway/concepts/index.md);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ресурсам сервиса Cloud Functions;
* просматривать информацию о [квотах](../functions/concepts/limits.md#functions-quotas) сервиса Cloud Functions;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `functions.viewer`.

#### functions.mdbProxiesUser {#functions-mdbProxiesUser}

Роль `functions.mdbProxiesUser` позволяет подключаться к управляемым БД из [функций](../functions/concepts/function.md).

#### functions.admin {#functions-admin}

Роль `functions.admin` позволяет управлять функциями, триггерами, API-шлюзами и подключениями к управляемым БД, а также доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ресурсам сервиса Cloud Functions и изменять права доступа;
* просматривать список [функций](../functions/concepts/function.md) и информацию о них, а также создавать функции и их [версии](../functions/concepts/function.md#version), изменять, вызывать и удалять функции;
* просматривать переменные [окружения](../functions/concepts/runtime/environment-variables.md) и программный код версий функций;
* просматривать список [триггеров](../functions/concepts/trigger/index.md) и информацию о них, а также создавать, останавливать, запускать, изменять и удалять триггеры;
* просматривать список подключений к базам данных и информацию о таких подключениях, а также создавать, изменять и удалять подключения к БД и подключаться к БД из функций;
* создавать, изменять и удалять [API-шлюзы](../api-gateway/concepts/index.md);
* просматривать информацию о [квотах](../functions/concepts/limits.md#functions-quotas) сервиса Cloud Functions;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `functions.editor`.

Подробнее в [Управление доступом в Cloud Functions](../functions/security/index.md).


## Yandex Cloud Interconnect {#interconnect-roles}

#### cic.auditor {#cic-auditor}

Роль `cic.auditor` позволяет просматривать информацию о ресурсах сервиса Cloud Interconnect.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [точках присутствия](../interconnect/concepts/pops.md);
* просматривать информацию о [партнерах CIC](../interconnect/concepts/partners.md);
* просматривать информацию о [транковых подключениях](../interconnect/concepts/trunk.md);
* просматривать информацию о [приватных соединениях](../interconnect/concepts/priv-con.md);
* просматривать информацию о [публичных соединениях](../interconnect/concepts/pub-con.md);
* просматривать информацию о [квотах](../interconnect/concepts/limits.md#interconnect-quotas) сервиса Cloud Interconnect;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

#### cic.viewer {#cic-viewer}

Роль `cic.viewer` позволяет просматривать информацию о ресурсах сервиса Cloud Interconnect.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [точках присутствия](../interconnect/concepts/pops.md);
* просматривать информацию о [партнерах CIC](../interconnect/concepts/partners.md);
* просматривать информацию о [транковых подключениях](../interconnect/concepts/trunk.md);
* просматривать информацию о [приватных соединениях](../interconnect/concepts/priv-con.md);
* просматривать информацию о [публичных соединениях](../interconnect/concepts/pub-con.md);
* просматривать информацию о [квотах](../interconnect/concepts/limits.md#interconnect-quotas) сервиса Cloud Interconnect;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `cic.auditor`.

#### cic.user {#cic-user}

Роль `cic.user` позволяет использовать [приватные соединения](../interconnect/concepts/priv-con.md).

Включает разрешения, предоставляемые ролью `cic.viewer`.

#### cic.editor {#cic-editor}

Роль `cic.editor` позволяет управлять транковыми подключениями, приватными и публичными соединениями, а также просматривать информацию о квотах и ресурсах сервиса Cloud Interconnect.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [транковых подключениях](../interconnect/concepts/trunk.md), а также создавать, изменять и удалять их;
* просматривать информацию о [приватных соединениях](../interconnect/concepts/priv-con.md), а также создавать, изменять и удалять их;
* просматривать информацию о [публичных соединениях](../interconnect/concepts/pub-con.md), а также создавать, изменять и удалять их;
* просматривать информацию о [точках присутствия](../interconnect/concepts/pops.md);
* просматривать информацию о [партнерах CIC](../interconnect/concepts/partners.md);
* просматривать информацию о [квотах](../interconnect/concepts/limits.md#interconnect-quotas) сервиса Cloud Interconnect;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `cic.viewer`.

#### cic.admin {#cic-admin}

Роль `cic.admin` позволяет управлять ресурсами сервиса Cloud Interconnect.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [транковых подключениях](../interconnect/concepts/trunk.md), а также создавать, изменять и удалять их;
* просматривать информацию о [приватных соединениях](../interconnect/concepts/priv-con.md), а также создавать, изменять и удалять их;
* просматривать информацию о [публичных соединениях](../interconnect/concepts/pub-con.md), а также создавать, изменять и удалять их;
* просматривать информацию о [точках присутствия](../interconnect/concepts/pops.md);
* просматривать информацию о [партнерах CIC](../interconnect/concepts/partners.md);
* просматривать информацию о [квотах](../interconnect/concepts/limits.md#interconnect-quotas) сервиса Cloud Interconnect;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `cic.editor`.

#### cic.secretViewer {#cic-secretviewer}

Роль `cic.secretViewer` позволяет получать секреты [приватных](../interconnect/concepts/priv-con.md) и [публичных](../interconnect/concepts/pub-con.md) соединений Cloud Interconnect.

#### cic.secretEditor {#cic-secreteditor}

Роль `cic.secretEditor` позволяет получать и изменять секреты [приватных](../interconnect/concepts/priv-con.md) и [публичных](../interconnect/concepts/pub-con.md) соединений Cloud Interconnect.

Включает разрешения, предоставляемые ролью `cic.secretViewer`.

Подробнее в [Управление доступом в Cloud Interconnect](../interconnect/security/index.md).


## Yandex Cloud Marketplace {#marketplace-roles}

### Роли партнера {#marketplace-partner-roles}

#### marketplace.meteringAgent {#marketplace-meteringagent}

Роль `marketplace.meteringAgent` позволяет регистрировать потребление [продуктов](../marketplace/concepts/product.md) Marketplace.

Роль позволяет [партнеру](../marketplace/quickstart.md):
* авторизовывать приложения в Metering API;
* отслеживать установленные [метрики приложений](../marketplace/concepts/api-usage.md#guidelines), чтобы [тарифицировать](../marketplace/concepts/tariff.md) их потребление.

Роль можно назначить на [сервисный аккаунт](concepts/users/service-accounts.md), от имени которого отправляются метрики потребления.

#### license-manager.saasSubscriptionSupervisor {#license-manager-saasSubscriptionSupervisor}

Роль `license-manager.saasSubscriptionSupervisor` позволяет просматривать информацию о [подписках](../marketplace/concepts/users/subscription.md) и их привязках к ресурсам, приложениям или сервисам, а также создавать такие привязки.

Роль предназначена для продуктов SaaS и может быть назначена на [сервисный аккаунт](concepts/users/service-accounts.md), от имени которого будут создаваться привязки к ресурсам, приложениям или сервисам.

#### marketplace.productInstances.saasSupervisor {#marketplace-productInstances-saasSupervisor}

Роль `marketplace.productInstances.saasSupervisor` позволяет просматривать информацию об установленных SaaS-[продуктах](../marketplace/concepts/product.md) Marketplace и активировать такие продукты.

#### marketplace.product.creator {#marketplace-product-creator}

Роль `marketplace.product.creator` позволяет создавать [продукты Marketplace](../marketplace/concepts/product.md) в [профиле партнера](../marketplace/quickstart.md#registration) и управлять доступом к таким продуктам.

#### marketplace.product.admin {#marketplace-product-admin}

Роль `marketplace.product.admin` позволяет управлять продуктами Marketplace и доступом к ним, а также их версиями, тарифами, пробными периодами, формами и заявками на модерацию.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных правах доступа к продуктам, а также изменять такие права доступа;
* просматривать информацию о [продуктах](../marketplace/concepts/product.md), а также создавать и изменять их;
* просматривать список [версий](../marketplace/concepts/version.md) продуктов и информацию о них, а также создавать, изменять и удалять версии продуктов;
* просматривать список [тарифов](../marketplace/concepts/tariff.md) на продукты и информацию о тарифах, а также создавать и редактировать тарифы;
* просматривать информацию о [пробных периодах](../marketplace/concepts/trial-period.md) продуктов, а также создавать, изменять и удалять пробные периоды;
* просматривать список заявок на модерацию продуктов и информацию о таких заявках, а также создавать, изменять, применять и удалять их;
* просматривать список форм продуктов и информацию о них, а также создавать, изменять и удалять формы продуктов;
* просматривать список категорий продуктов.

#### marketplace.publishers.reportViewer {#marketplace-publishers-reportViewer}

Роль `marketplace.publishers.reportViewer` позволяет просматривать отчеты по [продуктам Marketplace](../marketplace/concepts/product.md) в [профиле партнера](../marketplace/quickstart.md#registration).

#### marketplace.publishers.viewer {#marketplace-publishers-viewer}

Роль `marketplace.publishers.viewer` позволяет просматривать информацию о профиле партнера и продуктах Marketplace в нем, а также обращаться в техническую поддержку.

Пользователи с этой ролью могут:
* просматривать список доступных [профилей партнера](../marketplace/quickstart.md#registration), информацию о них и о назначенных правах доступа к ним;
* просматривать список [версий](../marketplace/concepts/version.md) продуктов партнера и информацию о таких версиях;
* просматривать список заявок на модерацию продуктов партнера и информацию о таких заявках;
* создавать [обращения](../support/overview.md) в техническую поддержку, просматривать их и оставлять в них комментарии, а также закрывать такие обращения.

Включает разрешения, предоставляемые ролью `marketplace.publishers.member`.

#### marketplace.publishers.editor {#marketplace-publishers-editor}

Роль `marketplace.publishers.editor` позволяет управлять продуктами Marketplace и доступом к ним, их версиями, тарифами, пробными периодами, формами и заявками на модерацию, а также обращаться в техническую поддержку.

Пользователи с этой ролью могут:
* просматривать список доступных [профилей партнера](../marketplace/quickstart.md#registration), информацию о них и о назначенных правах доступа к ним;
* просматривать информацию о назначенных правах доступа к продуктам, а также изменять такие права доступа;
* просматривать информацию о [продуктах](../marketplace/concepts/product.md), а также создавать и изменять их;
* просматривать список [версий](../marketplace/concepts/version.md) продуктов и информацию о них, а также создавать, изменять и удалять версии продуктов;
* просматривать список [тарифов](../marketplace/concepts/tariff.md) на продукты и информацию о тарифах, а также создавать и редактировать тарифы;
* просматривать список [пробных периодов](../marketplace/concepts/trial-period.md) продуктов и информацию о них, а также создавать, изменять и удалять пробные периоды;
* просматривать список заявок на модерацию продуктов и информацию о таких заявках, а также создавать, изменять, применять и удалять их;
* просматривать список форм продуктов и информацию о них, а также создавать, изменять и удалять формы продуктов;
* просматривать список категорий продуктов;
* создавать [обращения](../support/overview.md) в техническую поддержку, просматривать их и оставлять в них комментарии, а также закрывать такие обращения.

Включает разрешения, предоставляемые ролями `marketplace.publishers.viewer` и `marketplace.product.admin`.

#### marketplace.publishers.admin {#marketplace-publishers-admin}

Роль `marketplace.publishers.admin` позволяет управлять доступом к профилю партнера, управлять продуктами Marketplace и доступом к ним, их версиями, тарифами, пробными периодами, формами и заявками на модерацию, а также просматривать отчеты по продуктам Marketplace в профиле партнера.

Пользователи с этой ролью могут:
* просматривать список доступных [профилей партнера](../marketplace/quickstart.md#registration), информацию о них и о назначенных правах доступа к ним, а также изменять такие права доступа;
* просматривать информацию о назначенных правах доступа к продуктам, а также изменять такие права доступа;
* просматривать информацию о [продуктах](../marketplace/concepts/product.md), а также создавать и изменять их;
* просматривать список [версий](../marketplace/concepts/version.md) продуктов и информацию о них, а также создавать, изменять и удалять версии продуктов;
* просматривать список [тарифов](../marketplace/concepts/tariff.md) на продукты и информацию о тарифах, а также создавать и редактировать тарифы;
* просматривать информацию о [пробных периодах](../marketplace/concepts/trial-period.md) продуктов, а также создавать, изменять и удалять пробные периоды;
* просматривать список заявок на модерацию продуктов и информацию о таких заявках, а также создавать, изменять, применять и удалять их;
* просматривать список форм продуктов и информацию о них, а также создавать, изменять и удалять формы продуктов;
* просматривать список категорий продуктов;
* просматривать отчеты по продуктам Marketplace в профиле партнера;
* создавать [обращения](../support/overview.md) в техническую поддержку, просматривать их и оставлять в них комментарии, а также закрывать такие обращения.

Включает разрешения, предоставляемые ролями `marketplace.publishers.editor` и `marketplace.publishers.reportViewer`.

#### marketplace.publishers.owner {#marketplace-publishers-owner}

Роль `marketplace.publishers.owner` позволяет управлять доступом к профилю партнера, управлять продуктами Marketplace и доступом к ним, их версиями, тарифами, пробными периодами, формами и заявками на модерацию, а также просматривать отчеты по продуктам Marketplace в профиле партнера.

Роль выдается владельцу платежного аккаунта при создании профиля партнера и не может быть переназначена.

Пользователи с этой ролью могут:
* просматривать список доступных [профилей партнера](../marketplace/quickstart.md#registration), информацию о них и о назначенных правах доступа к ним, а также изменять такие права доступа;
* просматривать информацию о назначенных правах доступа к продуктам, а также изменять такие права доступа;
* просматривать информацию о [продуктах](../marketplace/concepts/product.md), а также создавать и изменять их;
* просматривать список [версий](../marketplace/concepts/version.md) продуктов и информацию о них, а также создавать, изменять и удалять версии продуктов;
* просматривать список [тарифов](../marketplace/concepts/tariff.md) на продукты и информацию о тарифах, а также создавать и редактировать тарифы;
* просматривать список [пробных периодов](../marketplace/concepts/trial-period.md) продуктов и информацию о них, а также создавать, изменять и удалять пробные периоды;
* просматривать список заявок на модерацию продуктов и информацию о таких заявках, а также создавать, изменять, применять и удалять их;
* просматривать список форм продуктов и информацию о них, а также создавать, изменять и удалять формы продуктов;
* просматривать список категорий продуктов;
* просматривать отчеты по продуктам Marketplace в профиле партнера;
* создавать [обращения](../support/overview.md) в техническую поддержку, просматривать их и оставлять в них комментарии, а также закрывать такие обращения.

Включает разрешения, предоставляемые ролью `marketplace.publishers.admin`.

#### marketplace.publishers.member {#marketplace-publishers-member}

Роль `marketplace.publishers.member` предоставляет права участника [профиля партнера](../marketplace/quickstart.md#registration), но не дает доступа к ресурсам профиля. Чтобы предоставить пользователю доступ к [продуктам](../marketplace/concepts/product.md) или отчетам в профиле партнера, дополнительно назначьте ему роль `marketplace.publishers.viewer`, `marketplace.publishers.editor`, `marketplace.publishers.admin` или `marketplace.publishers.owner`.

Подробнее в [Управление доступом партнера в Marketplace](../marketplace/security/partners.md).


### Роли пользователя {#marketplace-user-roles}

#### license-manager.auditor {#license-manager-auditor}

Роль `license-manager.auditor` позволяет просматривать информацию о [подписках](../marketplace/concepts/users/subscription.md).

#### license-manager.viewer {#license-manager-viewer}

Роль `license-manager.viewer` позволяет просматривать информацию о [подписках](../marketplace/concepts/users/subscription.md) и их [привязках](../marketplace/operations/users/lock-subscription.md) к ресурсу, приложению или сервису.

Включает разрешения, предоставляемые ролью `license-manager.auditor`.

#### license-manager.user {#license-manager-user}

Роль `license-manager.user` позволяет управлять подписками, а также просматривать информацию о них и их привязках к ресурсам, приложениям или сервисам.

Пользователи с этой ролью могут:
* просматривать информацию о [подписках](../marketplace/concepts/users/subscription.md) и их привязках к ресурсам, приложениям или сервисам; 
* [покупать](../marketplace/operations/users/buy-subscription.md) подписки;
* [отключать](../marketplace/operations/users/cancel-subscription.md) автопродление подписок;
* [привязывать](../marketplace/operations/users/lock-subscription.md) подписки к ресурсам, приложениям или сервисам и [отвязывать](../marketplace/operations/users/unlock-subscription.md) подписки от них;
* [перемещать](../marketplace/operations/users/move-subscription.md) подписки между каталогами.

Включает разрешения, предоставляемые ролью `license-manager.viewer`.

#### license-manager.subscriptionAgent {#license-manager-subscriptionAgent}

Роль `license-manager.subscriptionAgent` позволяет [привязывать](../marketplace/operations/users/lock-subscription.md) подписки к ресурсам, приложениям или сервисам, а также просматривать информацию о [подписках](../marketplace/concepts/users/subscription.md) и их привязках к ресурсам, приложениям или сервисам.

#### marketplace.productInstances.auditor {#marketplace-productInstances-auditor}

Роль `marketplace.productInstances.auditor` позволяет просматривать информацию об установленных [продуктах](../marketplace/concepts/product.md) Marketplace и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также просматривать метаданные [каталога](../resource-manager/concepts/resources-hierarchy.md#folder).

#### marketplace.productInstances.viewer {#marketplace-productInstances-viewer}

Роль `marketplace.productInstances.viewer` позволяет просматривать информацию об установленных [продуктах](../marketplace/concepts/product.md) Marketplace и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `marketplace.productInstances.auditor`.

#### marketplace.productInstances.user {#marketplace-productInstances-user}

Роль `marketplace.productInstances.user` позволяет просматривать информацию об установленных [продуктах](../marketplace/concepts/product.md) Marketplace, активировать и деактивировать их, просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ним, а также информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `marketplace.productInstances.viewer`.

#### marketplace.productInstances.editor {#marketplace-productInstances-editor}

Роль `marketplace.productInstances.editor` позволяет управлять установленными продуктами Marketplace.

Пользователи с этой ролью могут:
* просматривать информацию об установленных [продуктах](../marketplace/concepts/product.md) Marketplace и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать продукты Marketplace, изменять их метаданные, а также активировать и деактивировать продукты Marketplace;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `marketplace.productInstances.user`.

#### marketplace.productInstances.admin {#marketplace-productInstances-admin}

Роль `marketplace.productInstances.admin` позволяет управлять установленными продуктами Marketplace и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию об установленных [продуктах](../marketplace/concepts/product.md) Marketplace;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к установленным продуктам Marketplace и изменять такие права доступа;
* создавать продукты Marketplace, изменять их метаданные, а также активировать и деактивировать продукты Marketplace;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `marketplace.productInstances.editor`.

Подробнее в [Управление доступом пользователя в Marketplace](../marketplace/security/index.md).


## Yandex Cloud Notification Service {#cns-roles}

#### notifications.auditor {#notifications-auditor}

Роль `notifications.auditor` позволяет просматривать метаданные всех [каналов уведомлений](../notifications/concepts/index.md#channels), метаданные [топиков](../notifications/concepts/topics.md), а также информацию о [квотах](../notifications/concepts/limits.md) сервиса Cloud Notification Service.

#### notifications.viewer {#notifications-viewer}

Роль `notifications.viewer` позволяет просматривать информацию о топиках и каналах уведомлений, а также о квотах сервиса Cloud Notification Service.

Пользователи с этой ролью могут:
* просматривать информацию о [топиках](../notifications/concepts/topics.md) и подписках в них;
* просматривать информацию о каналах [мобильных Push-уведомлений](../notifications/concepts/push.md) и их [эндпоинтах](../notifications/concepts/push.md#mobile-endpoints);
* просматривать информацию о каналах [Push-уведомлений в браузере](../notifications/concepts/browser.md) и их [эндпоинтах](../notifications/concepts/browser.md#create-endpoint);
* просматривать информацию о каналах [SMS-уведомлений](../notifications/concepts/sms.md), [шаблонах](../notifications/concepts/sms.md#templates) SMS и [тестовых](../notifications/concepts/sms.md#sandbox) телефонных номерах;
* просматривать информацию о [квотах](../notifications/concepts/limits.md) сервиса Cloud Notification Service.

Включает разрешения, предоставляемые ролью `notifications.auditor`.

#### notifications.publisher {#notifications-publisher}

Роль `notifications.publisher` позволяет отправлять уведомления во все [каналы](../notifications/concepts/index.md#channels) и [топики](../notifications/concepts/topics.md).

#### notifications.editor {#notifications-editor}

Роль `notifications.editor` позволяет управлять всеми каналами уведомлений и топиками, а также отправлять уведомления во все каналы и топики.

Пользователи с этой ролью могут:
* просматривать информацию о [топиках](../notifications/concepts/topics.md), создавать, изменять и удалять их;
* просматривать информацию о подписках в топиках, а также создавать и удалять их;
* просматривать информацию о каналах [мобильных Push-уведомлений](../notifications/concepts/push.md) и их [эндпоинтах](../notifications/concepts/push.md#mobile-endpoints), а также создавать, изменять и удалять каналы мобильных Push-уведомлений и их эндпоинты;
* просматривать информацию о каналах [Push-уведомлений в браузере](../notifications/concepts/browser.md) и их [эндпоинтах](../notifications/concepts/browser.md#create-endpoint), а также создавать, изменять и удалять каналы Push-уведомлений в браузере и их эндпоинты;
* просматривать информацию о каналах [SMS-уведомлений](../notifications/concepts/sms.md), а также создавать, изменять и удалять их;
* просматривать информацию о [шаблонах](../notifications/concepts/sms.md#templates) SMS и [тестовых](../notifications/concepts/sms.md#sandbox) телефонных номерах, а также изменять их;
* отправлять уведомления во все топики и каналы;
* просматривать информацию о [квотах](../notifications/concepts/limits.md) сервиса Cloud Notification Service.

Включает разрешения, предоставляемые ролями `notifications.viewer` и `notifications.publisher`.

#### notifications.admin {#notifications-admin}

Роль `notifications.admin` позволяет управлять всеми каналами уведомлений и топиками, а также отправлять уведомления во все каналы и топики.

Пользователи с этой ролью могут:
* просматривать информацию о [топиках](../notifications/concepts/topics.md), создавать, изменять и удалять их;
* просматривать информацию о подписках в топиках, а также создавать и удалять их;
* просматривать информацию о каналах [мобильных Push-уведомлений](../notifications/concepts/push.md) и их [эндпоинтах](../notifications/concepts/push.md#mobile-endpoints), а также создавать, изменять и удалять каналы мобильных Push-уведомлений и их эндпоинты;
* просматривать информацию о каналах [Push-уведомлений в браузере](../notifications/concepts/browser.md) и их [эндпоинтах](../notifications/concepts/browser.md#create-endpoint), а также создавать, изменять и удалять каналы Push-уведомлений в браузере и их эндпоинты;
* просматривать информацию о каналах [SMS-уведомлений](../notifications/concepts/sms.md), а также создавать, изменять и удалять их;
* просматривать информацию о [шаблонах](../notifications/concepts/sms.md#templates) SMS и [тестовых](../notifications/concepts/sms.md#sandbox) телефонных номерах, а также изменять их;
* отправлять уведомления во все топики и каналы;
* просматривать информацию о [квотах](../notifications/concepts/limits.md) сервиса Cloud Notification Service.

Включает разрешения, предоставляемые ролью `notifications.editor`.

Подробнее в [Управление доступом в Yandex Cloud Notification Service](../notifications/security/index.md).


## Yandex Cloud Postbox {#postbox-roles}

#### postbox.sender {#postbox-sender}

Роль `postbox.sender` позволяет отправлять письма из Yandex Cloud Postbox.

#### postbox.auditor {#postbox-auditor}

Роль `postbox.auditor` позволяет просматривать информацию об адресах Yandex Cloud Postbox.

Пользователи с этой ролью могут:
* просматривать информацию об [адресах](../postbox/concepts/glossary.md#address) и их [конфигурациях](../postbox/concepts/glossary.md#configuration);
* получать списки адресов и их конфигураций;
* просматривать информацию о [выделенных IP-адресах](../postbox/concepts/glossary.md#dedicated-ip) и их [пулах](../postbox/concepts/glossary.md#dedicated-ip-pool), а также получать их списки.

#### postbox.viewer {#postbox-viewer}

Роль `postbox.viewer` позволяет просматривать информацию об адресах Yandex Cloud Postbox и пользовательский стоп-лист.

Пользователи с этой ролью могут:
* просматривать информацию об [адресах](../postbox/concepts/glossary.md#address) и их [конфигурациях](../postbox/concepts/glossary.md#configuration);
* получать списки адресов и их конфигураций;
* просматривать информацию о [выделенных IP-адресах](../postbox/concepts/glossary.md#dedicated-ip) и их [пулах](../postbox/concepts/glossary.md#dedicated-ip-pool), а также получать их списки;
* просматривать [пользовательский стоп-лист](../postbox/concepts/suppression-list.md#user).

Включает разрешения, предоставляемые ролью `postbox.auditor`.

#### postbox.editor {#postbox-editor}

Роль `postbox.editor` позволяет управлять адресами Yandex Cloud Postbox и отправлять письма.

Пользователи с этой ролью могут:
* создавать, изменять и удалять [адреса](../postbox/concepts/glossary.md#address) и их [конфигурации](../postbox/concepts/glossary.md#configuration);
* просматривать информацию об адресах и их конфигурациях;
* получать список адресов и их конфигураций;
* создавать и удалять [пулы выделенных IP-адресов](../postbox/concepts/glossary.md#dedicated-ip-pool), а также перемещать [выделенные IP-адреса](../postbox/concepts/glossary.md#dedicated-ip) между пулами;
* просматривать информацию о выделенных IP-адресах и их пулах, а также получать их списки;
* просматривать [пользовательский стоп-лист](../postbox/concepts/suppression-list.md#user);
* отправлять письма.

Включает разрешения, предоставляемые ролью `postbox.viewer`.

#### postbox.messages.reader {#postbox-messages-reader}

Роль `postbox.messages.reader` позволяет просматривать в разделе **Отправленные письма** [консоли управления](https://console.yandex.cloud) информацию об отправленных письмах, включая сведения об отправителе, получателях, теме, дате отправки, а также о [метриках](../postbox/concepts/statistics.md#metrics) доставки и вовлеченности, жалобах и отписках.

#### postbox.statistics.reader {#postbox-statistics-reader}

Роль `postbox.statistics.reader` позволяет просматривать [статистику](../postbox/concepts/statistics.md) по отправленным письмам в разделе **Статистика** [консоли управления](https://console.yandex.cloud).

#### postbox.suppressedDestinations.moderator {#postbox-suppressedDestinations-moderator}

Роль `postbox.suppressedDestinations.moderator` позволяет просматривать [пользовательский стоп-лист](../postbox/concepts/suppression-list.md#user) Yandex Cloud Postbox, а также добавлять в него адреса и удалять их.

#### postbox.admin {#postbox-admin}

Роль `postbox.admin` позволяет управлять адресами и пользовательским стоп-листом Yandex Cloud Postbox, отправлять письма, а также просматривать информацию об отправленных письмах и статистику по ним.

Пользователи с этой ролью могут:
* создавать, изменять и удалять [адреса](../postbox/concepts/glossary.md#address) и их [конфигурации](../postbox/concepts/glossary.md#configuration);
* просматривать информацию об адресах и их конфигурациях;
* получать список адресов и их конфигураций;
* создавать и удалять [пулы выделенных IP-адресов](../postbox/concepts/glossary.md#dedicated-ip-pool), а также перемещать [выделенные IP-адреса](../postbox/concepts/glossary.md#dedicated-ip) между пулами;
* просматривать информацию о выделенных IP-адресах и их пулах, а также получать их списки;
* отправлять письма;
* просматривать [пользовательский стоп-лист](../postbox/concepts/suppression-list.md#user), а также добавлять в него адреса и удалять их;
* просматривать [статистику](../postbox/concepts/statistics.md) по отправленным письмам в разделе **Статистика** [консоли управления](https://console.yandex.cloud);
* просматривать в разделе **Отправленные письма** консоли управления информацию об отправленных письмах, включая сведения об отправителе, получателях, теме, дате отправки, а также о [метриках](../postbox/concepts/statistics.md#metrics) доставки и вовлеченности, жалобах и отписках.

Включает разрешения, предоставляемые ролями `postbox.editor`, `postbox.messages.reader`, `postbox.statistics.reader` и `postbox.suppressedDestinations.moderator`.

Подробнее в [Управление доступом в Yandex Cloud Postbox](../postbox/security/index.md).


## Yandex Cloud Registry {#cloud-registry-roles}

#### cloud-registry.auditor {#cloud-registry-auditor}

Роль `cloud-registry.auditor` позволяет просматривать метаданные артефактов, информацию о реестрах и назначенных правах доступа к ним, а также о квотах сервиса Cloud Registry.

Пользователи с этой ролью могут:
* просматривать метаданные [артефактов](../cloud-registry/concepts/artifacts/index.md);
* просматривать информацию о [реестрах](../cloud-registry/concepts/registry.md);
* просматривать политики доступа к реестрам;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к реестрам, папкам внутри реестров и артефактам;
* просматривать информацию о [политиках жизненного цикла](../cloud-registry/concepts/lifecycle-policy.md) реестров;
* просматривать настройки и результаты сканирования артефактов на наличие уязвимостей;
* просматривать информацию о квотах сервиса Cloud Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### cloud-registry.viewer {#cloud-registry-viewer}

Роль `cloud-registry.viewer` позволяет скачивать артефакты, просматривать информацию об артефактах и реестрах, о назначенных правах доступа к реестрам, а также о квотах сервиса Cloud Registry.

Пользователи с этой ролью могут:
* просматривать информацию об [артефактах](../cloud-registry/concepts/artifacts/index.md) и скачивать их;
* просматривать информацию о [реестрах](../cloud-registry/concepts/registry.md);
* просматривать политики доступа к реестрам;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к реестрам, папкам внутри реестров и артефактам;
* просматривать информацию о [политиках жизненного цикла](../cloud-registry/concepts/lifecycle-policy.md) реестров;
* просматривать настройки и результаты сканирования артефактов на наличие уязвимостей;
* просматривать информацию о статусе заданий [миграции](../container-registry/tutorials/container-registry-migration.md) с Container Registry на Cloud Registry;
* просматривать информацию о квотах сервиса Cloud Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `cloud-registry.auditor` и `cloud-registry.registries.migrationViewer`.

#### cloud-registry.editor {#cloud-registry-editor}

Роль `cloud-registry.editor` позволяет управлять артефактами, реестрами и политиками жизненного цикла, а также просматривать информацию о назначенных правах доступа к реестрам и о квотах сервиса Cloud Registry.

Пользователи с этой ролью могут:
* просматривать информацию о [реестрах](../cloud-registry/concepts/registry.md), а также создавать, изменять и удалять их;
* просматривать информацию об [артефактах](../cloud-registry/concepts/artifacts/index.md), а также создавать, изменять, скачивать и удалять их;
* создавать и удалять папки внутри реестров;
* сканировать артефакты в реестрах на наличие уязвимостей;
* просматривать и изменять настройки сканирования артефактов на наличие уязвимостей;
* просматривать результаты сканирования артефактов на наличие уязвимостей;
* просматривать политики доступа к реестрам;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к реестрам, папкам внутри реестров и артефактам;
* просматривать информацию о [политиках жизненного цикла](../cloud-registry/concepts/lifecycle-policy.md) реестров, а также создавать, изменять, тестировать в режиме `dry run` и удалять такие политики;
* просматривать информацию о статусе заданий [миграции](../container-registry/tutorials/container-registry-migration.md) с Container Registry на Cloud Registry;
* просматривать информацию о квотах сервиса Cloud Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `cloud-registry.viewer`, `cloud-registry.artifacts.pusher` и `cloud-registry.artifacts.scanner`.

#### cloud-registry.admin {#cloud-registry-admin}

Роль `cloud-registry.admin` позволяет управлять артефактами, реестрами и доступом к реестрам, а также просматривать информацию о квотах сервиса Cloud Registry.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [реестрам](../cloud-registry/concepts/registry.md), папкам внутри реестров и [артефактам](../cloud-registry/concepts/artifacts/index.md), а также изменять такие права доступа;
* просматривать и изменять политики доступа к реестрам;
* просматривать информацию о реестрах, а также создавать, изменять и удалять их (в том числе удалять вместе с данными);
* просматривать информацию об артефактах, а также создавать, изменять, скачивать и удалять их;
* создавать и удалять папки внутри реестров;
* удалять историю изменений [Docker-образов](../cloud-registry/concepts/artifacts/docker.md) в реестрах;
* сканировать артефакты в реестрах на наличие уязвимостей;
* просматривать и изменять настройки сканирования артефактов на наличие уязвимостей;
* просматривать результаты сканирования артефактов на наличие уязвимостей;
* просматривать информацию о [политиках жизненного цикла](../cloud-registry/concepts/lifecycle-policy.md) реестров, а также создавать, изменять, тестировать в режиме `dry run` и удалять такие политики;
* запускать задания [миграции](../container-registry/tutorials/container-registry-migration.md) с Container Registry на Cloud Registry, а также просматривать информацию о статусе таких заданий;
* просматривать информацию о квотах сервиса Cloud Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `cloud-registry.editor` и `cloud-registry.registries.migrationRunner`.

#### cloud-registry.artifacts.puller {#cloud-registry-artifacts-puller}

Роль `cloud-registry.artifacts.puller` позволяет скачивать [артефакты](../cloud-registry/concepts/artifacts/index.md), а также получать информацию об артефактах и [реестрах](../cloud-registry/concepts/registry.md) Cloud Registry.

#### cloud-registry.artifacts.pusher {#cloud-registry-artifacts-pusher}

Роль `cloud-registry.artifacts.pusher` позволяет управлять артефактами, а также просматривать информацию о реестрах Cloud Registry и управлять папками в них.

Пользователи с этой ролью могут:
* просматривать информацию об [артефактах](../cloud-registry/concepts/artifacts/index.md), а также создавать, изменять, скачивать и удалять их;
* просматривать информацию о [реестрах](../cloud-registry/concepts/registry.md).

Включает разрешения, предоставляемые ролью `cloud-registry.artifacts.puller`.

#### cloud-registry.artifacts.scanner {#cloud-registry-artifacts-scanner}

Роль `cloud-registry.artifacts.scanner` позволяет сканировать артефакты в реестрах на наличие уязвимостей, а также скачивать артефакты, просматривать информацию об артефактах и реестрах, о назначенных правах доступа к реестрам, а также о квотах сервиса Cloud Registry.

Пользователи с этой ролью могут:
* сканировать [артефакты](../cloud-registry/concepts/artifacts/index.md) в [реестрах](../cloud-registry/concepts/registry.md) на наличие уязвимостей;
* просматривать настройки и результаты сканирования артефактов на наличие уязвимостей;
* просматривать информацию об артефактах и скачивать их;
* просматривать информацию о реестрах;
* просматривать политики доступа к реестрам;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к реестрам, папкам внутри реестров и артефактам;
* просматривать информацию о [политиках жизненного цикла](../cloud-registry/concepts/lifecycle-policy.md) реестров;
* просматривать информацию о статусе заданий [миграции](../container-registry/tutorials/container-registry-migration.md) с Container Registry на Cloud Registry;
* просматривать информацию о квотах сервиса Cloud Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `cloud-registry.viewer`.

#### cloud-registry.registries.migrationViewer {#cloud-registry-registries-migrationViewer}

Роль `cloud-registry.registries.migrationViewer` позволяет просматривать информацию о статусе заданий [миграции](../container-registry/tutorials/container-registry-migration.md) с Container Registry на Cloud Registry.

#### cloud-registry.registries.migrationRunner {#cloud-registry-registries-migrationRunner}

Роль `cloud-registry.registries.migrationRunner` позволяет запускать задания [миграции](../container-registry/tutorials/container-registry-migration.md) с Container Registry на Cloud Registry, а также просматривать информацию о статусе таких заданий.

Подробнее в [Управление доступом в Yandex Cloud Registry](../cloud-registry/security/index.md).


## Yandex Cloud Router {#cloudrouter-roles}

#### cloud-router.auditor {#cloudrouter-auditor}

Роль `cloud-router.auditor` позволяет просматривать информацию о ресурсах сервиса Cloud Router.

Пользователи с этой ролью могут:
* просматривать информацию о [Routing Instance](../cloud-router/concepts/routing-instance.md);
* просматривать информацию о квотах сервиса Cloud Router;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### cloud-router.viewer {#cloudrouter-viewer}

Роль `cloud-router.viewer` позволяет просматривать информацию о ресурсах сервиса Cloud Router.

"Пользователи с этой ролью могут:
* просматривать информацию о [Routing Instance](../cloud-router/concepts/routing-instance.md);
* просматривать информацию о квотах сервиса Cloud Router;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `cloud-router.auditor`.

#### cloud-router.prefixEditor {#cloudrouter-prefixEditor}

Роль `cloud-router.prefixEditor` позволяет управлять IP-префиксами облачных подсетей в Routing Instance, а также просматривать информацию о ресурсах сервиса Cloud Router.

"Пользователи с этой ролью могут:
* просматривать информацию о [Routing Instance](../cloud-router/concepts/routing-instance.md);
* добавлять, изменять и удалять [IP-префиксы](../cloud-router/concepts/announces.md) облачных [подсетей](../vpc/concepts/network.md#subnet) в Routing Instance;
* просматривать информацию о квотах сервиса Cloud Router;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `cloud-router.viewer`.

#### cloud-router.policyEditor {#cloudrouter-policyEditor}

Роль `cloud-router.policyEditor` позволяет управлять маршрутными политиками, наборами IP-префиксов и наборами значений атрибута BGP community в Cloud Router.

Пользователи с этой ролью могут:

* просматривать, создавать, изменять и удалять маршрутные политики, наборы IP-префиксов и наборы значений атрибута BGP community, а также перемещать эти ресурсы между [каталогами](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [виртуальных маршрутизаторах](../cloud-router/concepts/routing-instance.md), связанных с ними ресурсах и пирингах;
* просматривать информацию о [квотах](../cloud-router/concepts/limits.md) сервиса Cloud Router, [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и каталоге.

Включает разрешения, предоставляемые ролью `cloud-router.viewer`.

#### cloud-router.editor {#cloudrouter-editor}

Роль `cloud-router.editor` позволяет управлять виртуальными маршрутизаторами, маршрутными политиками, наборами IP-префиксов и наборами значений атрибута BGP community, а также просматривать информацию о ресурсах сервиса Cloud Router.

Пользователи с этой ролью могут:
* просматривать информацию о [Routing Instance](../cloud-router/concepts/routing-instance.md), а также создавать, изменять и удалять их;
* добавлять, изменять и удалять [IP-префиксы](../cloud-router/concepts/announces.md) облачных [подсетей](../vpc/concepts/network.md#subnet) в Routing Instance;
* просматривать, создавать, изменять и удалять маршрутные политики, наборы IP-префиксов и наборы значений атрибута BGP community, а также перемещать эти ресурсы между каталогами;
* просматривать информацию о квотах сервиса Cloud Router;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `cloud-router.prefixEditor` и `cloud-router.policyEditor`.

#### cloud-router.admin {#cloudrouter-admin}

Роль `cloud-router.admin` позволяет управлять ресурсами сервиса Cloud Router.

Пользователи с этой ролью могут:
* просматривать информацию о [Routing Instance](../cloud-router/concepts/routing-instance.md), а также создавать, изменять и удалять их;
* добавлять, изменять и удалять [IP-префиксы](../cloud-router/concepts/announces.md) облачных [подсетей](../vpc/concepts/network.md#subnet) в Routing Instance;
* просматривать информацию о квотах сервиса Cloud Router;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `cloud-router.editor`.

Подробнее в [Управление доступом в Cloud Router](../cloud-router/security/index.md).


## Yandex Cloud Video {#video-roles}

#### video.auditor {#video-auditor}

Роль `video.auditor` позволяет просматривать информацию о ресурсах сервиса Cloud Video или отдельного [канала](../video/concepts/index.md#channels), их настройках и назначенных [правах доступа](concepts/access-control/index.md).

#### video.viewer {#video-viewer}

Роль `video.viewer` позволяет просматривать информацию о ресурсах сервиса Cloud Video или отдельного канала, их настройках и назначенных правах доступа.

Пользователи с этой ролью могут:
* просматривать информацию о ресурсах сервиса Cloud Video и их настройках;
* скачивать исходные файлы [видео](../video/concepts/videos.md) и их [субтитров](../video/concepts/videos.md#subtitles), а также изображения обложек видео;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [каналам](../video/concepts/index.md#channels) Cloud Video.

Включает разрешения, предоставляемые ролью `video.auditor`.

#### video.editor {#video-editor}

Роль `video.editor` позволяет управлять ресурсами сервиса Cloud Video или отдельного канала, а также выполнять трансляцию видеопотока.

Пользователи с этой ролью могут:
* просматривать информацию о ресурсах сервиса Cloud Video и их настройках, а также создавать, изменять и удалять такие ресурсы;
* выполнять [трансляцию](../video/concepts/streams.md#streams) видеопотока Cloud Video в прямом эфире;
* скачивать исходные файлы [видео](../video/concepts/videos.md) и их [субтитров](../video/concepts/videos.md#subtitles), а также изображения обложек видео;
* использовать возможности ИИ, такие как [суммаризация](../video/concepts/videos.md#summarization) и [нейроперевод](../video/concepts/videos.md#stranslation) видео;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [каналам](../video/concepts/index.md#channels) Cloud Video.

Включает разрешения, предоставляемые ролью `video.viewer`.

#### video.admin {#video-admin}

Роль `video.admin` позволяет управлять ресурсами сервиса Cloud Video или отдельного канала, назначать права доступа ко всем ресурсам или ресурсам канала.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [каналам](../video/concepts/index.md#channels) Cloud Video и изменять такие права доступа;
* просматривать информацию о ресурсах сервиса Cloud Video и их настройках, а также создавать, изменять и удалять такие ресурсы;
* выполнять [трансляцию](../video/concepts/streams.md#streams) видеопотока Cloud Video в прямом эфире;
* скачивать исходные файлы [видео](../video/concepts/videos.md) и их [субтитров](../video/concepts/videos.md#subtitles), а также изображения обложек видео;
* использовать возможности ИИ, такие как [суммаризация](../video/concepts/videos.md#summarization) и [нейроперевод](../video/concepts/videos.md#stranslation) видео.

Включает разрешения, предоставляемые ролью `video.editor`.


## Yandex Compute Cloud {#compute-roles}

#### compute.auditor {#compute-auditor}

Роль `compute.auditor` позволяет просматривать информацию о ресурсах сервиса Compute Cloud и операциях с ними, а также об объеме использованных ресурсов и квот. Не позволяет получать доступ к последовательному порту или серийной консоли виртуальных машин.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [виртуальных машин](../compute/concepts/vm.md) и информацию о них;
* просматривать список [групп виртуальных машин](../compute/concepts/instance-groups/index.md) и информацию о них;
* просматривать список [групп размещения виртуальных машин](../compute/concepts/placement-groups.md) и информацию о них;
* просматривать списки ВМ, входящих в группы размещения;
* просматривать список [групп выделенных хостов](../compute/concepts/dedicated-host.md#host-group-size) и информацию о них;
* просматривать списки [хостов](../compute/concepts/dedicated-host.md) и виртуальных машин, входящих в группы выделенных хостов;
* просматривать информацию о [кластерах GPU](../compute/concepts/gpus.md#gpu-clusters) и виртуальных машинах, входящих в такие кластеры;
* просматривать список [дисков](../compute/concepts/disk.md) и информацию о них;
* просматривать список [файловых хранилищ](../compute/concepts/filesystem.md) и информацию о них;
* просматривать список [групп размещения нереплицируемых дисков](../compute/concepts/disk-placement-group.md) и информацию о них;
* просматривать списки дисков, входящих в группы размещения;
* просматривать информацию о [пулах резервов ВМ](../compute/concepts/reserved-pools.md);
* просматривать список [образов](../compute/concepts/image.md) и информацию о них;
* просматривать информацию о [семействах образов](../compute/concepts/image.md#family), о входящих в семейства образах, о наиболее актуальном образе в семействе, а также о назначенных [правах доступа](concepts/access-control/index.md) к семействам образов;
* просматривать список [снимков дисков](../compute/concepts/snapshot.md) и информацию о них;
* просматривать информацию о [расписаниях](../compute/concepts/snapshot-schedule.md) создания снимков дисков;
* просматривать в консоли управления информацию об объеме потребления ресурсов и [квот](../compute/concepts/limits.md#compute-quotas) сервиса Compute Cloud, о [лимитах дисков](../compute/concepts/limits.md#compute-limits-disks);
* просматривать списки операций с ресурсами сервиса Compute Cloud, а также информацию об этих операциях;
* просматривать информацию о статусе настройки доступа по [OS Login](../organization/concepts/os-login.md) на виртуальных машинах;
* просматривать информацию о доступных [платформах](../compute/concepts/vm-platforms.md);
* просматривать список [зон доступности](../overview/concepts/geo-scope.md) и информацию о них.

{% endcut %}

#### compute.viewer {#compute-viewer}

Роль `compute.viewer` позволяет просматривать информацию о ресурсах сервиса Compute Cloud и операциях с ними, а также о назначенных правах доступа к ресурсам сервиса и об объеме использованных ресурсов и квот. Роль также предоставляет доступ к метаданным и выводу последовательного порта виртуальных машин.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать [вывод последовательного порта](../compute/operations/vm-info/get-serial-port-output.md) виртуальной машины;
* просматривать [метаданные](../compute/concepts/vm-metadata.md) виртуальной машины;
* просматривать список [виртуальных машин](../compute/concepts/vm.md), информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать список [групп виртуальных машин](../compute/concepts/instance-groups/index.md) и информацию о них;
* просматривать список [групп размещения виртуальных машин](../compute/concepts/placement-groups.md), информацию о них и о назначенных правах доступа к ним;
* просматривать списки ВМ, входящих в группы размещения;
* просматривать список [групп выделенных хостов](../compute/concepts/dedicated-host.md#host-group-size), информацию о них и о назначенных правах доступа к ним;
* просматривать списки [хостов](../compute/concepts/dedicated-host.md) и виртуальных машин, входящих в группы выделенных хостов;
* просматривать информацию о [кластерах GPU](../compute/concepts/gpus.md#gpu-clusters) и виртуальных машинах, входящих в кластеры GPU, а также о назначенных правах доступа к таким кластерам;
* просматривать список [дисков](../compute/concepts/disk.md), информацию о них и о назначенных правах доступа к ним;
* просматривать список [файловых хранилищ](../compute/concepts/filesystem.md), информацию о них и о назначенных правах доступа к ним;
* просматривать список [групп размещения нереплицируемых дисков](../compute/concepts/disk-placement-group.md), информацию о них и о назначенных правах доступа к ним;
* просматривать списки дисков, входящих в группы размещения;
* просматривать информацию о [пулах резервов ВМ](../compute/concepts/reserved-pools.md);
* просматривать список [образов](../compute/concepts/image.md), информацию о них и о назначенных правах доступа к ним;
* просматривать информацию о [семействах образов](../compute/concepts/image.md#family), о входящих в семейства образах, о наиболее актуальном образе в семействе, а также о назначенных правах доступа к семействам образов;
* просматривать список [снимков дисков](../compute/concepts/snapshot.md), информацию о них и о назначенных правах доступа к ним;
* просматривать информацию о [расписаниях](../compute/concepts/snapshot-schedule.md) создания снимков дисков и о назначенных правах доступа к расписаниям;
* просматривать в консоли управления информацию об объеме потребления ресурсов и [квот](../compute/concepts/limits.md#compute-quotas) сервиса Compute Cloud, о [лимитах дисков](../compute/concepts/limits.md#compute-limits-disks);
* просматривать списки операций с ресурсами сервиса Compute Cloud, а также информацию об этих операциях;
* просматривать информацию о статусе настройки доступа по [OS Login](../organization/concepts/os-login.md) на виртуальных машинах;
* просматривать информацию о доступных [платформах](../compute/concepts/vm-platforms.md);
* просматривать список [зон доступности](../overview/concepts/geo-scope.md), информацию о них и о назначенных правах доступа к ним.

{% endcut %}

Включает разрешения, предоставляемые ролями `compute.auditor` и `compute.snapshotSchedules.viewer`.

#### compute.editor {#compute-editor}

Роль `compute.editor` позволяет управлять виртуальными машинами, группами виртуальных машин, дисками, образами, кластерами GPU и другими ресурсами сервиса Compute Cloud, а также управлять резервным копированием виртуальных машин с помощью сервиса Cloud Backup.

{% cut "Пользователи с этой ролью могут:" %}

* создавать, изменять, запускать, перезапускать, останавливать, переносить и удалять [виртуальные машины](../compute/concepts/vm.md);
* просматривать список виртуальных машин, информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* подключать к виртуальным машинам и отключать от них диски, файловые хранилища и сетевые интерфейсы, привязывать [группы безопасности](../vpc/concepts/security-groups.md) к сетевым интерфейсам виртуальных машин;
* создавать виртуальные машины с пользовательскими [FQDN](../vpc/concepts/address.md#fqdn), создавать мультиинтерфейсные виртуальные машины;
* привязывать [сервисные аккаунты](concepts/users/service-accounts.md) к виртуальным машинам, активировать на виртуальных машинах токен AWS v1;
* использовать [последовательный порт](../compute/operations/vm-info/get-serial-port-output.md) виртуальной машины в режиме чтения и записи;
* имитировать события обслуживания виртуальной машины;
* просматривать [метаданные](../compute/concepts/vm-metadata.md) виртуальной машины;
* просматривать информацию о статусе настройки доступа по [OS Login](../organization/concepts/os-login.md) на виртуальных машинах и подключаться к виртуальным машинам через OS Login с помощью SSH-сертификатов или SSH-ключей;
* просматривать список [групп виртуальных машин](../compute/concepts/instance-groups/index.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять, запускать, останавливать и удалять группы виртуальных машин;
* просматривать список [групп размещения виртуальных машин](../compute/concepts/placement-groups.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять группы размещения виртуальных машин;
* просматривать списки ВМ, входящих в группы размещения;
* просматривать список [групп выделенных хостов](../compute/concepts/dedicated-host.md#host-group-size), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять группы выделенных хостов;
* просматривать списки [хостов](../compute/concepts/dedicated-host.md) и виртуальных машин, входящих в группы выделенных хостов;
* изменять запланированное время обслуживания хостов, входящих в группы выделенных хостов;
* использовать [кластеры GPU](../compute/concepts/gpus.md#gpu-clusters), а также создавать, изменять и удалять их;
* просматривать информацию о кластерах GPU и виртуальных машинах, входящих в кластеры GPU, а также о назначенных правах доступа к таким кластерам;
* просматривать информацию о [пулах резервов ВМ](../compute/concepts/reserved-pools.md), а также создавать, использовать, изменять и удалять их;
* просматривать список [дисков](../compute/concepts/disk.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять, переносить и удалять диски;
* создавать [зашифрованные диски](../compute/concepts/disk.md#encryption);
* просматривать и обновлять ссылки на диски;
* просматривать список [файловых хранилищ](../compute/concepts/filesystem.md), информацию о них и о назначенных правах доступа к ним, а также использовать файловые хранилища и создавать, изменять и удалять их;
* просматривать список [групп размещения нереплицируемых дисков](../compute/concepts/disk-placement-group.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять группы размещения нереплицируемых дисков;
* просматривать списки дисков, входящих в группы размещения;
* просматривать список [образов](../compute/concepts/image.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять образы;
* создавать, изменять и удалять [семейства образов](../compute/concepts/image.md#family), обновлять образы в них;
* просматривать информацию о семействах образов, о входящих в семейства образах, о наиболее актуальном образе в семействе, а также о назначенных правах доступа к семействам образов;
* просматривать список [снимков дисков](../compute/concepts/snapshot.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять снимки дисков;
* просматривать информацию о [расписаниях](../compute/concepts/snapshot-schedule.md) создания снимков дисков и о назначенных правах доступа к расписаниям, а также создавать, изменять и удалять их;
* просматривать информацию об [облачных сетях](../vpc/concepts/network.md#network) и использовать их;
* просматривать информацию о [подсетях](../vpc/concepts/network.md#subnet) и использовать их;
* просматривать информацию об [адресах облачных ресурсов](../vpc/concepts/address.md) и использовать их;
* просматривать информацию о [таблицах маршрутизации](../vpc/concepts/routing.md#rt-vpc) и использовать их;
* просматривать информацию о группах безопасности и использовать их;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md) и подключать их к таблицам маршрутизации;
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать в консоли управления информацию об объеме потребления ресурсов и [квот](../compute/concepts/limits.md#compute-quotas) Compute Cloud, о [лимитах дисков](../compute/concepts/limits.md#compute-limits-disks);
* просматривать списки операций с ресурсами сервиса Compute Cloud и информацию об операциях, а также отменять выполнение этих операций;
* просматривать информацию о доступных [платформах](../compute/concepts/vm-platforms.md) и использовать их;
* просматривать список [зон доступности](../overview/concepts/geo-scope.md), информацию о них и о назначенных правах доступа к ним;
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования, а также подключать провайдеров, доступных в Cloud Backup;
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup защищаемых ресурсах, а также подключать и отключать защищаемые ресурсы от сервиса;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним ресурсах;
* привязывать политики резервного копирования к защищаемым ресурсам, а также отвязывать их;
* просматривать информацию о назначенных правах доступа к политикам резервного копирования;
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролями `compute.operator`, `compute.osLogin`, `compute.snapshotSchedules.editor`, `compute.disks.user`, `vpc.user` и `backup.user`.

{% note info %}

Роль `compute.editor` включает разрешения роли [backup.user](../backup/security/index.md#backup-user), позволяющие подключать виртуальные машины к сервису [Yandex Cloud Backup](../backup/index.md), а также привязывать и отвязывать их от [политик резервного копирования](../backup/concepts/policy.md).

Если вы не планируете подключать ваши ресурсы к Cloud Backup и не хотите предоставлять вашим пользователям такие разрешения, вы можете отключить эти возможности с помощью [политики авторизации](concepts/access-control/access-policies.md#backup-denyActivation) `backup.denyActivation`, назначенной на каталог, облако или организацию. Подробнее о том, как создать политику авторизации, читайте в разделе [Создание политики авторизации для ресурса](operations/access-policies/assign.md).

{% endnote %}

#### compute.admin {#compute-admin}

Роль `compute.admin` позволяет управлять виртуальными машинами, группами виртуальных машин, дисками, образами, кластерами GPU и другими ресурсами сервиса Compute Cloud, а также доступом к ним.

{% cut "Пользователи с этой ролью могут:" %}

* создавать, изменять, запускать, перезапускать, останавливать, переносить и удалять [виртуальные машины](../compute/concepts/vm.md), а также управлять доступом к ним;
* просматривать список виртуальных машин, информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* подключать к виртуальным машинам и отключать от них диски, файловые хранилища и сетевые интерфейсы, привязывать [группы безопасности](../vpc/concepts/security-groups.md) к сетевым интерфейсам виртуальных машин;
* создавать виртуальные машины с пользовательскими [FQDN](../vpc/concepts/address.md#fqdn), создавать мультиинтерфейсные виртуальные машины;
* привязывать [сервисные аккаунты](concepts/users/service-accounts.md) к виртуальным машинам, активировать на виртуальных машинах токен AWS v1;
* использовать [последовательный порт](../compute/operations/vm-info/get-serial-port-output.md) виртуальной машины в режиме чтения и записи;
* имитировать события обслуживания виртуальной машины;
* просматривать [метаданные](../compute/concepts/vm-metadata.md) виртуальной машины;
* просматривать информацию о статусе настройки доступа по [OS Login](../organization/concepts/os-login.md) на виртуальных машинах и подключаться к виртуальным машинам через OS Login при помощи SSH-сертификатов или SSH-ключей с возможностью выполнять команды от имени суперпользователя (`sudo`);
* использовать, создавать, изменять, запускать, останавливать и удалять [группы виртуальных машин](../compute/concepts/instance-groups/index.md), а также управлять доступом к группам виртуальных машин;
* просматривать список групп виртуальных машин, информацию о них и о назначенных правах доступа к ним;
* использовать, создавать, изменять и удалять [группы размещения виртуальных машин](../compute/concepts/placement-groups.md), а также управлять доступом к группам размещения виртуальных машин;
* просматривать список групп размещения виртуальных машин, информацию о них и о назначенных правах доступа к ним;
* просматривать списки виртуальных машин, входящих в группы размещения;
* использовать, создавать, изменять и удалять [группы выделенных хостов](../compute/concepts/dedicated-host.md#host-group-size), а также управлять доступом к группам выделенных хостов;
* просматривать список групп выделенных хостов, информацию о них и о назначенных правах доступа к ним;
* просматривать списки [хостов](../compute/concepts/dedicated-host.md) и виртуальных машин, входящих в группы выделенных хостов;
* изменять запланированное время обслуживания хостов, входящих в группы выделенных хостов;
* использовать, создавать, изменять и удалять [кластеры GPU](../compute/concepts/gpus.md#gpu-clusters), а также управлять доступом к ним;
* просматривать информацию о кластерах GPU и виртуальных машинах, входящих в кластеры GPU, а также о назначенных правах доступа к таким кластерам;
* просматривать информацию о [пулах резервов ВМ](../compute/concepts/reserved-pools.md), а также создавать, использовать, изменять и удалять их;
* использовать, создавать, изменять, переносить и удалять [диски](../compute/concepts/disk.md), а также управлять доступом к ним;
* создавать [зашифрованные диски](../compute/concepts/disk.md#encryption);
* просматривать список дисков, информацию о них и о назначенных правах доступа к ним;
* просматривать и обновлять ссылки на диски;
* использовать, создавать, изменять и удалять [файловые хранилища](../compute/concepts/filesystem.md), а также управлять доступом к ним;
* просматривать список файловых хранилищ, информацию о них и о назначенных правах доступа к ним;
* использовать, создавать, изменять и удалять [группы размещения нереплицируемых дисков](../compute/concepts/disk-placement-group.md), а также управлять доступом к группам размещения нереплицируемых дисков;
* просматривать список групп размещения нереплицируемых дисков, информацию о них и о назначенных правах доступа к ним;
* просматривать списки дисков, входящих в группы размещения;
* использовать, создавать, изменять и удалять [образы](../compute/concepts/image.md), а также управлять доступом к ним;
* просматривать список образов, информацию о них и о назначенных правах доступа к ним;
* создавать, изменять, удалять [семейства образов](../compute/concepts/image.md#family) и обновлять образы в них, а также управлять доступом к семействам образов;
* просматривать информацию о семействах образов, о входящих в семейства образах, о наиболее актуальном образе в семействе, а также о назначенных правах доступа к семействам образов;
* использовать, создавать, изменять и удалять [снимки дисков](../compute/concepts/snapshot.md), а также управлять доступом к снимкам дисков;
* просматривать список снимков дисков, информацию о них и о назначенных правах доступа к ним;
* создавать, изменять и удалять [расписания создания снимков дисков](../compute/concepts/snapshot-schedule.md), а также управлять доступом к расписаниям;
* просматривать информацию о расписаниях создания снимков дисков и о назначенных правах доступа к расписаниям;
* просматривать информацию об [облачных сетях](../vpc/concepts/network.md#network) и использовать их;
* просматривать информацию о [подсетях](../vpc/concepts/network.md#subnet) и использовать их;
* просматривать информацию об [адресах облачных ресурсов](../vpc/concepts/address.md) и использовать их;
* просматривать информацию о [таблицах маршрутизации](../vpc/concepts/routing.md#rt-vpc) и использовать их;
* просматривать информацию о группах безопасности и использовать их;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md) и подключать их к таблицам маршрутизации;
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать в консоли управления информацию об объеме потребления ресурсов и [квот](../compute/concepts/limits.md#compute-quotas) Compute Cloud, о [лимитах дисков](../compute/concepts/limits.md#compute-limits-disks);
* просматривать списки операций с ресурсами сервиса Compute Cloud и информацию об операциях, а также отменять выполнение этих операций;
* просматривать информацию о доступных [платформах](../compute/concepts/vm-platforms.md) и использовать их;
* просматривать список [зон доступности](../overview/concepts/geo-scope.md), информацию о них и о назначенных правах доступа к ним;
* просматривать информацию о подключенных [провайдерах](../backup/concepts/index.md#providers) резервного копирования, а также подключать провайдеров, доступных в Cloud Backup;
* просматривать информацию о [подключенных](../backup/concepts/vm-connection/index.md) к Cloud Backup защищаемых ресурсах, а также подключать и отключать защищаемые ресурсы от сервиса;
* просматривать информацию о [политиках резервного копирования](../backup/concepts/policy.md) и привязанных к ним ресурсах;
* привязывать политики резервного копирования к защищаемым ресурсам, а также отвязывать их;
* просматривать информацию о назначенных правах доступа к политикам резервного копирования;
* просматривать информацию о [квотах](../backup/concepts/limits.md#backup-quotas) сервиса Cloud Backup;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролями `compute.editor` и `compute.osAdminLogin`.

{% note info %}

Роль `compute.admin` включает разрешения роли [backup.user](../backup/security/index.md#backup-user), позволяющие подключать виртуальные машины к сервису [Yandex Cloud Backup](../backup/index.md), а также привязывать и отвязывать их от [политик резервного копирования](../backup/concepts/policy.md).

Если вы не планируете подключать ваши ресурсы к Cloud Backup и не хотите предоставлять вашим пользователям такие разрешения, вы можете отключить эти возможности с помощью [политики авторизации](concepts/access-control/access-policies.md#backup-denyActivation) `backup.denyActivation`, назначенной на каталог, облако или организацию. Подробнее о том, как создать политику авторизации, читайте в разделе [Создание политики авторизации для ресурса](operations/access-policies/assign.md).

{% endnote %}

#### compute.osLogin {#compute-oslogin}

Роль `compute.osLogin` позволяет подключаться к [виртуальным машинам](../compute/concepts/vm.md) через [OS Login](../organization/concepts/os-login.md) с помощью SSH-сертификатов или SSH-ключей.

#### compute.osAdminLogin {#compute-osadminlogin}

Роль `compute.osAdminLogin` позволяет подключаться к [виртуальным машинам](../compute/concepts/vm.md) при помощи SSH-сертификатов или SSH-ключей через [OS Login](../organization/concepts/os-login.md) с возможностью выполнять команды от имени суперпользователя (`sudo`).

#### compute.disks.user {#compute-disks-user}

Роль `compute.disks.user` позволяет просматривать список [дисков](../compute/concepts/disk.md) и информацию о них, а также использовать диски для создания новых ресурсов, например [виртуальных машин](../compute/concepts/vm.md).

#### compute.images.user {#compute-images-user}

Роль `compute.images.user` позволяет просматривать список [образов](../compute/concepts/image.md) и информацию о них, получать информацию о наиболее актуальном образе в [семействе образов](../compute/concepts/image.md#family), а также использовать образы для создания новых ресурсов, например [виртуальных машин](../compute/concepts/vm.md).

#### compute.operator {#compute-operator}

Роль `compute.operator` позволяет запускать и останавливать виртуальные машины и группы виртуальных машин, а также просматривать информацию о ресурсах сервиса Compute Cloud и операциях с ними, а также о назначенных правах доступа к ресурсам сервиса и об объеме использованных ресурсов и квот.

{% cut "Пользователи с этой ролью могут:" %}

* запускать, перезапускать и останавливать [виртуальные машины](../compute/concepts/vm.md);
* просматривать список виртуальных машин, информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* запускать и останавливать [группы виртуальных машин](../compute/concepts/instance-groups/index.md);
* просматривать список групп виртуальных машин и информацию о них;
* просматривать [вывод последовательного порта](../compute/operations/vm-info/get-serial-port-output.md) виртуальной машины;
* просматривать [метаданные](../compute/concepts/vm-metadata.md) виртуальной машины;
* просматривать список [групп размещения виртуальных машин](../compute/concepts/placement-groups.md), информацию о них и о назначенных правах доступа к ним;
* просматривать списки ВМ, входящих в группы размещения;
* просматривать список [групп выделенных хостов](../compute/concepts/dedicated-host.md#host-group-size), информацию о них и о назначенных правах доступа к ним;
* просматривать списки [хостов](../compute/concepts/dedicated-host.md) и виртуальных машин, входящих в группы выделенных хостов;
* просматривать информацию о [кластерах GPU](../compute/concepts/gpus.md#gpu-clusters) и виртуальных машинах, входящих в кластеры GPU, а также о назначенных правах доступа к таким кластерам;
* просматривать список [дисков](../compute/concepts/disk.md), информацию о них и о назначенных правах доступа к ним;
* просматривать список [файловых хранилищ](../compute/concepts/filesystem.md), информацию о них и о назначенных правах доступа к ним;
* просматривать список [групп размещения нереплицируемых дисков](../compute/concepts/disk-placement-group.md), информацию о них и о назначенных правах доступа к ним;
* просматривать списки дисков, входящих в группы размещения;
* просматривать информацию о [пулах резервов ВМ](../compute/concepts/reserved-pools.md);
* просматривать список [образов](../compute/concepts/image.md), информацию о них и о назначенных правах доступа к ним;
* просматривать информацию о [семействах образов](../compute/concepts/image.md#family), о входящих в семейства образах, о наиболее актуальном образе в семействе, а также о назначенных правах доступа к семействам образов;
* просматривать список [снимков дисков](../compute/concepts/snapshot.md), информацию о них и о назначенных правах доступа к ним;
* просматривать информацию о [расписаниях](../compute/concepts/snapshot-schedule.md) создания снимков дисков и о назначенных правах доступа к расписаниям;
* просматривать в консоли управления информацию об объеме потребления ресурсов и [квот](../compute/concepts/limits.md#compute-quotas) сервиса Compute Cloud, о [лимитах дисков](../compute/concepts/limits.md#compute-limits-disks);
* просматривать списки операций с ресурсами сервиса Compute Cloud, а также информацию об этих операциях;
* просматривать информацию о статусе настройки доступа по [OS Login](../organization/concepts/os-login.md) на виртуальных машинах;
* просматривать информацию о доступных [платформах](../compute/concepts/vm-platforms.md);
* просматривать список [зон доступности](../overview/concepts/geo-scope.md), информацию о них и о назначенных правах доступа к ним.

{% endcut %}

Включает разрешения, предоставляемые ролью `compute.viewer`.

#### compute.snapshotSchedules.viewer {#compute-snapshotSchedules-viewer}

Роль `compute.snapshotSchedules.viewer` позволяет просматривать информацию о создании снимков дисков по расписаниям.

Пользователи с этой ролью могут:
* просматривать информацию о [расписаниях](../compute/concepts/snapshot-schedule.md) создания снимков дисков и о назначенных [правах доступа](concepts/access-control/index.md) к расписаниям;
* просматривать списки [дисков](../compute/concepts/disk.md);
* просматривать списки [снимков дисков](../compute/concepts/snapshot.md);
* просматривать список операций со снимками дисков.

#### compute.snapshotSchedules.editor {#compute-snapshotSchedules-editor}

Роль `compute.snapshotSchedules.editor` позволяет создавать, изменять и удалять расписания создания снимков дисков, создавать и удалять снимки дисков, а также просматривать информацию об операциях со снимками дисков.

Пользователи с этой ролью могут:
* просматривать информацию о [расписаниях](../compute/concepts/snapshot-schedule.md) создания снимков дисков и о назначенных [правах доступа](concepts/access-control/index.md) к расписаниям, а также создавать, изменять и удалять расписания;
* просматривать списки [дисков](../compute/concepts/disk.md) и использовать диски для создания снимков;
* просматривать списки [снимков дисков](../compute/concepts/snapshot.md), создавать и удалять снимки;
* просматривать список операций со снимками дисков и информацию об этих операциях.

Включает разрешения, предоставляемые ролью `compute.snapshotSchedules.viewer`.

Подробнее в [Управление доступом в Compute Cloud](../compute/security/index.md).


## Yandex Connection Manager {#connection-manager-roles}

#### connection-manager.auditor {#connection-manager-auditor}

Роль `connection-manager.auditor` позволяет просматривать несекретную информацию о [подключениях](../metadata-hub/concepts/connection-manager.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним. Если роль выдана на облако, то она позволяет просматривать [квоты](../metadata-hub/concepts/limits.md) сервиса Connection Manager.

#### connection-manager.viewer {#connection-manager-viewer}

Роль `connection-manager.viewer` позволяет просматривать информацию о [подключениях](../metadata-hub/concepts/connection-manager.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../metadata-hub/concepts/limits.md) сервиса Connection Manager.

Включает разрешения, предоставляемые ролью `connection-manager.auditor`.

#### connection-manager.editor {#connection-manager-editor}

Роль `connection-manager.editor` позволяет управлять подключениями, а также просматривать информацию о них.

Пользователи с этой ролью могут:
* создавать, использовать, изменять и удалять [подключения](../metadata-hub/concepts/connection-manager.md);
* просматривать информацию о подключениях и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md) сервиса Connection Manager.

Включает разрешения, предоставляемые ролью `connection-manager.viewer`.

#### connection-manager.admin {#connection-manager-admin}

Роль `connection-manager.admin` позволяет управлять подключениями и доступом к ним, а также просматривать информацию о подключениях.

Пользователи с этой ролью могут:
* создавать, использовать, изменять и удалять [подключения](../metadata-hub/concepts/connection-manager.md), а также управлять доступом к ним;
* просматривать информацию о подключениях и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md) сервиса Connection Manager.

Включает разрешения, предоставляемые ролью `connection-manager.editor`.

Подробнее в [Управление доступом в Connection Manager](../metadata-hub/security/index.md).


## Yandex Container Registry {#cr-roles}

#### container-registry.registries.forceDeleter {#container-registry-registries-forceDeleter}

Роль `container-registry.registries.forceDeleter` позволяет удалять реестры вместе со всеми хранящимися в них Docker-образами.

{% note info %}

Роль `container-registry.registries.forceDeleter` не входит в состав ролей `container-registry.admin` и `resource-manager.clouds.owner` и должна назначаться отдельно.

{% endnote %}

#### container-registry.viewer {#container-registry.viewer}

Роль `container-registry.viewer` позволяет просматривать информацию о реестрах, Docker-образах и репозиториях, а также об облаке, каталоге и квотах сервиса.

Пользователи с этой ролью могут:
* просматривать список [реестров](../container-registry/concepts/registry.md) и информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [настройках политик доступа](../container-registry/operations/registry/registry-access.md) для IP-адресов и настройках [сканера уязвимостей](../container-registry/concepts/vulnerability-scanner.md);
* просматривать информацию о [репозиториях](../container-registry/concepts/repository.md) и назначенных правах доступа к ним;
* просматривать список [политик](../container-registry/concepts/lifecycle-policy.md) автоматического удаления [Docker-образов](../container-registry/concepts/docker-image.md) и информацию о таких политиках;
* просматривать список результатов [тестирования](../container-registry/operations/lifecycle-policy/lifecycle-policy-dry-run.md) политик автоматического удаления Docker-образов и информацию о таких результатах;
* просматривать список Docker-образов в реестре и информацию о них, а также скачивать Docker-образы из реестра;
* просматривать историю сканирования Docker-образов на уязвимости и информацию о результатах такого сканирования;
* просматривать информацию о [квотах](../container-registry/concepts/limits.md#container-registry-quotas) сервиса Container Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### container-registry.editor {#container-registry.editor}

Роль `container-registry.editor` позволяет управлять реестрами, Docker-образами, репозиториями и их настройками.

Пользователи с этой ролью могут:
* просматривать список [реестров](../container-registry/concepts/registry.md) и информацию о них, а также создавать, изменять и удалять реестры;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к реестрам, а также о [настройках политик доступа](../container-registry/operations/registry/registry-access.md) для IP-адресов;
* просматривать информацию о настройках [сканера уязвимостей](../container-registry/concepts/vulnerability-scanner.md), а также создавать, изменять и удалять правила сканирования;
* просматривать список [Docker-образов](../container-registry/concepts/docker-image.md) в реестре и информацию о них, а также создавать, скачивать, изменять и удалять Docker-образы;
* [запускать](../container-registry/operations/scanning-docker-image.md#manual) и отменять сканирование Docker-образов на уязвимости, а также просматривать историю сканирования и информацию о его результатах;
* просматривать информацию о [репозиториях](../container-registry/concepts/repository.md) и назначенных правах доступа к ним, а также создавать и удалять репозитории;
* просматривать список [политик](../container-registry/concepts/lifecycle-policy.md) автоматического удаления Docker-образов и информацию о таких политиках, а также создавать, изменять и удалять такие политики;
* запускать [тестирование](../container-registry/operations/lifecycle-policy/lifecycle-policy-dry-run.md) политик автоматического удаления Docker-образов, просматривать список результатов тестирования и информацию о таких результатах;
* просматривать информацию о [квотах](../container-registry/concepts/limits.md#container-registry-quotas) сервиса Container Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `container-registry.viewer`.

#### container-registry.admin {#container-registry.admin}

Роль `container-registry.admin` позволяет управлять доступом к реестрам и репозиториям, а также управлять реестрами, Docker-образами, репозиториями и их настройками.

Пользователи с этой ролью могут:
* просматривать список [реестров](../container-registry/concepts/registry.md) и информацию о них, а также создавать, изменять и удалять реестры;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к реестрам и изменять такие права доступа;
* просматривать информацию о [настройках политик доступа](../container-registry/operations/registry/registry-access.md) для IP-адресов и изменять такие настройки;
* просматривать информацию о настройках [сканера уязвимостей](../container-registry/concepts/vulnerability-scanner.md), а также создавать, изменять и удалять правила сканирования;
* просматривать список [Docker-образов](../container-registry/concepts/docker-image.md) в реестре и информацию о них, а также создавать, скачивать, изменять и удалять Docker-образы;
* [запускать](../container-registry/operations/scanning-docker-image.md#manual) и отменять сканирование Docker-образов на уязвимости, а также просматривать историю сканирования и информацию о его результатах;
* просматривать информацию о [репозиториях](../container-registry/concepts/repository.md), а также создавать и удалять репозитории;
* просматривать информацию о назначенных правах доступа к репозиториям и изменять такие права доступа; 
* просматривать список [политик](../container-registry/concepts/lifecycle-policy.md) автоматического удаления Docker-образов и информацию о таких политиках, а также создавать, изменять и удалять такие политики;
* запускать [тестирование](../container-registry/operations/lifecycle-policy/lifecycle-policy-dry-run.md) политик автоматического удаления Docker-образов, просматривать список результатов тестирования и информацию о таких результатах;
* просматривать информацию о [квотах](../container-registry/concepts/limits.md#container-registry-quotas) сервиса Container Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `container-registry.editor`.

#### container-registry.images.pusher {#container-registry-images-pusher}

Роль `container-registry.images.pusher` позволяет управлять Docker-образами и репозиториями, а также просматривать информацию о Docker-образах, репозиториях и реестрах.

Пользователи с этой ролью могут:
* просматривать список [реестров](../container-registry/concepts/registry.md) и информацию о них;
* просматривать список [Docker-образов](../container-registry/concepts/docker-image.md) в реестре и информацию о них, а также загружать, скачивать, обновлять, и удалять Docker-образы;
* создавать и удалять [репозитории](../container-registry/concepts/repository.md).

#### container-registry.images.puller {#container-registry-images-puller}

Роль `container-registry.images.puller` позволяет скачивать [Docker-образы](../container-registry/concepts/docker-image.md) из реестра и просматривать список [реестров](../container-registry/concepts/registry.md) и Docker-образов, а также информацию о них.

#### container-registry.images.scanner {#container-registry-images-scanner}

Роль `container-registry.images.scanner` позволяет сканировать Docker-образы на наличие уязвимостей, а также просматривать информацию о реестрах, Docker-образах и репозиториях, а также об облаке, каталоге и квотах сервиса.

Пользователи с этой ролью могут:
* просматривать список [Docker-образов](../container-registry/concepts/docker-image.md) в реестре и информацию о них, а также скачивать Docker-образы из реестра;
* [запускать](../container-registry/operations/scanning-docker-image.md#manual) и отменять сканирование Docker-образов на уязвимости, а также просматривать историю сканирования и информацию о его результатах;
* просматривать список [реестров](../container-registry/concepts/registry.md) и информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [настройках политик доступа](../container-registry/operations/registry/registry-access.md) для IP-адресов и настройках [сканера уязвимостей](../container-registry/concepts/vulnerability-scanner.md);
* просматривать информацию о [репозиториях](../container-registry/concepts/repository.md) и назначенных правах доступа к ним;
* просматривать список [политик](../container-registry/concepts/lifecycle-policy.md) автоматического удаления Docker-образов и информацию о таких политиках;
* просматривать список результатов [тестирования](../container-registry/operations/lifecycle-policy/lifecycle-policy-dry-run.md) политик автоматического удаления Docker-образов и информацию о таких результатах;
* просматривать информацию о [квотах](../container-registry/concepts/limits.md#container-registry-quotas) сервиса Container Registry;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `container-registry.viewer`.

Подробнее в [Управление доступом в Container Registry](../container-registry/security/index.md).


## Yandex Data Catalog {#data-catalog-roles}

#### data-catalog.auditor {#data-catalog-auditor}

Роль `data-catalog.auditor` позволяет просматривать информацию о ресурсах и квотах Data Catalog.

Пользователи с этой ролью могут:
* просматривать информацию о каталогах в Data Catalog и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog и назначенных правах доступа к ним;
* просматривать информацию об [источниках и загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog;
* просматривать информацию о данных и связях данных в Data Catalog;
* просматривать информацию о [глоссариях и терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog;
* просматривать информацию о [классификациях и тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролями `data-catalog.catalogs.auditor`, `data-catalog.domains.auditor`, `data-catalog.ingestionSources.auditor`, `data-catalog.ingestions.auditor`, `data-catalog.assets.auditor`, `data-catalog.lineages.auditor`, `data-catalog.glossaries.auditor`, `data-catalog.glossaryTerms.auditor`, `data-catalog.classifications.auditor` и `data-catalog.classificationTags.auditor`.

#### data-catalog.viewer {#data-catalog-viewer}

Роль `data-catalog.viewer` позволяет просматривать информацию о ресурсах и квотах Data Catalog.

Пользователи с этой ролью могут:
* просматривать информацию о каталогах в Data Catalog и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog и назначенных правах доступа к ним;
* просматривать информацию об [источниках и загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog;
* просматривать информацию о данных и связях данных в Data Catalog;
* просматривать информацию о [глоссариях и терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog;
* просматривать информацию о [классификациях и тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.auditor`.

#### data-catalog.editor {#data-catalog-editor}

Роль `data-catalog.editor` позволяет управлять ресурсами Data Catalog.

Пользователи с этой ролью могут:
* просматривать информацию о каталогах в Data Catalog и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также создавать, изменять и удалять такие каталоги;
* просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog и назначенных правах доступа к ним, а также создавать, использовать, изменять и удалять такие домены;
* просматривать информацию об [источниках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также создавать, изменять и удалять их;
* просматривать информацию о [загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также создавать, изменять и удалять их;
* просматривать информацию о данных в Data Catalog, а также создавать, изменять и удалять такие данные;
* просматривать информацию о связях данных в Data Catalog, а также создавать, изменять и удалять такие связи;
* просматривать информацию о [глоссариях](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также создавать, изменять и удалять их;
* просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также создавать, использовать, изменять и удалять их;
* просматривать информацию о [классификациях](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также создавать, изменять и удалять их;
* просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также создавать, использовать, изменять и удалять их;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролями `data-catalog.catalogs.editor`, `data-catalog.domains.editor`, `data-catalog.ingestionSources.editor`, `data-catalog.ingestions.editor`, `data-catalog.assets.editor`, `data-catalog.lineages.editor`, `data-catalog.glossaries.editor`, `data-catalog.glossaryTerms.editor`, `data-catalog.classifications.editor` и `data-catalog.classificationTags.editor`.

#### data-catalog.admin {#data-catalog-admin}

Роль `data-catalog.admin` позволяет управлять ресурсами Data Catalog и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к каталогам в Data Catalog и изменять такие права доступа;
* просматривать информацию о каталогах в Data Catalog, а также создавать, изменять и удалять такие каталоги;
* просматривать информацию о назначенных правах доступа к доменам в Data Catalog и изменять такие права доступа;
* просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog, а также создавать, использовать, изменять и удалять такие домены;
* просматривать информацию об [источниках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также создавать, изменять и удалять их;
* просматривать информацию о [загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также создавать, запускать, останавливать, изменять и удалять их;
* просматривать информацию о данных в Data Catalog, а также создавать, изменять и удалять такие данные;
* просматривать информацию о связях данных в Data Catalog, а также создавать, изменять и удалять такие связи;
* просматривать информацию о [глоссариях](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также создавать, изменять и удалять их;
* просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также создавать, использовать, изменять и удалять их;
* просматривать информацию о [классификациях](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также создавать, изменять и удалять их;
* просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также создавать, использовать, изменять и удалять их;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролями `data-catalog.catalogs.admin`, `data-catalog.domains.admin`, `data-catalog.ingestionSources.admin`, `data-catalog.ingestions.admin`, `data-catalog.assets.admin`, `data-catalog.lineages.admin`, `data-catalog.glossaries.admin`, `data-catalog.glossaryTerms.admin`, `data-catalog.classifications.admin` и `data-catalog.classificationTags.admin`.

#### data-catalog.dataSteward {#data-catalog-dataSteward}

Роль `data-catalog.dataSteward` позволяет просматривать информацию о ресурсах Data Catalog, использовать и изменять такие ресурсы, а также управлять загрузками Data Catalog.

Пользователи с этой ролью могут:
* просматривать информацию о каталогах в Data Catalog и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog и назначенных правах доступа к ним, а также использовать и изменять такие домены;
* просматривать информацию об [источниках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog и изменять их;
* просматривать информацию об [загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также запускать, останавливать и изменять их;
* просматривать информацию о данных и связях данных в Data Catalog, а также изменять такие данные и связи данных;
* просматривать информацию о [глоссариях](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog и изменять их;
* просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также использовать и изменять их;
* просматривать информацию о [классификациях](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog и изменять их;
* просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также использовать и изменять их;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.dataConsumer`.

#### data-catalog.dataConsumer {#data-catalog-dataConsumer}

Роль `data-catalog.dataConsumer` позволяет просматривать информацию о ресурсах Data Catalog, а также использовать и изменять их.

Роль не позволяет изменять источники и управлять загрузками Data Catalog.

Пользователи с этой ролью могут:
* просматривать информацию о каталогах в Data Catalog и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog и назначенных правах доступа к ним, а также использовать и изменять такие домены;
* просматривать информацию об [источниках и загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog;
* просматривать информацию о данных и связях данных в Data Catalog, а также изменять такие данные и связи данных;
* просматривать информацию о [глоссариях](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog и изменять их;
* просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также использовать и изменять их;
* просматривать информацию о [классификациях](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog и изменять их;
* просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также использовать и изменять их;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролями `data-catalog.viewer` и `data-catalog.user`.

#### data-catalog.user {#data-catalog-user}

Роль `data-catalog.user` позволяет просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains), [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) и [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также использовать такие домены, теги и термины.

Включает разрешения, предоставляемые ролями `data-catalog.domains.user`, `data-catalog.classificationTags.user` и `data-catalog.glossaryTerms.user`.

#### data-catalog.catalogs.auditor {#data-catalog-catalogs-auditor}

Роль `data-catalog.catalogs.auditor` позволяет просматривать информацию о каталогах в Data Catalog и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

#### data-catalog.catalogs.viewer {#data-catalog-catalogs-viewer}

Роль `data-catalog.catalogs.viewer` позволяет просматривать информацию о каталогах в Data Catalog и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.catalogs.auditor`.

#### data-catalog.catalogs.editor {#data-catalog-catalogs-editor}

Роль `data-catalog.catalogs.editor` позволяет просматривать информацию о каталогах в Data Catalog и управлять ими.

Пользователи с этой ролью могут:
* просматривать информацию о каталогах в Data Catalog, а также создавать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к каталогам в Data Catalog;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.catalogs.viewer`.

#### data-catalog.catalogs.admin {#data-catalog-catalogs-admin}

Роль `data-catalog.catalogs.admin` позволяет управлять каталогами в Data Catalog и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к каталогам в Data Catalog и изменять такие права доступа;
* просматривать информацию о каталогах в Data Catalog, а также создавать, изменять и удалять такие каталоги;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.catalogs.editor`.

#### data-catalog.assets.auditor {#data-catalog-assets-auditor}

Роль `data-catalog.assets.auditor` позволяет просматривать информацию о данных в Data Catalog.

#### data-catalog.assets.viewer {#data-catalog-assets-viewer}

Роль `data-catalog.catalogs.viewer` позволяет просматривать информацию о каталогах в Data Catalog и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.catalogs.auditor`.

#### data-catalog.assets.editor {#data-catalog-assets-editor}

Роль `data-catalog.assets.editor` позволяет просматривать информацию о данных в Data Catalog, а также создавать, изменять и удалять такие данные.

Включает разрешения, предоставляемые ролью `data-catalog.assets.viewer`.

#### data-catalog.assets.admin {#data-catalog-assets-admin}

Роль `data-catalog.catalogs.admin` позволяет управлять каталогами в Data Catalog и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к каталогам в Data Catalog и изменять такие права доступа;
* просматривать информацию о каталогах в Data Catalog, а также создавать, изменять и удалять такие каталоги;
* просматривать информацию о [квотах](../metadata-hub/concepts/limits.md#data-catalog-quota) Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.catalogs.editor`.

#### data-catalog.classifications.auditor {#data-catalog-classifications-auditor}

Роль `data-catalog.classifications.auditor` позволяет просматривать информацию о [классификациях](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog.

#### data-catalog.classifications.viewer {#data-catalog-classifications-viewer}

Роль `data-catalog.classifications.viewer` позволяет просматривать информацию о [классификациях](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.classifications.auditor`.

#### data-catalog.classifications.editor {#data-catalog-classifications-editor}

Роль `data-catalog.classifications.editor` позволяет просматривать информацию о [классификациях](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также создавать, изменять и удалять такие классификации.

Включает разрешения, предоставляемые ролью `data-catalog.classifications.viewer`.

#### data-catalog.classifications.admin {#data-catalog-classifications-admin}

Роль `data-catalog.classifications.admin` позволяет просматривать информацию о [классификациях](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также создавать, изменять и удалять такие классификации.

Включает разрешения, предоставляемые ролью `data-catalog.classifications.editor`.

#### data-catalog.classificationsTags.auditor {#data-catalog-classificationTags-auditor}

Роль `data-catalog.classificationTags.auditor` позволяет просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog.

#### data-catalog.classificationsTags.viewer {#data-catalog-classificationTags-viewer}

Роль `data-catalog.classificationTags.viewer` позволяет просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.classificationTags.auditor`.

#### data-catalog.classificationsTags.user {#data-catalog-classificationTags-user}

Роль `data-catalog.classificationTags.user` позволяет просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog и использовать такие теги.

#### data-catalog.classificationsTags.editor {#data-catalog-classificationTags-editor}

Роль `data-catalog.classificationTags.editor` позволяет просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также создавать, использовать, изменять и удалять такие теги.

Включает разрешения, предоставляемые ролями `data-catalog.classificationTags.viewer` и `data-catalog.classificationTags.user`.

#### data-catalog.classificationsTags.admin {#data-catalog-classificationTags-admin}

Роль `data-catalog.classificationTags.admin` позволяет просматривать информацию о [тегах](../metadata-hub/concepts/data-catalog.md#classifications-and-tags) в Data Catalog, а также создавать, использовать, изменять и удалять такие теги.

Включает разрешения, предоставляемые ролью `data-catalog.classificationTags.editor`.

#### data-catalog.domains.auditor {#data-catalog-domains-auditor}

Роль `data-catalog.domains.auditor` позволяет просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog, а также о назначенных [правах доступа](concepts/access-control/index.md) к ним.

#### data-catalog.domains.viewer {#data-catalog-domains-viewer}

Роль `data-catalog.domains.viewer` позволяет просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog, а также о назначенных [правах доступа](concepts/access-control/index.md) к ним.

Включает разрешения, предоставляемые ролью `data-catalog.domains.auditor`.

#### data-catalog.domains.user {#data-catalog-domains-user}

Роль `data-catalog.domains.user` позволяет просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog и использовать их.

#### data-catalog.domains.editor {#data-catalog-domains-editor}

Роль `data-catalog.domains.editor` позволяет просматривать информацию о доменах в Data Catalog и управлять ими.

Пользователи с этой ролью могут:
* просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog, а также создавать, использовать, изменять и удалять такие домены;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к доменам в Data Catalog.

Включает разрешения, предоставляемые ролями `data-catalog.domains.viewer` и `data-catalog.domains.user`.

#### data-catalog.domains.admin {#data-catalog-domains-admin}

Роль `data-catalog.domains.admin` позволяет управлять доменами в Data Catalog и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к доменам в Data Catalog и изменять такие права доступа;
* просматривать информацию о [доменах](../metadata-hub/concepts/data-catalog.md#domains-and-subdomains) в Data Catalog, а также создавать, использовать, изменять и удалять такие домены.

Включает разрешения, предоставляемые ролью `data-catalog.domains.editor`.

#### data-catalog.glossaries.auditor {#data-catalog-glossaries-auditor}

Роль `data-catalog.glossaries.auditor` позволяет просматривать информацию о [глоссариях](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog.

#### data-catalog.glossaries.viewer {#data-catalog-glossaries-viewer}

Роль `data-catalog.glossaries.viewer` позволяет просматривать информацию о [глоссариях](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.glossaries.auditor`.

#### data-catalog.glossaries.editor {#data-catalog-glossaries-editor}

Роль `data-catalog.glossaries.editor` позволяет просматривать информацию о [глоссариях](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также создавать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `data-catalog.glossaries.viewer`.

#### data-catalog.glossaries.admin {#data-catalog-glossaries-admin}

Роль `data-catalog.glossaries.admin` позволяет просматривать информацию о [глоссариях](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также создавать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `data-catalog.glossaries.editor`.

#### data-catalog.glossaryTerms.auditor {#data-catalog-glossaryTerms-auditor}

Роль `data-catalog.glossaryTerms.auditor` позволяет просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog.

#### data-catalog.glossaryTerms.viewer {#data-catalog-glossaryTerms-viewer}

Роль `data-catalog.glossaryTerms.viewer` позволяет просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.glossaryTerms.auditor`.

#### data-catalog.glossaryTerms.user {#data-catalog-glossaryTerms-user}

Роль `data-catalog.glossaryTerms.user` позволяет просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog и использовать их.

#### data-catalog.glossaryTerms.editor {#data-catalog-glossaryTerms-editor}

Роль `data-catalog.glossaryTerms.editor` позволяет просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также создавать, использовать, изменять и удалять их.

Включает разрешения, предоставляемые ролями `data-catalog.glossaryTerms.viewer` и `data-catalog.glossaryTerms.user`.

#### data-catalog.glossaryTerms.admin {#data-catalog-glossaryTerms-admin}

Роль `data-catalog.glossaryTerms.admin` позволяет просматривать информацию о [терминах](../metadata-hub/concepts/data-catalog.md#glossaries-and-terms) в Data Catalog, а также создавать, использовать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `data-catalog.glossaryTerms.editor`.

#### data-catalog.ingestions.auditor {#data-catalog-ingestions-auditor}

Роль `data-catalog.ingestions.auditor` позволяет просматривать информацию о [загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog.

#### data-catalog.ingestions.viewer {#data-catalog-ingestions-viewer}

Роль `data-catalog.ingestions.viewer` позволяет просматривать информацию о [загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.ingestions.auditor`.

#### data-catalog.ingestions.editor {#data-catalog-ingestions-editor}

Роль `data-catalog.ingestions.editor` позволяет просматривать информацию о [загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также создавать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `data-catalog.ingestions.viewer`.

#### data-catalog.ingestions.admin {#data-catalog-ingestions-admin}

Роль `data-catalog.ingestions.admin` позволяет просматривать информацию о [загрузках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также создавать, запускать, останавливать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `data-catalog.ingestions.editor`.

#### data-catalog.ingestionSources.auditor {#data-catalog-ingestionSources-auditor}

Роль `data-catalog.ingestionSources.auditor` позволяет просматривать информацию об [источниках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog.

#### data-catalog.ingestionSources.viewer {#data-catalog-ingestionSources-viewer}

Роль `data-catalog.ingestionSources.viewer` позволяет просматривать информацию об [источниках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.ingestionSources.auditor`.

#### data-catalog.ingestionSources.editor {#data-catalog-ingestionSources-editor}

Роль `data-catalog.ingestionSources.editor` позволяет просматривать информацию об [источниках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также создавать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `data-catalog.ingestionSources.viewer`.

#### data-catalog.ingestionSources.admin {#data-catalog-ingestionSources-admin}

Роль `data-catalog.ingestionSources.admin` позволяет просматривать информацию об [источниках](../metadata-hub/concepts/data-catalog.md#metadata-upload) в Data Catalog, а также создавать, изменять и удалять их.

Включает разрешения, предоставляемые ролью `data-catalog.ingestionSources.editor`.

#### data-catalog.lineages.auditor {#data-catalog-lineages-auditor}

Роль `data-catalog.lineages.auditor` позволяет просматривать информацию о связях данных в Data Catalog.

#### data-catalog.lineages.viewer {#data-catalog-lineages-viewer}

Роль `data-catalog.lineages.viewer` позволяет просматривать информацию о связях данных в Data Catalog.

Включает разрешения, предоставляемые ролью `data-catalog.lineages.auditor`.

#### data-catalog.lineages.editor {#data-catalog-lineages-editor}

Роль `data-catalog.lineages.editor` позволяет просматривать информацию о связях данных в Data Catalog, а также создавать, изменять и удалять такие связи.

Включает разрешения, предоставляемые ролью `data-catalog.lineages.viewer`.

#### data-catalog.lineages.admin {#data-catalog-lineages-admin}

Роль `data-catalog.lineages.admin` позволяет просматривать информацию о связях данных в Data Catalog, а также создавать, изменять и удалять такие связи.

Включает разрешения, предоставляемые ролью `data-catalog.lineages.editor`.

Подробнее в [Сервисные роли для работы с метаданными в Yandex Data Catalog](../metadata-hub/security/data-catalog-roles.md).


## Yandex DataLens {#datalens-roles}

#### datalens.workbooks.limitedViewer {#datalens-workbooks-limitedViewer}

Роль `datalens.workbooks.limitedViewer` назначается на [воркбук](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/) и позволяет просматривать вложенные в него [чарты](https://datalens.ru/cloud/docs/ru/datalens/concepts/chart/), [дашборды](https://datalens.ru/cloud/docs/ru/datalens/concepts/dashboard) и [отчеты](https://datalens.ru/cloud/docs/ru/datalens/reports/), а также информацию о назначенных [правах доступа](concepts/access-control/index.md) к нему. В интерфейсе DataLens эта роль называется `Ограниченный просмотр`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

#### datalens.workbooks.viewer {#datalens-workbooks-viewer}

Роль `datalens.workbooks.viewer` назначается на [воркбук](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/) и позволяет просматривать все вложенные в него [объекты](https://datalens.ru/cloud/docs/ru/datalens/concepts/), а также информацию о назначенных [правах доступа](concepts/access-control/index.md) к нему. В интерфейсе DataLens эта роль называется `Просмотр`. Рекомендуем выдавать эту роль только через интерфейс DataLens.


Включает разрешения, предоставляемые ролью `datalens.workbooks.limitedViewer`.

#### datalens.workbooks.editor {#datalens-workbooks-editor}

Роль `datalens.workbooks.editor` назначается на воркбук и позволяет управлять им и всеми вложенными в него объектами. В интерфейсе DataLens эта роль называется `Редактирование`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Пользователи с этой ролью могут:


* редактировать [воркбук](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/) и создавать его копии, а также экспортировать и удалять воркбук;
* просматривать все вложенные в воркбук [объекты](https://datalens.ru/cloud/docs/ru/datalens/concepts/) и редактировать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к воркбуку.


Включает разрешения, предоставляемые ролью `datalens.workbooks.viewer`.

#### datalens.workbooks.admin {#datalens-workbooks-admin}

Роль `datalens.workbooks.admin` назначается на воркбук и позволяет управлять им, доступом к нему и всеми вложенными в него объектами. В интерфейсе DataLens эта роль называется `Администрирование`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Пользователи с этой ролью могут:


* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [воркбуку](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/) и изменять такие права доступа;
* редактировать, перемещать, экспортировать воркбук, создавать копии воркбука и удалять его;
* просматривать все вложенные в воркбук [объекты](https://datalens.ru/cloud/docs/ru/datalens/concepts/) и редактировать их;
* [встраивать](https://datalens.ru/cloud/docs/ru/datalens/security/private-embedded-objects) вложенные в воркбук непубличные объекты на сайты и в приложения;
* [публиковать](https://datalens.ru/cloud/docs/ru/datalens/concepts/datalens-public#how-to-publish) вложенные в воркбук объекты.


Включает разрешения, предоставляемые ролью `datalens.workbooks.editor`.

#### datalens.collections.visitor {#datalens-collections-visitor}

Роль `datalens.collections.visitor` назначается на коллекцию и позволяет просматривать информацию о текущей коллекции без доступа ко вложенным в нее объектам. В интерфейсе DataLens эта роль называется `Посещение коллекции`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

#### datalens.collections.limitedViewer {#datalens-collections-limitedViewer}

Роль `datalens.collections.limitedViewer` назначается на коллекцию и позволяет просматривать информацию о ней и вложенных в нее коллекциях и воркбуках, в том числе просматривать чарты, дашборды и отчеты вложенных воркбуков. В интерфейсе DataLens эта роль называется `Ограниченный просмотр`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Пользователи с этой ролью могут:


* просматривать информацию о текущей коллекции и вложенных в нее [воркбуках и коллекциях](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текущей коллекции, а также к вложенным в нее коллекциям и воркбукам;
* просматривать [чарты](https://datalens.ru/cloud/docs/ru/datalens/concepts/chart/), [дашборды](https://datalens.ru/cloud/docs/ru/datalens/concepts/dashboard) и [отчеты](https://datalens.ru/cloud/docs/ru/datalens/reports/), вложенные в воркбуки, которые относятся к текущей и вложенным коллекциям.


Включает разрешения, предоставляемые ролью `datalens.workbooks.limitedViewer`.

#### datalens.collections.viewer {#datalens-collections-viewer}

Роль `datalens.collections.viewer` назначается на коллекцию и позволяет просматривать информацию о ней и вложенных в нее коллекциях и воркбуках, а также просматривать все объекты вложенных воркбуков. В интерфейсе DataLens эта роль называется `Просмотр`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Пользователи с этой ролью могут:

* просматривать информацию о текущей коллекции и вложенных в нее [воркбуках и коллекциях](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текущей коллекции, а также к вложенным в нее коллекциям и воркбукам;
* просматривать все [объекты](https://datalens.ru/cloud/docs/ru/datalens/concepts/), вложенные в воркбуки, которые относятся к текущей и вложенным коллекциям.


Включает разрешения, предоставляемые ролями `datalens.collections.limitedViewer` и `datalens.workbooks.viewer`.

#### datalens.collections.limitedEntryBindingCreator {#datalens-collections-limitedEntryBindingCreator}

Роль `datalens.collections.limitedEntryBindingCreator` назначается на коллекцию и позволяет переиспользовать общие объекты из этой коллекции без делегации прав доступа. В интерфейсе DataLens эта роль называется `Привязки без делегаций`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Включает разрешения, предоставляемые ролью `datalens.sharedEntries.limitedEntryBindingCreator`.

#### datalens.collections.entryBindingCreator {#datalens-collections-entryBindingCreator}

Роль `datalens.collections.entryBindingCreator` назначается на коллекцию и позволяет переиспользовать общие объекты из этой коллекции как без делегации прав доступа, так и с делегацией. В интерфейсе DataLens эта роль называется `Привязки с делегацией`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Включает разрешения, предоставляемые ролью `datalens.sharedEntries.entryBindingCreator`.

#### datalens.collections.creator {#datalens-collections-creator}

Роль `datalens.collections.creator` назначается на коллекцию и позволяет просматривать коллекцию, а также создавать объекты внутри нее без доступа к другим объектам, существующим внутри коллекции. В интерфейсе DataLens эта роль называется `Создание в коллекции`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Включает разрешения, предоставляемые ролью `datalens.collections.visitor`.

#### datalens.collections.editor {#datalens-collections-editor}

Роль `datalens.collections.editor` назначается на коллекцию и позволяет управлять ей и всеми вложенными в нее коллекциями, воркбуками, а также всеми объектами в таких воркбуках. В интерфейсе DataLens эта роль называется `Редактирование`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Пользователи с этой ролью могут:


* просматривать информацию о текущей коллекции и вложенных в нее [коллекциях и воркбуках](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/);
* редактировать и удалять текущую коллекцию, а также все вложенные в нее коллекции и воркбуки;
* создавать копии воркбуков, вложенных в текущую коллекцию, а также экспортировать такие воркбуки;
* создавать новые коллекции и воркбуки внутри текущей и всех вложенных коллекций;
* просматривать и редактировать все [объекты](https://datalens.ru/cloud/docs/ru/datalens/concepts/), вложенные в воркбуки, которые относятся к текущей и вложенным коллекциям;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текущей коллекции, а также к вложенным в нее коллекциям и воркбукам.


Включает разрешения, предоставляемые ролями `datalens.collections.viewer` и `datalens.workbooks.editor`.

#### datalens.collections.admin {#datalens-collections-admin}

Роль `datalens.collections.admin` назначается на коллекцию и позволяет управлять ей, доступом к ней, а также всеми вложенными в нее коллекциями, воркбуками и объектами в таких воркбуках. В интерфейсе DataLens эта роль называется `Администрирование`. Рекомендуем выдавать эту роль только через интерфейс DataLens.

Пользователи с этой ролью могут:


* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к текущей коллекции, к вложенным в нее [коллекциям и воркбукам](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/), а также изменять такие права доступа;
* просматривать информацию о текущей коллекции и вложенных в нее коллекциях и воркбуках;
* редактировать текущую коллекцию и все вложенные в нее коллекции и воркбуки;
* создавать копии воркбуков, вложенных в текущую коллекцию, а также экспортировать такие воркбуки;
* перемещать и удалять текущую коллекцию и все вложенные в нее коллекции и воркбуки;
* создавать новые коллекции и воркбуки внутри текущей коллекции;
* просматривать и редактировать все [объекты](https://datalens.ru/cloud/docs/ru/datalens/concepts/), вложенные в воркбуки, которые относятся к текущей и вложенным коллекциям;
* [встраивать](https://datalens.ru/cloud/docs/ru/datalens/security/private-embedded-objects) на сайты и в приложения непубличные объекты, вложенные в воркбуки, которые относятся к текущей и вложенным коллекциям;
* [публиковать](https://datalens.ru/cloud/docs/ru/datalens/concepts/datalens-public#how-to-publish) объекты, вложенные в воркбуки, которые относятся к текущей и вложенным коллекциям.


Включает разрешения, предоставляемые ролями `datalens.collections.editor` и `datalens.workbooks.admin`.

#### datalens.visitor {#datalens-visitor}

Роль `datalens.visitor` предоставляет доступ к сервису DataLens. Просмотр или редактирование [воркбуков и коллекций](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/) возможны при наличии соответствующих [ролей](https://datalens.ru/cloud/docs/ru/datalens/security/roles#workbooks-collections-roles) для доступа к этим воркбукам и коллекциям.

#### datalens.creator {#datalens-creator}

Роль `datalens.creator` предоставляет доступ к сервису DataLens с правами на создание [воркбуков и коллекций](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/) в корне DataLens. Просмотр или редактирование воркбуков и коллекций, созданных другими пользователями, возможны только при наличии [прав доступа](https://datalens.ru/cloud/docs/ru/datalens/security/roles#workbooks-collections-roles) к этим воркбукам и коллекциям.

Включает разрешения, предоставляемые ролью `datalens.visitor`.

#### datalens.admin {#datalens-admin}

Роль `datalens.admin` предоставляет полный доступ к сервису DataLens и всем [воркбукам и коллекциям](https://datalens.ru/cloud/docs/ru/datalens/workbooks-collections/) в нем.

Включает разрешения, предоставляемые ролями `datalens.creator` и `datalens.metaReader`.

#### datalens.instances.user {#datalens-instances-user}

Роль `datalens.instances.user` предоставляет доступ к сервису DataLens в качестве пользователя с правами на создание, чтение и изменение [объектов](https://datalens.ru/cloud/docs/ru/datalens/concepts/) согласно правам доступа к ним, а также позволяет просматривать информацию о [каталогах](../resource-manager/concepts/resources-hierarchy.md#folder).

После назначения сервисной роли вы можете [назначить](https://datalens.ru/cloud/docs/ru/datalens/operations/permission/grant) пользователю права доступа к объектам и папкам в сервисе DataLens.


{% note tip %}

Рекомендуем использовать роль `datalens.creator` вместо `datalens.instances.user`. При аналогичном наборе разрешений она более безопасна, так как предоставляет доступ только к экземпляру DataLens и не дает прав на просмотр всех каталогов в организации.

{% endnote %}

#### datalens.instances.admin {#datalens-instances-admin}

Роль `datalens.instances.admin` предоставляет доступ к сервису DataLens в качестве администратора экземпляра DataLens. Администратор получает полные права на все [объекты](https://datalens.ru/cloud/docs/ru/datalens/concepts/) и папки в сервисе DataLens, доступ к настройкам DataLens, а также может просматривать информацию о [каталогах](../resource-manager/concepts/resources-hierarchy.md#folder).


Включает разрешения, предоставляемые ролью `datalens.instances.user`.

{% note tip %}

Рекомендуем использовать роль `datalens.admin` вместо `datalens.instances.admin`. При аналогичном наборе разрешений она более безопасна, так как предоставляет доступ только к экземпляру DataLens и не дает прав на просмотр всех каталогов в организации.

{% endnote %}

#### datalens.metaReader {#datalens-metaReader}

Роль `datalens.metaReader` позволяет выполнять запросы в [DataLens Public API](https://datalens.ru/cloud/docs/ru/datalens/operations/api-start) из раздела [Audit](https://api.datalens.tech/#/Audit), а также запросы для получения сущностей DataLens.

Доступно получение следующих сущностей:

* подключение — [метод](https://api.datalens.tech/#/Connection/post_rpc_getConnection) `getConnection`;
* датасет — [метод](https://api.datalens.tech/#/Dataset/post_rpc_getDataset) `getDataset`;
* чарт в Wizard — [метод](https://api.datalens.tech/#/Wizard/post_rpc_getWizardChart) `getWizardChart`;
* чарт в Editor — [метод](https://api.datalens.tech/#/Editor/post_rpc_getEditorChart) `getEditorChart`;
* QL-чарт — [метод](https://api.datalens.tech/#/QL/post_rpc_getQLChart) `getQLChart`;
* дашборд — [метод](https://api.datalens.tech/#/Dashboard/post_rpc_getDashboard) `getDashboard`;
* отчет — [метод](https://api.datalens.tech/#/Reports/post_rpc_getReport) `getReport`;
* коллекция — [метод](https://api.datalens.tech/#/Collection/post_rpc_getCollection) `getCollection`;
* информация о коллекции — [метод](https://api.datalens.tech/#/Collection/post_rpc_getCollectionContent) `getCollectionContent`;
* воркбук — [метод](https://api.datalens.tech/#/Workbook/post_rpc_getWorkbook) `getWorkbook`;
* сущности в воркбуке — [метод](https://api.datalens.tech/#/Workbook/post_rpc_getWorkbookEntries) `getWorkbookEntries`;
* сущности — [метод](https://api.datalens.tech/#/Navigation/post_rpc_getEntries) `getEntries`;
* связи между сущностями — [метод](https://api.datalens.tech/#/Entries/post_rpc_getEntriesRelations) `getEntriesRelations`.

{% note warning %}

Получение сущностей работает, только если в запросе передан заголовок `x-dl-audit-mode` со значением `true`.

{% endnote %}

Подробнее в [Роли в Yandex DataLens](../datalens/security/roles.md).


## Yandex Data Processing {#dataproc-roles}

#### dataproc.agent {#dataproc-agent}

Роль `dataproc.agent` позволяет [сервисному аккаунту](concepts/users/service-accounts.md), привязанному к кластеру Yandex Data Processing, сообщать сервису о состоянии хостов кластера. Роль назначается сервисному аккаунту, привязанному к кластеру Yandex Data Processing.

Сервисные аккаунты с этой ролью могут:

* сообщать сервису Yandex Data Processing о состоянии хостов [кластера](../data-proc/concepts/index.md#resources);
* получать информацию о [заданиях](../data-proc/concepts/jobs.md) и статусах их выполнения;
* получать информацию о лог-группах и добавлять в них записи;
* записывать [логи кластера](../monium/logs/quickstart-resources.md) в Monium.

Если отправка логов в Monium включена, сервисному аккаунту нужны права на запись логов в каталоге кластера. Yandex Data Processing проверяет эти права при создании и изменении кластера.

Сейчас эту роль можно назначить только на каталог или облако.

#### dataproc.auditor {#dataproc-auditor}

Роль `dataproc.auditor` позволяет просматривать информацию о [кластерах](../data-proc/concepts/index.md#resources) Yandex Data Processing.

#### dataproc.viewer {#dataproc-viewer}

Роль `dataproc.viewer` позволяет просматривать информацию о [кластерах](../data-proc/concepts/index.md#resources) Yandex Data Processing и [заданиях](../data-proc/concepts/jobs.md).

#### dataproc.user {#dataproc-user}

Роль `dataproc.user` предоставляет доступ к веб-интерфейсам компонентов Yandex Data Processing и позволяет создавать задания, а также позволяет просматривать информацию о кластерах управляемых баз данных Yandex Cloud.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [кластерах](../data-proc/concepts/index.md#resources) Yandex Data Processing и [заданиях](../data-proc/concepts/jobs.md), а также создавать задания;
* использовать веб-интерфейс для доступа к компонентам Yandex Data Processing;
* просматривать информацию о кластерах [ClickHouse®](../managed-clickhouse/concepts/index.md), [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md), [Apache Kafka®](../managed-kafka/concepts/index.md), [Yandex StoreDoc](../storedoc/concepts/index.md), [MySQL®](../managed-mysql/concepts/index.md), [PostgreSQL](../managed-postgresql/concepts/index.md), [Valkey™](../managed-valkey/concepts/index.md), [OpenSearch](../managed-opensearch/concepts/index.md) и SQL Server;
* просматривать информацию о хостах кластеров [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/instance-types.md), [Yandex StoreDoc](../storedoc/concepts/instance-types.md), [MySQL®](../managed-mysql/concepts/instance-types.md), [PostgreSQL](../managed-postgresql/concepts/instance-types.md), [Valkey™](../managed-valkey/concepts/instance-types.md) и SQL Server;
* просматривать информацию о резервных копиях БД кластеров [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/backup.md), [Yandex StoreDoc](../storedoc/concepts/backup.md), [MySQL®](../managed-mysql/concepts/backup.md), [PostgreSQL](../managed-postgresql/concepts/backup.md), [Valkey™](../managed-valkey/concepts/backup.md) и SQL Server;
* просматривать информацию о пользователях кластеров [Yandex StoreDoc](../storedoc/concepts/users-and-roles.md), [MySQL®](../managed-mysql/concepts/user-rights.md), [PostgreSQL](../managed-postgresql/concepts/roles.md) и SQL Server;
* просматривать информацию о базах данных Yandex StoreDoc, MySQL®, PostgreSQL и SQL Server;
* просматривать информацию об алертах Yandex StoreDoc, MySQL®, PostgreSQL и Valkey™;
* просматривать информацию о результатах диагностики производительности кластеров Yandex MPP Analytics for PostgreSQL, Yandex StoreDoc, MySQL® и PostgreSQL;
* просматривать информацию о шардах кластеров [Yandex StoreDoc](../storedoc/concepts/sharding.md) и [Valkey™](../managed-valkey/concepts/sharding.md);
* просматривать логи работы кластеров Yandex MPP Analytics for PostgreSQL, Yandex StoreDoc, MySQL®, PostgreSQL, Valkey™ и SQL Server;
* просматривать информацию о квотах сервисов [Managed Service for ClickHouse®](../managed-clickhouse/concepts/limits.md#mch-quotas), [Managed Service for Apache Kafka®](../managed-kafka/concepts/limits.md#mkf-quotas), [Managed Service for OpenSearch](../managed-opensearch/concepts/limits.md#quotas), [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/limits.md#quotas), [Yandex StoreDoc](../storedoc/concepts/limits.md#mmg-quotas), [Managed Service for MySQL®](../managed-mysql/concepts/limits.md#mmy-quotas), [Managed Service for PostgreSQL](../managed-postgresql/concepts/limits.md#mpg-quotas), [Yandex Managed Service for Valkey™](../managed-valkey/concepts/limits.md#mrd-quotas) и SQL Server;
* просматривать информацию об операциях с ресурсами всех сервисов управляемых баз данных Yandex Cloud;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролями `dataproc.viewer` и `mdb.viewer`.

#### dataproc.provisioner {#dataproc-provisioner}

Роль `dataproc.provisioner` предоставляет доступ к API для создания, изменения и удаления объектов кластеров Yandex Data Processing.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [DNS-зонах](../dns/concepts/dns-zone.md), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о [ресурсных записях](../dns/concepts/resource-record.md), а также создавать, изменять и удалять их;
* создавать вложенные публичные DNS-зоны;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к DNS-зонам;
* просматривать информацию о доступных [платформах](../compute/concepts/vm-platforms.md) и использовать их;
* создавать, изменять, запускать, перезапускать, останавливать, переносить и удалять [виртуальные машины](../compute/concepts/vm.md);
* просматривать список виртуальных машин, информацию о них и о назначенных правах доступа к ним;
* подключать к виртуальным машинам и отключать от них диски, файловые хранилища и сетевые интерфейсы, привязывать [группы безопасности](../vpc/concepts/security-groups.md) к сетевым интерфейсам виртуальных машин;
* создавать виртуальные машины с пользовательскими [FQDN](../vpc/concepts/address.md#fqdn), создавать мультиинтерфейсные виртуальные машины;
* привязывать [сервисные аккаунты](concepts/users/service-accounts.md) к виртуальным машинам, активировать на виртуальных машинах токен AWS v1;
* просматривать список сервисных аккаунтов и информацию о них, а также выполнять операции от имени сервисного аккаунта;
* использовать [последовательный порт](../compute/operations/vm-info/get-serial-port-output.md) виртуальной машины в режиме чтения и записи;
* имитировать события обслуживания виртуальной машины;
* просматривать [метаданные](../compute/concepts/vm-metadata.md) виртуальной машины;
* просматривать информацию о статусе настройки доступа по [OS Login](../organization/concepts/os-login.md) на виртуальных машинах и подключаться к виртуальным машинам через OS Login с помощью SSH-сертификатов или SSH-ключей;
* просматривать список [групп виртуальных машин](../compute/concepts/instance-groups/index.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять, запускать, останавливать и удалять группы виртуальных машин;
* просматривать список [групп размещения виртуальных машин](../compute/concepts/placement-groups.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять группы размещения виртуальных машин;
* просматривать списки ВМ, входящих в группы размещения;
* просматривать список [групп выделенных хостов](../compute/concepts/dedicated-host.md#host-group-size), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять группы выделенных хостов;
* просматривать списки [хостов](../compute/concepts/dedicated-host.md) и виртуальных машин, входящих в группы выделенных хостов;
* изменять запланированное время обслуживания хостов, входящих в группы выделенных хостов;
* использовать [кластеры GPU](../compute/concepts/gpus.md#gpu-clusters), а также создавать, изменять и удалять их;
* просматривать информацию о кластерах GPU и виртуальных машинах, входящих в кластеры GPU, а также о назначенных правах доступа к таким кластерам;
* просматривать список [дисков](../compute/concepts/disk.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять, переносить и удалять диски;
* создавать [зашифрованные диски](../compute/concepts/disk.md#encryption);
* просматривать и обновлять ссылки на диски;
* просматривать список [файловых хранилищ](../compute/concepts/filesystem.md), информацию о них и о назначенных правах доступа к ним, а также использовать файловые хранилища и создавать, изменять и удалять их;
* просматривать список [групп размещения нереплицируемых дисков](../compute/concepts/disk-placement-group.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять группы размещения нереплицируемых дисков;
* просматривать списки дисков, входящих в группы размещения;
* просматривать список [образов](../compute/concepts/image.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять образы;
* создавать, изменять и удалять [семейства образов](../compute/concepts/image.md#family), обновлять образы в них;
* просматривать информацию о семействах образов, о входящих в семейства образах, о наиболее актуальном образе в семействе, а также о назначенных правах доступа к семействам образов;
* просматривать список [снимков дисков](../compute/concepts/snapshot.md), информацию о них и о назначенных правах доступа к ним, а также использовать, создавать, изменять и удалять снимки дисков;
* просматривать информацию о [расписаниях](../compute/concepts/snapshot-schedule.md) создания снимков дисков и о назначенных правах доступа к расписаниям, а также создавать, изменять и удалять их;
* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также использовать облачные сети;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также использовать подсети;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них, а также использовать такие адреса;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них, а также использовать таблицы маршрутизации;
* просматривать список групп безопасности и информацию о них, а также использовать группы безопасности;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md) и подключать их к таблицам маршрутизации;
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [метриках](../monium/concepts/data-model.md#metric) Monium и их [метках](../monium/concepts/data-model.md#label), а также выгружать метрики;
* просматривать список [дашбордов](../monium/concepts/visualization/dashboard.md) и [виджетов](../monium/concepts/visualization/widget.md) Monium, а также информацию о них;
* просматривать историю [уведомлений](../monium/concepts/alerting/notification-channel.md) Monium;
* просматривать информацию о лог-группах;
* просматривать информацию о приемниках логов;
* просматривать информацию о назначенных правах доступа к ресурсам сервиса Cloud Logging;
* просматривать информацию о выгрузках логов;
* просматривать в консоли управления информацию об объеме потребления ресурсов и [квот](../compute/concepts/limits.md#compute-quotas) Compute Cloud, о [лимитах дисков](../compute/concepts/limits.md#compute-limits-disks);
* просматривать информацию о квотах сервисов [Cloud DNS](../dns/concepts/limits.md#cloud-dns-quotas), [Virtual Private Cloud](../vpc/concepts/limits.md#vpc-quotas) и [Monium](../monium/concepts/limits.md#default-quotas);
* просматривать списки операций с ресурсами сервиса Compute Cloud и информацию об операциях, а также отменять выполнение этих операций;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать список [зон доступности](../overview/concepts/geo-scope.md), информацию о них и о назначенных правах доступа к ним;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролями `iam.serviceAccounts.user`, `dns.editor`, `compute.editor`, `monitoring.viewer` и `logging.viewer`.

#### dataproc.editor {#dataproc-editor}

Роль `dataproc.editor` позволяет управлять кластерами Yandex Data Processing, запускать задания и просматривать информацию о них, а также предоставляет доступ к веб-интерфейсам компонентов сервиса.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [кластерах](../data-proc/concepts/index.md#resources) Yandex Data Processing, а также создавать, изменять, запускать останавливать и удалять такие кластеры;
* просматривать информацию о [заданиях](../data-proc/concepts/jobs.md), а также создавать задания;
* использовать веб-интерфейс для доступа к компонентам Yandex Data Processing;
* просматривать информацию о кластерах [ClickHouse®](../managed-clickhouse/concepts/index.md), [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md), [Apache Kafka®](../managed-kafka/concepts/index.md), [Yandex StoreDoc](../storedoc/concepts/index.md), [MySQL®](../managed-mysql/concepts/index.md), [PostgreSQL](../managed-postgresql/concepts/index.md), [Valkey™](../managed-valkey/concepts/index.md), [OpenSearch](../managed-opensearch/concepts/index.md) и SQL Server;
* просматривать информацию о хостах кластеров [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/instance-types.md), [Yandex StoreDoc](../storedoc/concepts/instance-types.md), [MySQL®](../managed-mysql/concepts/instance-types.md), [PostgreSQL](../managed-postgresql/concepts/instance-types.md), [Valkey™](../managed-valkey/concepts/instance-types.md) и SQL Server;
* просматривать информацию о резервных копиях БД кластеров [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/backup.md), [Yandex StoreDoc](../storedoc/concepts/backup.md), [MySQL®](../managed-mysql/concepts/backup.md), [PostgreSQL](../managed-postgresql/concepts/backup.md), [Valkey™](../managed-valkey/concepts/backup.md) и SQL Server;
* просматривать информацию о пользователях кластеров [Yandex StoreDoc](../storedoc/concepts/users-and-roles.md), [MySQL®](../managed-mysql/concepts/user-rights.md), [PostgreSQL](../managed-postgresql/concepts/roles.md) и SQL Server;
* просматривать информацию о базах данных Yandex StoreDoc, MySQL®, PostgreSQL и SQL Server;
* просматривать информацию об алертах Yandex StoreDoc, MySQL®, PostgreSQL и Valkey™;
* просматривать информацию о результатах диагностики производительности кластеров Yandex MPP Analytics for PostgreSQL, Yandex StoreDoc, MySQL® и PostgreSQL;
* просматривать информацию о шардах кластеров [Yandex StoreDoc](../storedoc/concepts/sharding.md) и [Valkey™](../managed-valkey/concepts/sharding.md);
* просматривать логи работы кластеров Yandex MPP Analytics for PostgreSQL, Yandex StoreDoc, MySQL®, PostgreSQL, Valkey™ и SQL Server;
* просматривать информацию о квотах сервисов [Managed Service for ClickHouse®](../managed-clickhouse/concepts/limits.md#mch-quotas), [Managed Service for Apache Kafka®](../managed-kafka/concepts/limits.md#mkf-quotas), [Managed Service for OpenSearch](../managed-opensearch/concepts/limits.md#quotas), [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/limits.md#quotas), [Yandex StoreDoc](../storedoc/concepts/limits.md#mmg-quotas), [Managed Service for MySQL®](../managed-mysql/concepts/limits.md#mmy-quotas), [Managed Service for PostgreSQL](../managed-postgresql/concepts/limits.md#mpg-quotas), [Yandex Managed Service for Valkey™](../managed-valkey/concepts/limits.md#mrd-quotas) и SQL Server;
* просматривать информацию об операциях с ресурсами всех сервисов управляемых баз данных Yandex Cloud;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `dataproc.user`.

#### dataproc.admin {#dataproc-admin}

Роль `dataproc.admin` позволяет управлять кластерами Yandex Data Processing, запускать задания и просматривать информацию о них, а также предоставляет доступ к веб-интерфейсам компонентов сервиса.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [кластерах](../data-proc/concepts/index.md#resources) Yandex Data Processing, а также создавать, изменять, запускать, останавливать и удалять такие кластеры;
* просматривать информацию о [заданиях](../data-proc/concepts/jobs.md), а также создавать задания;
* использовать веб-интерфейс для доступа к компонентам Yandex Data Processing;
* просматривать информацию о кластерах [ClickHouse®](../managed-clickhouse/concepts/index.md), [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md), [Apache Kafka®](../managed-kafka/concepts/index.md), [Yandex StoreDoc](../storedoc/concepts/index.md), [MySQL®](../managed-mysql/concepts/index.md), [PostgreSQL](../managed-postgresql/concepts/index.md), [Valkey™](../managed-valkey/concepts/index.md), [OpenSearch](../managed-opensearch/concepts/index.md) и SQL Server;
* просматривать информацию о хостах кластеров [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/instance-types.md), [Yandex StoreDoc](../storedoc/concepts/instance-types.md), [MySQL®](../managed-mysql/concepts/instance-types.md), [PostgreSQL](../managed-postgresql/concepts/instance-types.md), [Valkey™](../managed-valkey/concepts/instance-types.md) и SQL Server;
* просматривать информацию о резервных копиях БД кластеров [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/backup.md), [Yandex StoreDoc](../storedoc/concepts/backup.md), [MySQL®](../managed-mysql/concepts/backup.md), [PostgreSQL](../managed-postgresql/concepts/backup.md), [Valkey™](../managed-valkey/concepts/backup.md) и SQL Server;
* просматривать информацию о пользователях кластеров [Yandex StoreDoc](../storedoc/concepts/users-and-roles.md), [MySQL®](../managed-mysql/concepts/user-rights.md), [PostgreSQL](../managed-postgresql/concepts/roles.md) и SQL Server;
* просматривать информацию о базах данных Yandex StoreDoc, MySQL®, PostgreSQL и SQL Server;
* просматривать информацию об алертах Yandex StoreDoc, MySQL®, PostgreSQL и Valkey™;
* просматривать информацию о результатах диагностики производительности кластеров Yandex MPP Analytics for PostgreSQL, Yandex StoreDoc, MySQL® и PostgreSQL;
* просматривать информацию о шардах кластеров [Yandex StoreDoc](../storedoc/concepts/sharding.md) и [Valkey™](../managed-valkey/concepts/sharding.md);
* просматривать логи работы кластеров Yandex MPP Analytics for PostgreSQL, Yandex StoreDoc, MySQL®, PostgreSQL, Valkey™ и SQL Server;
* просматривать информацию о квотах сервисов [Managed Service for ClickHouse®](../managed-clickhouse/concepts/limits.md#mch-quotas), [Managed Service for Apache Kafka®](../managed-kafka/concepts/limits.md#mkf-quotas), [Managed Service for OpenSearch](../managed-opensearch/concepts/limits.md#quotas), [Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/limits.md#quotas), [Yandex StoreDoc](../storedoc/concepts/limits.md#mmg-quotas), [Managed Service for MySQL®](../managed-mysql/concepts/limits.md#mmy-quotas), [Managed Service for PostgreSQL](../managed-postgresql/concepts/limits.md#mpg-quotas), [Yandex Managed Service for Valkey™](../managed-valkey/concepts/limits.md#mrd-quotas) и SQL Server;
* просматривать информацию об операциях с ресурсами всех сервисов управляемых баз данных Yandex Cloud;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `dataproc.editor`.

Подробнее в [Управление доступом в Yandex Data Processing](../data-proc/security/index.md).


## Yandex DataSphere {#datasphere-roles}

#### datasphere.community-projects.viewer {#datasphere-communityprojects-viewer}

Роль `datasphere.community-projects.viewer` позволяет просматривать информацию о [проектах](../datasphere/concepts/project.md), настройках проектов и закрепленных за ними [ресурсах](../datasphere/concepts/resources.md), а также о назначенных [правах доступа](concepts/access-control/index.md) к проектам.

В интерфейсе DataSphere пользователи с ролью `datasphere.community-projects.viewer` имеют роль `Viewer` на вкладке **Участники** на странице проекта.

#### datasphere.community-projects.developer {#datasphere-communityprojects-developer}

Роль `datasphere.community-projects.developer` позволяет работать в проектах и управлять ресурсами, которые закреплены за проектами.

Пользователи с этой ролью могут:
* просматривать информацию о [проектах](../datasphere/concepts/project.md), настройках проектов и закрепленных за ними [ресурсах](../datasphere/concepts/resources.md);
* создавать, изменять и удалять ресурсы в проектах;
* запускать IDE и исполнение ячеек с кодом в проектах;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к проектам.

Включает разрешения, предоставляемые ролью `datasphere.community-projects.viewer`.

В интерфейсе DataSphere пользователи с ролью `datasphere.community-projects.developer` имеют роль `Developer` на вкладке **Участники** на странице проекта.

#### datasphere.community-projects.editor {#datasphere-communityprojects-editor}

Роль `datasphere.community-projects.editor` позволяет работать в проектах, изменять и удалять их, а также управлять ресурсами, которые закреплены за проектами, и делиться такими ресурсами в сообществе.

Пользователи с этой ролью могут:
* просматривать информацию о [проектах](../datasphere/concepts/project.md), настройках проектов и закрепленных за ними ресурсах, а также изменять и удалять проекты;
* создавать, изменять и удалять [ресурсы](../datasphere/concepts/resources.md) в проектах, а также делиться ресурсами этого проекта с сообществами, в которых пользователь имеет права `Developer` (роль `datasphere.communities.developer` и выше);
* запускать IDE и исполнение ячеек с кодом в проектах;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к проектам.

Включает разрешения, предоставляемые ролью `datasphere.community-projects.developer`.

В интерфейсе DataSphere пользователи с ролью `datasphere.community-projects.editor` имеют роль `Editor` на вкладке **Участники** на странице проекта.

#### datasphere.community-projects.admin {#datasphere-communityprojects-admin}

Роль `datasphere.community-projects.admin` позволяет управлять доступом к проектам, работать в них, изменять и удалять проекты, а также управлять ресурсами, которые закреплены за проектами, и делиться такими ресурсами в сообществе.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к проектам и изменять права доступа;
* просматривать информацию о [проектах](../datasphere/concepts/project.md), настройках проектов и закрепленных за ними ресурсах, а также изменять и удалять проекты;
* создавать, изменять и удалять [ресурсы](../datasphere/concepts/resources.md) в проектах, а также делиться ресурсами этого проекта с сообществами, в которых пользователь имеет роль `Developer` (`datasphere.communities.developer`) и выше;
* запускать IDE и исполнение ячеек с кодом в проектах.

Включает разрешения, предоставляемые ролью `datasphere.community-projects.editor`.

В интерфейсе DataSphere пользователи с ролью `datasphere.community-projects.admin` имеют роль `Admin` на вкладке **Участники** на странице проекта.

#### datasphere.communities.viewer {#datasphere-communities-viewer}

Роль `datasphere.communities.viewer` позволяет просматривать информацию о сообществах и проектах, а также о назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать информацию о [сообществах](../datasphere/concepts/community.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [проектах](../datasphere/concepts/project.md) сообществ, настройках проектов и закрепленных за ними [ресурсах](../datasphere/concepts/resources.md), а также о назначенных правах доступа к проектам;
* просматривать информацию об [организации](../organization/concepts/organization.md).

Включает разрешения, предоставляемые ролью `datasphere.community-projects.viewer`.

В интерфейсе DataSphere пользователи с ролью `datasphere.communities.viewer` имеют роль `Viewer` на вкладке **Участники** на странице сообщества.

#### datasphere.communities.developer {#datasphere-communities-developer}

Роль `datasphere.communities.developer` позволяет создавать новые проекты и публиковать ресурсы проектов в сообществах, а также просматривать информацию о сообществах и проектах.

Пользователи с этой ролью могут:
* просматривать информацию о [сообществах](../datasphere/concepts/community.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать новые [проекты](../datasphere/concepts/project.md) в сообществах;
* публиковать [ресурсы](../datasphere/concepts/resources.md) проектов в сообществах, в которых пользователь имеет права `Developer` (роль `datasphere.communities.developer`) и выше;
* просматривать информацию о проектах, настройках проектов и закрепленных за ними ресурсах, а также о назначенных правах доступа к проектам;
* просматривать информацию об [организации](../organization/concepts/organization.md).

Включает разрешения, предоставляемые ролью `datasphere.communities.viewer`.

В интерфейсе DataSphere пользователи с ролью `datasphere.communities.developer` имеют роль `Developer` на вкладке **Участники** на странице сообщества.

#### datasphere.communities.editor {#datasphere-communities-editor}

Роль `datasphere.communities.editor` позволяет привязывать платежный аккаунт к сообществам, удалять сообщества и редактировать их настройки, а также управлять проектами и ресурсами сообществ.

Пользователи с этой ролью могут:
* просматривать информацию о [сообществах](../datasphere/concepts/community.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также изменять и удалять сообщества;
* привязывать [платежный аккаунт](../billing/concepts/billing-account.md) к сообществам;
* создавать новые [проекты](../datasphere/concepts/project.md) в сообществах, а также изменять и удалять проекты;
* просматривать информацию о проектах, настройках проектов и закрепленных за ними ресурсах, а также о назначенных правах доступа к проектам;
* создавать, изменять и удалять [ресурсы](../datasphere/concepts/resources.md) в проектах, а также публиковать ресурсы проектов в сообществах, в которых пользователь имеет права `Developer` (роль `datasphere.communities.developer`) и выше;
* запускать IDE и исполнение ячеек с кодом в проектах;
* просматривать информацию об [организации](../organization/concepts/organization.md).

Включает разрешения, предоставляемые ролями `datasphere.communities.developer` и `datasphere.community-projects.editor`.

В интерфейсе DataSphere пользователи с ролью `datasphere.communities.editor` имеют роль `Editor` на вкладке **Участники** на странице сообщества.

#### datasphere.communities.admin {#datasphere-communities-admin}

Роль `datasphere.communities.admin` позволяет управлять сообществами и проектами сообществ, а также доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о [сообществах](../datasphere/concepts/community.md), а также изменять и удалять сообщества;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к сообществам и изменять права доступа;
* привязывать [платежный аккаунт](../billing/concepts/billing-account.md) к сообществам;
* создавать новые [проекты](../datasphere/concepts/project.md) в сообществах, а также изменять и удалять проекты;
* просматривать информацию о проектах, настройках проектов и закрепленных за ними ресурсах;
* просматривать информацию о назначенных правах доступа к проектам и изменять права доступа;
* создавать, изменять и удалять [ресурсы](../datasphere/concepts/resources.md) в проектах, а также публиковать ресурсы проектов в сообществах, в которых пользователь имеет права `Developer` (роль `datasphere.communities.developer` и выше);
* запускать IDE и исполнение ячеек с кодом в проектах;
* просматривать информацию об [организации](../organization/concepts/organization.md).

Включает разрешения, предоставляемые ролями `datasphere.communities.editor` и `datasphere.community-projects.admin`.

В интерфейсе DataSphere пользователи с ролью `datasphere.communities.admin` имеют роль `Admin` на вкладке **Участники** на странице сообщества.

Подробнее в [Управление доступом в DataSphere](../datasphere/security/index.md).


## Yandex Data Streams {#yds-roles}

#### yds.auditor {#yds-auditor}

Роль `yds.auditor` позволяет просматривать метаданные потоков данных Data Streams, устанавливать соединения c базами данных YDB, просматривать информацию о БД YDB и назначенных правах доступа к ним, а также о схемных объектах и резервных копиях БД YDB.

Пользователи с этой ролью могут:
* просматривать метаданные [потоков данных](../data-streams/concepts/glossary.md#stream-concepts) Data Streams;
* устанавливать соединения c [базами данных YDB](../ydb/concepts/resources.md#database);
* просматривать список баз данных и информацию о них, а также о назначенных [правах доступа](concepts/access-control/index.md) к базам данных YDB;
* просматривать информацию о резервных копиях баз данных YDB и назначенных правах доступа к таким резервным копиям;
* просматривать список схемных объектов БД YDB (таблиц, индексов и каталогов) и информацию о них;
* просматривать информацию о [квотах](../ydb/concepts/limits.md#ydb-quotas) сервиса Managed Service for YDB;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `ydb.auditor`.

#### yds.viewer {#yds-viewer}

Роль `yds.viewer` позволяет читать данные из потоков данных Data Streams и просматривать их настройки, а также устанавливать соединения c БД YDB, выполнять запросы на чтение данных, просматривать информацию о БД YDB и назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать метаданные [потоков данных](../data-streams/concepts/glossary.md#stream-concepts) Data Streams и читать данные из таких потоков;
* устанавливать соединения c [базами данных YDB](../ydb/concepts/resources.md#database) и выполнять запросы на чтение данных;
* просматривать список баз данных YDB и информацию о них, а также о назначенных [правах доступа](concepts/access-control/index.md) к базам данных YDB;
* просматривать информацию о резервных копиях баз данных YDB и назначенных правах доступа к резервным копиям;
* просматривать список схемных объектов БД YDB (таблиц, индексов и каталогов) и информацию о них;
* просматривать информацию о [квотах](../ydb/concepts/limits.md#ydb-quotas) сервиса Managed Service for YDB;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `ydb.viewer`.

#### yds.writer {#yds-writer}

Роль `yds.writer` позволяет записывать данные в [потоки Data Streams](../data-streams/concepts/glossary.md#stream-concepts), а также устанавливать соединения c [базами данных YDB](../ydb/concepts/resources.md#database).

#### yds.editor {#yds-editor}

Роль `yds.editor` позволяет создавать, изменять и удалять потоки данных Data Streams, а также выполнять чтение и запись данных в потоках.

Пользователи с этой ролью могут:
* просматривать информацию о [потоках данных](../data-streams/concepts/glossary.md#stream-concepts), а также создавать, изменять и удалять потоки данных;
* выполнять чтение и запись данных в потоках Data Streams;
* просматривать список [баз данных YDB](../ydb/concepts/resources.md#database) и информацию о них и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также создавать, запускать, останавливать, изменять и удалять базы данных YDB; 
* устанавливать соединения c базами данных YDB и выполнять запросы на чтение и запись данных;
* просматривать информацию о резервных копиях баз данных YDB и назначенных правах доступа к резервным копиям, а также создавать резервные копии, удалять их и восстанавливать базы данных YDB из резервных копий;
* просматривать список схемных объектов БД YDB (таблиц, индексов и каталогов) и информацию о них, а также создавать, изменять и удалять схемные объекты БД YDB;
* просматривать информацию о [квотах](../ydb/concepts/limits.md#ydb-quotas) сервиса Managed Service for YDB;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `ydb.editor` и `yds.writer`.

#### yds.admin {#yds-admin}

Роль `yds.admin` позволяет создавать, изменять и удалять потоки данных Data Streams, а также выполнять чтение и запись данных в потоках.

Пользователи с этой ролью могут:
* просматривать информацию о [потоках данных](../data-streams/concepts/glossary.md#stream-concepts), а также создавать, изменять и удалять потоки данных;
* выполнять чтение и запись данных в потоках Data Streams;
* просматривать список [баз данных YDB](../ydb/concepts/resources.md#database) и информацию о них, а также создавать, запускать, останавливать, изменять и удалять базы данных YDB;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к базам данных YDB и изменять такие права доступа;
* устанавливать соединения c базами данных YDB и выполнять запросы на чтение и запись данных;
* просматривать информацию о резервных копиях баз данных YDB, а также создавать резервные копии, удалять их и восстанавливать базы данных YDB из резервных копий;
* просматривать информацию о назначенных правах доступа к резервным копиям и изменять такие права доступа;
* просматривать список схемных объектов БД YDB (таблиц, индексов и каталогов) и информацию о них, а также создавать, изменять и удалять схемные объекты БД YDB;
* просматривать информацию о [квотах](../ydb/concepts/limits.md#ydb-quotas) сервиса Managed Service for YDB;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `ydb.admin`.

Подробнее в [Управление доступом в Data Streams](../data-streams/security/index.md).


## Yandex Data Transfer {#data-transfer-roles}

#### data-transfer.auditor {#data-transfer-auditor}

Роль `data-transfer.auditor` позволяет просматривать метаданные сервиса, в том числе информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder), [эндпоинтах](../data-transfer/concepts/index.md#endpoint) и [трансферах](../data-transfer/concepts/index.md#transfer), а также о [квотах](../data-transfer/concepts/limits.md#dataproc-quotas) сервиса Data Transfer.

Сейчас эту роль можно назначить только на каталог или облако.

#### data-transfer.viewer {#data-transfer-viewer}

Роль `data-transfer.viewer` позволяет просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder), [эндпоинтах](../data-transfer/concepts/index.md#endpoint) и [трансферах](../data-transfer/concepts/index.md#transfer), а также о [квотах](../data-transfer/concepts/limits.md#dataproc-quotas) сервиса Data Transfer.

Включает разрешения, предоставляемые ролью `data-transfer.auditor`.

Сейчас эту роль можно назначить только на каталог или облако.

#### data-transfer.privateAdmin {#data-transfer-privateadmin}

Роль `data-transfer.privateAdmin` позволяет управлять эндпоинтами и трансферами с передачей данных только в сетях Yandex Cloud, а также просматривать информацию о каталоге и квотах сервиса Data Transfer.

Пользователи с этой ролью могут:
* просматривать информацию о [трансферах](../data-transfer/concepts/index.md#transfer), а также создавать, изменять, удалять, активировать, использовать и деактивировать трансферы с передачей данных в сетях Yandex Cloud;
* просматривать информацию об [эндпоинтах](../data-transfer/concepts/index.md#endpoint), а также создавать, изменять и удалять эндпоинты в Yandex Cloud;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [квотах](../data-transfer/concepts/limits.md#dataproc-quotas) сервиса Data Transfer.

Включает разрешения, предоставляемые ролью `data-transfer.viewer`.

Сейчас эту роль можно назначить только на каталог или облако.

#### data-transfer.admin {#data-transfer-admin}

Роль `data-transfer.admin` позволяет управлять эндпоинтами и трансферами с передачей данных в сетях Yandex Cloud и через интернет, а также просматривать информацию о каталоге и квотах сервиса Data Transfer.

Пользователи с этой ролью могут:
* просматривать информацию о [трансферах](../data-transfer/concepts/index.md#transfer), а также создавать, изменять, удалять, активировать, использовать и деактивировать трансферы с передачей данных как в сетях Yandex Cloud, так и через интернет;
* просматривать информацию об [эндпоинтах](../data-transfer/concepts/index.md#endpoint), а также создавать, изменять и удалять эндпоинты как в Yandex Cloud, так и за его пределами;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [квотах](../data-transfer/concepts/limits.md#dataproc-quotas) сервиса Data Transfer.

Включает разрешения, предоставляемые ролью `data-transfer.privateAdmin`.

Сейчас эту роль можно назначить только на каталог или облако.

Подробнее в [Управление доступом в Data Transfer](../data-transfer/security/index.md).


## Yandex Identity and Access Management {#iam-roles}

#### iam.serviceAccounts.user {#iam-serviceAccounts-user}

Роль `iam.serviceAccounts.user` позволяет пользователю просматривать список сервисных аккаунтов и информацию о них, а также выполнять операции от имени сервисного аккаунта.

Например, если при создании группы виртуальных машин пользователь укажет [сервисный аккаунт](concepts/users/accounts.md#sa), сервис IAM проверяет, что у этого пользователя есть права на использование этого сервисного аккаунта.

#### iam.serviceAccounts.operator {#iam-serviceAccounts-operator}

Роль `iam.serviceAccounts.operator` позволяет просматривать список сервисных аккаунтов и информацию о них, а также блокировать и разблокировать сервисные аккаунты.

Пользователи с этой ролью могут:
* просматривать список [сервисных аккаунтов](concepts/users/accounts.md#sa) и информацию о них;
* [блокировать и разблокировать](operations/sa/suspend-reactivate.md) сервисные аккаунты.

#### iam.serviceAccounts.admin {#iam-serviceAccounts-admin}

Роль `iam.serviceAccounts.admin` позволяет управлять сервисными аккаунтами, доступом к ним и их ключами, а также позволяет пользователю получать IAM-токен для сервисного аккаунта.

Пользователи с этой ролью могут:
* просматривать список [сервисных аккаунтов](concepts/users/accounts.md#sa) и информацию о них, а также создавать, использовать, изменять и удалять сервисные аккаунты;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к сервисным аккаунтам и изменять такие права доступа;
* получать [IAM-токен](concepts/authorization/iam-token.md) для сервисного аккаунта;
* просматривать список [API-ключей](concepts/authorization/api-key.md) сервисных аккаунтов и информацию о таких ключах, а также создавать, изменять и удалять их;
* просматривать список [статических ключей доступа](concepts/authorization/access-key.md) сервисных аккаунтов и информацию о таких ключах, а также создавать, изменять и удалять их;
* просматривать информацию об [авторизованных ключах](concepts/authorization/key.md) сервисных аккаунтов, а также создавать, изменять и удалять их;
* создавать [эфемерные ключи доступа](concepts/authorization/ephemeral-keys.md) сервисных аккаунтов;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и его настройки.

#### iam.serviceAccounts.ephemeralAccessKeyAdmin {#iam-serviceAccounts-ephemeralAccessKeyAdmin}

Роль `iam.serviceAccounts.ephemeralAccessKeyAdmin` позволяет создавать [эфемерные ключи доступа](concepts/authorization/ephemeral-keys.md) сервисных аккаунтов.

#### iam.serviceAccounts.accessKeyAdmin {#iam-serviceAccounts-accessKeyAdmin}

Роль `iam.serviceAccounts.accessKeyAdmin` позволяет управлять статическими и эфемерными ключами доступа сервисных аккаунтов.

Пользователи с этой ролью могут:
* просматривать список [статических ключей доступа](concepts/authorization/access-key.md) сервисных аккаунтов и информацию о таких ключах;
* создавать, изменять и удалять статические ключи доступа [сервисных аккаунтов](concepts/users/accounts.md#sa);
* создавать [эфемерные ключи доступа](concepts/authorization/ephemeral-keys.md) сервисных аккаунтов.

Включает разрешения, предоставляемые ролью `iam.serviceAccounts.ephemeralAccessKeyAdmin`.

#### iam.serviceAccounts.apiKeyAdmin {#iam-serviceAccounts-apiKeyAdmin}

Роль `iam.serviceAccounts.apiKeyAdmin` позволяет управлять API-ключами сервисных аккаунтов.

Пользователи с этой ролью могут:
* просматривать список [API-ключей](concepts/authorization/api-key.md) сервисных аккаунтов и информацию о таких ключах;
* создавать, изменять и удалять API-ключи [сервисных аккаунтов](concepts/users/accounts.md#sa).

#### iam.serviceAccounts.authorizedKeyAdmin {#iam-serviceAccounts-authorizedKeyAdmin}

Роль `iam.serviceAccounts.authorizedKeyAdmin` позволяет просматривать информацию об [авторизованных ключах](concepts/authorization/key.md) сервисных аккаунтов, а также создавать, изменять и удалять такие ключи.

#### iam.serviceAccounts.keyAdmin {#iam-serviceAccounts-keyAdmin}

Роль `iam.serviceAccounts.keyAdmin` позволяет управлять ключами доступа сервисных аккаунтов: статическими, эфемерными, авторизованными и API‑ключами.
Пользователи с этой ролью могут:
* просматривать список [статических ключей доступа](concepts/authorization/access-key.md) сервисных аккаунтов и информацию о таких ключах, а также создавать, изменять и удалять статические ключи доступа;
* просматривать список [API-ключей](concepts/authorization/api-key.md) сервисных аккаунтов и информацию о таких ключах, а также создавать, изменять и удалять API-ключи;
* просматривать информацию об [авторизованных ключах](concepts/authorization/key.md) сервисных аккаунтов, а также создавать, изменять и удалять такие ключи;
* создавать [эфемерные ключи доступа](concepts/authorization/ephemeral-keys.md) сервисных аккаунтов.

Включает разрешения, предоставляемые ролями `iam.serviceAccounts.accessKeyAdmin`, `iam.serviceAccounts.apiKeyAdmin` и `iam.serviceAccounts.authorizedKeyAdmin`.

#### iam.serviceAccounts.tokenCreator {#iam-serviceAccounts-tokenCreator}

Роль `iam.serviceAccounts.tokenCreator` позволяет пользователю получать IAM-токен для сервисного аккаунта.

С помощью такого [IAM-токена](concepts/authorization/iam-token.md) пользователь сможет [имперсонироваться](concepts/access-control/impersonation.md) в сервисный аккаунт и выполнять действия, разрешенные для этого [сервисного аккаунта](concepts/users/accounts.md#sa).

Роль не позволяет пользователю изменять права доступа или удалять сервисный аккаунт.

#### iam.serviceAccounts.federatedCredentialViewer {#iam-serviceAccounts-federatedCredentialViewer}

Роль `iam.serviceAccounts.federatedCredentialViewer` позволяет просматривать список [привязок](concepts/workload-identity.md#federated-credentials) в [федерациях сервисных аккаунтов](concepts/workload-identity.md) и информацию о таких привязках.

#### iam.serviceAccounts.federatedCredentialEditor {#iam-serviceAccounts-federatedCredentialEditor}

Роль `iam.serviceAccounts.federatedCredentialEditor` позволяет просматривать список [привязок](concepts/workload-identity.md#federated-credentials) в [федерациях сервисных аккаунтов](concepts/workload-identity.md) и информацию о таких привязках, а также создавать и удалять привязки.

Включает разрешения, предоставляемые ролью `iam.serviceAccounts.federatedCredentialViewer`.

#### iam.workloadIdentityFederations.auditor {#iam-workloadIdentityFederations-auditor}

Роль `iam.workloadIdentityFederations.auditor` позволяет просматривать метаданные [федераций сервисных аккаунтов](concepts/workload-identity.md).

#### iam.workloadIdentityFederations.viewer {#iam-workloadIdentityFederations-viewer}

Роль `iam.workloadIdentityFederations.viewer` позволяет просматривать информацию о [федерациях сервисных аккаунтов](concepts/workload-identity.md).

Включает разрешения, предоставляемые ролью `iam.workloadIdentityFederations.auditor`.

#### iam.workloadIdentityFederations.user {#iam-workloadIdentityFederations-user}

Роль `iam.workloadIdentityFederations.user` позволяет использовать [федерации сервисных аккаунтов](concepts/workload-identity.md).

#### iam.workloadIdentityFederations.editor {#iam-workloadIdentityFederations-editor}

Роль `iam.workloadIdentityFederations.editor` позволяет просматривать информацию о [федерациях сервисных аккаунтов](concepts/workload-identity.md), а также создавать, изменять и удалять такие федерации.

Включает разрешения, предоставляемые ролью `iam.workloadIdentityFederations.viewer`.

#### iam.workloadIdentityFederations.admin {#iam-workloadIdentityFederations-admin}

Роль `iam.workloadIdentityFederations.admin` позволяет просматривать информацию о [федерациях сервисных аккаунтов](concepts/workload-identity.md), а также создавать, изменять, использовать и удалять такие федерации.

Включает разрешения, предоставляемые ролями `iam.workloadIdentityFederations.editor` и `iam.workloadIdentityFederations.user`.

#### iam.userAccounts.refreshTokenViewer {#iam-userAccounts-refreshTokenViewer}

Роль `iam.userAccounts.refreshTokenViewer` позволяет просматривать списки [refresh-токенов](concepts/authorization/refresh-token.md) федеративных пользователей. Роль назначается на [организацию](../organization/concepts/organization.md).

#### iam.userAccounts.refreshTokenRevoker {#iam-userAccounts-refreshTokenRevoker}

Роль `iam.userAccounts.refreshTokenRevoker` позволяет отзывать [refresh-токены](concepts/authorization/refresh-token.md) федеративных пользователей. Роль назначается на [организацию](../organization/concepts/organization.md).

#### iam.auditor {#iam-auditor}

Роль `iam.auditor` позволяет просматривать информацию о сервисных аккаунтах и их ключах, а также об операциях с ресурсами и квотах сервиса.

Пользователи с этой ролью могут:
* просматривать список [сервисных аккаунтов](concepts/users/accounts.md#sa) и информацию о них;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к сервисным аккаунтам;
* просматривать список [API-ключей](concepts/authorization/api-key.md) сервисных аккаунтов и информацию о таких ключах;
* просматривать список [статических ключей доступа](concepts/authorization/access-key.md) сервисных аккаунтов и информацию о таких ключах;
* просматривать информацию об [авторизованных ключах](concepts/authorization/key.md) сервисных аккаунтов;
* просматривать список операций и информацию об операциях с ресурсами сервиса;
* просматривать информацию о [квотах](concepts/limits.md#iam-quotas) сервиса Identity and Access Management;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и его настройки;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и его настройки.

#### iam.viewer {#iam-viewer}

Роль `iam.viewer` позволяет просматривать информацию о сервисных аккаунтах и их ключах, а также об операциях с ресурсами и квотах сервиса.

Пользователи с этой ролью могут:
* просматривать список [сервисных аккаунтов](concepts/users/accounts.md#sa) и информацию о них;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к сервисным аккаунтам;
* просматривать список [API-ключей](concepts/authorization/api-key.md) сервисных аккаунтов и информацию о таких ключах;
* просматривать список [статических ключей доступа](concepts/authorization/access-key.md) сервисных аккаунтов и информацию о таких ключах;
* просматривать информацию об [авторизованных ключах](concepts/authorization/key.md) сервисных аккаунтов;
* просматривать список операций и информацию об операциях с ресурсами сервиса;
* просматривать информацию о [квотах](concepts/limits.md#iam-quotas) сервиса Identity and Access Management;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и его настройки;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и его настройки.

Включает разрешения, предоставляемые ролью `iam.auditor`.

#### iam.editor {#iam-editor}

Роль `iam.editor` позволяет управлять сервисными аккаунтами и их ключами, управлять каталогами, а также просматривать информацию об операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать список [сервисных аккаунтов](concepts/users/accounts.md#sa) и информацию о них, а также создавать, использовать, изменять и удалять их;
* просматривать список [API-ключей](concepts/authorization/api-key.md) сервисных аккаунтов и информацию о таких ключах, а также создавать, изменять и удалять их;
* просматривать список [статических ключей доступа](concepts/authorization/access-key.md) сервисных аккаунтов и информацию о таких ключах, а также создавать, изменять и удалять их;
* просматривать информацию об [авторизованных ключах](concepts/authorization/key.md) сервисных аккаунтов, а также создавать, изменять и удалять их;
* создавать [эфемерные ключи доступа](concepts/authorization/ephemeral-keys.md) сервисных аккаунтов;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к сервисным аккаунтам;
* просматривать список операций и информацию об операциях с ресурсами сервиса;
* просматривать информацию о [квотах](concepts/limits.md#iam-quotas) сервиса Identity and Access Management;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и его настройки;
* просматривать информацию о [каталогах](../resource-manager/concepts/resources-hierarchy.md#folder) и их настройки;
* создавать, изменять, удалять и настраивать каталоги.

Включает разрешения, предоставляемые ролью `iam.viewer`.

#### iam.admin {#iam-admin}

Роль `iam.admin` позволяет управлять сервисными аккаунтами, доступом к ним и их ключами, управлять каталогами, просматривать информацию о квотах и операциях с ресурсами сервиса, а также позволяет пользователю получать IAM-токен для сервисного аккаунта.

Пользователи с этой ролью могут:
* просматривать список [сервисных аккаунтов](concepts/users/accounts.md#sa) и информацию о них, а также создавать, использовать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к сервисным аккаунтам и изменять такие права доступа;
* получать [IAM-токен](concepts/authorization/iam-token.md) для сервисного аккаунта;
* просматривать список [API-ключей](concepts/authorization/api-key.md) сервисных аккаунтов и информацию о таких ключах, а также создавать, изменять и удалять их;
* просматривать список [статических ключей доступа](concepts/authorization/access-key.md) сервисных аккаунтов и информацию о таких ключах, а также создавать, изменять и удалять их;
* просматривать информацию об [авторизованных ключах](concepts/authorization/key.md) сервисных аккаунтов, а также создавать, изменять и удалять их;
* создавать [эфемерные ключи доступа](concepts/authorization/ephemeral-keys.md) сервисных аккаунтов;
* просматривать информацию о [федерациях удостоверений](concepts/federations.md);
* просматривать список операций и информацию об операциях с ресурсами сервиса;
* просматривать информацию о [квотах](concepts/limits.md#iam-quotas) сервиса Identity and Access Management;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и его настройки;
* просматривать информацию о [каталогах](../resource-manager/concepts/resources-hierarchy.md#folder) и их настройки;
* создавать, изменять, удалять и настраивать каталоги.

Включает разрешения, предоставляемые ролями `iam.editor` и `iam.serviceAccounts.admin`.

Подробнее в [Управление доступом в сервисе Identity and Access Management](security/index.md).


## Yandex Identity Hub {#organization-roles}

#### organization-manager.auditor {#organization-manager-auditor}

Роль `organization-manager.auditor` позволяет просматривать информацию об организации и ее настройках, о входящих в организацию федерациях удостоверений, пулах пользователей, SAML-приложениях и OIDC-приложениях, а также о пользователях и группах пользователей организации.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию об [организации](../organization/concepts/organization.md) Yandex Identity Hub и ее настройках;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к организации;
* просматривать [политики авторизации](concepts/access-control/access-policies.md), назначенные на организацию;
* просматривать настройки [брендирования](../organization/concepts/branding.md) организации;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации и сведения в профилях пользователей (кроме номера телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [двухфакторной аутентификации](../organization/concepts/mfa.md);
* просматривать информацию о правах доступа, назначенных [субъектам](concepts/access-control/index.md#subject) в организации Yandex Identity Hub;
* просматривать информацию о [федерациях удостоверений](../organization/concepts/add-federation.md) в организации;
* просматривать информацию о [сертификатах](../organization/concepts/add-federation.md#build-trust) федераций удостоверений;
* просматривать списки [сопоставлений](../organization/concepts/add-federation.md#group-mapping) групп [федеративных пользователей](concepts/users/accounts.md#saml-federation) и информацию о таких сопоставлениях;
* просматривать информацию об атрибутах [федеративных](concepts/users/accounts.md#saml-federation) пользователей;
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md) и назначенных правах доступа к ним;
* просматривать информацию об атрибутах [локальных](concepts/users/accounts.md#local) пользователей, входящих в пулы пользователей;
* просматривать информацию о [доменах](../organization/concepts/domains.md), привязанных к пулам пользователей;
* просматривать информацию о SAML-приложениях и OIDC-приложениях, а также о назначенных правах доступа к ним;
* просматривать список пользователей, добавленных в SAML-приложения и OIDC-приложения;
* получать сертификаты SAML-приложений;
* просматривать список пользователей организации, [подписанных](../organization/operations/subscribe-user-for-notifications.md) на получение технических уведомлений о событиях в организации;
* просматривать информацию о [политиках MFA](../organization/concepts/auth-security/mfa-policy.md);
* просматривать информацию о [политиках аутентификации](../organization/concepts/authentication-policy.md);
* просматривать информацию о [политиках использования аутентификаторов](../organization/concepts/auth-security/authenticator-usage-policy.md);
* просматривать информацию о настройках [OS Login](../organization/concepts/os-login.md) организации;
* просматривать список [профилей](../organization/concepts/os-login.md#os-login-profiles) OS Login пользователей и сервисных аккаунтов;
* просматривать список SSH-ключей пользователей организации, а также информацию об SSH-ключах;
* просматривать информацию о [группах пользователей](../organization/concepts/groups.md) и о назначенных правах доступа к таким группам;
* просматривать список групп, в которые входит тот или иной пользователь, а также список пользователей, которые входят в ту или иную группу;
* просматривать информацию о [refresh-токенах](concepts/authorization/refresh-token.md) пользователей организации, а также о настройках refresh-токенов в организации;
* просматривать информацию о квотах сервиса Yandex Identity Hub;
* просматривать информацию о действующем [тарифном плане](../support/pricing.md#effective-plans) технической поддержки;
* просматривать список [обращений](../support/overview.md) в техническую поддержку и информацию о них, а также создавать такие обращения, оставлять в них комментарии и вложения и закрывать их.

{% endcut %}

Включает разрешения, предоставляемые ролями `iam.userAccounts.refreshTokenViewer`, `organization-manager.federations.auditor`, `organization-manager.osLogins.viewer`, `organization-manager.userpools.auditor`, `organization-manager.samlApplications.auditor`, `organization-manager.oauthApplications.auditor` и `organization-manager.groups.viewer`.

#### organization-manager.viewer {#organization-manager-viewer}

Роль `organization-manager.viewer` позволяет просматривать информацию об организации и ее настройках, о входящих в организацию федерациях удостоверений, пулах пользователей, SAML-приложениях и OIDC-приложениях, а также о пользователях и группах пользователей организации.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию об [организации](../organization/concepts/organization.md) Yandex Identity Hub и ее настройках;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к организации;
* просматривать [политики авторизации](concepts/access-control/access-policies.md), назначенные на организацию;
* просматривать настройки [брендирования](../organization/concepts/branding.md) организации;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [двухфакторной аутентификации](../organization/concepts/mfa.md);
* просматривать информацию о правах доступа, назначенных [субъектам](concepts/access-control/index.md#subject) в организации Yandex Identity Hub;
* просматривать информацию о [федерациях удостоверений](../organization/concepts/add-federation.md) в организации;
* просматривать информацию о [сертификатах](../organization/concepts/add-federation.md#build-trust) федераций удостоверений;
* просматривать списки [сопоставлений](../organization/concepts/add-federation.md#group-mapping) групп [федеративных пользователей](concepts/users/accounts.md#saml-federation) и информацию о таких сопоставлениях;
* просматривать информацию об атрибутах [федеративных](concepts/users/accounts.md#saml-federation) пользователей;
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md) и назначенных правах доступа к ним;
* просматривать информацию об атрибутах [локальных](concepts/users/accounts.md#local) пользователей, входящих в пулы пользователей;
* просматривать события аудита пользователя;
* просматривать информацию о [доменах](../organization/concepts/domains.md), привязанных к пулам пользователей;
* просматривать информацию о SAML-приложениях и OIDC-приложениях, а также о назначенных правах доступа к ним;
* просматривать список пользователей, добавленных в SAML-приложения и OIDC-приложения;
* получать сертификаты SAML-приложений;
* просматривать список пользователей организации, [подписанных](../organization/operations/subscribe-user-for-notifications.md) на получение технических уведомлений о событиях в организации;
* просматривать информацию о [политиках MFA](../organization/concepts/auth-security/mfa-policy.md);
* просматривать информацию о [политиках аутентификации](../organization/concepts/authentication-policy.md);
* просматривать информацию о [политиках использования аутентификаторов](../organization/concepts/auth-security/authenticator-usage-policy.md);
* просматривать информацию о настройках [OS Login](../organization/concepts/os-login.md) организации;
* просматривать список [профилей](../organization/concepts/os-login.md#os-login-profiles) OS Login пользователей и сервисных аккаунтов;
* просматривать список SSH-ключей пользователей организации, а также информацию об SSH-ключах;
* просматривать информацию о [группах пользователей](../organization/concepts/groups.md) и о назначенных правах доступа к таким группам;
* просматривать список групп, в которые входит тот или иной пользователь, а также список пользователей, которые входят в ту или иную группу;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к федерациям удостоверений и пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать информацию о подписке на платные возможности сервиса Yandex Identity Hub;
* просматривать информацию о статистике использования квот по подписке на платные возможности сервиса Yandex Identity Hub;
* просматривать список пользователей, которые в текущем [отчетном периоде](../billing/concepts/reporting-period.md) используют квоту для аутентификации в Yandex Identity Hub;
* просматривать информацию о [refresh-токенах](concepts/authorization/refresh-token.md) пользователей организации, а также о настройках refresh-токенов в организации;
* просматривать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей;
* просматривать информацию о квотах сервиса Yandex Identity Hub;
* просматривать информацию о действующем [тарифном плане](../support/pricing.md#effective-plans) технической поддержки;
* просматривать список [обращений](../support/overview.md) в техническую поддержку и информацию о них, а также создавать такие обращения, оставлять в них комментарии и вложения и закрывать их.

{% endcut %}

Включает разрешения, предоставляемые ролями `organization-manager.auditor`, `organization-manager.federations.viewer`, `organization-manager.users.viewer`, `organization-manager.samlApplications.viewer`, `organization-manager.oauthApplications.viewer`, `organization-manager.userpools.viewer` и `organization-manager.idpInstances.billingViewer`.

#### organization-manager.editor {#organization-manager-editor}

Роль `organization-manager.editor` позволяет управлять настройками организации, федерациями удостоверений, пулами пользователей, SAML-приложениями, OIDC-приложениями, а также пользователями и их группами.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать и изменять информацию об [организации](../organization/concepts/organization.md) Yandex Identity Hub;
* просматривать и изменять настройки организации;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к организации;
* просматривать [политики авторизации](concepts/access-control/access-policies.md), назначенные на организацию;
* просматривать и изменять настройки [брендирования](../organization/concepts/branding.md) организации;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [многофакторной аутентификации](../organization/concepts/mfa.md);
* просматривать информацию о правах доступа, назначенных [субъектам](concepts/access-control/index.md#subject) в организации Yandex Identity Hub;
* просматривать информацию о [федерациях удостоверений](../organization/concepts/add-federation.md) в организации, а также создавать, изменять и удалять федерации удостоверений;
* добавлять и удалять федеративных пользователей;
* просматривать информацию о [сертификатах](../organization/concepts/add-federation.md#build-trust) федераций удостоверений, а также добавлять, изменять и удалять такие сертификаты;
* настраивать [сопоставление](../organization/concepts/add-federation.md#group-mapping) групп [федеративных пользователей](concepts/users/accounts.md#saml-federation);
* просматривать списки сопоставлений групп федеративных пользователей и информацию о таких сопоставлениях, а также создавать, изменять и удалять такие списки сопоставлений;
* просматривать информацию об атрибутах [федеративных](concepts/users/accounts.md#saml-federation) пользователей, а также создавать и удалять такие атрибуты;
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md) и назначенных правах доступа к ним;
* создавать, изменять и удалять пулы пользователей;
* просматривать информацию о [доменах](../organization/concepts/domains.md), привязанных к пулам пользователей, а также добавлять, подтверждать и удалять домены;
* создавать, удалять, активировать и деактивировать [локальных](concepts/users/accounts.md#local) пользователей, входящих в пулы пользователей;
* просматривать информацию об атрибутах локальных пользователей;
* просматривать события аудита пользователя;
* изменять данные пользователей: имя пользователя, пароль, домен, адрес электронной почты, а также ФИО и телефон;
* просматривать информацию о SAML-приложениях и OIDC-приложениях, а также о назначенных правах доступа к ним;
* создавать, деактивировать, активировать, изменять и удалять SAML-приложения и OIDC-приложения;
* просматривать список пользователей, добавленных в SAML-приложения и OIDC-приложения;
* получать сертификаты SAML-приложений, а также создавать, изменять и удалять такие сертификаты;
* просматривать список пользователей организации, [подписанных](../organization/operations/subscribe-user-for-notifications.md) на получение технических уведомлений о событиях в организации, и изменять этот список;
* просматривать информацию о [политиках MFA](../organization/concepts/auth-security/mfa-policy.md), а также создавать, изменять, активировать, деактивировать и удалять такие политики;
* просматривать информацию о [политиках аутентификации](../organization/concepts/authentication-policy.md);
* просматривать информацию о [политиках использования аутентификаторов](../organization/concepts/auth-security/authenticator-usage-policy.md), а также создавать, изменять, активировать, деактивировать и удалять такие политики;
* удалять [аутентификаторы](../organization/concepts/mfa.md#mfa-methods) из федеративных и [локальных](concepts/users/accounts.md#local) аккаунтов пользователей;
* сбрасывать дату верификации федеративных и локальных аккаунтов пользователей;
* просматривать информацию о настройках [OS Login](../organization/concepts/os-login.md) организации;
* просматривать список [профилей](../organization/concepts/os-login.md#os-login-profiles) OS Login пользователей и сервисных аккаунтов;
* просматривать список SSH-ключей пользователей организации, а также информацию об SSH-ключах;
* просматривать информацию о [группах пользователей](../organization/concepts/groups.md), а также создавать, изменять и удалять группы пользователей;
* просматривать информацию о назначенных правах доступа к группам пользователей;
* просматривать список групп, в которые входит тот или иной пользователь, а также список пользователей, которые входят в ту или иную группу;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к федерациям удостоверений и пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать информацию о подписке на платные возможности сервиса Yandex Identity Hub;
* просматривать информацию о статистике использования квот по подписке на платные возможности сервиса Yandex Identity Hub;
* просматривать список пользователей, которые в текущем [отчетном периоде](../billing/concepts/reporting-period.md) используют квоту для аутентификации в Yandex Identity Hub;
* просматривать и изменять настройки [refresh-токенов](concepts/authorization/refresh-token.md) в организации;
* просматривать информацию о refresh-токенах пользователей организации и отзывать такие refresh-токены;
* просматривать и завершать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей;
* просматривать информацию о квотах сервиса Yandex Identity Hub;
* просматривать информацию о действующем [тарифном плане](../support/pricing.md#effective-plans) технической поддержки;
* просматривать список [обращений](../support/overview.md) в техническую поддержку и информацию о них, а также создавать такие обращения, оставлять в них комментарии и вложения и закрывать их.

{% endcut %}

Включает разрешения, предоставляемые ролями `organization-manager.viewer`, `organization-manager.federations.editor`, `organization-manager.userpools.editor`, `organization-manager.samlApplications.editor`, `organization-manager.oauthApplications.editor` и `organization-manager.groups.editor`.

Для настройки сопоставления групп пользователей роль должна быть назначена на те группы в Yandex Identity Hub, которые вы будете сопоставлять.

#### organization-manager.admin {#organization-manager-admin}

Роль `organization-manager.admin` позволяет управлять настройками организации, федерациями удостоверений, пулами пользователей, SAML-приложениями, OIDC-приложениями, пользователями и их группами, а также правами доступа пользователей к организации и ресурсам в ней.

{% cut "Пользователи с этой ролью могут:" %}

* привязывать [платежный аккаунт](../billing/concepts/billing-account.md) к [организации Yandex Identity Hub](../organization/concepts/organization.md);
* просматривать и изменять информацию об организации Yandex Identity Hub;
* просматривать и изменять настройки организации;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к организации и изменять такие права доступа;
* просматривать [политики авторизации](concepts/access-control/access-policies.md), назначенные на организацию, а также назначать и отзывать такие политики;
* просматривать и изменять настройки [брендирования](../organization/concepts/branding.md) организации;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [многофакторной аутентификации](../organization/concepts/mfa.md);
* просматривать информацию о правах доступа, назначенных [субъектам](concepts/access-control/index.md#subject) в организации Yandex Identity Hub;
* исключать пользователей из организации;
* просматривать информацию об отправленных пользователям приглашениях в организацию, а также [отправлять](../organization/operations/add-account.md#send-invitation) и удалять такие приглашения;
* просматривать информацию о [федерациях удостоверений](../organization/concepts/add-federation.md) в организации, а также создавать, изменять и удалять федерации удостоверений;
* добавлять и удалять федеративных пользователей;
* просматривать информацию о [сертификатах](../organization/concepts/add-federation.md#build-trust) федераций удостоверений, а также добавлять, изменять и удалять такие сертификаты;
* настраивать [сопоставление](../organization/concepts/add-federation.md#group-mapping) групп [федеративных пользователей](concepts/users/accounts.md#saml-federation);
* просматривать списки сопоставлений групп федеративных пользователей и информацию о таких сопоставлениях, а также создавать, изменять и удалять такие списки сопоставлений;
* просматривать информацию об атрибутах [федеративных](concepts/users/accounts.md#saml-federation) пользователей, а также создавать и удалять такие атрибуты;
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md), а также создавать, изменять и удалять их;
* просматривать информацию о назначенных правах доступа к пулам пользователей и изменять такие права доступа;
* просматривать информацию о [доменах](../organization/concepts/domains.md), привязанных к пулам пользователей, а также добавлять, подтверждать и удалять домены;
* создавать, удалять, активировать и деактивировать [локальных](concepts/users/accounts.md#local) пользователей, входящих в пулы пользователей;
* просматривать информацию об атрибутах локальных пользователей;
* просматривать события аудита пользователя;
* изменять данные пользователей: имя пользователя, пароль, домен, адрес электронной почты, а также ФИО и телефон;
* просматривать информацию о SAML-приложениях и OIDC-приложениях, а также создавать, деактивировать, активировать, изменять и удалять их;
* просматривать информацию о назначенных правах доступа к SAML-приложениям и OIDC-приложениям, а также изменять такие права доступа;
* просматривать и изменять список пользователей, добавленных в SAML-приложения и OIDC-приложения;
* получать сертификаты SAML-приложений, а также создавать, изменять и удалять такие сертификаты;
* просматривать список пользователей организации, [подписанных](../organization/operations/subscribe-user-for-notifications.md) на получение технических уведомлений о событиях в организации, и изменять этот список;
* просматривать информацию о [политиках MFA](../organization/concepts/auth-security/mfa-policy.md), а также создавать, изменять, активировать, деактивировать и удалять такие политики;
* просматривать информацию о [политиках аутентификации](../organization/concepts/authentication-policy.md), а также создавать, изменять и удалять такие политики;
* просматривать информацию о [политиках использования аутентификаторов](../organization/concepts/auth-security/authenticator-usage-policy.md), а также создавать, изменять, активировать, деактивировать и удалять такие политики;
* удалять [аутентификаторы](../organization/concepts/mfa.md#mfa-methods) из федеративных и [локальных](concepts/users/accounts.md#local) аккаунтов пользователей;
* сбрасывать дату верификации федеративных и локальных аккаунтов пользователей;
* просматривать информацию о настройках [OS Login](../organization/concepts/os-login.md) организации и изменять такие настройки;
* просматривать список [профилей](../organization/concepts/os-login.md#os-login-profiles) OS Login пользователей и [сервисных аккаунтов](concepts/users/service-accounts.md), а также создавать, изменять и удалять профили OS Login;
* просматривать список SSH-ключей пользователей организации и информацию об SSH-ключах, а также создавать, изменять и удалять SSH-ключи пользователей;
* просматривать информацию о [группах пользователей](../organization/concepts/groups.md), а также создавать, изменять и удалять группы пользователей;
* добавлять пользователей и сервисные аккаунты в группы пользователей и удалять их из групп;
* просматривать информацию о назначенных правах доступа к группам пользователей и изменять такие права доступа;
* просматривать список групп, в которые входит тот или иной пользователь, а также список пользователей, которые входят в ту или иную группу;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к федерациям удостоверений и пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать состав участников групп пользователей Yandex Identity Hub, связанных с пользовательскими группами в каталоге Active Directory или другом внешнем источнике, а также управлять составом участников таких групп;
* привязывать группы пользователей к федерациям удостоверений и пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике, а также отвязывать их;
* изменять и удалять группы пользователей Yandex Identity Hub, связанные с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* привязывать сервис Yandex Identity Hub к платежному аккаунту;
* просматривать информацию о подписке на платные возможности сервиса Yandex Identity Hub;
* просматривать информацию о статистике использования квот по подписке на платные возможности сервиса Yandex Identity Hub, а также изменять эти квоты;
* просматривать список пользователей, которые в текущем [отчетном периоде](../billing/concepts/reporting-period.md) используют квоту для аутентификации в Yandex Identity Hub;
* просматривать и изменять настройки [refresh-токенов](concepts/authorization/refresh-token.md) в организации;
* просматривать информацию о refresh-токенах пользователей организации и отзывать такие refresh-токены;
* просматривать и завершать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей;
* просматривать информацию о квотах сервиса Yandex Identity Hub;
* просматривать информацию о действующем [тарифном плане](../support/pricing.md#effective-plans) технической поддержки;
* просматривать список [обращений](../support/overview.md) в техническую поддержку и информацию о них, а также создавать такие обращения, оставлять в них комментарии и вложения и закрывать их;
* просматривать, создавать, изменять и удалять репозитории Sourcecraft;
* читать файлы из репозитория Sourcecraft;
* просматривать, создавать, изменять и удалять предложения изменений в репозиториях Sourcecraft;
* выполнять слияние правок из предложения изменений в репозиториях Sourcecraft;
* вносить изменения в обычные и защищенные ветки репозитория Sourcecraft;
* просматривать, создавать и изменять публичные и приватные задачи (issues) в репозиториях Sourcecraft;
* изменять тип доступа к задачам в репозиториях Sourcecraft;
* оставлять реакции к задачам в репозиториях Sourcecraft;
* просматривать, создавать, изменять, удалять и отмечать выполненными комментарии к предложениям изменений, публичным и приватным задачам в репозиториях Sourcecraft;
* просматривать, создавать, изменять и удалять метки в репозиториях Sourcecraft;
* управлять доступом к репозиторию Sourcecraft;
* просматривать, получать, создавать, изменять и удалять секреты в репозиториях Sourcecraft.

{% endcut %}

Включает разрешения, предоставляемые ролями `organization-manager.editor`, `organization-manager.federations.admin`, `organization-manager.osLogins.admin`, `organization-manager.userpools.admin`, `organization-manager.samlApplications.admin`, `organization-manager.oauthApplications.admin`, `organization-manager.groups.memberAdmin`, `organization-manager.groups.externalCreator`, `organization-manager.groups.externalManager`, `organization-manager.idpInstances.billingAdmin` и `src.repositories.admin`.

Для настройки сопоставления групп пользователей роль должна быть назначена на те группы в Yandex Identity Hub, которые вы будете сопоставлять.

#### organization-manager.organizations.owner {#organization-manager-organizations-owner}

Роль `organization-manager.organizations.owner` позволяет совершать любые действия с любыми [ресурсами в организации](../organization/concepts/organization.md) и с [платежными аккаунтами](../billing/concepts/billing-account.md), в том числе создавать платежные аккаунты и привязывать их к [облакам](../resource-manager/concepts/resources-hierarchy.md#cloud). Роль также позволяет назначать дополнительных владельцев организации.

Прежде чем назначить эту роль, ознакомьтесь с информацией о защите [привилегированных аккаунтов](../security/standard/all.md#privileged-users).

#### organization-manager.federations.extGroupsViewer {#organization-manager-federations-extGroupsViewer}

Роль `organization-manager.federations.extGroupsViewer` позволяет просматривать список и информацию о [группах пользователей](../organization/concepts/groups.md) Yandex Identity Hub, привязанных к [федерациям удостоверений](../organization/concepts/add-federation.md) в процессе синхронизации с группами пользователей в каталоге Active Directory или другом внешнем источнике.

#### organization-manager.federations.extGroupsManager {#organization-manager-federations-extGroupsManager}

Роль `organization-manager.federations.extGroupsManager` позволяет просматривать список и информацию о [группах пользователей](../organization/concepts/groups.md) Yandex Identity Hub, привязанных к [федерациям удостоверений](../organization/concepts/add-federation.md) в процессе синхронизации с группами пользователей в каталоге Active Directory или другом внешнем источнике, а также привязывать такие группы к федерациям удостоверений.

Включает разрешения, предоставляемые ролью `organization-manager.federations.extGroupsViewer`.

#### organization-manager.federations.extGroupsCleaner {#organization-manager-federations-extGroupsCleaner}

Роль `organization-manager.federations.extGroupsCleaner` позволяет просматривать список и информацию о [группах пользователей](../organization/concepts/groups.md) Yandex Identity Hub, привязанных к [федерациям удостоверений](../organization/concepts/add-federation.md) в процессе синхронизации с группами пользователей в каталоге Active Directory или другом внешнем источнике, а также отвязывать такие группы от федераций удостоверений.

Включает разрешения, предоставляемые ролью `organization-manager.federations.extGroupsViewer`.

#### organization-manager.federations.auditor {#organization-manager-federations-auditor}

Роль `organization-manager.federations.auditor` позволяет просматривать информацию об организации и ее настройках, о федерациях удостоверений и пользователях организации.

Пользователи с этой ролью могут:
* просматривать информацию об [организации](../organization/concepts/organization.md) Yandex Identity Hub и ее настройках;
* просматривать информацию о [федерациях удостоверений](../organization/concepts/add-federation.md);
* просматривать информацию о [сертификатах](../organization/concepts/add-federation.md#build-trust);
* просматривать списки [сопоставлений](../organization/concepts/add-federation.md#group-mapping) групп пользователей и информацию о таких сопоставлениях;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации и сведения в профилях пользователей (кроме номера телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [двухфакторной аутентификации](../organization/concepts/mfa.md);
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать [атрибуты](../organization/operations/setup-federation.md#claims-mapping) федеративных и локальных пользователей.

#### organization-manager.federations.viewer {#organization-manager-federations-viewer}

Роль `organization-manager.federations.viewer` позволяет просматривать информацию об организации и ее настройках, о федерациях удостоверений и пользователях организации.

Пользователи с этой ролью могут:
* просматривать информацию об [организации](../organization/concepts/organization.md) Yandex Identity Hub и ее настройках;
* просматривать информацию о [федерациях удостоверений](../organization/concepts/add-federation.md);
* просматривать информацию о [сертификатах](../organization/concepts/add-federation.md#build-trust);
* просматривать списки [сопоставлений](../organization/concepts/add-federation.md#group-mapping) групп пользователей и информацию о таких сопоставлениях;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату их последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [двухфакторной аутентификации](../organization/concepts/mfa.md);
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к федерациям удостоверений в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать [атрибуты](../organization/operations/setup-federation.md#claims-mapping) федеративных и локальных пользователей.

Включает разрешения, предоставляемые ролями `organization-manager.federations.auditor` и `organization-manager.federations.extGroupsViewer`.

#### organization-manager.federations.editor {#organization-manager-federations-editor}

Роль `organization-manager.federations.editor` позволяет управлять федерациями удостоверений, федеративными пользователями и сертификатами, а также просматривать информацию об организации, ее настройках и пользователях.

Пользователи с этой ролью могут:
* просматривать информацию об [организации](../organization/concepts/organization.md) Yandex Identity Hub и ее настройках;
* просматривать информацию о [федерациях удостоверений](../organization/concepts/add-federation.md), а также создавать, изменять и удалять такие федерации;
* просматривать информацию о [сертификатах](../organization/concepts/add-federation.md#build-trust), а также создавать, изменять и удалять их;
* добавлять и удалять [федеративных пользователей](concepts/users/accounts.md#saml-federation);
* отзывать [refresh-токены](concepts/authorization/refresh-token.md) федеративных пользователей;
* удалять [аутентификаторы](../organization/concepts/mfa.md#mfa-methods) из федеративных и [локальных](concepts/users/accounts.md#local) аккаунтов пользователей;
* сбрасывать дату верификации федеративных и локальных аккаунтов пользователей;
* настраивать [сопоставление](../organization/concepts/add-federation.md#group-mapping) групп [федеративных пользователей](concepts/users/accounts.md#saml-federation);
* просматривать списки сопоставлений групп федеративных пользователей и информацию о таких сопоставлениях, а также создавать, изменять и удалять такие списки сопоставлений;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату их последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [многофакторной аутентификации](../organization/concepts/mfa.md);
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к федерациям удостоверений в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать [атрибуты](../organization/operations/setup-federation.md#claims-mapping) федеративных и локальных пользователей;
* просматривать и завершать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей.

Включает разрешения, предоставляемые ролями `organization-manager.federations.viewer` и `organization-manager.federations.userAdmin`.

Для настройки сопоставления групп пользователей роль должна быть назначена на те группы в Yandex Identity Hub, которые вы будете сопоставлять.

#### organization-manager.federations.userAdmin {#organization-manager-federations-userAdmin}

Роль `organization-manager.federations.userAdmin` позволяет добавлять федеративных пользователей в организацию и удалять их, отзывать refresh-токены, управлять аутентификаторами в пользовательских аккаунтах, а также просматривать список пользователей организации и данные их профилей.

Пользователи с этой ролью могут:
* добавлять и удалять [федеративных пользователей](concepts/users/accounts.md#saml-federation);
* отзывать [refresh-токены](concepts/authorization/refresh-token.md) федеративных пользователей;
* удалять [аутентификаторы](../organization/concepts/mfa.md#mfa-methods) из федеративных и [локальных](concepts/users/accounts.md#local) аккаунтов пользователей;
* сбрасывать дату верификации федеративных и локальных аккаунтов пользователей;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, сведения в профилях пользователей (включая номер телефона), дату их последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [многофакторной аутентификации](../organization/concepts/mfa.md);
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать [атрибуты](../organization/operations/setup-federation.md#claims-mapping) федеративных и локальных пользователей;
* просматривать и завершать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей.

Включает разрешения, предоставляемые ролью `iam.userAccounts.refreshTokenRevoker`.

#### organization-manager.federations.admin {#organization-manager-federations-admin}

Роль `organization-manager.federations.admin` позволяет управлять федерациями удостоверений, федеративными пользователями и сертификатами, а также просматривать информацию об организации, ее настройках и пользователях.

Пользователи с этой ролью могут:
* просматривать информацию об [организации](../organization/concepts/organization.md) Yandex Identity Hub и ее настройках;
* просматривать информацию о [федерациях удостоверений](../organization/concepts/add-federation.md), а также создавать, изменять и удалять такие федерации;
* просматривать информацию о [сертификатах](../organization/concepts/add-federation.md#build-trust), а также создавать, изменять и удалять их;
* добавлять и удалять [федеративных пользователей](concepts/users/accounts.md#saml-federation);
* отзывать [refresh-токены](concepts/authorization/refresh-token.md) федеративных пользователей;
* удалять [аутентификаторы](../organization/concepts/mfa.md#mfa-methods) из федеративных и [локальных](concepts/users/accounts.md#local) аккаунтов пользователей;
* сбрасывать дату верификации федеративных и локальных аккаунтов пользователей;
* настраивать [сопоставление](../organization/concepts/add-federation.md#group-mapping) групп [федеративных пользователей](concepts/users/accounts.md#saml-federation);
* просматривать списки сопоставлений групп федеративных пользователей и информацию о таких сопоставлениях, а также создавать, изменять и удалять такие списки сопоставлений;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату их последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [многофакторной аутентификации](../organization/concepts/mfa.md);
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к федерациям удостоверений в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* привязывать группы пользователей к федерациям удостоверений в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике, а также отвязывать их;
* просматривать [атрибуты](../organization/operations/setup-federation.md#claims-mapping) федеративных и локальных пользователей;
* просматривать и завершать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей.

Включает разрешения, предоставляемые ролями `organization-manager.federations.editor`, `organization-manager.federations.extGroupsManager` и `organization-manager.federations.extGroupsCleaner`.

Для настройки сопоставления групп пользователей роль должна быть назначена на те группы в Yandex Identity Hub, которые вы будете сопоставлять.

#### organization-manager.osLogins.viewer {#organization-manager-osLogins-viewer}

Роль `organization-manager.osLogins.viewer` позволяет просматривать информацию о настройках OS Login [организации](../organization/concepts/organization.md) и список [профилей OS Login](../organization/concepts/os-login.md#os-login-profiles) пользователей и [сервисных аккаунтов](concepts/users/service-accounts.md), а также просматривать список SSH-ключей [пользователей](../overview/roles-and-resources.md#users) и информацию об SSH-ключах.

#### organization-manager.osLogins.admin {#organization-manager-osLogins-admin}

Роль `organization-manager.osLogins.admin` позволяет управлять настройками OS Login организации, а также профилями OS Login и SSH-ключами пользователей.

Пользователи с этой ролью могут:
* просматривать информацию о настройках [OS Login](../organization/concepts/os-login.md) организации и изменять такие настройки;
* просматривать список [профилей](../organization/concepts/os-login.md#os-login-profiles) OS Login пользователей [организации](../organization/concepts/organization.md) и [сервисных аккаунтов](concepts/users/service-accounts.md), а также создавать, изменять и удалять профили OS Login;
* просматривать список SSH-ключей пользователей организации и информацию об SSH-ключах, а также создавать, изменять и удалять SSH-ключи пользователей.

Включает разрешения, предоставляемые ролью `organization-manager.osLogins.viewer`.

#### organization-manager.groups.externalCreator {#organization-manager-groups-externalCreator}

Роль `organization-manager.groups.externalCreator` позволяет создавать [группы пользователей](../organization/concepts/groups.md) Yandex Identity Hub при выполнении синхронизации с группами пользователей в каталоге Active Directory или другом внешнем источнике.

#### organization-manager.groups.externalConverter {#organization-manager-groups-externalConverter}

Роль `organization-manager.groups.externalConverter` позволяет добавлять в [группы пользователей](../organization/concepts/groups.md) Yandex Identity Hub атрибут с идентификатором внешней группы при выполнении синхронизации с группами пользователей в каталоге Active Directory или другом внешнем источнике.

#### organization-manager.groups.externalManager {#organization-manager-groups-externalManager}

Роль `organization-manager.groups.externalManager` позволяет управлять группами пользователей Yandex Identity Hub, связанными с группами пользователей в каталоге Active Directory или другом внешнем источнике.

Пользователи с этой ролью могут:
* связывать [группы пользователей](../organization/concepts/groups.md) Yandex Identity Hub с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* изменять и удалять группы пользователей Yandex Identity Hub, связанные с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать состав участников групп пользователей Yandex Identity Hub, связанных с пользовательскими группами в каталоге Active Directory или другом внешнем источнике, а также управлять составом участников таких групп;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к группам пользователей в Yandex Identity Hub.

#### organization-manager.groups.viewer {#organization-manager-groups-viewer}

Роль `organization-manager.groups.viewer` позволяет просматривать информацию о [группах пользователей](../organization/concepts/groups.md) и о назначенных [правах доступа](concepts/access-control/index.md) к ним, а также просматривать список [пользователей](../overview/roles-and-resources.md#users) и [сервисных аккаунтов](concepts/users/service-accounts.md), входящих в группу.

#### organization-manager.groups.editor {#organization-manager-groups-editor}

Роль `organization-manager.groups.editor` позволяет управлять группами пользователей.

Роль назначается на организацию или группу пользователей.

Пользователи с этой ролью могут:
* просматривать информацию о [группах пользователей](../organization/concepts/groups.md), а также создавать, изменять и удалять такие группы;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) и [сервисных аккаунтов](concepts/users/service-accounts.md), входящих в группы пользователей;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к группам пользователей.

Включает разрешения, предоставляемые ролью `organization-manager.groups.viewer`.

#### organization-manager.groups.memberAdmin {#organization-manager-groups-memberAdmin}

Роль `organization-manager.groups.memberAdmin` позволяет просматривать информацию о [группах пользователей](../organization/concepts/groups.md), а также просматривать и изменять списки [пользователей](../overview/roles-and-resources.md#users) и [сервисных аккаунтов](concepts/users/service-accounts.md), входящих в группы.

#### organization-manager.groups.admin {#organization-manager-groups-admin}

Роль `organization-manager.groups.admin` позволяет управлять группами пользователей и их участниками, а также доступом к ним.

Роль назначается на организацию или группу пользователей.

Пользователи с этой ролью могут:
* просматривать информацию о [группах пользователей](../organization/concepts/groups.md), а также создавать, изменять и удалять такие группы;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к группам пользователей и изменять такие права доступа;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) и [сервисных аккаунтов](concepts/users/service-accounts.md), входящих в группы пользователей;
* добавлять пользователей и сервисные аккаунты в группы пользователей и удалять их из таких групп.

Включает разрешения, предоставляемые ролями `organization-manager.groups.editor` и `organization-manager.groups.memberAdmin`.

#### organization-manager.users.viewer {#organization-manager-users-viewer}

Роль `organization-manager.users.viewer` позволяет просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату их последней аутентификации, [атрибуты](../organization/operations/setup-federation.md#claims-mapping) и дату последней верификации [федеративных](concepts/users/accounts.md#saml-federation) и [локальных](concepts/users/accounts.md#local) аккаунтов с помощью [двухфакторной аутентификации](../organization/concepts/mfa.md), а также списки [групп](../organization/concepts/groups.md), в которые входят пользователи.

#### organization-manager.passportUserAdmin {#organization-manager-passportUserAdmin}

Роль `organization-manager.passportUserAdmin` позволяет просматривать информацию о пользователях организации, а также приглашать в организацию и исключать из нее пользователей с аккаунтами на Яндексе.

Пользователи с этой ролью могут:
* [приглашать](../organization/operations/add-account.md#send-invitation), в том числе [повторно](../organization/operations/add-account.md#resend-invitation), в организацию новых [пользователей](../organization/concepts/membership.md) с аккаунтами на Яндексе, а также просматривать и [удалять](../organization/operations/add-account.md#delete-invitation) отправленные приглашения;
* [удалять](../organization/operations/edit-account.md) аккаунты пользователей из [организации](../organization/concepts/organization.md);
* просматривать список пользователей организации и сведения в профилях пользователей (кроме номера телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [двухфакторной аутентификации](../organization/concepts/mfa.md);
* просматривать [атрибуты](../organization/operations/setup-federation.md#claims-mapping) [федеративных](concepts/users/accounts.md#saml-federation) и [локальных](concepts/users/accounts.md#local) пользователей организации.

#### organization-manager.oauthApplications.auditor {#organization-manager-oauthApplications-auditor}

Роль `organization-manager.oauthApplications.auditor` позволяет просматривать информацию об OIDC-приложениях и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также просматривать список [пользователей](../overview/roles-and-resources.md#users), добавленных в OIDC-приложения.

#### organization-manager.oauthApplications.viewer {#organization-manager-oauthApplications-viewer}

Роль `organization-manager.oauthApplications.viewer` позволяет просматривать информацию об OIDC-приложениях и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также просматривать список [пользователей](../overview/roles-and-resources.md#users), добавленных в OIDC-приложения.

Включает разрешения, предоставляемые ролью `organization-manager.oauthApplications.auditor`.

#### organization-manager.oauthApplications.editor {#organization-manager-oauthApplications-editor}

Роль `organization-manager.oauthApplications.editor` позволяет управлять OIDC-приложениями и просматривать добавленных в них пользователей.

Пользователи с этой ролью могут:
* просматривать информацию об OIDC-приложениях и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, деактивировать, активировать, изменять и удалять OIDC-приложения;
* просматривать список [пользователей](../overview/roles-and-resources.md#users), добавленных в OIDC-приложения.

Включает разрешения, предоставляемые ролью `organization-manager.oauthApplications.viewer`.

#### organization-manager.oauthApplications.userAdmin {#organization-manager-oauthApplications-userAdmin}

Роль `organization-manager.oauthApplications.userAdmin` позволяет просматривать и изменять список [пользователей](../overview/roles-and-resources.md#users), добавленных в OIDC-приложение.

#### organization-manager.oauthApplications.admin {#organization-manager-oauthApplications-admin}

Роль `organization-manager.oauthApplications.admin` позволяет управлять OIDC-приложениями и доступом к ним, а также пользователями, добавленными в OIDC-приложения.

Пользователи с этой ролью могут:
* просматривать информацию об OIDC-приложениях, а также создавать, деактивировать, активировать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к OIDC-приложениям и изменять такие права доступа;
* просматривать и изменять список [пользователей](../overview/roles-and-resources.md#users), добавленных в OIDC-приложения.

Включает разрешения, предоставляемые ролями `organization-manager.oauthApplications.editor` и `organization-manager.oauthApplications.userAdmin`.

#### organization-manager.samlApplications.auditor {#organization-manager-samlApplications-auditor}

Роль `organization-manager.samlApplications.auditor` позволяет просматривать информацию о SAML-приложениях и назначенных [правах доступа](concepts/access-control/index.md) к ним, просматривать список [пользователей](../overview/roles-and-resources.md#users), добавленных в SAML-приложения, а также получать сертификаты SAML-приложений.

#### organization-manager.samlApplications.viewer {#organization-manager-samlApplications-viewer}

Роль `organization-manager.samlApplications.viewer` позволяет просматривать информацию о SAML-приложениях и назначенных [правах доступа](concepts/access-control/index.md) к ним, просматривать список [пользователей](../overview/roles-and-resources.md#users), добавленных в SAML-приложения, а также получать сертификаты SAML-приложений.

Включает разрешения, предоставляемые ролью `organization-manager.samlApplications.auditor`.

#### organization-manager.samlApplications.editor {#organization-manager-samlApplications-editor}

Роль `organization-manager.samlApplications.editor` позволяет управлять SAML-приложениями и просматривать добавленных в них пользователей.

Пользователи с этой ролью могут:
* просматривать информацию о SAML-приложениях и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, деактивировать, активировать, изменять и удалять SAML-приложения;
* получать сертификаты SAML-приложений, а также создавать, изменять и удалять такие сертификаты;
* просматривать список [пользователей](../overview/roles-and-resources.md#users), добавленных в SAML-приложения;
* просматривать список пользователей, добавленных в OIDC-приложения.

Включает разрешения, предоставляемые ролью `organization-manager.samlApplications.viewer`.

#### organization-manager.samlApplications.userAdmin {#organization-manager-samlApplications-userAdmin}

Роль `organization-manager.samlApplications.userAdmin` позволяет просматривать и изменять список [пользователей](../overview/roles-and-resources.md#users), добавленных в SAML-приложение.

#### organization-manager.samlApplications.admin {#organization-manager-samlApplications-admin}

Роль `organization-manager.samlApplications.admin` позволяет управлять SAML-приложениями и доступом к ним, а также пользователями, добавленными в SAML-приложения.

Пользователи с этой ролью могут:
* просматривать информацию о SAML-приложениях, а также создавать, деактивировать, активировать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к SAML-приложениям и изменять такие права доступа;
* получать сертификаты SAML-приложений, а также создавать, изменять и удалять такие сертификаты;
* просматривать и изменять список [пользователей](../overview/roles-and-resources.md#users), добавленных в SAML-приложения;
* просматривать список пользователей, добавленных в OIDC-приложения.

Включает разрешения, предоставляемые ролями `organization-manager.samlApplications.editor` и `organization-manager.samlApplications.userAdmin`.

#### organization-manager.userpools.extGroupsViewer {#organization-manager-userpools-extGroupsViewer}

Роль `organization-manager.userpools.extGroupsViewer` позволяет просматривать список и информацию о [группах пользователей](../organization/concepts/groups.md) Yandex Identity Hub, привязанных к [пулам пользователей](../organization/concepts/user-pools.md) в процессе синхронизации с группами пользователей в каталоге Active Directory или другом внешнем источнике.

#### organization-manager.userpools.extGroupsManager {#organization-manager-userpools-extGroupsManager}

Роль `organization-manager.userpools.extGroupsManager` позволяет просматривать список и информацию о [группах пользователей](../organization/concepts/groups.md) Yandex Identity Hub, привязанных к [пулам пользователей](../organization/concepts/user-pools.md) в процессе синхронизации с группами пользователей в каталоге Active Directory или другом внешнем источнике, а также привязывать такие группы к пулам пользователей.

Включает разрешения, предоставляемые ролью `organization-manager.userpools.extGroupsViewer`.

#### organization-manager.userpools.extGroupsCleaner {#organization-manager-userpools-extGroupsCleaner}

Роль `organization-manager.userpools.extGroupsCleaner` позволяет просматривать список и информацию о [группах пользователей](../organization/concepts/groups.md) Yandex Identity Hub, привязанных к [пулам пользователей](../organization/concepts/user-pools.md) в процессе синхронизации с группами пользователей в каталоге Active Directory или другом внешнем источнике, а также отвязывать такие группы от пулов пользователей.

Включает разрешения, предоставляемые ролью `organization-manager.userpools.extGroupsViewer`.

#### organization-manager.userpools.syncAgent {#organization-manager-userpools-syncAgent}

Роль `organization-manager.userpools.syncAgent` позволяет выполнять синхронизацию пользователей и групп Yandex Identity Hub с пользователями и группами в каталоге Active Directory или другом внешнем источнике.

Пользователи с этой ролью могут:
* просматривать информацию о сессиях синхронизации агента Yandex Identity Hub Sync Agent с сервисом Yandex Identity Hub, а также создавать и изменять такие сессии;
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md) и о настройках синхронизации в пулах пользователей;
* просматривать список и информацию о [группах пользователей](../organization/concepts/groups.md) Yandex Identity Hub, привязанных к пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* привязывать группы пользователей к пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать информацию о пользователях Yandex Identity Hub, создавать, изменять, активировать, деактивировать, удалять пользователей, а также изменять пароли и другие данные пользователей Yandex Identity Hub.

Включает разрешения, предоставляемые ролью `organization-manager.userpools.extGroupsManager`.

#### organization-manager.userpools.auditor {#organization-manager-userpools-auditor}

Роль `organization-manager.userpools.auditor` позволяет просматривать информацию о пулах пользователей и пользователях организации.

Пользователи с этой ролью могут:
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [доменах](../organization/concepts/domains.md), привязанных к пулам пользователей;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации и сведения в профилях пользователей (кроме номера телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [двухфакторной аутентификации](../organization/concepts/mfa.md);
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать атрибуты федеративных и локальных пользователей.

#### organization-manager.userpools.viewer {#organization-manager-userpools-viewer}

Роль `organization-manager.userpools.viewer` позволяет просматривать информацию о пулах пользователей, а также список пользователей организации и информацию о них.

Пользователи с этой ролью могут:
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [доменах](../organization/concepts/domains.md), привязанных к пулам пользователей;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [двухфакторной аутентификации](../organization/concepts/mfa.md);
* просматривать события аудита пользователя;
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать атрибуты федеративных и локальных пользователей.

Включает разрешения, предоставляемые ролями `organization-manager.userpools.auditor` и `organization-manager.userpools.extGroupsViewer`.

#### organization-manager.userpools.editor {#organization-manager-userpools-editor}

Роль `organization-manager.userpools.editor` позволяет управлять пулами пользователей и входящими в них пользователями.

Пользователи с этой ролью могут:
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, изменять и удалять пулы пользователей;
* просматривать информацию о [доменах](../organization/concepts/domains.md), привязанных к пулам пользователей, а также добавлять, подтверждать и удалять домены;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [многофакторной аутентификации](../organization/concepts/mfa.md);
* создавать, удалять, активировать и деактивировать локальных пользователей, входящих в пулы пользователей;
* изменять данные пользователей: имя пользователя, пароль, домен, адрес электронной почты, а также ФИО и телефон;
* удалять [аутентификаторы](../organization/concepts/mfa.md#mfa-methods) из [федеративных](concepts/users/accounts.md#saml-federation) и [локальных](concepts/users/accounts.md#local) аккаунтов пользователей;
* сбрасывать дату верификации федеративных и локальных аккаунтов пользователей;
* отзывать [refresh-токены](concepts/authorization/refresh-token.md) пользователей;
* просматривать события аудита пользователя;
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* просматривать атрибуты федеративных и локальных пользователей;
* просматривать и завершать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей.

Включает разрешения, предоставляемые ролями `organization-manager.userpools.userAdmin` и `organization-manager.userpools.viewer`.

#### organization-manager.userpools.userAdmin {#organization-manager-userpools-userAdmin}

Роль `organization-manager.userpools.userAdmin` позволяет управлять локальными пользователями организации, входящими в пулы пользователей.

Пользователи с этой ролью могут:
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [многофакторной аутентификации](../organization/concepts/mfa.md);
* создавать, удалять, активировать и деактивировать локальных пользователей, входящих в [пулы пользователей](../organization/concepts/user-pools.md);
* изменять данные пользователей: имя пользователя, пароль, домен, адрес электронной почты, а также ФИО и телефон;
* удалять [аутентификаторы](../organization/concepts/mfa.md#mfa-methods) из [федеративных](concepts/users/accounts.md#saml-federation) и [локальных](concepts/users/accounts.md#local) аккаунтов пользователей;
* сбрасывать дату верификации федеративных и локальных аккаунтов пользователей;
* отзывать [refresh-токены](concepts/authorization/refresh-token.md) пользователей;
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать атрибуты федеративных и локальных пользователей;
* просматривать и завершать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей.

Включает разрешения, предоставляемые ролью `iam.userAccounts.refreshTokenRevoker`.

#### organization-manager.userpools.admin {#organization-manager-userpools-admin}

Роль `organization-manager.userpools.admin` позволяет управлять пулами пользователей и доступом к ним, а также управлять входящими в них пользователями.

Пользователи с этой ролью могут:
* просматривать информацию о [пулах пользователей](../organization/concepts/user-pools.md), а также создавать, изменять и удалять пулы пользователей;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к пулам пользователей и изменять такие права доступа;
* просматривать информацию о [доменах](../organization/concepts/domains.md), привязанных к пулам пользователей, а также добавлять, подтверждать и удалять домены;
* просматривать список [пользователей](../overview/roles-and-resources.md#users) организации, информацию о них (включая номер телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [многофакторной аутентификации](../organization/concepts/mfa.md);
* создавать, удалять, активировать и деактивировать локальных пользователей, входящих в пулы пользователей;
* изменять данные пользователей: имя пользователя, пароль, домен, адрес электронной почты, а также ФИО и телефон;
* удалять [аутентификаторы](../organization/concepts/mfa.md#mfa-methods) из [федеративных](concepts/users/accounts.md#saml-federation) и [локальных](concepts/users/accounts.md#local) аккаунтов пользователей;
* сбрасывать дату верификации федеративных и локальных аккаунтов пользователей;
* отзывать [refresh-токены](concepts/authorization/refresh-token.md) пользователей;
* просматривать события аудита пользователя;
* просматривать список [групп](../organization/concepts/groups.md), в которые входят пользователи;
* просматривать список и информацию о группах пользователей Yandex Identity Hub, привязанных к пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике;
* привязывать группы пользователей к пулам пользователей в процессе синхронизации с пользовательскими группами в каталоге Active Directory или другом внешнем источнике, а также отвязывать их;
* просматривать атрибуты федеративных и локальных пользователей;
* просматривать и завершать [сессии](../organization/concepts/sessions.md) федеративных и локальных пользователей.

Включает разрешения, предоставляемые ролями `organization-manager.userpools.editor`, `organization-manager.userpools.extGroupsManager` и `organization-manager.userpools.extGroupsCleaner`.

#### organization-manager.idpInstances.billingViewer {#organization-manager-idpInstances-billingViewer}

Роль `organization-manager.idpInstances.billingViewer` позволяет просматривать список пользователей, которые в текущем [отчетном периоде](../billing/concepts/reporting-period.md) используют квоту для аутентификации в Yandex Identity Hub, а также информацию о подписке на платные возможности сервиса Yandex Identity Hub и статистике использования квот по этой подписке.

#### organization-manager.idpInstances.billingAdmin {#organization-manager-idpInstances-billingAdmin}

Роль `organization-manager.idpInstances.billingAdmin` позволяет управлять подпиской на платные возможности сервиса Yandex Identity Hub.

Пользователи с этой ролью могут:
* привязывать сервис Yandex Identity Hub к [платежному аккаунту](../billing/concepts/billing-account.md);
* просматривать информацию о подписке на платные возможности сервиса Yandex Identity Hub;
* просматривать информацию о статистике использования квот по подписке на платные возможности сервиса Yandex Identity Hub, а также изменять эти квоты;
* просматривать список пользователей, которые в текущем [отчетном периоде](../billing/concepts/reporting-period.md) используют квоту для аутентификации в Yandex Identity Hub.

Включает разрешения, предоставляемые ролью `organization-manager.idpInstances.billingViewer`.

Подробнее в [Управление доступом в Yandex Identity Hub](../organization/security/index.md).


## Yandex Key Management Service {#kms-roles}

#### kms.keys.user {#kms-keys-user}

Роль `kms.keys.user` позволяет просматривать список [симметричных ключей шифрования](../kms/concepts/key.md) и информацию о них, а также использовать такие ключи.

#### kms.keys.encrypter {#kms-keys-encrypter}

Роль `kms.keys.encrypter` позволяет просматривать информацию о [симметричных ключах шифрования](../kms/concepts/key.md) и шифровать данные с помощью таких ключей.

#### kms.keys.decrypter {#kms-keys-decrypter}

Роль `kms.keys.decrypter` позволяет просматривать информацию о [симметричных ключах шифрования](../kms/concepts/key.md) и расшифровывать данные с помощью таких ключей.

#### kms.keys.encrypterDecrypter {#kms-keys-encrypterDecrypter}

Роль `kms.keys.encrypterDecrypter` позволяет просматривать информацию о [симметричных ключах шифрования](../kms/concepts/key.md), а также шифровать и расшифровывать данные с помощью таких ключей.

Включает разрешения, предоставляемые ролями `kms.keys.encrypter` и `kms.keys.decrypter`.

#### kms.asymmetricEncryptionKeys.publicKeyViewer {#kms-asymmetricEncryptionKeys-publicKeyViewer}

Роль `kms.asymmetricEncryptionKeys.publicKeyViewer` позволяет просматривать информацию об [асимметричных ключевых парах шифрования](../kms/concepts/asymmetric-encryption-key.md), а также получать [открытый ключ](../kms/concepts/asymmetric-encryption.md#acquire-public-key) ключевой пары шифрования.

#### kms.asymmetricSignatureKeys.publicKeyViewer {#kms-asymmetricSignatureKeys-publicKeyViewer}

Роль `kms.asymmetricSignatureKeys.publicKeyViewer` позволяет просматривать информацию о [ключевых парах электронной подписи](../kms/concepts/asymmetric-signature-key.md), а также получать открытый ключ ключевой пары электронной подписи.

#### kms.asymmetricSignatureKeys.signer {#kms-asymmetricSignatureKeys-signer}

Роль `kms.asymmetricSignatureKeys.signer` позволяет подписывать данные с помощью закрытого ключа [ключевой пары электронной подписи](../kms/concepts/asymmetric-signature-key.md).

#### kms.asymmetricEncryptionKeys.decrypter {#kms-asymmetricEncryptionKeys-decrypter}

Роль `kms.asymmetricEncryptionKeys.decrypter` позволяет расшифровывать данные с помощью закрытого ключа [асимметричной ключевой пары шифрования](../kms/concepts/asymmetric-encryption-key.md).

#### kms.auditor {#kms-auditor}

Роль `kms.auditor` позволяет просматривать информацию о ключах и ключевых парах шифрования и электронной подписи, а также о назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать список [симметричных ключей](../kms/concepts/key.md) шифрования, информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию об [асимметричных ключевых парах шифрования](../kms/concepts/asymmetric-encryption-key.md) и о назначенных правах доступа к ним;
* просматривать информацию о [ключевых парах электронной подписи](../kms/concepts/asymmetric-signature-key.md) и о назначенных правах доступа к ним;
* просматривать информацию о [квотах](../kms/concepts/limits.md#kms-quotas) сервиса Key Management Service.

#### kms.viewer {#kms-viewer}

Роль `kms.viewer` позволяет просматривать информацию о ключах и ключевых парах шифрования и электронной подписи, о назначенных правах доступа к ним, а также о квотах сервиса.

Пользователи с этой ролью могут:
* просматривать список [симметричных ключей](../kms/concepts/key.md) шифрования, информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию об [асимметричных ключевых парах шифрования](../kms/concepts/asymmetric-encryption-key.md) и о назначенных правах доступа к ним;
* просматривать информацию о [ключевых парах электронной подписи](../kms/concepts/asymmetric-signature-key.md) и о назначенных правах доступа к ним;
* просматривать информацию о [квотах](../kms/concepts/limits.md#kms-quotas) сервиса Key Management Service.

Включает разрешения, предоставляемые ролью `kms.auditor`.

#### kms.editor {#kms-editor}

Роль `kms.editor` позволяет создавать ключи и ключевые пары шифрования и электронной подписи, а также использовать их для шифрования, расшифрования и подписи данных.

Пользователи с этой ролью могут:
* просматривать список [симметричных ключей](../kms/concepts/key.md) шифрования, информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним, а также создавать, ротировать и изменять метаданные симметричных ключей (в т.ч. период их ротации);
* шифровать и расшифровывать данные с помощью симметричных ключей шифрования;
* просматривать информацию об [асимметричных ключевых парах шифрования](../kms/concepts/asymmetric-encryption-key.md) и о назначенных правах доступа к ним, а также создавать ассиметричные ключевые пары шифрования и изменять их метаданные;
* получать [открытый ключ](../kms/concepts/asymmetric-encryption.md#acquire-public-key) и расшифровывать данные с помощью закрытого ключа асимметричной ключевой пары шифрования;
* просматривать информацию о [ключевых парах электронной подписи](../kms/concepts/asymmetric-signature-key.md) и назначенных правах доступа к ним, а также создавать ключевые пары электронной подписи и изменять их метаданные;
* получать открытый ключ и подписывать данные с помощью закрытого ключа ключевой пары электронной подписи;
* просматривать информацию о [квотах](../kms/concepts/limits.md#kms-quotas) сервиса Key Management Service.

#### kms.admin {#kms-admin}

Роль `kms.admin` позволяет управлять ключами и ключевыми парами шифрования и электронной подписи и доступом к ним, а также использовать их для шифрования, расшифрования и подписи данных.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [симметричным ключам](../kms/concepts/key.md) шифрования, а также изменять такие права доступа;
* просматривать список симметричных ключей шифрования и информацию о них, а также создавать, активировать, деактивировать, ротировать, удалять симметричные ключи шифрования, изменять их основную версию и метаданные (в т.ч. период ротации);
* шифровать и расшифровывать данные с помощью симметричных ключей шифрования;
* просматривать информацию о назначенных правах доступа к [асимметричным ключевым парам шифрования](../kms/concepts/asymmetric-encryption-key.md), а также изменять такие права доступа;
* просматривать информацию об асимметричных ключевых парах шифрования, а также создавать, активировать, деактивировать, удалять ассиметричные ключевые пары шифрования и изменять их метаданные;
* получать [открытый ключ](../kms/concepts/asymmetric-encryption.md#acquire-public-key) и расшифровывать данные с помощью закрытого ключа асимметричной ключевой пары шифрования;
* просматривать информацию о назначенных правах доступа к [ключевым парам электронной подписи](../kms/concepts/asymmetric-signature-key.md), а также изменять такие права доступа;
* просматривать информацию о ключевых парах электронной подписи, а также создавать, активировать, деактивировать, удалять ключевые пары электронной подписи и изменять их метаданные;
* получать открытый ключ и подписывать данные с помощью закрытого ключа ключевой пары электронной подписи;
* просматривать информацию о [квотах](../kms/concepts/limits.md#kms-quotas) сервиса Key Management Service;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `kms.editor`.

Подробнее в [Управление доступом в Key Management Service](../kms/security/index.md).


## Yandex Lockbox {#lockbox-roles}

#### lockbox.auditor {#lockbox-auditor}

Роль `lockbox.auditor` позволяет просматривать информацию о [секретах](../lockbox/concepts/secret.md#secret) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также информацию о [квотах](../lockbox/concepts/limits.md#quotas) сервиса Yandex Lockbox и метаинформацию [каталога](../resource-manager/concepts/resources-hierarchy.md#folder).

#### lockbox.viewer {#lockbox-viewer}

Роль `lockbox.viewer` позволяет просматривать информацию о [секретах](../lockbox/concepts/secret.md#secret) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](../lockbox/concepts/limits.md#quotas) сервиса Yandex Lockbox.

Включает разрешения, предоставляемые ролью `lockbox.auditor`.

#### lockbox.editor {#lockbox-editor}

Роль `lockbox.editor` позволяет управлять секретами и их версиями, а также просматривать информацию о назначенных правах доступа к секретам.

Пользователи с этой ролью могут:
* просматривать информацию о [секретах](../lockbox/concepts/secret.md#secret) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также создавать, активировать, деактивировать и удалять секреты;
* изменять метаданные [версий](../lockbox/concepts/secret.md#version) секретов, создавать и удалять версии секретов, а также изменять текущие версии секретов, планировать удаление и отменять запланированное удаление версий секретов;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [квотах](../lockbox/concepts/limits.md#quotas) сервиса Yandex Lockbox.

Включает разрешения, предоставляемые ролью `lockbox.viewer`.

#### lockbox.admin {#lockbox-admin}

Роль `lockbox.admin` позволяет управлять секретами, их версиями и доступом к ним, а также просматривать содержимое секретов.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к секретам, а также изменять такие права доступа;
* просматривать информацию о [секретах](../lockbox/concepts/secret.md#secret), в том числе содержимое секретов;
* создавать, активировать, деактивировать и удалять секреты;
* изменять метаданные [версий](../lockbox/concepts/secret.md#version) секретов, создавать и удалять версии секретов, а также изменять текущие версии секретов, планировать удаление и отменять запланированное удаление версий секретов;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [квотах](../lockbox/concepts/limits.md#quotas) сервиса Yandex Lockbox.

Включает разрешения, предоставляемые ролями `lockbox.editor` и `lockbox.payloadViewer`.

#### lockbox.payloadViewer {#lockbox-payloadViewer}

Роль `lockbox.payloadViewer` позволяет просматривать содержимое [секретов](../lockbox/concepts/secret.md#secret).

Подробнее в [Управление доступом в Yandex Lockbox](../lockbox/security/index.md).


## Управляемые базы данных {#mdb}

#### mdb.auditor {#mdb-auditor}

Роль `mdb.auditor` предоставляет минимально необходимые разрешения для просмотра информации о кластерах управляемых баз данных (без доступа к данным и логам работы).

Пользователи с этой ролью могут просматривать информацию о кластерах управляемых баз данных, квотах и операциях с ресурсами сервисов.

Включает разрешения, предоставляемые ролями `managed-opensearch.auditor`, `managed-kafka.auditor`, `managed-mysql.auditor`, `managed-postgresql.auditor`, `managed-spqr.auditor`, `managed-greenplum.auditor`, `managed-clickhouse.auditor`, `managed-redis.auditor` и `managed-mongodb.auditor`.

#### mdb.viewer {#mdb-viewer}

Роль `mdb.viewer` предоставляет доступ к чтению информации из кластеров управляемых баз данных и к логам работы кластеров.

Пользователи с этой ролью могут читать информацию из баз данных и просматривать логи кластеров управляемых баз данных, просматривать информацию о заданиях на техническое обслуживание кластеров, а также информацию о кластерах, квотах и операциях с ресурсами сервисов.

Включает разрешения, предоставляемые ролями `managed-opensearch.viewer`, `managed-kafka.viewer`, `managed-mysql.viewer`, `managed-postgresql.viewer`, `managed-greenplum.viewer`, `managed-clickhouse.viewer`, `managed-redis.viewer`, `managed-mongodb.viewer` и `dataproc.viewer`.

#### mdb.admin {#mdb-admin}

Роль `mdb.admin` предоставляет полный доступ к кластерам управляемых баз данных.

Пользователи с этой ролью могут создавать, изменять, удалять, запускать и останавливать кластеры управляемых баз данных, управлять доступом к кластерам, создавать резервные копии кластеров и восстанавливать кластеры из резервных копий, читать и сохранять информацию в базах данных, а также просматривать информацию о кластерах, просматривать и изменять задания на техническое обслуживание кластеров, просматривать логи работы кластеров, информацию о квотах и операциях с ресурсами сервисов.

Включает разрешения, предоставляемые ролями `mdb.viewer`, `vpc.user`, `managed-opensearch.admin`, `managed-kafka.admin`, `managed-mysql.admin`, `managed-postgresql.admin`, `managed-spqr.admin`, `managed-greenplum.admin`, `managed-clickhouse.admin`, `managed-redis.admin`, `managed-mongodb.admin` и `dataproc.admin`.

#### mdb.restorer {#mdb-restorer}

Роль `mdb.restorer` позволяет восстанавливать кластеры управляемых баз данных из резервных копий, а также предоставляет доступ к чтению информации из кластеров и к логам их работы.

Пользователи с этой ролью могут восстанавливать кластеры управляемых баз данных из резервных копий, читать информацию из баз данных и просматривать логи кластеров, а также просматривать информацию о кластерах, заданиях на их техническое обслуживание, квотах и операциях с ресурсами сервисов.

Включает разрешения, предоставляемые ролями `mdb.viewer`, `managed-opensearch.restorer`, `managed-mysql.restorer`, `managed-postgresql.restorer`, `managed-spqr.restorer`, `managed-greenplum.restorer`, `managed-clickhouse.restorer`, `managed-redis.restorer` и `managed-mongodb.restorer`.

#### mdb.switcher {#mdb-switcher}

Роль `mdb.switcher` позволяет переназначать хост-мастер в кластерах управляемых баз данных, а также предоставляет доступ к информации о кластерах и к логам их работы.

Пользователи с этой ролью могут переназначать хост-мастер в кластерах управляемых баз данных, просматривать информацию о кластерах, хостах, базах данных и пользователях, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервисов.

Включает разрешения, предоставляемые ролями `mdb.viewer`, `managed-mongodb.switcher`, `managed-mysql.switcher`, `managed-postgresql.switcher` и `managed-redis.switcher`.

#### mdb.maintenanceTask.viewer {#mdb-maintenanceTask-viewer}

Роль `mdb.maintenanceTask.viewer` предоставляет доступ к информации о заданиях на техническое обслуживание кластеров управляемых баз данных.

Пользователи с этой ролью могут просматривать информацию о заданиях на техническое обслуживание кластеров управляемых баз данных, а также информацию о таких кластерах и назначенных правах доступа к ним, о хостах и резервных копиях кластеров, о квотах и операциях с ресурсами сервисов.

Включает разрешения, предоставляемые ролями `mdb.auditor`, `managed-clickhouse.maintenanceTask.viewer`, `managed-greenplum.maintenanceTask.viewer`, `managed-kafka.maintenanceTask.viewer`, `managed-mongodb.maintenanceTask.viewer`, `managed-mysql.maintenanceTask.viewer`, `managed-opensearch.maintenanceTask.viewer`, `managed-postgresql.maintenanceTask.viewer`, `managed-redis.maintenanceTask.viewer` и `managed-spqr.maintenanceTask.viewer`.

#### mdb.maintenanceTask.editor {#mdb-maintenanceTask-editor}

Роль `mdb.maintenanceTask.editor` предоставляет доступ к управлению заданиями на техническое обслуживание кластеров управляемых баз данных.

Пользователи с этой ролью могут просматривать информацию о заданиях на техническое обслуживание кластеров управляемых баз данных и изменять такие задания, просматривать информацию о кластерах и назначенных правах доступа к ним, о хостах и резервных копиях кластеров, а также о квотах и операциях с ресурсами сервисов.

Включает разрешения, предоставляемые ролями `mdb.maintenanceTask.viewer`, `managed-clickhouse.maintenanceTask.editor`, `managed-greenplum.maintenanceTask.editor`, `managed-kafka.maintenanceTask.editor`, `managed-mongodb.maintenanceTask.editor`, `managed-mysql.maintenanceTask.editor`, `managed-opensearch.maintenanceTask.editor`, `managed-postgresql.maintenanceTask.editor`, `managed-redis.maintenanceTask.editor` и `managed-spqr.maintenanceTask.editor`.


## Yandex Managed Service for Apache Airflow™ {#managed-airflow-roles}

#### managed-airflow.auditor {#managed-airflow-auditor}

Роль `managed-airflow.auditor` позволяет просматривать информацию о [кластерах Apache Airflow™](../managed-airflow/concepts/index.md#cluster) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-airflow/concepts/limits.md#quotas) сервиса Managed Service for Apache Airflow™.

#### managed-airflow.viewer {#managed-airflow-viewer}

Роль `managed-airflow.viewer` позволяет просматривать информацию о [кластерах Apache Airflow™](../managed-airflow/concepts/index.md#cluster) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о заданиях на [техническое обслуживание](../managed-airflow/concepts/maintenance.md) таких кластеров, а также о [квотах](../managed-airflow/concepts/limits.md#quotas) сервиса Managed Service for Apache Airflow™.

Включает разрешения, предоставляемые ролями `managed-airflow.auditor` и `managed-airflow.maintenanceTask.viewer`.

#### managed-airflow.user {#managed-airflow-user}

Роль `managed-airflow.user` позволяет выполнять базовые операции с кластерами Apache Airflow™.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Apache Airflow™](../managed-airflow/concepts/index.md#cluster) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* [использовать веб-интерфейс](../managed-airflow/operations/af-interfaces.md#web-gui) Apache Airflow™;
* [отправлять запросы](../managed-airflow/operations/af-interfaces.md#rest-api) к API Apache Airflow™;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-airflow/concepts/maintenance.md) кластеров Apache Airflow™;
* просматривать информацию о [квотах](../managed-airflow/concepts/limits.md#quotas) сервиса Managed Service for Apache Airflow™.

Включает разрешения, предоставляемые ролью `managed-airflow.viewer`.


#### managed-airflow.operator {#managed-airflow-operator}

Роль `managed-airflow.operator` позволяет запускать и останавливать кластеры Apache Airflow™, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Apache Airflow™](../managed-airflow/concepts/index.md#cluster) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* запускать и останавливать кластеры Apache Airflow™;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-airflow/concepts/maintenance.md) кластеров Apache Airflow™ и изменять такие задания;
* просматривать информацию о [квотах](../managed-airflow/concepts/limits.md#quotas) сервиса Managed Service for Apache Airflow™.

Включает разрешения, предоставляемые ролью `managed-airflow.maintenanceTask.editor`.

Роль не предоставляет разрешений на создание, изменение и удаление кластеров, изменение прав доступа к ним, а также на использование веб-интерфейса и API Apache Airflow™.

Роль можно назначить на отдельный кластер, каталог, облако или организацию. При назначении роли на кластер разрешения действуют в пределах этого кластера.


#### managed-airflow.editor {#managed-airflow-editor}

Роль `managed-airflow.editor` позволяет управлять кластерами Apache Airflow™.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Apache Airflow™](../managed-airflow/concepts/index.md#cluster), а также создавать, изменять, запускать, останавливать и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Apache Airflow™;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-airflow/concepts/maintenance.md) кластеров Apache Airflow™ и изменять такие задания;
* [использовать веб-интерфейс](../managed-airflow/operations/af-interfaces.md#web-gui) Apache Airflow™;
* [отправлять запросы](../managed-airflow/operations/af-interfaces.md#rest-api) к API Apache Airflow™;
* просматривать информацию о [квотах](../managed-airflow/concepts/limits.md#quotas) сервиса Managed Service for Apache Airflow™.

Включает разрешения, предоставляемые ролями `managed-airflow.user` и `managed-airflow.operator`.

Для создания кластеров Apache Airflow™ дополнительно необходима роль `vpc.user`.

#### managed-airflow.admin {#managed-airflow-admin}

Роль `managed-airflow.admin` позволяет управлять кластерами Apache Airflow™ и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам Apache Airflow™](../managed-airflow/concepts/index.md#cluster) и изменять такие права доступа;
* просматривать информацию о кластерах Apache Airflow™, а также создавать, изменять, запускать, останавливать и удалять их;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-airflow/concepts/maintenance.md) кластеров Apache Airflow™ и изменять такие задания;
* [использовать веб-интерфейс](../managed-airflow/operations/af-interfaces.md#web-gui) Apache Airflow™;
* [отправлять запросы](../managed-airflow/operations/af-interfaces.md#rest-api) к API Apache Airflow™;
* просматривать информацию о [квотах](../managed-airflow/concepts/limits.md#quotas) сервиса Managed Service for Apache Airflow™.

Включает разрешения, предоставляемые ролью `managed-airflow.editor`.

Для создания кластеров Apache Airflow™ дополнительно необходима роль `vpc.user`.

#### managed-airflow.maintenanceTask.viewer {#managed-airflow-maintenanceTask-viewer}

Роль `managed-airflow.maintenanceTask.viewer` позволяет просматривать информацию о [кластерах Apache Airflow™](../managed-airflow/concepts/index.md#cluster) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о заданиях на [техническое обслуживание](../managed-airflow/concepts/maintenance.md) таких кластеров, а также о [квотах](../managed-airflow/concepts/limits.md#quotas) сервиса Managed Service for Apache Airflow™.

Включает разрешения, предоставляемые ролью `managed-airflow.auditor`.

#### managed-airflow.maintenanceTask.editor {#managed-airflow-maintenanceTask-editor}

Роль `managed-airflow.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-airflow/concepts/maintenance.md) кластеров Apache Airflow™ и изменять такие задания, просматривать информацию о [кластерах Apache Airflow™](../managed-airflow/concepts/index.md#cluster) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-airflow/concepts/limits.md#quotas) сервиса Managed Service for Apache Airflow™.

Включает разрешения, предоставляемые ролью `managed-airflow.maintenanceTask.viewer`.

#### managed-airflow.integrationProvider {#managed-airflow-integrationProvider}

Роль `managed-airflow.integrationProvider` позволяет кластеру Apache Airflow™ взаимодействовать от имени сервисного аккаунта с пользовательскими ресурсами, необходимыми для работы кластера. Роль назначается сервисному аккаунту, привязанному к кластеру Apache Airflow™.

{% cut "Сервисные аккаунты с этой ролью могут:" %}

* добавлять записи в лог-группы;
* просматривать информацию о лог-группах;
* просматривать информацию о приемниках логов;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ресурсам сервиса Cloud Logging;
* просматривать информацию о выгрузках логов;
* просматривать информацию о [метриках](../monium/concepts/data-model.md#metric) Monium и их [метках](../monium/concepts/data-model.md#label), а также загружать и выгружать метрики;
* просматривать список [дашбордов](../monium/concepts/visualization/dashboard.md) и [виджетов](../monium/concepts/visualization/widget.md) Monium и информацию о них, а также создавать, изменять и удалять дашборды и виджеты;
* просматривать историю [уведомлений](../monium/concepts/alerting/notification-channel.md) Monium;
* просматривать список [бакетов](../storage/concepts/bucket.md) и информацию о них, в том числе о регионе размещения, [версионировании](../storage/concepts/versioning.md), [шифровании](../storage/concepts/encryption.md), конфигурации [CORS](../storage/concepts/cors.md), конфигурации [хостинга статических сайтов](../storage/concepts/hosting.md), конфигурации [HTTPS](../storage/concepts/bucket.md#bucket-https), настройках [логирования](../storage/concepts/server-logs.md), назначенных правах доступа, [публичном доступе](../storage/concepts/bucket.md#bucket-access) и [классе хранилища](../storage/concepts/storage-class.md#default-storage-class) по умолчанию;
* просматривать списки [объектов](../storage/concepts/object.md) в бакетах и информацию об объектах, в том числе о конфигурации [жизненных циклов](../storage/concepts/lifecycles.md) объектов, назначенных правах доступа к объектам, текущих [составных загрузках](../storage/concepts/multipart.md), версиях объектов с их [метаданными](../storage/concepts/object.md#metadata), временных и бессрочных [блокировках версий объектов](../storage/concepts/object-lock.md);
* просматривать [метки](../storage/concepts/tags.md) бакетов, объектов и версий объектов, а также статистику сервиса Object Storage;
* просматривать информацию о [секретах Yandex Lockbox](../lockbox/concepts/secret.md#secret) и назначенных правах доступа к ним;
* просматривать информацию о квотах сервисов [Object Storage](../storage/concepts/limits.md#storage-quotas), [Monium](../monium/concepts/limits.md#default-quotas) и [Yandex Lockbox](../lockbox/concepts/limits.md#quotas);
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролями `logging.writer`, `monitoring.editor`, `storage.viewer` и `lockbox.viewer`.

Роль не разрешает доступ к содержимому секретов Yandex Lockbox. Для того чтобы кластер Apache Airflow™ имел доступ к содержимому секретов в Yandex Lockbox, выдайте [сервисному аккаунту](concepts/users/service-accounts.md) дополнительную [роль](../lockbox/security/index.md#lockbox-payloadViewer) `lockbox.payloadViewer` на каталог или на определенные секреты.

Подробнее в [Управление доступом в Managed Service for Apache Airflow™](../managed-airflow/security/index.md).


## Yandex Managed Service for Apache Kafka® {#managed-kafka-roles}

#### managed-kafka.auditor {#managed-kafka-auditor}

Роль `managed-kafka.auditor` позволяет просматривать информацию о [кластерах Apache Kafka®](../managed-kafka/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-kafka/concepts/limits.md#mkf-quotas) и операциях с ресурсами сервиса Managed Service for Apache Kafka®.

#### managed-kafka.viewer {#managed-kafka-viewer}

Роль `managed-kafka.viewer` позволяет просматривать информацию о кластерах Apache Kafka® и логи их работы, а также данные о квотах и операциях с ресурсами сервиса Managed Service for Apache Kafka®.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Apache Kafka®](../managed-kafka/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-kafka/concepts/maintenance.md) кластеров Apache Kafka®;
* просматривать логи работы кластеров Apache Kafka®;
* просматривать информацию о [квотах](../managed-kafka/concepts/limits.md#mkf-quotas) сервиса Managed Service for Apache Kafka®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for Apache Kafka®.

Включает разрешения, предоставляемые ролями `managed-kafka.auditor` и `managed-kafka.maintenanceTask.viewer`.


#### managed-kafka.user {#managed-kafka-user}

Роль `managed-kafka.user` позволяет использовать [кластеры Apache Kafka®](../managed-kafka/concepts/index.md).


#### managed-kafka.operator {#managed-kafka-operator}

Роль `managed-kafka.operator` позволяет запускать и останавливать кластеры Apache Kafka®, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Apache Kafka®](../managed-kafka/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* запускать и останавливать кластеры Apache Kafka®;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-kafka/concepts/maintenance.md) кластеров Apache Kafka® и изменять такие задания;
* просматривать информацию о [квотах](../managed-kafka/concepts/limits.md#mkf-quotas) сервиса Managed Service for Apache Kafka®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for Apache Kafka®.

Включает разрешения, предоставляемые ролью `managed-kafka.maintenanceTask.editor`.

Роль не предоставляет разрешений на создание, изменение и удаление кластеров, изменение прав доступа к ним, просмотр пользователей, коннекторов и логов кластеров, а также на использование Kafka UI. Не включает разрешения ролей `managed-kafka.user` и `managed-kafka.interfaceUser`.

Роль можно назначить на отдельный кластер, каталог, облако или организацию. При назначении роли на кластер разрешения действуют в пределах этого кластера.


#### managed-kafka.editor {#managed-kafka-editor}

Роль `managed-kafka.editor` позволяет управлять кластерами Apache Kafka®.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Apache Kafka®](../managed-kafka/concepts/index.md), а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Apache Kafka®;
* использовать [веб-интерфейс](../managed-kafka/concepts/kafka-ui.md) Kafka UI для Apache Kafka®;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-kafka/concepts/maintenance.md) кластеров Apache Kafka® и изменять такие задания;
* просматривать логи работы кластеров Apache Kafka®;
* просматривать информацию о [квотах](../managed-kafka/concepts/limits.md#mkf-quotas) сервиса Managed Service for Apache Kafka®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for Apache Kafka®.

Включает разрешения, предоставляемые ролями `managed-kafka.viewer`, `managed-kafka.user`, `managed-kafka.interfaceUser` и `managed-kafka.operator`.

Для создания кластеров Apache Kafka® дополнительно необходима роль `vpc.user`.

#### managed-kafka.admin {#managed-kafka-admin}

Роль `managed-kafka.admin` позволяет управлять кластерами Apache Kafka® и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам Apache Kafka®](../managed-kafka/concepts/index.md) и изменять такие права доступа;
* просматривать информацию о кластерах Apache Kafka®, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* использовать [веб-интерфейс](../managed-kafka/concepts/kafka-ui.md) Kafka UI для Apache Kafka®;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-kafka/concepts/maintenance.md) кластеров Apache Kafka® и изменять такие задания;
* просматривать логи работы кластеров Apache Kafka®;
* просматривать информацию о [квотах](../managed-kafka/concepts/limits.md#mkf-quotas) сервиса Managed Service for Apache Kafka®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for Apache Kafka®.

Включает разрешения, предоставляемые ролью `managed-kafka.editor`.

Для создания кластеров Apache Kafka® дополнительно необходима роль `vpc.user`.

#### managed-kafka.maintenanceTask.viewer {#managed-kafka-maintenanceTask-viewer}

Роль `managed-kafka.maintenanceTask.viewer` позволяет просматривать информацию о [кластерах Apache Kafka®](../managed-kafka/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о заданиях на [техническое обслуживание](../managed-kafka/concepts/maintenance.md) таких кластеров, а также о [квотах](../managed-kafka/concepts/limits.md#mkf-quotas) и операциях с ресурсами сервиса Managed Service for Apache Kafka®.

Включает разрешения, предоставляемые ролью `managed-kafka.auditor`.

#### managed-kafka.maintenanceTask.editor {#managed-kafka-maintenanceTask-editor}

Роль `managed-kafka.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-kafka/concepts/maintenance.md) кластеров Apache Kafka® и изменять такие задания, просматривать информацию о [кластерах Apache Kafka®](../managed-kafka/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-kafka/concepts/limits.md#mkf-quotas) и операциях с ресурсами сервиса Managed Service for Apache Kafka®.

Включает разрешения, предоставляемые ролью `managed-kafka.maintenanceTask.viewer`.

#### managed-kafka.interfaceUser {#managed-kafka-interface-user}

Роль `managed-kafka.interfaceUser` позволяет использовать [веб-интерфейс](../managed-kafka/concepts/kafka-ui.md) Kafka UI для Apache Kafka®.

Подробнее в [Управление доступом в Managed Service for Apache Kafka®](../managed-kafka/security/index.md).


## Yandex Managed Service for Apache Spark™ {#msp-roles}

#### managed-spark.auditor {#managed-spark-auditor}

Роль `managed-spark.auditor` позволяет просматривать информацию о [кластерах Apache Spark™](../managed-spark/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-spark/concepts/limits.md#quotas) сервиса Managed Service for Apache Spark™.

#### managed-spark.viewer {#managed-spark-viewer}

Роль `managed-spark.viewer` позволяет просматривать информацию о кластерах Apache Spark™, заданиях и квотах сервиса Managed Service for Apache Spark™.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Apache Spark™](../managed-spark/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-spark/concepts/maintenance.md) кластеров Apache Spark™;
* просматривать информацию о [заданиях](../managed-spark/operations/index.md#jobs);
* просматривать информацию о [квотах](../managed-spark/concepts/limits.md#quotas) сервиса Managed Service for Apache Spark™.

Включает разрешения, предоставляемые ролями `managed-spark.auditor` и `managed-spark.maintenanceTask.viewer`.

#### managed-spark.user {#managed-spark-user}

Роль `managed-spark.user` позволяет выполнять базовые операции с кластерами Apache Spark™ и заданиями.

Пользователи с этой ролью могут:
* использовать веб-интерфейс Apache Spark™;
* просматривать информацию о [заданиях](../managed-spark/operations/index.md#jobs), а также создавать, запускать и отменять их;
* просматривать информацию о [кластерах Apache Spark™](../managed-spark/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-spark/concepts/maintenance.md) кластеров Apache Spark™;
* просматривать информацию о [квотах](../managed-spark/concepts/limits.md#quotas) сервиса Managed Service for Apache Spark™.

Включает разрешения, предоставляемые ролью `managed-spark.viewer`.


#### managed-spark.operator {#managed-spark-operator}

Роль `managed-spark.operator` позволяет запускать и останавливать кластеры Apache Spark™, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Apache Spark™](../managed-spark/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* запускать и останавливать кластеры Apache Spark™;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-spark/concepts/maintenance.md) кластеров Apache Spark™ и изменять такие задания;
* просматривать информацию о [квотах](../managed-spark/concepts/limits.md#quotas) сервиса Managed Service for Apache Spark™;
* просматривать информацию об [окружениях](../managed-spark/operations/environment-create.md), если эти ресурсы входят в область действия роли.

Включает разрешения, предоставляемые ролью `managed-spark.maintenanceTask.editor`.

Роль не предоставляет разрешений на создание, изменение и удаление кластеров, изменение прав доступа к ним, просмотр, создание и отмену заданий Apache Spark™, а также на использование веб-интерфейса Apache Spark™.

Роль можно назначить на отдельный кластер, каталог, облако или организацию. При назначении роли на кластер разрешения действуют в пределах этого кластера.


#### managed-spark.editor {#managed-spark-editor}

Роль `managed-spark.editor` позволяет управлять кластерами Apache Spark™ и заданиями.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Apache Spark™](../managed-spark/concepts/index.md), а также создавать, изменять, запускать, останавливать и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Apache Spark™;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-spark/concepts/maintenance.md) кластеров Apache Spark™ и изменять такие задания;
* использовать веб-интерфейс Apache Spark™;
* просматривать информацию о [заданиях](../managed-spark/operations/index.md#jobs), а также создавать, запускать и отменять их;
* просматривать информацию о [квотах](../managed-spark/concepts/limits.md#quotas) сервиса Managed Service for Apache Spark™.

Включает разрешения, предоставляемые ролями `managed-spark.user` и `managed-spark.operator`.

Для создания кластеров Apache Spark™ дополнительно необходима роль `vpc.user`.

#### managed-spark.admin {#managed-spark-admin}

Роль `managed-spark.admin` позволяет управлять кластерами Apache Spark™ и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам Apache Spark™](../managed-spark/concepts/index.md) и изменять такие права доступа;
* просматривать информацию о кластерах Apache Spark™, а также создавать, изменять, запускать, останавливать и удалять их;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-spark/concepts/maintenance.md) кластеров Apache Spark™ и изменять такие задания;
* использовать веб-интерфейс Apache Spark™;
* просматривать информацию о [заданиях](../managed-spark/operations/index.md#jobs), а также создавать, запускать и отменять их;
* просматривать информацию о [квотах](../managed-spark/concepts/limits.md#quotas) сервиса Managed Service for Apache Spark™.

Включает разрешения, предоставляемые ролью `managed-spark.editor`.

Для создания кластеров Apache Spark™ дополнительно необходима роль `vpc.user`.

#### managed-spark.maintenanceTask.viewer {#managed-spark-maintenanceTask-viewer}

Роль `managed-spark.maintenanceTask.viewer` позволяет просматривать информацию о [кластерах Apache Spark™](../managed-spark/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о заданиях на [техническое обслуживание](../managed-spark/concepts/maintenance.md) таких кластеров и [квотах](../managed-spark/concepts/limits.md#quotas) сервиса Managed Service for Apache Spark™.

Включает разрешения, предоставляемые ролью `managed-spark.auditor`.

#### managed-spark.maintenanceTask.editor {#managed-spark-maintenanceTask-editor}

Роль `managed-spark.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-spark/concepts/maintenance.md) кластеров Apache Spark™ и изменять такие задания, просматривать информацию о [кластерах Apache Spark™](../managed-spark/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-spark/concepts/limits.md#quotas) сервиса Managed Service for Apache Spark™.

Включает разрешения, предоставляемые ролью `managed-spark.maintenanceTask.viewer`.

#### managed-spark.integrationProvider {#managed-spark-integrationProvider}

Роль `managed-spark.integrationProvider` позволяет кластеру Apache Spark™ взаимодействовать от имени сервисного аккаунта с пользовательскими ресурсами, необходимыми для работы кластера. Роль назначается сервисному аккаунту, привязанному к кластеру Apache Spark™.

Пользователи с этой ролью могут:
* добавлять записи в лог-группы;
* просматривать информацию о лог-группах;
* просматривать информацию о приемниках логов;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ресурсам сервиса Cloud Logging;
* просматривать информацию о выгрузках логов;
* просматривать информацию о [метриках](../monium/concepts/data-model.md#metric) и их [метках](../monium/concepts/data-model.md#label), а также загружать и выгружать метрики;
* просматривать список [дашбордов](../monium/concepts/visualization/dashboard.md) и [виджетов](../monium/concepts/visualization/widget.md) и информацию о них, а также создавать, изменять и удалять дашборды и виджеты;
* просматривать историю [уведомлений](../monium/concepts/alerting/notification-channel.md);
* просматривать информацию о [квотах](../monium/concepts/limits.md#default-quotas) сервиса Monium;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `logging.writer` и `monitoring.editor`.

Подробнее в [Управление доступом к Yandex Managed Service for Apache Spark™](../managed-spark/security.md).


## Yandex Managed Service for ClickHouse® {#managed-clickhouse-roles}

#### managed-clickhouse.clusters.connector {#managed-clickhouse-clusters-connector}

Роль `managed-clickhouse.clusters.connector` позволяет [пользователям](concepts/users/accounts.md) Yandex Cloud подключаться к базам данных в [кластерах ClickHouse®](../managed-clickhouse/concepts/index.md) с помощью механизмов сервиса [Yandex Identity and Access Management](index.md).

#### managed-clickhouse.auditor {#managed-clickhouse-auditor}

Роль `managed-clickhouse.auditor` позволяет просматривать информацию о [кластерах ClickHouse®](../managed-clickhouse/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-clickhouse/concepts/limits.md#mch-quotas) и операциях с ресурсами сервиса Managed Service for ClickHouse®.

#### managed-clickhouse.viewer {#managed-clickhouse-viewer}

Роль `managed-clickhouse.viewer` позволяет просматривать информацию о кластерах ClickHouse® и логи их работы, а также данные о квотах и операциях с ресурсами сервиса Managed Service for ClickHouse®.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах ClickHouse®](../managed-clickhouse/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-clickhouse/concepts/maintenance.md) кластеров ClickHouse®;
* просматривать логи работы кластеров ClickHouse®;
* просматривать информацию о результатах диагностики производительности кластеров ClickHouse®;
* просматривать информацию о [квотах](../managed-clickhouse/concepts/limits.md#mch-quotas) сервиса Managed Service for ClickHouse®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for ClickHouse®.

Включает разрешения, предоставляемые ролями `managed-clickhouse.auditor` и `managed-clickhouse.maintenanceTask.viewer`.

#### managed-clickhouse.restorer {#managed-clickhouse-restorer}

Роль `managed-clickhouse.restorer` позволяет восстанавливать кластеры ClickHouse® из резервных копий, просматривать информацию о кластерах и логи их работы, а также данные о квотах и операциях с ресурсами сервиса Managed Service for ClickHouse®.

Пользователи с этой ролью могут:
* восстанавливать [кластеры ClickHouse®](../managed-clickhouse/concepts/index.md) из резервных копий;
* просматривать информацию о кластерах ClickHouse® и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-clickhouse/concepts/maintenance.md) кластеров ClickHouse®;
* просматривать логи работы кластеров ClickHouse®;
* просматривать информацию о результатах диагностики производительности кластеров ClickHouse®;
* просматривать информацию о [квотах](../managed-clickhouse/concepts/limits.md#mch-quotas) сервиса Managed Service for ClickHouse®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for ClickHouse®.

Включает разрешения, предоставляемые ролью `managed-clickhouse.viewer`.

#### managed-clickhouse.user {#managed-clickhouse-user}

Роль `managed-clickhouse.user` позволяет использовать [кластеры ClickHouse®](../managed-clickhouse/concepts/index.md).

#### managed-clickhouse.operator {#managed-clickhouse-operator}

Роль `managed-clickhouse.operator` позволяет запускать и останавливать кластеры ClickHouse®, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах ClickHouse®](../managed-clickhouse/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры ClickHouse®](../managed-clickhouse/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../managed-clickhouse/concepts/maintenance.md) кластеров;
* просматривать результаты [диагностики производительности](../managed-clickhouse/operations/performance-diagnostics.md);
* просматривать информацию о [квотах](../managed-clickhouse/concepts/limits.md) и [операциях с кластерами](../managed-clickhouse/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-clickhouse.maintenanceTask.editor`.

#### managed-clickhouse.editor {#managed-clickhouse-editor}

Роль `managed-clickhouse.editor` позволяет управлять кластерами ClickHouse®.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах ClickHouse®](../managed-clickhouse/concepts/index.md), а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам ClickHouse®;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-clickhouse/concepts/maintenance.md) кластеров ClickHouse® и изменять такие задания;
* восстанавливать кластеры ClickHouse® из резервных копий;
* просматривать логи работы кластеров ClickHouse®;
* просматривать информацию о результатах диагностики производительности кластеров ClickHouse®;
* просматривать информацию о [квотах](../managed-clickhouse/concepts/limits.md#mch-quotas) сервиса Managed Service for ClickHouse®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for ClickHouse®.

Включает разрешения, предоставляемые ролями `managed-clickhouse.viewer`, `managed-clickhouse.user`, `managed-clickhouse.restorer` и `managed-clickhouse.maintenanceTask.editor`.

Для создания кластеров ClickHouse® дополнительно необходима роль `vpc.user`.

#### managed-clickhouse.admin {#managed-clickhouse-admin}

Роль `managed-clickhouse.admin` позволяет управлять кластерами ClickHouse® и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам ClickHouse®](../managed-clickhouse/concepts/index.md), а также изменять такие права доступа;
* просматривать информацию о кластерах ClickHouse®, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-clickhouse/concepts/maintenance.md) кластеров ClickHouse® и изменять такие задания;
* восстанавливать кластеры ClickHouse® из резервных копий;
* просматривать логи работы кластеров ClickHouse®;
* просматривать информацию о результатах диагностики производительности кластеров ClickHouse®;
* просматривать информацию о [квотах](../managed-clickhouse/concepts/limits.md#mch-quotas) сервиса Managed Service for ClickHouse®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for ClickHouse®.

Включает разрешения, предоставляемые ролью `managed-clickhouse.editor`.

Для создания кластеров ClickHouse® дополнительно необходима роль `vpc.user`.

#### managed-clickhouse.maintenanceTask.viewer {#managed-clickhouse-maintenanceTask-viewer}

Роль `managed-clickhouse.maintenanceTask.viewer` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-clickhouse/concepts/maintenance.md) кластеров ClickHouse®, о [кластерах ClickHouse®](../managed-clickhouse/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-clickhouse/concepts/limits.md#mch-quotas) и операциях с ресурсами сервиса Managed Service for ClickHouse®.

Включает разрешения, предоставляемые ролью `managed-clickhouse.auditor`.

#### managed-clickhouse.maintenanceTask.editor {#managed-clickhouse-maintenanceTask-editor}

Роль `managed-clickhouse.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-clickhouse/concepts/maintenance.md) кластеров ClickHouse® и изменять такие задания, просматривать информацию о [кластерах ClickHouse®](../managed-clickhouse/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-clickhouse/concepts/limits.md#mch-quotas) и операциях с ресурсами сервиса Managed Service for ClickHouse®.

Включает разрешения, предоставляемые ролью `managed-clickhouse.maintenanceTask.viewer`.

Подробнее в [Управление доступом в Managed Service for ClickHouse®](../managed-clickhouse/security.md).


## Yandex Managed Service for GitLab {#managed-gitlab-roles}

#### gitlab.auditor {#gitlab-auditor}

Роль `gitlab.auditor` позволяет просматривать информацию об [инстансах](../managed-gitlab/concepts/index.md#instance) Managed Service for GitLab и [квотах](../managed-gitlab/concepts/limits.md#quotas) сервиса.

#### gitlab.viewer {#gitlab-viewer}

Роль `gitlab.viewer` позволяет просматривать информацию об [инстансах](../managed-gitlab/concepts/index.md#instance) Managed Service for GitLab и [квотах](../managed-gitlab/concepts/limits.md#quotas) сервиса.

Включает разрешения, предоставляемые ролью `gitlab.auditor`.

#### gitlab.editor {#gitlab-editor}

Роль `gitlab.editor` позволяет управлять инстансами Managed Service for GitLab и переносить их в другую зону доступности.

Пользователи с этой ролью могут:
* просматривать информацию об [инстансах](../managed-gitlab/concepts/index.md#instance) Managed Service for GitLab, а также создавать, изменять и удалять инстансы;
* переносить инстансы в другую [зону доступности](../overview/concepts/geo-scope.md);
* просматривать информацию о [квотах](../managed-gitlab/concepts/limits.md#quotas) сервиса Managed Service for GitLab;
* восстанавливать инстансы из резервных копий.

Включает разрешения, предоставляемые ролями `gitlab.viewer` и `gitlab.backupRestorer`.

Для создания инстансов Managed Service for GitLab дополнительно необходима роль `vpc.user`.

#### gitlab.admin {#gitlab-admin}

Роль `gitlab.admin` позволяет управлять инстансами Managed Service for GitLab и переносить их в другую зону доступности.

Пользователи с этой ролью могут:
* просматривать информацию об [инстансах](../managed-gitlab/concepts/index.md#instance) Managed Service for GitLab, а также создавать, изменять и удалять инстансы;
* переносить инстансы в другую [зону доступности](../overview/concepts/geo-scope.md);
* просматривать информацию о [квотах](../managed-gitlab/concepts/limits.md#quotas) сервиса Managed Service for GitLab;
* полностью управлять резервными копиями инстанса: создавать, скачивать и удалять их, а также восстанавливать инстансы и создавать новые из резервных копий.

Включает разрешения, предоставляемые ролями `gitlab.editor` и `gitlab.backupAdmin`.

Для создания инстансов Managed Service for GitLab дополнительно необходима роль `vpc.user`.

Подробнее в [Управление доступом в Managed Service for GitLab](../managed-gitlab/security/index.md).


## Yandex MPP Analytics for PostgreSQL {#managed-greenplum-roles}

#### managed-greenplum.clusters.connector {#managed-greenplum-clusters-connector}

Роль `managed-greenplum.clusters.connector` позволяет [пользователям](concepts/users/accounts.md) Yandex Cloud подключаться к базам данных в [кластерах Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md) в сервисе Yandex MPP Analytics for PostgreSQL с помощью механизмов сервиса [Yandex Identity and Access Management](index.md).

#### managed-greenplum.auditor {#managed-greenplum-auditor}

Роль `managed-greenplum.auditor` позволяет просматривать информацию о [кластерах Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-greenplum/concepts/instance-types.md) и [резервных копиях](../managed-greenplum/concepts/backup.md) кластеров, а также о [квотах](../managed-greenplum/concepts/limits.md#quotas) и операциях с ресурсами сервиса Yandex MPP Analytics for PostgreSQL.

#### managed-greenplum.viewer {#managed-greenplum-viewer}

Роль `managed-greenplum.viewer` позволяет просматривать информацию о кластерах и хостах Yandex MPP Analytics for PostgreSQL в сервисе Yandex MPP Analytics for PostgreSQL, логи их работы, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-greenplum/concepts/maintenance.md) кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о [хостах](../managed-greenplum/concepts/instance-types.md) кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о [резервных копиях](../managed-greenplum/concepts/backup.md) кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать логи работы кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о результатах диагностики производительности кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о [квотах](../managed-greenplum/concepts/limits.md#quotas) сервиса Yandex MPP Analytics for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Yandex MPP Analytics for PostgreSQL.

Включает разрешения, предоставляемые ролями `managed-greenplum.auditor` и `managed-greenplum.maintenanceTask.viewer`.

#### managed-greenplum.restorer {#managed-greenplum-restorer}

Роль `managed-greenplum.restorer` позволяет восстанавливать из резервных копий кластеры Yandex MPP Analytics for PostgreSQL в сервисе Yandex MPP Analytics for PostgreSQL, просматривать информацию о кластерах и хостах Yandex MPP Analytics for PostgreSQL, логи их работы, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о резервных копиях [кластеров Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md) и восстанавливать кластеры из [резервных копий](../managed-greenplum/concepts/backup.md);
* просматривать информацию о кластерах Yandex MPP Analytics for PostgreSQL и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-greenplum/concepts/maintenance.md) кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о [хостах](../managed-greenplum/concepts/instance-types.md) кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать логи работы кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о результатах диагностики производительности кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о [квотах](../managed-greenplum/concepts/limits.md#quotas) сервиса Yandex MPP Analytics for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Yandex MPP Analytics for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-greenplum.viewer`.

#### managed-greenplum.user {#managed-greenplum-user}

Роль `managed-greenplum.user` позволяет использовать [кластеры Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md).

#### managed-greenplum.operator {#managed-greenplum-operator}

Роль `managed-greenplum.operator` позволяет запускать и останавливать кластеры Yandex MPP Analytics for PostgreSQL, управлять заданиями на техническое обслуживание, а также запросами и сессиями в командном центре.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md), запускать и останавливать кластеры;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-greenplum/concepts/maintenance.md) кластеров и изменять такие задания;
* просматривать информацию о [хостах](../managed-greenplum/concepts/instance-types.md) и [резервных копиях](../managed-greenplum/concepts/backup.md) кластеров;
* просматривать данные [командного центра](../managed-greenplum/operations/command-center.md), прерывать запросы и сессии, в том числе несколько сессий одновременно, и переносить запросы между [ресурсными группами](../managed-greenplum/concepts/resource-groups.md);
* просматривать информацию о [квотах](../managed-greenplum/concepts/limits.md#quotas) и операциях с ресурсами сервиса Yandex MPP Analytics for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-greenplum.maintenanceTask.editor`.

#### managed-greenplum.editor {#managed-greenplum-editor}

Роль `managed-greenplum.editor` позволяет управлять кластерами Yandex MPP Analytics for PostgreSQL в сервисе Yandex MPP Analytics for PostgreSQL.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md), а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-greenplum/concepts/maintenance.md) кластеров Yandex MPP Analytics for PostgreSQL и изменять такие задания;
* просматривать информацию о [хостах](../managed-greenplum/concepts/instance-types.md) кластеров Yandex MPP Analytics for PostgreSQL, а также создавать, изменять и удалять их;
* просматривать информацию о [резервных копиях](../managed-greenplum/concepts/backup.md) кластеров Yandex MPP Analytics for PostgreSQL, создавать и удалять резервные копии кластеров, а также восстанавливать кластеры из резервных копий;
* просматривать логи работы кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать данные [командного центра](../managed-greenplum/operations/command-center.md), прерывать запросы и сессии и переносить запросы между ресурсными группами;
* просматривать информацию о [квотах](../managed-greenplum/concepts/limits.md#quotas) сервиса Yandex MPP Analytics for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Yandex MPP Analytics for PostgreSQL.

Включает разрешения, предоставляемые ролями `managed-greenplum.viewer`, `managed-greenplum.user`, `managed-greenplum.restorer` и `managed-greenplum.operator`.

Для создания кластеров Yandex MPP Analytics for PostgreSQL в сервисе Yandex MPP Analytics for PostgreSQL дополнительно необходима роль `vpc.user`.

#### managed-greenplum.admin {#managed-greenplum-admin}

Роль `managed-greenplum.admin` позволяет управлять кластерами Yandex MPP Analytics for PostgreSQL и доступом к ним в сервисе Yandex MPP Analytics for PostgreSQL.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md) и изменять такие права доступа;
* просматривать информацию о кластерах Yandex MPP Analytics for PostgreSQL, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-greenplum/concepts/maintenance.md) кластеров Yandex MPP Analytics for PostgreSQL и изменять такие задания;
* просматривать информацию о [хостах](../managed-greenplum/concepts/instance-types.md) кластеров Yandex MPP Analytics for PostgreSQL, а также создавать, изменять и удалять их;
* просматривать информацию о [резервных копиях](../managed-greenplum/concepts/backup.md) кластеров Yandex MPP Analytics for PostgreSQL, создавать и удалять резервные копии кластеров, а также восстанавливать кластеры из резервных копий;
* просматривать логи работы кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о результатах диагностики производительности кластеров Yandex MPP Analytics for PostgreSQL;
* просматривать информацию о [квотах](../managed-greenplum/concepts/limits.md#quotas) сервиса Yandex MPP Analytics for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Yandex MPP Analytics for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-greenplum.editor`.

Для создания кластеров Yandex MPP Analytics for PostgreSQL в сервисе Yandex MPP Analytics for PostgreSQL дополнительно необходима роль `vpc.user`.

#### managed-greenplum.maintenanceTask.viewer {#managed-greenplum-maintenanceTask-viewer}

Роль `managed-greenplum.maintenanceTask.viewer` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-greenplum/concepts/maintenance.md) кластеров Yandex MPP Analytics for PostgreSQL, а также о таких [кластерах](../managed-greenplum/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-greenplum/concepts/instance-types.md) и [резервных копиях](../managed-greenplum/concepts/backup.md) кластеров, о [квотах](../managed-greenplum/concepts/limits.md#quotas) и операциях с ресурсами сервиса Yandex MPP Analytics for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-greenplum.auditor`.

#### managed-greenplum.maintenanceTask.editor {#managed-greenplum-maintenanceTask-editor}

Роль `managed-greenplum.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-greenplum/concepts/maintenance.md) кластеров Yandex MPP Analytics for PostgreSQL и изменять такие задания, просматривать информацию о [кластерах Yandex MPP Analytics for PostgreSQL](../managed-greenplum/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-greenplum/concepts/instance-types.md) и [резервных копиях](../managed-greenplum/concepts/backup.md) кластеров, а также о [квотах](../managed-greenplum/concepts/limits.md#quotas) и операциях с ресурсами сервиса Yandex MPP Analytics for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-greenplum.maintenanceTask.viewer`.

Подробнее в [Управление доступом в Yandex MPP Analytics for PostgreSQL](../managed-greenplum/security/index.md).


## Yandex Managed Service for Kubernetes {#managed-kubernetes-roles}

#### k8s.viewer {#k8s-viewer}

Роль `k8s.viewer` позволяет просматривать информацию о кластерах и группах узлов Kubernetes.

Пользователи с этой ролью могут:
* просматривать список [кластеров Kubernetes](../managed-kubernetes/concepts/index.md#kubernetes-cluster), информацию о них и настройках их взаимодействия с Cloud Marketplace, а также о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать список [групп узлов](../managed-kubernetes/concepts/index.md#node-group) кластеров Kubernetes и информацию о таких группах узлов;
* просматривать информацию о приложениях из Cloud Marketplace, а также о назначенных правах доступа к ним;
* просматривать статистику использования ресурсов и информацию о [квотах](../managed-kubernetes/concepts/limits.md#managed-k8s-quotas) сервиса Managed Service for Kubernetes;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### k8s.editor {#k8s-editor}

Роль `k8s.editor` позволяет управлять кластерами и группами узлов Kubernetes.

Пользователи с этой ролью могут:
* просматривать список [кластеров Kubernetes](../managed-kubernetes/concepts/index.md#kubernetes-cluster), информацию о них и о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, изменять, запускать, останавливать и удалять кластеры Kubernetes;
* просматривать список [групп узлов](../managed-kubernetes/concepts/index.md#node-group) кластеров Kubernetes и информацию о таких группах узлов;
* создавать, изменять и удалять группы узлов кластеров Kubernetes;
* просматривать и изменять настройки взаимодействия кластеров Kubernetes с Cloud Marketplace;
* просматривать информацию о приложениях из Cloud Marketplace и о назначенных правах доступа к ним, а также устанавливать, обновлять и удалять такие приложения;
* просматривать статистику использования ресурсов и информацию о [квотах](../managed-kubernetes/concepts/limits.md#managed-k8s-quotas) сервиса Managed Service for Kubernetes;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `k8s.viewer`.

#### k8s.admin {#k8s-admin}

Роль `k8s.admin` позволяет управлять кластерами и группами узлов Kubernetes, а также доступом к кластерам Kubernetes.

Пользователи с этой ролью могут:
* просматривать список [кластеров Kubernetes](../managed-kubernetes/concepts/index.md#kubernetes-cluster) и информацию о них, а также создавать, изменять, запускать, останавливать и удалять кластеры Kubernetes;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Kubernetes и изменять такие права доступа;
* просматривать список [групп узлов](../managed-kubernetes/concepts/index.md#node-group) кластеров Kubernetes и информацию о таких группах узлов, а также создавать, изменять и удалять группы узлов кластеров Kubernetes;
* просматривать и изменять настройки взаимодействия кластеров Kubernetes с Cloud Marketplace;
* просматривать информацию о приложениях из Cloud Marketplace, а также устанавливать, обновлять и удалять такие приложения;
* просматривать информацию о назначенных правах доступа к приложениям из Cloud Marketplace и изменять такие права доступа;
* просматривать статистику использования ресурсов и информацию о [квотах](../managed-kubernetes/concepts/limits.md#managed-k8s-quotas) сервиса Managed Service for Kubernetes;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `k8s.editor`.

#### k8s.cluster-api.viewer {#k8s-cluster-api-viewer}

Пользователь с ролью `k8s.cluster-api.viewer` получает группу `yc:viewer` и роль `view` в Kubernetes RBAC для всех пространств имен в кластере.

#### k8s.cluster-api.editor {#k8s-cluster-api-editor}

Пользователь с ролью `k8s.cluster-api.editor` получает группу `yc:editor` и роль `edit` в Kubernetes RBAC для всех пространств имен в кластере.

#### k8s.cluster-api.admin {#k8s-cluster-api-admin}

Пользователь с ролью `k8s.cluster-api.admin` получает группу `yc:k8s-core-admin` и роль `admin` в Kubernetes RBAC.

#### k8s.cluster-api.cluster-admin {#k8s-cluster-api-cluster-admin}

Пользователь с ролью `k8s.cluster-api.cluster-admin` получает группу `yc:admin` и роль `cluster-admin` в Kubernetes RBAC.

#### k8s.tunnelClusters.agent {#k8s-tunnelclusters-agent}

`k8s.tunnelClusters.agent` — специальная роль для создания [кластера Kubernetes](../managed-kubernetes/concepts/index.md#kubernetes-cluster) с туннельным режимом. Дает право на создание [групп узлов](../managed-kubernetes/concepts/index.md#node-group), дисков, внутренних балансировщиков. Позволяет использовать заранее созданные [ключи](../kms/concepts/key.md) Yandex Key Management Service для шифрования и расшифрования секретов.

Включает разрешения, предоставляемые ролями `compute.admin`, `iam.serviceAccounts.user`, `k8s.viewer`, `kms.keys.encrypterDecrypter` и `load-balancer.privateAdmin`.

#### k8s.clusters.agent {#k8s-clusters-agent}

`k8s.clusters.agent` — специальная роль для сервисного аккаунта [кластера Kubernetes](../managed-kubernetes/concepts/index.md#kubernetes-cluster). Дает право на создание [групп узлов](../managed-kubernetes/concepts/index.md#node-group), дисков, внутренних балансировщиков. Позволяет использовать заранее созданные [ключи](../kms/concepts/key.md) Yandex Key Management Service для шифрования и расшифрования секретов, а также подключать заранее созданные [группы безопасности](../vpc/concepts/security-groups.md). В комбинации с [ролью](../network-load-balancer/security/index.md#load-balancer-admin) `load-balancer.admin` позволяет создать [сетевой балансировщик нагрузки](../network-load-balancer/concepts/index.md) с публичным IP-адресом.

Включает разрешения, предоставляемые ролями `k8s.tunnelClusters.agent` и `vpc.privateAdmin`.

Подробнее в [Управление доступом в Managed Service for Kubernetes](../managed-kubernetes/security/index.md).


## Yandex Managed Service for MySQL® {#managed-mysql-roles}

#### managed-mysql.clusters.connector {#managed-mysql-clusters-connector}

Роль `managed-mysql.clusters.connector` позволяет [пользователям](concepts/users/accounts.md) Yandex Cloud подключаться к базам данных в [кластерах MySQL®](../managed-mysql/concepts/index.md) с помощью механизмов сервиса [Yandex Identity and Access Management](index.md).

#### managed-mysql.auditor {#managed-mysql-auditor}

Роль `managed-mysql.auditor` позволяет просматривать информацию о [кластерах MySQL®](../managed-mysql/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-mysql/concepts/instance-types.md) и [резервных копиях](../managed-mysql/concepts/backup.md) кластеров, а также о [квотах](../managed-mysql/concepts/limits.md#mmy-quotas) и операциях с ресурсами сервиса Managed Service for MySQL®.

#### managed-mysql.viewer {#managed-mysql-viewer}

Роль `managed-mysql.viewer` позволяет просматривать информацию о кластерах, хостах, базах данных и пользователях MySQL®, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../managed-mysql/concepts/index.md) MySQL® и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-mysql/concepts/maintenance.md) кластеров MySQL®;
* просматривать информацию о [хостах](../managed-mysql/concepts/instance-types.md) кластеров MySQL®;
* просматривать информацию о базах данных MySQL®;
* просматривать информацию о [пользователях](../managed-mysql/concepts/user-rights.md) MySQL®;
* просматривать информацию о [резервных копиях](../managed-mysql/concepts/backup.md) кластеров MySQL®;
* просматривать информацию об алертах MySQL®;
* просматривать логи работы кластеров MySQL®;
* просматривать информацию о результатах диагностики производительности кластеров MySQL®;
* просматривать информацию о [квотах](../managed-mysql/concepts/limits.md#mmy-quotas) сервиса Managed Service for MySQL®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for MySQL®.

Включает разрешения, предоставляемые ролями `managed-mysql.auditor` и `managed-mysql.maintenanceTask.viewer`.

#### managed-mysql.restorer {#managed-mysql-restorer}

Роль `managed-mysql.restorer` позволяет восстанавливать кластеры MySQL® из резервных копий, просматривать информацию о кластерах, хостах, базах данных и пользователях MySQL®, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о резервных копиях [кластеров](../managed-mysql/concepts/index.md) MySQL® и восстанавливать кластеры из [резервных копий](../managed-mysql/concepts/backup.md);
* просматривать информацию о кластерах MySQL® и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-mysql/concepts/maintenance.md) кластеров MySQL®;
* просматривать информацию о [хостах](../managed-mysql/concepts/instance-types.md) кластеров MySQL®;
* просматривать информацию о базах данных MySQL®;
* просматривать информацию о [пользователях](../managed-mysql/concepts/user-rights.md) MySQL®;
* просматривать информацию об алертах MySQL®;
* просматривать логи работы кластеров MySQL®;
* просматривать информацию о результатах диагностики производительности кластеров MySQL®;
* просматривать информацию о [квотах](../managed-mysql/concepts/limits.md#mmy-quotas) сервиса Managed Service for MySQL®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for MySQL®.

Включает разрешения, предоставляемые ролью `managed-mysql.viewer`.

#### managed-mysql.user {#managed-mysql-user}

Роль `managed-mysql.user` позволяет использовать [кластеры MySQL®](../managed-mysql/concepts/index.md).

#### managed-mysql.switcher {#managed-mysql-switcher}

Роль `managed-mysql.switcher` позволяет переназначать хост-мастер в кластерах MySQL®, просматривать информацию о кластерах, хостах, базах данных и пользователях MySQL®, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* переназначать хост-мастер в [кластерах MySQL®](../managed-mysql/concepts/index.md);
* просматривать информацию о кластерах MySQL® и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-mysql/concepts/maintenance.md) кластеров MySQL®;
* просматривать информацию о [хостах](../managed-mysql/concepts/instance-types.md) кластеров MySQL®;
* просматривать информацию о базах данных MySQL®;
* просматривать информацию о [пользователях](../managed-mysql/concepts/user-rights.md) MySQL®;
* просматривать информацию о [резервных копиях](../managed-mysql/concepts/backup.md) кластеров MySQL®;
* просматривать информацию об алертах MySQL®;
* просматривать логи работы кластеров MySQL®;
* просматривать информацию о результатах диагностики производительности кластеров MySQL®;
* просматривать информацию о [квотах](../managed-mysql/concepts/limits.md#mmy-quotas) сервиса Managed Service for MySQL®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for MySQL®.

Включает разрешения, предоставляемые ролью `managed-mysql.viewer`.

#### managed-mysql.operator {#managed-mysql-operator}

Роль `managed-mysql.operator` позволяет запускать и останавливать кластеры MySQL®, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах MySQL®](../managed-mysql/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры MySQL®](../managed-mysql/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../managed-mysql/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../managed-mysql/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../managed-mysql/concepts/backup.md) кластеров;
* просматривать информацию о [базах данных](../managed-mysql/operations/databases.md#list-db);
* просматривать информацию об алертах;
* просматривать результаты [диагностики производительности](../managed-mysql/operations/performance-diagnostics.md);
* [переключать мастер-хост](../managed-mysql/operations/update.md#start-manual-failover);
* просматривать информацию о [квотах](../managed-mysql/concepts/limits.md) и [операциях с кластерами](../managed-mysql/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-mysql.maintenanceTask.editor`.

#### managed-mysql.editor {#managed-mysql-editor}

Роль `managed-mysql.editor` позволяет управлять кластерами MySQL®.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../managed-mysql/concepts/index.md) MySQL®, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам MySQL®;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-mysql/concepts/maintenance.md) кластеров MySQL® и изменять такие задания;
* просматривать информацию о [хостах](../managed-mysql/concepts/instance-types.md) кластеров MySQL®, а также создавать, изменять и удалять их;
* переназначать хост-мастер в кластерах MySQL®;
* просматривать информацию о базах данных MySQL®, а также создавать, изменять и удалять их;
* просматривать информацию о [пользователях](../managed-mysql/concepts/user-rights.md) MySQL®, а также создавать, изменять и удалять их;
* просматривать информацию о [резервных копиях](../managed-mysql/concepts/backup.md) кластеров MySQL®, создавать и удалять резервные копии, а также восстанавливать кластеры из резервных копий;
* просматривать информацию об алертах MySQL®, а также создавать, изменять и удалять их;
* просматривать логи работы кластеров MySQL®;
* просматривать информацию о результатах диагностики производительности кластеров MySQL®;
* просматривать информацию о [квотах](../managed-mysql/concepts/limits.md#mmy-quotas) сервиса Managed Service for MySQL®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for MySQL®.

Включает разрешения, предоставляемые ролями `managed-mysql.viewer`, `managed-mysql.restorer`, `managed-mysql.user`, `managed-mysql.switcher` и `managed-mysql.maintenanceTask.editor`.

Для создания кластеров MySQL® дополнительно необходима роль `vpc.user`.

#### managed-mysql.admin {#managed-mysql-admin}

Роль `managed-mysql.admin` позволяет управлять кластерами MySQL® и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам MySQL®](../managed-mysql/concepts/index.md) и изменять такие права доступа;
* просматривать информацию о кластерах MySQL®, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-mysql/concepts/maintenance.md) кластеров MySQL® и изменять такие задания;
* просматривать информацию о [хостах](../managed-mysql/concepts/instance-types.md) кластеров MySQL®, а также создавать, изменять и удалять их;
* переназначать хост-мастер в кластерах MySQL®;
* просматривать информацию о базах данных MySQL®, а также создавать, изменять и удалять их;
* просматривать информацию о [пользователях](../managed-mysql/concepts/user-rights.md) MySQL®, а также создавать, изменять и удалять их;
* просматривать информацию о [резервных копиях](../managed-mysql/concepts/backup.md) кластеров MySQL®, создавать и удалять резервные копии, а также восстанавливать кластеры из резервных копий;
* просматривать информацию об алертах MySQL®, а также создавать, изменять и удалять их;
* просматривать логи работы кластеров MySQL®;
* просматривать информацию о результатах диагностики производительности кластеров MySQL®;
* просматривать информацию о [квотах](../managed-mysql/concepts/limits.md#mmy-quotas) сервиса Managed Service for MySQL®;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for MySQL®.

Включает разрешения, предоставляемые ролью `managed-mysql.editor`.

Для создания кластеров MySQL® дополнительно необходима роль `vpc.user`.

#### managed-mysql.maintenanceTask.viewer {#managed-mysql-maintenanceTask-viewer}

Роль `managed-mysql.maintenanceTask.viewer` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-mysql/concepts/maintenance.md) кластеров MySQL®, а также о таких [кластерах](../managed-mysql/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-mysql/concepts/instance-types.md) и [резервных копиях](../managed-mysql/concepts/backup.md) кластеров, о [квотах](../managed-mysql/concepts/limits.md#mmy-quotas) и операциях с ресурсами сервиса Managed Service for MySQL®.

Включает разрешения, предоставляемые ролью `managed-mysql.auditor`.

#### managed-mysql.maintenanceTask.editor {#managed-mysql-maintenanceTask-editor}

Роль `managed-mysql.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-mysql/concepts/maintenance.md) кластеров MySQL® и изменять такие задания, просматривать информацию о [кластерах MySQL®](../managed-mysql/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-mysql/concepts/instance-types.md) и [резервных копиях](../managed-mysql/concepts/backup.md) кластеров, а также о [квотах](../managed-mysql/concepts/limits.md#mmy-quotas) и операциях с ресурсами сервиса Managed Service for MySQL®.

Включает разрешения, предоставляемые ролью `managed-mysql.maintenanceTask.viewer`.

Подробнее в [Управление доступом в Managed Service for MySQL®](../managed-mysql/security/index.md).


## Yandex Managed Service for OpenSearch {#opensearch-roles}

#### managed-opensearch.auditor {#managed-opensearch-auditor}

Роль `managed-opensearch.auditor` позволяет просматривать информацию о [кластерах OpenSearch](../managed-opensearch/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-opensearch/concepts/limits.md#quotas) и операциях с ресурсами сервиса Managed Service for OpenSearch.

#### managed-opensearch.viewer {#managed-opensearch-viewer}

Роль `managed-opensearch.viewer` позволяет просматривать информацию о кластерах OpenSearch и логи их работы, а также информацию о квотах и операциях с ресурсами сервиса Managed Service for OpenSearch.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах OpenSearch](../managed-opensearch/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-opensearch/concepts/maintenance.md) кластеров OpenSearch;
* просматривать логи работы кластеров OpenSearch;
* просматривать информацию о [квотах](../managed-opensearch/concepts/limits.md#quotas) сервиса Managed Service for OpenSearch;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for OpenSearch.

Включает разрешения, предоставляемые ролями `managed-opensearch.auditor` и `managed-opensearch.maintenanceTask.viewer`.

#### managed-opensearch.restorer {#managed-opensearch-restorer}

Роль `managed-opensearch.restorer` позволяет восстанавливать кластеры OpenSearch из резервных копий, просматривать информацию о кластерах OpenSearch, логи их работы, а также информацию о квотах и операциях с ресурсами сервиса Managed Service for OpenSearch.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах OpenSearch](../managed-opensearch/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* восстанавливать кластеры OpenSearch из резервных копий;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-opensearch/concepts/maintenance.md) кластеров OpenSearch;
* просматривать логи работы кластеров OpenSearch;
* просматривать информацию о [квотах](../managed-opensearch/concepts/limits.md#quotas) сервиса Managed Service for OpenSearch;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for OpenSearch.

Включает разрешения, предоставляемые ролью `managed-opensearch.viewer`.

#### managed-opensearch.user {#managed-opensearch-user}

Роль `managed-opensearch.user` позволяет использовать [кластеры OpenSearch](../managed-opensearch/concepts/index.md).

#### managed-opensearch.operator {#managed-opensearch-operator}

Роль `managed-opensearch.operator` позволяет запускать и останавливать кластеры OpenSearch, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах OpenSearch](../managed-opensearch/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры OpenSearch](../managed-opensearch/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../managed-opensearch/concepts/maintenance.md) кластеров;
* просматривать информацию о [квотах](../managed-opensearch/concepts/limits.md) и [операциях с кластерами](../managed-opensearch/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-opensearch.maintenanceTask.editor`.

#### managed-opensearch.editor {#managed-opensearch-editor}

Роль `managed-opensearch.editor` позволяет управлять кластерами OpenSearch.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах OpenSearch](../managed-opensearch/concepts/index.md), а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам OpenSearch;
* восстанавливать кластеры OpenSearch из резервных копий;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-opensearch/concepts/maintenance.md) кластеров OpenSearch и изменять такие задания;
* просматривать логи работы кластеров OpenSearch;
* просматривать информацию о [квотах](../managed-opensearch/concepts/limits.md#quotas) сервиса Managed Service for OpenSearch;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for OpenSearch.

Включает разрешения, предоставляемые ролями `managed-opensearch.viewer`, `managed-opensearch.user`, `managed-opensearch.restorer` и `managed-opensearch.maintenanceTask.editor`.

Для создания кластеров OpenSearch дополнительно необходима роль `vpc.user`.

#### managed-opensearch.admin {#managed-opensearch-admin}

Роль `managed-opensearch.admin` позволяет управлять кластерами OpenSearch и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам OpenSearch](../managed-opensearch/concepts/index.md) и изменять такие права доступа;
* просматривать информацию о кластерах OpenSearch, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* восстанавливать кластеры OpenSearch из резервных копий;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-opensearch/concepts/maintenance.md) кластеров OpenSearch и изменять такие задания;
* просматривать логи работы кластеров OpenSearch;
* просматривать информацию о [квотах](../managed-opensearch/concepts/limits.md#quotas) сервиса Managed Service for OpenSearch;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for OpenSearch.

Включает разрешения, предоставляемые ролью `managed-opensearch.editor`.

Для создания кластеров OpenSearch дополнительно необходима роль `vpc.user`.

#### managed-opensearch.maintenanceTask.viewer {#managed-opensearch-maintenanceTask-viewer}

Роль `managed-opensearch.maintenanceTask.viewer` позволяет просматривать информацию о [кластерах OpenSearch](../managed-opensearch/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о заданиях на [техническое обслуживание](../managed-opensearch/concepts/maintenance.md) таких кластеров, а также о [квотах](../managed-opensearch/concepts/limits.md#quotas) и операциях с ресурсами сервиса Managed Service for OpenSearch.

Включает разрешения, предоставляемые ролью `managed-opensearch.auditor`.

#### managed-opensearch.maintenanceTask.editor {#managed-opensearch-maintenanceTask-editor}

Роль `managed-opensearch.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-opensearch/concepts/maintenance.md) кластеров OpenSearch и изменять такие задания, просматривать информацию о [кластерах OpenSearch](../managed-opensearch/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-opensearch/concepts/limits.md#quotas) и операциях с ресурсами сервиса Managed Service for OpenSearch.

Включает разрешения, предоставляемые ролью `managed-opensearch.maintenanceTask.viewer`.

Подробнее в [Управление доступом к Managed Service for OpenSearch](../managed-opensearch/security/index.md).


## Yandex Managed Service for PostgreSQL {#mpg-roles}

#### managed-postgresql.clusters.connector {#managed-postgresql-clusters-connector}

Роль `managed-postgresql.clusters.connector` позволяет [пользователям](concepts/users/accounts.md) Yandex Cloud подключаться к базам данных в [кластерах PostgreSQL](../managed-postgresql/concepts/index.md) с помощью механизмов сервиса [Yandex Identity and Access Management](index.md).

#### managed-postgresql.auditor {#managed-postgresql-auditor}

Роль `managed-postgresql.auditor` позволяет просматривать информацию о [кластерах PostgreSQL](../managed-postgresql/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-postgresql/concepts/instance-types.md) и [резервных копиях](../managed-postgresql/concepts/backup.md) кластеров, а также о [квотах](../managed-postgresql/concepts/limits.md#mpg-quotas) и операциях с ресурсами сервиса Managed Service for PostgreSQL.

#### managed-postgresql.viewer {#managed-postgresql-viewer}

Роль `managed-postgresql.viewer` позволяет просматривать информацию о кластерах, хостах, базах данных и пользователях PostgreSQL, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../managed-postgresql/concepts/index.md) PostgreSQL и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-postgresql/concepts/maintenance.md) кластеров PostgreSQL;
* просматривать информацию о [хостах](../managed-postgresql/concepts/instance-types.md) кластеров PostgreSQL;
* просматривать информацию о базах данных PostgreSQL;
* просматривать информацию о [пользователях](../managed-postgresql/concepts/roles.md) PostgreSQL;
* просматривать информацию о [резервных копиях](../managed-postgresql/concepts/backup.md) кластеров PostgreSQL;
* просматривать информацию об алертах PostgreSQL;
* просматривать логи работы кластеров PostgreSQL;
* просматривать информацию о результатах диагностики производительности кластеров PostgreSQL;
* просматривать информацию о [квотах](../managed-postgresql/concepts/limits.md#mpg-quotas) сервиса Managed Service for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for PostgreSQL.

Включает разрешения, предоставляемые ролями `managed-postgresql.auditor` и `managed-postgresql.maintenanceTask.viewer`.

#### managed-postgresql.restorer {#managed-postgresql-restorer}

Роль `managed-postgresql.restorer` позволяет восстанавливать кластеры PostgreSQL из резервных копий, просматривать информацию о кластерах, хостах, базах данных и пользователях PostgreSQL, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о резервных копиях [кластеров PostgreSQL](../managed-postgresql/concepts/index.md) и восстанавливать кластеры из [резервных копий](../managed-postgresql/concepts/backup.md);
* просматривать информацию о кластерах PostgreSQL и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-postgresql/concepts/maintenance.md) кластеров PostgreSQL;
* просматривать информацию о [хостах](../managed-postgresql/concepts/instance-types.md) кластеров PostgreSQL;
* просматривать информацию о базах данных PostgreSQL;
* просматривать информацию о [пользователях](../managed-postgresql/concepts/roles.md) PostgreSQL;
* просматривать информацию об алертах PostgreSQL;
* просматривать логи работы кластеров PostgreSQL;
* просматривать информацию о результатах диагностики производительности кластеров PostgreSQL;
* просматривать информацию о [квотах](../managed-postgresql/concepts/limits.md#mpg-quotas) сервиса Managed Service for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-postgresql.viewer`.

#### managed-postgresql.user {#managed-postgresql-user}

Роль `managed-postgresql.user` позволяет использовать [кластеры PostgreSQL](../managed-postgresql/concepts/index.md).

#### managed-postgresql.switcher {#managed-postgresql-switcher}

Роль `managed-postgresql.switcher` позволяет переназначать хост-мастер в кластерах PostgreSQL, просматривать информацию о кластерах, хостах, базах данных и пользователях PostgreSQL, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* переназначать хост-мастер в [кластерах PostgreSQL](../managed-postgresql/concepts/index.md);
* просматривать информацию о кластерах PostgreSQL и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-postgresql/concepts/maintenance.md) кластеров PostgreSQL;
* просматривать информацию о [хостах](../managed-postgresql/concepts/instance-types.md) кластеров PostgreSQL;
* просматривать информацию о базах данных PostgreSQL;
* просматривать информацию о [пользователях](../managed-postgresql/concepts/roles.md) PostgreSQL;
* просматривать информацию о [резервных копиях](../managed-postgresql/concepts/backup.md) кластеров PostgreSQL;
* просматривать информацию об алертах PostgreSQL;
* просматривать логи работы кластеров PostgreSQL;
* просматривать информацию о результатах диагностики производительности кластеров PostgreSQL;
* просматривать информацию о [квотах](../managed-postgresql/concepts/limits.md#mpg-quotas) сервиса Managed Service for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-postgresql.viewer`.

#### managed-postgresql.operator {#managed-postgresql-operator}

Роль `managed-postgresql.operator` позволяет запускать и останавливать кластеры PostgreSQL, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах PostgreSQL](../managed-postgresql/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры PostgreSQL](../managed-postgresql/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../managed-postgresql/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../managed-postgresql/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../managed-postgresql/concepts/backup.md) кластеров;
* просматривать информацию о [базах данных](../managed-postgresql/operations/databases.md#list-db);
* просматривать информацию об алертах;
* просматривать результаты [диагностики производительности](../managed-postgresql/operations/performance-diagnostics.md);
* [переключать мастер-хост](../managed-postgresql/operations/update.md#start-manual-failover);
* просматривать информацию о [квотах](../managed-postgresql/concepts/limits.md) и [операциях с кластерами](../managed-postgresql/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-postgresql.maintenanceTask.editor`.

#### managed-postgresql.editor {#managed-postgresql-editor}

Роль `managed-postgresql.editor` позволяет управлять кластерами PostgreSQL.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../managed-postgresql/concepts/index.md) PostgreSQL, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам PostgreSQL;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-postgresql/concepts/maintenance.md) кластеров PostgreSQL и изменять такие задания;
* просматривать информацию о [хостах](../managed-postgresql/concepts/instance-types.md) кластеров PostgreSQL, а также создавать, изменять и удалять их;
* переназначать хост-мастер в кластерах PostgreSQL;
* просматривать информацию о базах данных PostgreSQL, а также создавать, изменять и удалять их;
* просматривать информацию о [пользователях](../managed-postgresql/concepts/roles.md) PostgreSQL, а также создавать, изменять и удалять их;
* просматривать информацию о [резервных копиях](../managed-postgresql/concepts/backup.md) кластеров PostgreSQL, создавать и удалять резервные копии, а также восстанавливать кластеры из резервных копий;
* просматривать информацию об алертах PostgreSQL, а также создавать, изменять и удалять их;
* просматривать логи работы кластеров PostgreSQL;
* просматривать информацию о результатах диагностики производительности кластеров PostgreSQL;
* просматривать информацию о [квотах](../managed-postgresql/concepts/limits.md#mpg-quotas) сервиса Managed Service for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for PostgreSQL.

Включает разрешения, предоставляемые ролями `managed-postgresql.viewer`, `managed-postgresql.restorer`, `managed-postgresql.user`, `managed-postgresql.switcher` и `managed-postgresql.maintenanceTask.editor`.

Для создания кластеров PostgreSQL дополнительно необходима роль `vpc.user`.

#### managed-postgresql.admin {#managed-postgresql-admin}

Роль `managed-postgresql.admin` позволяет управлять кластерами PostgreSQL и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам PostgreSQL](../managed-postgresql/concepts/index.md) и изменять такие права доступа;
* просматривать информацию о кластерах PostgreSQL, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-postgresql/concepts/maintenance.md) кластеров PostgreSQL и изменять такие задания;
* просматривать информацию о [хостах](../managed-postgresql/concepts/instance-types.md) кластеров PostgreSQL, а также создавать, изменять и удалять их;
* переназначать хост-мастер в кластерах PostgreSQL;
* просматривать информацию о базах данных PostgreSQL, а также создавать, изменять и удалять их;
* просматривать информацию о [пользователях](../managed-postgresql/concepts/roles.md) PostgreSQL, а также создавать, изменять и удалять их;
* просматривать информацию о [резервных копиях](../managed-postgresql/concepts/backup.md) кластеров PostgreSQL, создавать и удалять резервные копии, а также восстанавливать кластеры из резервных копий;
* просматривать информацию об алертах PostgreSQL, а также создавать, изменять и удалять их;
* просматривать логи работы кластеров PostgreSQL;
* просматривать информацию о результатах диагностики производительности кластеров PostgreSQL;
* просматривать информацию о [квотах](../managed-postgresql/concepts/limits.md#mpg-quotas) сервиса Managed Service for PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-postgresql.editor`.

Для создания кластеров PostgreSQL дополнительно необходима роль `vpc.user`.

#### managed-postgresql.maintenanceTask.viewer {#managed-postgresql-maintenanceTask-viewer}

Роль `managed-postgresql.maintenanceTask.viewer` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-postgresql/concepts/maintenance.md) кластеров PostgreSQL, а также о таких [кластерах](../managed-postgresql/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-postgresql/concepts/instance-types.md) и [резервных копиях](../managed-postgresql/concepts/backup.md), о [квотах](../managed-postgresql/concepts/limits.md#mpg-quotas) и операциях с ресурсами сервиса Managed Service for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-postgresql.auditor`.

#### managed-postgresql.maintenanceTask.editor {#managed-postgresql-maintenanceTask-editor}

Роль `managed-postgresql.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-postgresql/concepts/maintenance.md) кластеров PostgreSQL и изменять такие задания, просматривать информацию о [кластерах PostgreSQL](../managed-postgresql/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-postgresql/concepts/instance-types.md) и [резервных копиях](../managed-postgresql/concepts/backup.md) кластеров, а также о [квотах](../managed-postgresql/concepts/limits.md#mpg-quotas) и операциях с ресурсами сервиса Managed Service for PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-postgresql.maintenanceTask.viewer`.

Подробнее в [Управление доступом в Managed Service for PostgreSQL](../managed-postgresql/security/index.md).


## Yandex Managed Service for Sharded PostgreSQL {#mspqr-roles}

#### managed-spqr.auditor {#managed-spqr-auditor}

Роль `managed-spqr.auditor` позволяет просматривать информацию о [хостах](../managed-spqr/concepts/instance-types.md) и [кластерах](../managed-spqr/concepts/index.md) Sharded PostgreSQL, назначенных [правах доступа](concepts/access-control/index.md) к кластерам, а также о [квотах](../managed-spqr/concepts/limits.md#mspqr-quotas) и операциях с ресурсами сервиса Managed Service for Sharded PostgreSQL.

#### managed-spqr.viewer {#managed-spqr-viewer}

Роль `managed-spqr.viewer` позволяет просматривать информацию о кластерах, хостах, базах данных и пользователях в кластерах Sharded PostgreSQL, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../managed-spqr/concepts/index.md) Sharded PostgreSQL и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на техническое обслуживание кластеров Sharded PostgreSQL;
* просматривать информацию о [хостах](../managed-spqr/concepts/instance-types.md) кластеров Sharded PostgreSQL;
* просматривать информацию о базах данных в кластерах Sharded PostgreSQL;
* просматривать информацию о пользователях в кластерах Sharded PostgreSQL;
* просматривать информацию о резервных копиях кластеров Sharded PostgreSQL;
* просматривать логи работы кластеров Sharded PostgreSQL;
* просматривать информацию о [квотах](../managed-spqr/concepts/limits.md#mspqr-quotas) сервиса Managed Service for Sharded PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for Sharded PostgreSQL.

Включает разрешения, предоставляемые ролями `managed-spqr.auditor` и `managed-spqr.maintenanceTask.viewer`.

#### managed-spqr.restorer {#managed-spqr-restorer}

Роль `managed-spqr.restorer` позволяет восстанавливать кластеры Sharded PostgreSQL из резервных копий, а также просматривать информацию о кластерах, хостах, базах данных и пользователях в кластерах Sharded PostgreSQL, логи работы кластеров, данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о резервных копиях [кластеров](../managed-spqr/concepts/index.md) Sharded PostgreSQL, а также восстанавливать кластеры из резервных копий;
* просматривать информацию о кластерах Sharded PostgreSQL и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на техническое обслуживание кластеров Sharded PostgreSQL;
* просматривать информацию о [хостах](../managed-spqr/concepts/instance-types.md) кластеров Sharded PostgreSQL;
* просматривать информацию о базах данных в кластерах Sharded PostgreSQL;
* просматривать информацию о пользователях в кластерах Sharded PostgreSQL;
* просматривать логи работы кластеров Sharded PostgreSQL;
* просматривать информацию о [квотах](../managed-spqr/concepts/limits.md#mspqr-quotas) сервиса Managed Service for Sharded PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for Sharded PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-spqr.viewer`.

#### managed-spqr.operator {#managed-spqr-operator}

Роль `managed-spqr.operator` позволяет запускать и останавливать кластеры Sharded PostgreSQL, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Sharded PostgreSQL](../managed-spqr/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* запускать и останавливать кластеры Sharded PostgreSQL;
* просматривать и изменять задания на [техническое обслуживание](../managed-spqr/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../managed-spqr/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../managed-spqr/concepts/backup.md) кластеров;
* просматривать информацию о [базах данных](../managed-spqr/operations/databases.md#list-db);
* просматривать информацию о [квотах](../managed-spqr/concepts/limits.md) и [операциях с кластерами](../managed-spqr/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-spqr.maintenanceTask.editor`.

#### managed-spqr.editor {#managed-spqr-editor}

Роль `managed-spqr.editor` позволяет управлять кластерами Sharded PostgreSQL.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../managed-spqr/concepts/index.md) Sharded PostgreSQL и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, изменять, удалять, запускать и останавливать кластеры Sharded PostgreSQL;
* просматривать информацию о заданиях на техническое обслуживание кластеров Sharded PostgreSQL и изменять такие задания;
* просматривать информацию о [хостах](../managed-spqr/concepts/instance-types.md) кластеров Sharded PostgreSQL, а также создавать, изменять и удалять такие хосты;
* просматривать информацию о базах данных в кластерах Sharded PostgreSQL, а также создавать, изменять и удалять такие базы данных;
* просматривать информацию о пользователях в кластерах Sharded PostgreSQL, а также создавать, изменять и удалять таких пользователей;
* просматривать информацию о резервных копиях кластеров Sharded PostgreSQL, создавать и удалять резервные копии, а также восстанавливать кластеры из резервных копий;
* просматривать логи работы кластеров Sharded PostgreSQL;
* просматривать информацию о [квотах](../managed-spqr/concepts/limits.md#mspqr-quotas) сервиса Managed Service for Sharded PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for Sharded PostgreSQL.

Включает разрешения, предоставляемые ролями `managed-spqr.viewer`, `managed-spqr.restorer` и `managed-spqr.maintenanceTask.editor`.

#### managed-spqr.admin {#managed-spqr-admin}

Роль `managed-spqr.admin` позволяет управлять кластерами Sharded PostgreSQL и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам Sharded PostgreSQL](../managed-spqr/concepts/index.md) и изменять такие права доступа;
* просматривать информацию о кластерах Sharded PostgreSQL, а также создавать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о заданиях на техническое обслуживание кластеров Sharded PostgreSQL и изменять такие задания;
* просматривать информацию о [хостах](../managed-spqr/concepts/instance-types.md) кластеров Sharded PostgreSQL, а также создавать, изменять и удалять такие хосты;
* просматривать информацию о базах данных в кластерах Sharded PostgreSQL, а также создавать, изменять и удалять такие базы данных;
* просматривать информацию о пользователях в кластерах Sharded PostgreSQL, а также создавать, изменять и удалять таких пользователей;
* просматривать информацию о резервных копиях кластеров Sharded PostgreSQL, создавать и удалять резервные копии, а также восстанавливать кластеры из резервных копий;
* просматривать логи работы кластеров Sharded PostgreSQL;
* просматривать информацию о [квотах](../managed-spqr/concepts/limits.md#mspqr-quotas) сервиса Managed Service for Sharded PostgreSQL;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for Sharded PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-spqr.editor`.

#### managed-spqr.maintenanceTask.viewer {#managed-spqr-maintenanceTask-viewer}

Роль `managed-spqr.maintenanceTask.viewer` позволяет просматривать информацию о заданиях на техническое обслуживание кластеров Sharded PostgreSQL, а также о таких [кластерах](../managed-spqr/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-spqr/concepts/instance-types.md) кластеров, [квотах](../managed-spqr/concepts/limits.md#mspqr-quotas) и операциях с ресурсами сервиса Managed Service for Sharded PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-spqr.auditor`.

#### managed-spqr.maintenanceTask.editor {#managed-spqr-maintenanceTask-editor}

Роль `managed-spqr.maintenanceTask.editor` позволяет просматривать информацию о заданиях на техническое обслуживание [кластеров Sharded PostgreSQL](../managed-spqr/concepts/index.md) и изменять такие задания, просматривать информацию о кластерах Sharded PostgreSQL и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [хостах](../managed-spqr/concepts/instance-types.md) кластеров, [квотах](../managed-spqr/concepts/limits.md#mspqr-quotas) и операциях с ресурсами сервиса Managed Service for Sharded PostgreSQL.

Включает разрешения, предоставляемые ролью `managed-spqr.maintenanceTask.viewer`.

Подробнее в [Управление доступом в Managed Service for Sharded PostgreSQL](../managed-spqr/security.md).


## Yandex Managed Service for Valkey™ {#mrd-roles}

#### managed-redis.clusters.connector {#managed-redis-clusters-connector}

Роль устарела (Deprecated). Используйте роль `managed-valkey.clusters.connector`.

Роль `managed-redis.clusters.connector` позволяет [пользователям](concepts/users/accounts.md) Yandex Cloud подключаться к базам данных в [кластерах Valkey™](../managed-valkey/concepts/index.md) с помощью механизмов сервиса [Yandex Identity and Access Management](index.md).

#### managed-redis.auditor {#managed-redis-auditor}

Роль устарела (Deprecated). Используйте роль `managed-valkey.auditor`.

Роль `managed-redis.auditor` позволяет просматривать информацию о [кластерах](../managed-valkey/concepts/index.md) Valkey™ и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-valkey/concepts/instance-types.md) и [резервных копиях](../managed-valkey/concepts/backup.md) кластеров, а также о [квотах](../managed-valkey/concepts/limits.md#mrd-quotas) и операциях с ресурсами сервиса Yandex Managed Service for Valkey™.

#### managed-redis.viewer {#managed-redis-viewer}

Роль устарела (Deprecated). Используйте роль `managed-valkey.viewer`.

Роль `managed-redis.viewer` позволяет просматривать информацию о хостах и кластерах Valkey™, логи их работы, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../managed-valkey/concepts/index.md) Valkey™ и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-valkey/concepts/maintenance.md) кластеров Valkey™;
* просматривать информацию о [хостах](../managed-valkey/concepts/instance-types.md) кластеров Valkey™;
* просматривать информацию о [шардах](../managed-valkey/concepts/sharding.md) кластеров Valkey™;
* просматривать [информацию](../managed-valkey/operations/user-list.md) о пользователях Valkey™;
* просматривать информацию о [резервных копиях](../managed-valkey/concepts/backup.md) кластеров Valkey™;
* просматривать информацию об алертах Valkey™;
* просматривать логи работы кластеров Valkey™;
* просматривать информацию о [квотах](../managed-valkey/concepts/limits.md#mrd-quotas) сервиса Yandex Managed Service for Valkey™;
* просматривать информацию об операциях с ресурсами сервиса Yandex Managed Service for Valkey™.

Включает разрешения, предоставляемые ролями `managed-redis.auditor` и `managed-redis.maintenanceTask.viewer`.

#### managed-redis.restorer {#managed-redis-restorer}

Роль устарела (Deprecated). Используйте роль `managed-valkey.restorer`.

Роль `managed-redis.restorer` позволяет восстанавливать кластеры Valkey™ из резервных копий, а также просматривать информацию о хостах и кластерах Valkey™, логи их работы, данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о [резервных копиях](../managed-valkey/concepts/backup.md) кластеров Valkey™, а также восстанавливать [кластеры](../managed-valkey/concepts/index.md) из резервных копий;
* просматривать информацию о кластерах Valkey™ и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-valkey/concepts/maintenance.md) кластеров Valkey™;
* просматривать информацию о [хостах](../managed-valkey/concepts/instance-types.md) кластеров Valkey™;
* просматривать информацию о [шардах](../managed-valkey/concepts/sharding.md) кластеров Valkey™;
* просматривать [информацию](../managed-valkey/operations/user-list.md) о пользователях Valkey™;
* просматривать информацию об алертах Valkey™;
* просматривать логи работы кластеров Valkey™;
* просматривать информацию о [квотах](../managed-valkey/concepts/limits.md#mrd-quotas) сервиса Yandex Managed Service for Valkey™;
* просматривать информацию об операциях с ресурсами сервиса Yandex Managed Service for Valkey™.

Включает разрешения, предоставляемые ролью `managed-redis.viewer`.

#### managed-redis.user {#managed-redis-user}

Роль устарела (Deprecated). Используйте роль `managed-valkey.user`.

Роль `managed-redis.user` позволяет использовать [кластеры Valkey™](../managed-valkey/concepts/index.md).

#### managed-redis.switcher {#managed-redis-switcher}

Роль устарела (Deprecated). Используйте роль `managed-valkey.switcher`.

Роль `managed-redis.switcher` позволяет переназначать хост-мастер в кластерах Valkey™, просматривать информацию о хостах и кластерах Valkey™, логи их работы, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* переназначать хост-мастер в [кластерах Valkey™](../managed-valkey/concepts/index.md);
* просматривать информацию о кластерах Valkey™ и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-valkey/concepts/maintenance.md) кластеров Valkey™;
* просматривать информацию о [хостах](../managed-valkey/concepts/instance-types.md) кластеров Valkey™;
* просматривать информацию о [шардах](../managed-valkey/concepts/sharding.md) кластеров Valkey™;
* просматривать [информацию](../managed-valkey/operations/user-list.md) о пользователях Valkey™;
* просматривать информацию о [резервных копиях](../managed-valkey/concepts/backup.md) кластеров Valkey™;
* просматривать информацию об алертах Valkey™;
* просматривать логи работы кластеров Valkey™;
* просматривать информацию о [квотах](../managed-valkey/concepts/limits.md#mrd-quotas) сервиса Yandex Managed Service for Valkey™;
* просматривать информацию об операциях с ресурсами сервиса Yandex Managed Service for Valkey™.

Включает разрешения, предоставляемые ролью `managed-redis.viewer`.

#### managed-redis.operator {#managed-redis-operator}

Роль устарела (Deprecated). Используйте роль `managed-valkey.operator`.

Роль `managed-redis.operator` позволяет запускать и останавливать кластеры Valkey™, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Valkey™](../managed-valkey/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры Valkey™](../managed-valkey/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../managed-valkey/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../managed-valkey/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../managed-valkey/concepts/backup.md) кластеров;
* просматривать информацию о [шардах](../managed-valkey/concepts/sharding.md);
* просматривать информацию об алертах;
* [переключать мастер-хост](../managed-valkey/operations/failover.md);
* просматривать информацию о [квотах](../managed-valkey/concepts/limits.md) и [операциях с кластерами](../managed-valkey/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-redis.maintenanceTask.editor`.

#### managed-redis.editor {#managed-redis-editor}

Роль устарела (Deprecated). Используйте роль `managed-valkey.editor`.

Роль `managed-redis.editor` позволяет управлять кластерами Valkey™.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах](../managed-valkey/concepts/index.md) Valkey™, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Valkey™;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-valkey/concepts/maintenance.md) кластеров Valkey™ и изменять такие задания;
* просматривать информацию о [хостах](../managed-valkey/concepts/instance-types.md) кластеров Valkey™, а также создавать, изменять и удалять их;
* переназначать хост-мастер в кластерах Valkey™;
* просматривать информацию о [шардах](../managed-valkey/concepts/sharding.md) кластеров Valkey™, а также создавать и удалять их;
* просматривать [информацию](../managed-valkey/operations/user-list.md) о пользователях Valkey™, а также создавать, изменять и удалять таких пользователей;
* просматривать информацию о [резервных копиях](../managed-valkey/concepts/backup.md) кластеров Valkey™, создавать резервные копии и восстанавливать кластеры из резервных копий;
* просматривать информацию об алертах Valkey™, а также создавать, изменять и удалять их;
* просматривать логи работы кластеров Valkey™;
* просматривать информацию о [квотах](../managed-valkey/concepts/limits.md#mrd-quotas) сервиса Yandex Managed Service for Valkey™;
* просматривать информацию об операциях с ресурсами сервиса Yandex Managed Service for Valkey™.

Включает разрешения, предоставляемые ролями `managed-redis.viewer`, `managed-redis.restorer`, `managed-redis.user`, `managed-redis.switcher` и `managed-redis.maintenanceTask.editor`.

Для создания кластеров Valkey™ дополнительно необходима роль `vpc.user`.

#### managed-redis.admin {#managed-redis-admin}

Роль устарела (Deprecated). Используйте роль `managed-valkey.admin`.

Роль `managed-redis.admin` позволяет управлять кластерами Valkey™ и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам](../managed-valkey/concepts/index.md) Valkey™ и изменять такие права доступа;
* просматривать информацию о кластерах Valkey™, а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-valkey/concepts/maintenance.md) кластеров Valkey™ и изменять такие задания;
* просматривать информацию о [хостах](../managed-valkey/concepts/instance-types.md) кластеров Valkey™, а также создавать, изменять и удалять их;
* переназначать хост-мастер в кластерах Valkey™;
* просматривать информацию о [шардах](../managed-valkey/concepts/sharding.md) кластеров Valkey™, а также создавать и удалять их;
* просматривать [информацию](../managed-valkey/operations/user-list.md) о пользователях Valkey™, а также создавать, изменять и удалять таких пользователей;
* просматривать информацию о [резервных копиях](../managed-valkey/concepts/backup.md) кластеров Valkey™, создавать резервные копии и восстанавливать кластеры из резервных копий;
* просматривать информацию об алертах Valkey™, а также создавать, изменять и удалять их;
* просматривать логи работы кластеров Valkey™;
* просматривать информацию о [квотах](../managed-valkey/concepts/limits.md#mrd-quotas) сервиса Yandex Managed Service for Valkey™;
* просматривать информацию об операциях с ресурсами сервиса Yandex Managed Service for Valkey™.

Включает разрешения, предоставляемые ролью `managed-redis.editor`.

Для создания кластеров Valkey™ дополнительно необходима роль `vpc.user`.

#### managed-redis.maintenanceTask.viewer {#managed-redis-maintenanceTask-viewer}

Роль устарела (Deprecated). Используйте роль `managed-valkey.maintenanceTask.viewer`.

Роль `managed-redis.maintenanceTask.viewer` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-valkey/concepts/maintenance.md) кластеров Valkey™, а также о таких [кластерах](../managed-valkey/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-valkey/concepts/instance-types.md) и [резервных копиях](../managed-valkey/concepts/backup.md) кластеров, о [квотах](../managed-valkey/concepts/limits.md#mrd-quotas) и операциях с ресурсами сервиса Yandex Managed Service for Valkey™.

Включает разрешения, предоставляемые ролью `managed-redis.auditor`.

#### managed-redis.maintenanceTask.editor {#managed-redis-maintenanceTask-editor}

Роль устарела (Deprecated). Используйте роль `managed-valkey.maintenanceTask.editor`.

Роль `managed-redis.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-valkey/concepts/maintenance.md) кластеров Valkey™ и изменять такие задания, просматривать информацию о [кластерах](../managed-valkey/concepts/index.md) Valkey™ и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../managed-valkey/concepts/instance-types.md) и [резервных копиях](../managed-valkey/concepts/backup.md) кластеров, а также о [квотах](../managed-valkey/concepts/limits.md#mrd-quotas) и операциях с ресурсами сервиса Yandex Managed Service for Valkey™.

Включает разрешения, предоставляемые ролью `managed-redis.maintenanceTask.viewer`.

Подробнее в [Управление доступом в Yandex Managed Service for Valkey™](../managed-valkey/security/index.md).


## Yandex Managed Service for SQL Server {#mms-roles}

#### managed-sqlserver.auditor {#managed-sqlserver-auditor}

Роль `managed-sqlserver.auditor` позволяет просматривать информацию кластерах, хостах, пользователях, базах данных, резервных копиях кластеров SQL Server, а также о квотах и операциях с ресурсами сервиса Managed Service for SQL Server.

#### managed-sqlserver.viewer {#managed-sqlserver-viewer}

Роль `managed-sqlserver.viewer` позволяет просматривать логи кластеров SQL Server, а также информацию о кластерах, хостах, пользователях, базах данных и резервных копиях БД SQL Server.

Пользователи с этой ролью могут:
* просматривать информацию о кластерах SQL Server;
* просматривать информацию о хостах кластеров SQL Server;
* просматривать информацию о пользователях SQL Server;
* просматривать информацию о базах данных SQL Server;
* просматривать информацию о резервных копиях кластеров SQL Server;
* просматривать логи кластеров SQL Server;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for SQL Server;
* просматривать информацию о квотах сервиса Managed Service for SQL Server.

Включает разрешения, предоставляемые ролью `managed-sqlserver.auditor`.

#### managed-sqlserver.restorer {#managed-sqlserver-restorer}

Роль `managed-sqlserver.restorer` позволяет восстанавливать кластеры SQL Server из резервных копий, а также просматривать логи кластеров SQL Server, информацию о кластерах, хостах, пользователях, базах данных и резервных копиях кластеров SQL Server.

Пользователи с этой ролью могут:
* восстанавливать кластеры SQL Server из резервных копий;
* просматривать информацию о кластерах SQL Server;
* просматривать информацию о хостах кластеров SQL Server;
* просматривать информацию о пользователях SQL Server;
* просматривать информацию о базах данных SQL Server;
* просматривать информацию о резервных копиях баз данных SQL Server;
* просматривать логи кластеров SQL Server;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for SQL Server;
* просматривать информацию о квотах сервиса Managed Service for SQL Server.

Включает разрешения, предоставляемые ролью `managed-sqlserver.viewer`.

#### managed-sqlserver.editor {#managed-sqlserver-editor}

Роль `managed-sqlserver.editor` позволяет управлять кластерами, хостами, пользователями и базами данных SQL Server, создавать резервные копии кластеров и восстанавливать кластеры из резервных копий, а также просматривать логи кластеров SQL Server.

Пользователи с этой ролью могут:
* просматривать информацию о кластерах SQL Server, а также использовать такие кластеры, создавать, запускать, останавливать, изменять и удалять их;
* просматривать информацию о хостах кластеров SQL Server, а также создавать, изменять и удалять такие хосты;
* просматривать информацию о пользователях SQL Server, а также создавать, изменять и удалять их;
* просматривать информацию о базах данных SQL Server, а также создавать, изменять и удалять их;
* просматривать информацию о резервных копиях кластеров SQL Server, создавать резервные копии и восстанавливать кластеры из резервных копий;
* просматривать логи кластеров SQL Server;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for SQL Server;
* просматривать информацию о квотах сервиса Managed Service for SQL Server.

Включает разрешения, предоставляемые ролями `managed-sqlserver.viewer` и `managed-sqlserver.restorer`.

#### managed-sqlserver.admin {#managed-sqlserver-admin}

Роль `managed-sqlserver.admin` позволяет управлять кластерами, хостами, пользователями и базами данных SQL Server, создавать резервные копии кластеров и восстанавливать кластеры из резервных копий, а также просматривать логи кластеров SQL Server.

Пользователи с этой ролью могут:
* просматривать информацию о кластерах SQL Server, а также использовать такие кластеры, создавать, запускать, останавливать, изменять и удалять их;
* просматривать информацию о хостах кластеров SQL Server, а также создавать, изменять и удалять такие хосты;
* просматривать информацию о пользователях SQL Server, а также создавать, изменять и удалять их;
* просматривать информацию о базах данных SQL Server, а также создавать, изменять и удалять их;
* просматривать информацию о резервных копиях кластеров SQL Server, создавать резервные копии, а также восстанавливать кластеры из резервных копий;
* просматривать логи кластеров SQL Server;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for SQL Server;
* просматривать информацию о квотах сервиса Managed Service for SQL Server.

Включает разрешения, предоставляемые ролью `managed-sqlserver.editor`.


## Yandex Managed Service for Trino {#mtr-roles}

#### managed-trino.auditor {#managed-trino-auditor}

Роль `managed-trino.auditor` позволяет просматривать информацию о [кластерах Trino](../managed-trino/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-trino/concepts/limits.md#quotas) сервиса Managed Service for Trino.

#### managed-trino.viewer {#managed-trino-viewer}

Роль `managed-trino.viewer` позволяет просматривать информацию о кластерах Trino и квотах сервиса Managed Service for Trino.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Trino](../managed-trino/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-trino/concepts/maintenance.md) кластеров Trino;
* просматривать информацию о [квотах](../managed-trino/concepts/limits.md#quotas) сервиса Managed Service for Trino.

Включает разрешения, предоставляемые ролями `managed-trino.auditor` и `managed-trino.maintenanceTask.viewer`.

#### managed-trino.user {#managed-trino-user}

Роль `managed-trino.user` позволяет выполнять базовые операции с кластерами Trino.

Пользователи с этой ролью могут:
* использовать веб-интерфейс Trino;
* отправлять запросы к API Trino;
* просматривать информацию о [кластерах Trino](../managed-trino/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-trino/concepts/maintenance.md) кластеров Trino;
* просматривать информацию о [квотах](../managed-trino/concepts/limits.md#quotas) сервиса Managed Service for Trino.

Включает разрешения, предоставляемые ролью `managed-trino.viewer`.


#### managed-trino.operator {#managed-trino-operator}

Роль `managed-trino.operator` позволяет запускать и останавливать кластеры Trino, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Trino](../managed-trino/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* запускать и останавливать кластеры Trino;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-trino/concepts/maintenance.md) кластеров Trino и изменять такие задания;
* просматривать информацию о [квотах](../managed-trino/concepts/limits.md#quotas) сервиса Managed Service for Trino;
* просматривать информацию об окружениях и шлюзах Trino, если эти ресурсы входят в область действия роли.

Включает разрешения, предоставляемые ролью `managed-trino.maintenanceTask.editor`.

Роль не предоставляет разрешений на создание, изменение и удаление кластеров, изменение прав доступа к ним, выполнение запросов к API Trino и использование веб-интерфейса Trino.

Роль можно назначить на отдельный кластер, каталог, облако или организацию. При назначении роли на кластер разрешения действуют в пределах этого кластера.


#### managed-trino.editor {#managed-trino-editor}

Роль `managed-trino.editor` позволяет управлять кластерами Trino.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Trino](../managed-trino/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, изменять, запускать, останавливать и удалять кластеры Trino;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-trino/concepts/maintenance.md) кластеров Trino и изменять такие задания;
* использовать веб-интерфейс Trino;
* отправлять запросы к API Trino;
* просматривать информацию о [квотах](../managed-trino/concepts/limits.md#quotas) сервиса Managed Service for Trino.

Включает разрешения, предоставляемые ролями `managed-trino.user` и `managed-trino.operator`.

Для создания кластеров Trino дополнительно необходима роль `vpc.user`.

#### managed-trino.admin {#managed-trino-admin}

Роль `managed-trino.admin` позволяет управлять кластерами Trino и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам Trino](../managed-trino/concepts/index.md) и изменять такие права доступа;
* просматривать информацию о кластерах Trino, а также создавать, изменять, запускать, останавливать и удалять их;
* просматривать информацию о заданиях на [техническое обслуживание](../managed-trino/concepts/maintenance.md) кластеров Trino и изменять такие задания;
* использовать веб-интерфейс Trino;
* отправлять запросы к API Trino;
* просматривать информацию о [квотах](../managed-trino/concepts/limits.md#quotas) сервиса Managed Service for Trino.

Включает разрешения, предоставляемые ролью `managed-trino.editor`.

Для создания кластеров Trino дополнительно необходима роль `vpc.user`.

#### managed-trino.maintenanceTask.viewer {#managed-trino-maintenanceTask-viewer}

Роль `managed-trino.maintenanceTask.viewer` позволяет просматривать информацию о [кластерах Trino](../managed-trino/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о заданиях на [техническое обслуживание](../managed-trino/concepts/maintenance.md) таких кластеров и [квотах](../managed-trino/concepts/limits.md#quotas) сервиса Managed Service for Trino.

Включает разрешения, предоставляемые ролью `managed-trino.auditor`.

#### managed-trino.maintenanceTask.editor {#managed-trino-maintenanceTask-editor}

Роль `managed-trino.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../managed-trino/concepts/maintenance.md) кластеров Trino и изменять такие задания, просматривать информацию о [кластерах Trino](../managed-trino/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также о [квотах](../managed-trino/concepts/limits.md#quotas) сервиса Managed Service for Trino.

Включает разрешения, предоставляемые ролью `managed-trino.maintenanceTask.viewer`.

#### managed-trino.integrationProvider {#managed-trino-integrationProvider}

Роль `managed-trino.integrationProvider` позволяет кластеру Trino взаимодействовать от имени сервисного аккаунта с пользовательскими ресурсами, необходимыми для работы кластера. Роль назначается сервисному аккаунту, привязанному к кластеру Trino.

Пользователи с этой ролью могут:
* добавлять записи в лог-группы;
* просматривать информацию о лог-группах;
* просматривать информацию о приемниках логов;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к ресурсам сервиса Cloud Logging;
* просматривать информацию о выгрузках логов;
* просматривать информацию о [метриках](../monium/concepts/data-model.md#metric) и их [метках](../monium/concepts/data-model.md#label), а также загружать и выгружать метрики;
* просматривать список [дашбордов](../monium/concepts/visualization/dashboard.md) и [виджетов](../monium/concepts/visualization/widget.md) и информацию о них, а также создавать, изменять и удалять дашборды и виджеты;
* просматривать историю [уведомлений](../monium/concepts/alerting/notification-channel.md);
* просматривать информацию о [квотах](../monium/concepts/limits.md#default-quotas) сервиса Monium;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `logging.writer` и `monitoring.editor`.

Подробнее в [Управление доступом к Managed Service for Trino](../managed-trino/security.md).


## Yandex Managed Service for YTsaurus {#myt-roles}

#### managed-ytsaurus.auditor {#managed-ytsaurus-auditor}

Роль `managed-ytsaurus.auditor` позволяет просматривать информацию о кластерах YTsaurus, а также данные о [квотах](../managed-ytsaurus/concepts/limits.md#quotas) и операциях с ресурсами сервиса Managed Service for YTsaurus.

#### managed-ytsaurus.viewer {#managed-ytsaurus-viewer}

Роль `managed-ytsaurus.viewer` позволяет просматривать информацию о кластерах YTsaurus, [квотах](../managed-ytsaurus/concepts/limits.md#quotas) и операциях с ресурсами сервиса Managed Service for YTsaurus.

Включает разрешения, предоставляемые ролью `managed-ytsaurus.auditor`.

#### managed-ytsaurus.user {#managed-ytsaurus-user}

Роль `managed-ytsaurus.user` позволяет выполнять базовые операции с кластерами YTsaurus.

Пользователи с этой ролью могут:
* использовать веб-интерфейс YTsaurus;
* просматривать информацию о кластерах YTsaurus;
* просматривать информацию о [квотах](../managed-ytsaurus/concepts/limits.md#quotas) сервиса Managed Service for YTsaurus;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for YTsaurus.

Включает разрешения, предоставляемые ролью `managed-ytsaurus.viewer`.

#### managed-ytsaurus.editor {#managed-ytsaurus-editor}

Роль `managed-ytsaurus.editor` позволяет управлять кластерами YTsaurus, а также получать информацию о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о кластерах YTsaurus, а также создавать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о [квотах](../managed-ytsaurus/concepts/limits.md#quotas) сервиса Managed Service for YTsaurus;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for YTsaurus;
* использовать веб-интерфейс YTsaurus.

Включает разрешения, предоставляемые ролью `managed-ytsaurus.user`.

Для создания кластеров YTsaurus дополнительно необходима роль `vpc.user`.

#### managed-ytsaurus.admin {#managed-ytsaurus-admin}

Роль `managed-ytsaurus.admin` позволяет управлять кластерами YTsaurus, а также получать информацию о квотах и операциях с ресурсами сервиса Managed Service for YTsaurus.

Пользователи с этой ролью могут:
* просматривать информацию о кластерах YTsaurus, а также создавать, изменять, запускать, останавливать и удалять их;
* просматривать информацию о [квотах](../managed-ytsaurus/concepts/limits.md#quotas) сервиса Managed Service for YTsaurus;
* просматривать информацию об операциях с ресурсами сервиса Managed Service for YTsaurus;
* использовать веб-интерфейс YTsaurus.

Включает разрешения, предоставляемые ролью `managed-ytsaurus.editor`.

Для создания кластеров YTsaurus дополнительно необходима роль `vpc.user`.

Подробнее в [Управление доступом в Managed Service for YTsaurus](../managed-ytsaurus/security/index.md).


## Yandex Managed Service for YDB {#ydb-roles}

#### ydb.auditor {#ydb-auditor}

Роль `ydb.auditor` позволяет устанавливать соединения c базами данных, просматривать информацию о БД и назначенных правах доступа к ним, а также о схемных объектах и резервных копиях БД.

Пользователи с этой ролью могут:
* устанавливать соединения c [базами данных](../ydb/concepts/resources.md#database);
* просматривать список баз данных и информацию о них, а также о назначенных [правах доступа](concepts/access-control/index.md) к базам данных;
* просматривать информацию о резервных копиях баз данных и назначенных правах доступа к резервным копиям;
* просматривать список схемных объектов БД (таблиц, индексов и каталогов) и информацию о них;
* просматривать информацию о [квотах](../ydb/concepts/limits.md#ydb-quotas) сервиса Managed Service for YDB;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

#### ydb.viewer {#ydb-viewer}

Роль `ydb.viewer` позволяет устанавливать соединения c БД и выполнять запросы на чтение данных, просматривать информацию о БД и назначенных правах доступа к ним, а также о схемных объектах и резервных копиях БД.

Пользователи с этой ролью могут:
* устанавливать соединения c [базами данных](../ydb/concepts/resources.md#database) и выполнять запросы на чтение данных;
* просматривать список баз данных и информацию о них, а также о назначенных [правах доступа](concepts/access-control/index.md) к базам данных;
* просматривать информацию о резервных копиях баз данных и назначенных правах доступа к резервным копиям;
* просматривать список схемных объектов БД (таблиц, индексов и каталогов) и информацию о них;
* просматривать информацию о [квотах](../ydb/concepts/limits.md#ydb-quotas) сервиса Managed Service for YDB;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `ydb.auditor`.

#### ydb.editor {#ydb-editor}

Роль `ydb.editor` позволяет управлять базами данных, схемными объектами и резервными копиями БД, а также выполнять запросы к БД на чтение и запись данных.

Пользователи с этой ролью могут:
* просматривать список [баз данных](../ydb/concepts/resources.md#database) и информацию о них и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также создавать, запускать, останавливать, изменять и удалять базы данных; 
* устанавливать соединения c базами данных и выполнять запросы на чтение и запись данных;
* просматривать информацию о резервных копиях баз данных и назначенных правах доступа к резервным копиям, а также создавать резервные копии, удалять их и восстанавливать базы данных из резервных копий;
* просматривать список схемных объектов БД (таблиц, индексов и каталогов) и информацию о них, а также создавать, изменять и удалять схемные объекты БД;
* просматривать информацию о [квотах](../ydb/concepts/limits.md#ydb-quotas) сервиса Managed Service for YDB;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `ydb.viewer`.

#### ydb.admin {#ydb-admin}

Роль `ydb.admin` позволяет управлять базами данных и доступом к ним, управлять схемными объектами и резервными копиями БД, а также выполнять запросы к БД на чтение и запись данных.

Пользователи с этой ролью могут:
* просматривать список [баз данных](../ydb/concepts/resources.md#database) и информацию о них, а также создавать, запускать, останавливать, изменять и удалять базы данных;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к базам данных и изменять такие права доступа;
* устанавливать соединения c базами данных и выполнять запросы на чтение и запись данных;
* просматривать информацию о резервных копиях баз данных, а также создавать резервные копии, удалять их и восстанавливать базы данных из резервных копий;
* просматривать информацию о назначенных правах доступа к резервным копиям и изменять такие права доступа;
* просматривать список схемных объектов БД (таблиц, индексов и каталогов) и информацию о них, а также создавать, изменять и удалять схемные объекты БД;
* просматривать информацию о [квотах](../ydb/concepts/limits.md#ydb-quotas) сервиса Managed Service for YDB;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `ydb.editor`.

#### ydb.kafkaApi.client {#ydb-kafkaapi-client}

Роль `ydb.kafkaApi.client` позволяет работать с `ydb` по протоколу [Kafka API](https://ydb.tech/docs/ru/reference/kafka-api) с использованием plain-аутентификации через SSL-соединение.

Подробнее в [Управление доступом в Managed Service for YDB](../ydb/security/index.md).


## Yandex StoreDoc {#storedoc-roles}

#### managed-mongodb.clusters.connector {#managed-mongodb-clusters-connector}

Роль устарела (Deprecated). Используйте роль `storedoc.clusters.connector`.

Роль `managed-mongodb.clusters.connector` позволяет [пользователям](concepts/users/accounts.md) Yandex Cloud подключаться к базам данных в [кластерах Yandex StoreDoc](../storedoc/concepts/index.md) с помощью механизмов сервиса [Yandex Identity and Access Management](index.md).

#### managed-mongodb.auditor {#managed-mongodb-auditor}

Роль устарела (Deprecated). Используйте роль `storedoc.auditor`.

Роль `managed-mongodb.auditor` позволяет просматривать информацию о [кластерах Yandex StoreDoc](../storedoc/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../storedoc/concepts/instance-types.md) и [резервных копиях](../storedoc/concepts/backup.md) кластеров, а также о [квотах](../storedoc/concepts/limits.md#mmg-quotas) и операциях с ресурсами сервиса.

#### managed-mongodb.viewer {#managed-mongodb-viewer}

Роль устарела (Deprecated). Используйте роль `storedoc.viewer`.

Роль `managed-mongodb.viewer` позволяет просматривать информацию о кластерах, хостах, шардах, базах данных и пользователях Yandex StoreDoc, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах Yandex StoreDoc](../storedoc/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../storedoc/concepts/maintenance.md) кластеров Yandex StoreDoc;
* просматривать информацию о [хостах](../storedoc/concepts/instance-types.md) кластеров Yandex StoreDoc;
* просматривать информацию о [шардах](../storedoc/concepts/sharding.md) кластеров Yandex StoreDoc;
* просматривать информацию о базах данных Yandex StoreDoc;
* просматривать информацию о [пользователях](../storedoc/concepts/users-and-roles.md) Yandex StoreDoc;
* просматривать информацию о [резервных копиях](../storedoc/concepts/backup.md) кластеров Yandex StoreDoc;
* просматривать информацию об алертах Yandex StoreDoc;
* просматривать [логи](../storedoc/operations/cluster-logs.md) работы кластеров Yandex StoreDoc;
* просматривать информацию о результатах диагностики производительности кластеров Yandex StoreDoc;
* просматривать информацию о [квотах](../storedoc/concepts/limits.md#mmg-quotas) сервиса Yandex StoreDoc;
* просматривать информацию об операциях с ресурсами сервиса Yandex StoreDoc.

Включает разрешения, предоставляемые ролями `managed-mongodb.auditor` и `managed-mongodb.maintenanceTask.viewer`.

#### managed-mongodb.restorer {#managed-mongodb-restorer}

Роль устарела (Deprecated). Используйте роль `storedoc.restorer`.

Роль `managed-mongodb.restorer` позволяет восстанавливать кластеры Yandex StoreDoc из резервных копий, просматривать информацию о кластерах, хостах, шардах, базах данных и пользователях Yandex StoreDoc, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* просматривать информацию о резервных копиях [кластеров Yandex StoreDoc](../storedoc/concepts/index.md) и восстанавливать кластеры из [резервных копий](../storedoc/concepts/backup.md);
* просматривать информацию о кластерах Yandex StoreDoc и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../storedoc/concepts/maintenance.md) кластеров Yandex StoreDoc;
* просматривать информацию о [хостах](../storedoc/concepts/instance-types.md) кластеров Yandex StoreDoc;
* просматривать информацию о [шардах](../storedoc/concepts/sharding.md) кластеров Yandex StoreDoc;
* просматривать информацию о базах данных Yandex StoreDoc;
* просматривать информацию о [пользователях](../storedoc/concepts/users-and-roles.md) Yandex StoreDoc;
* просматривать информацию об алертах Yandex StoreDoc;
* просматривать [логи](../storedoc/operations/cluster-logs.md) работы кластеров Yandex StoreDoc;
* просматривать информацию о результатах диагностики производительности кластеров Yandex StoreDoc;
* просматривать информацию о [квотах](../storedoc/concepts/limits.md#mmg-quotas) сервиса Yandex StoreDoc;
* просматривать информацию об операциях с ресурсами сервиса Yandex StoreDoc.

Включает разрешения, предоставляемые ролью `managed-mongodb.viewer`.

#### managed-mongodb.user {#managed-mongodb-user}

Роль устарела (Deprecated). Используйте роль `storedoc.user`.

Роль `managed-mongodb.user` позволяет использовать [кластеры Yandex StoreDoc](../storedoc/concepts/index.md).

#### managed-mongodb.switcher {#managed-mongodb-switcher}

Роль устарела (Deprecated). Используйте роль `storedoc.switcher`.

Роль `managed-mongodb.switcher` позволяет переназначать хост-мастер в кластерах Yandex StoreDoc, просматривать информацию о кластерах, хостах, шардах, базах данных и пользователях Yandex StoreDoc, логи работы кластеров, а также данные о квотах и операциях с ресурсами сервиса.

Пользователи с этой ролью могут:
* переназначать хост-мастер в [кластерах Yandex StoreDoc](../storedoc/concepts/index.md);
* просматривать информацию о кластерах Yandex StoreDoc и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о заданиях на [техническое обслуживание](../storedoc/concepts/maintenance.md) кластеров Yandex StoreDoc;
* просматривать информацию о [хостах](../storedoc/concepts/instance-types.md) кластеров Yandex StoreDoc;
* просматривать информацию о [шардах](../storedoc/concepts/sharding.md) кластеров Yandex StoreDoc;
* просматривать информацию о базах данных Yandex StoreDoc;
* просматривать информацию о [пользователях](../storedoc/concepts/users-and-roles.md) Yandex StoreDoc;
* просматривать информацию о [резервных копиях](../storedoc/concepts/backup.md) кластеров Yandex StoreDoc;
* просматривать информацию об алертах Yandex StoreDoc;
* просматривать [логи](../storedoc/operations/cluster-logs.md) работы кластеров Yandex StoreDoc;
* просматривать информацию о результатах диагностики производительности кластеров Yandex StoreDoc;
* просматривать информацию о [квотах](../storedoc/concepts/limits.md#mmg-quotas) сервиса Yandex StoreDoc;
* просматривать информацию об операциях с ресурсами сервиса Yandex StoreDoc.

Включает разрешения, предоставляемые ролью `managed-mongodb.viewer`.

#### managed-mongodb.operator {#managed-mongodb-operator}

Роль устарела (Deprecated). Используйте роль `storedoc.operator`.

Роль `managed-mongodb.operator` позволяет запускать и останавливать кластеры Yandex StoreDoc, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах Yandex StoreDoc](../storedoc/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры Yandex StoreDoc](../storedoc/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../storedoc/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../storedoc/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../storedoc/concepts/backup.md) кластеров;
* просматривать информацию о [базах данных](../storedoc/operations/databases.md#list-db);
* просматривать информацию о [шардах](../storedoc/concepts/sharding.md);
* просматривать информацию об алертах;
* [перезапускать хосты](../storedoc/operations/hosts.md#restart) кластеров;
* [переключать мастер-хост](../storedoc/operations/stepdown.md);
* просматривать информацию о [квотах](../storedoc/concepts/limits.md) и [операциях с кластерами](../storedoc/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-mongodb.maintenanceTask.editor`.

#### managed-mongodb.editor {#managed-mongodb-editor}

Роль устарела (Deprecated). Используйте роль `storedoc.editor`.

Роль `managed-mongodb.editor` позволяет управлять кластерами Yandex StoreDoc.

Пользователи с этой ролью могут:
* создавать, использовать, изменять, удалять, запускать и останавливать [кластеры Yandex StoreDoc](../storedoc/concepts/index.md) и просматривать информацию о них;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к кластерам Yandex StoreDoc;
* просматривать информацию о заданиях на [техническое обслуживание](../storedoc/concepts/maintenance.md) кластеров Yandex StoreDoc и изменять такие задания;
* создавать, изменять и удалять [хосты](../storedoc/concepts/instance-types.md) кластеров Yandex StoreDoc и просматривать информацию о них;
* переназначать хост-мастер в кластерах Yandex StoreDoc;
* создавать и удалять [шарды](../storedoc/concepts/sharding.md) кластеров Yandex StoreDoc и просматривать информацию о них;
* создавать и удалять базы данных Yandex StoreDoc и просматривать информацию о них;
* создавать, изменять и удалять [пользователей](../storedoc/concepts/users-and-roles.md) Yandex StoreDoc и просматривать информацию о них;
* создавать [резервные копии](../storedoc/concepts/backup.md) кластеров Yandex StoreDoc, просматривать информацию о резервных копиях, а также восстанавливать кластеры из резервных копий;
* создавать, изменять и удалять алерты Yandex StoreDoc и просматривать информацию о них;
* просматривать логи работы кластеров Yandex StoreDoc;
* просматривать информацию о результатах диагностики производительности кластеров Yandex StoreDoc;
* просматривать информацию о [квотах](../storedoc/concepts/limits.md#mmg-quotas) сервиса Yandex StoreDoc;
* просматривать информацию об операциях с ресурсами сервиса Yandex StoreDoc.

Включает разрешения, предоставляемые ролями `managed-mongodb.viewer`, `managed-mongodb.restorer`, `managed-mongodb.user`, `managed-mongodb.switcher` и `managed-mongodb.maintenanceTask.editor`.

Для создания кластеров Yandex StoreDoc дополнительно необходима роль `vpc.user`.

#### managed-mongodb.admin {#managed-mongodb-admin}

Роль устарела (Deprecated). Используйте роль `storedoc.admin`.

Роль `managed-mongodb.admin` позволяет управлять кластерами Yandex StoreDoc и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [кластерам Yandex StoreDoc](../storedoc/concepts/index.md) и изменять такие права доступа;
* создавать, использовать, изменять, удалять, запускать и останавливать кластеры Yandex StoreDoc и просматривать информацию о них;
* просматривать информацию о заданиях на [техническое обслуживание](../storedoc/concepts/maintenance.md) кластеров Yandex StoreDoc и изменять такие задания;
* создавать, изменять и удалять [хосты](../storedoc/concepts/instance-types.md) кластеров Yandex StoreDoc и просматривать информацию о них;
* переназначать хост-мастер в кластерах Yandex StoreDoc;
* создавать и удалять [шарды](../storedoc/concepts/sharding.md) кластеров Yandex StoreDoc и просматривать информацию о них;
* создавать и удалять базы данных Yandex StoreDoc и просматривать информацию о них;
* создавать, изменять и удалять [пользователей](../storedoc/concepts/users-and-roles.md) Yandex StoreDoc и просматривать информацию о них;
* создавать [резервные копии](../storedoc/concepts/backup.md) кластеров Yandex StoreDoc, просматривать информацию о резервных копиях, а также восстанавливать кластеры из резервных копий;
* создавать, изменять и удалять алерты Yandex StoreDoc и просматривать информацию о них;
* просматривать логи работы кластеров Yandex StoreDoc;
* просматривать информацию о результатах диагностики производительности кластеров Yandex StoreDoc;
* просматривать информацию о [квотах](../storedoc/concepts/limits.md#mmg-quotas) сервиса Yandex StoreDoc;
* просматривать информацию об операциях с ресурсами сервиса Yandex StoreDoc.

Включает разрешения, предоставляемые ролью `managed-mongodb.editor`.

Для создания кластеров Yandex StoreDoc дополнительно необходима роль `vpc.user`.

#### managed-mongodb.maintenanceTask.viewer {#managed-mongodb-maintenanceTask-viewer}

Роль устарела (Deprecated). Используйте роль `storedoc.maintenanceTask.viewer`.

Роль `managed-mongodb.maintenanceTask.viewer` позволяет просматривать информацию о заданиях на [техническое обслуживание](../storedoc/concepts/maintenance.md) кластеров Yandex StoreDoc, а также о таких [кластерах](../storedoc/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../storedoc/concepts/instance-types.md) и [резервных копиях](../storedoc/concepts/backup.md) кластеров, о [квотах](../storedoc/concepts/limits.md#mmg-quotas) и операциях с ресурсами сервиса.

Включает разрешения, предоставляемые ролью `managed-mongodb.auditor`.

#### managed-mongodb.maintenanceTask.editor {#managed-mongodb-maintenanceTask-editor}

Роль устарела (Deprecated). Используйте роль `storedoc.maintenanceTask.editor`.

Роль `managed-mongodb.maintenanceTask.editor` позволяет просматривать информацию о заданиях на [техническое обслуживание](../storedoc/concepts/maintenance.md) кластеров Yandex StoreDoc и изменять такие задания, просматривать информацию о [кластерах Yandex StoreDoc](../storedoc/concepts/index.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, о [хостах](../storedoc/concepts/instance-types.md) и [резервных копиях](../storedoc/concepts/backup.md) кластеров, а также о [квотах](../storedoc/concepts/limits.md#mmg-quotas) и операциях с ресурсами сервиса.

Включает разрешения, предоставляемые ролью `managed-mongodb.maintenanceTask.viewer`.

Подробнее в [Управление доступом в Yandex StoreDoc](../storedoc/security/index.md).


## Yandex Message Queue {#message-queue-roles}

#### ymq.reader {#ymq-reader}

Роль `ymq.reader` дает право читать и удалять [сообщения](../message-queue/concepts/message.md), устанавливать [таймауты видимости](../message-queue/concepts/visibility-timeout.md) для сообщений, а также очищать [очередь](../message-queue/concepts/queue.md) от сообщений. Позволяет получать список очередей и информацию о них.

#### ymq.writer {#ymq-writer}

Роль `ymq.writer` дает права на запись [сообщений](../message-queue/concepts/message.md) в [очереди](../message-queue/concepts/queue.md) и создание новых очередей. Позволяет получать список очередей и информацию о них.

#### ymq.admin {#ymq-admin}

Роль `ymq.admin` включает права ролей `ymq.reader` и `ymq.writer`, а также дает права изменять атрибуты [очередей](../message-queue/concepts/queue.md) и удалять очереди. Позволяет получать список очередей и информацию о них.

Подробнее в [Управление доступом в Message Queue](../message-queue/security/index.md).


## Yandex Monium {#monium-roles}

#### monium.alerts.viewer {#monium-alerts-viewer}

Роль `monium.alerts.viewer` позволяет просматривать список [алертов](../monium/concepts/alerting/alert.md), а также их настройки и историю срабатываний.

#### monium.alerts.editor {#monium-alerts-editor}

Роль `monium.alerts.editor` позволяет просматривать список [алертов](../monium/concepts/alerting/alert.md), их настройки и историю срабатываний, а также создавать, изменять и удалять алерты.

Включает разрешения, предоставляемые ролью `monium.alerts.viewer`.

#### monium.channels.viewer {#monium-channels-viewer}

Роль `monium.channels.viewer` позволяет просматривать список и информацию о [каналах уведомлений](../monium/concepts/alerting/notification-channel.md) для [алертов](../monium/concepts/alerting/alert.md).

#### monium.channels.editor {#monium-channels-editor}

Роль `monium.channels.editor` позволяет просматривать список и информацию о [каналах уведомлений](../monium/concepts/alerting/notification-channel.md) для [алертов](../monium/concepts/alerting/alert.md), а также создавать, изменять и удалять каналы уведомлений.

Включает разрешения, предоставляемые ролью `monium.channels.viewer`.

#### monium.contextLinks.viewer {#monium-contextlinks-viewer}

Роль `monium.contextLinks.viewer` позволяет просматривать настроенные контекстные ссылки на [графиках](../monium/concepts/visualization/widget.md#chart) дашбордов.

#### monium.contextLinks.editor {#monium-contextLinks-editor}

Роль `monium.contextLinks.editor` позволяет просматривать настроенные контекстные ссылки на [графиках](../monium/concepts/visualization/widget.md#chart) дашбордов, а также создавать, изменять и удалять контекстные ссылки.

Включает разрешения, предоставляемые ролью `monium.contextLinks.viewer`.

#### monium.quickLinks.viewer {#monium-quickLinks-viewer}

Роль `monium.quickLinks.viewer` позволяет просматривать список настроенных [быстрых ссылок](../monium/concepts/glossary.md#project-menu) и информацию о них в меню [проекта](../monium/concepts/glossary.md#project).

#### monium.quickLinks.editor {#monium-quickLinks-editor}

Роль `monium.quickLinks.editor` позволяет просматривать список настроенных [быстрых ссылок](../monium/concepts/glossary.md#project-menu) и информацию о них в меню [проекта](../monium/concepts/glossary.md#project), а также создавать, изменять и удалять быстрые ссылки.

Включает разрешения, предоставляемые ролью `monium.quickLinks.viewer`.

#### monium.dashboards.viewer {#monium-dashboards-viewer}

Роль `monium.dashboards.viewer` позволяет просматривать [дашборды](../monium/concepts/visualization/dashboard.md) и их [виджеты](../monium/concepts/visualization/widget.md).

#### monium.dashboards.editor {#monium-dashboards-editor}

Роль `monium.dashboards.editor` позволяет просматривать [дашборды](../monium/concepts/visualization/dashboard.md) и их [виджеты](../monium/concepts/visualization/widget.md), а также создавать, изменять и удалять дашборды.

Включает разрешения, предоставляемые ролью `monium.dashboards.viewer`.

#### monium.escalations.viewer {#monium-escalations-viewer}

Роль `monium.escalations.viewer` позволяет просматривать информацию об уведомлениях и [эскалациях](../monium/concepts/alerting/escalations.md) для [алертов](../monium/concepts/alerting/alert.md).

#### monium.escalations.editor {#monium-escalations-editor}

Роль `monium.escalations.editor` позволяет просматривать информацию об уведомлениях и [эскалациях](../monium/concepts/alerting/escalations.md) для [алертов](../monium/concepts/alerting/alert.md), а также создавать, изменять и удалять эскалации.

Включает разрешения, предоставляемые ролью `monium.escalations.viewer`.

#### monium.escalationPolicies.viewer {#monium-escalationPolicies-viewer}

Роль `monium.escalationPolicies.viewer` позволяет просматривать список и настройки [политик эскалации](../monium/concepts/alerting/escalations.md#intro) для [алертов](../monium/concepts/alerting/alert.md).

#### monium.escalationPolicies.editor {#monium-escalationPolicies-editor}

Роль `monium.escalationPolicies.editor` позволяет просматривать список и настройки [политик эскалации](../monium/concepts/alerting/escalations.md#intro) для [алертов](../monium/concepts/alerting/alert.md), а также создавать, изменять и удалять политики эскалации.

Включает разрешения, предоставляемые ролью `monium.escalationPolicies.viewer`.

#### monium.logErrorLabels.viewer {#monium-logErrorLabels-viewer}

Роль `monium.logErrorLabels.viewer` позволяет просматривать [лейблы](../monium/traces/operations/traces-explorer.md), привязанные к ошибкам в логах.

#### monium.logErrorLabels.editor {#monium-logErrorLabels-editor}

Роль `monium.logErrorLabels.editor` позволяет просматривать, а также добавлять новые, редактировать и удалять существующие [лейблы](../monium/traces/operations/traces-explorer.md) к ошибкам в [логах](../monium/logs/quickstart.md).

Включает разрешения, предоставляемые ролью `monium.logErrorLabels.viewer`.

#### monium.mutes.viewer {#monium-mutes-viewer}

Роль `monium.mutes.viewer` позволяет просматривать [мьюты](../monium/alerts/mutes.md) — правила временного отключения [уведомлений](../monium/concepts/alerting/notification-channel.md) для [алертов](../monium/concepts/alerting/alert.md).

#### monium.mutes.editor {#monium-mutes-editor}

Роль `monium.mutes.editor` позволяет просматривать, а также создавать, изменять и удалять [мьюты](../monium/alerts/mutes.md) — правила временного отключения [уведомлений](../monium/concepts/alerting/notification-channel.md) для [алертов](../monium/concepts/alerting/alert.md).

Включает разрешения, предоставляемые ролью `monium.mutes.viewer`.

#### monium.serviceLevelObjectives.viewer {#monium-serviceLevelObjectives-viewer}

Роль `monium.serviceLevelObjectives.viewer` позволяет просматривать настроенные [SLO](../monium/slo/index.md) (Service Level Objectives).

#### monium.serviceLevelObjectives.editor {#monium-serviceLevelObjectives-editor}

Роль `monium.serviceLevelObjectives.editor` позволяет просматривать настроенные [SLO](../monium/slo/index.md) (Service Level Objectives), а также создавать, изменять и удалять SLO.

Включает разрешения, предоставляемые ролью `monium.serviceLevelObjectives.viewer`.

#### monium.shards.viewer {#monium-shards-viewer}

Роль `monium.shards.viewer` позволяет просматривать информацию о [шардах](../monium/concepts/glossary.md#shard), [кластерах](../monium/concepts/glossary.md#cluster), [сервисах](../monium/concepts/glossary.md#service) и их квотах.

#### monium.shards.editor {#monium-shards-editor}

Роль `monium.shards.editor` позволяет просматривать информацию о [шардах](../monium/concepts/glossary.md#shard), [кластерах](../monium/concepts/glossary.md#cluster), [сервисах](../monium/concepts/glossary.md#service) и их квотах, а также создавать, изменять и удалять шарды.

Включает разрешения, предоставляемые ролью `monium.shards.viewer`.

#### monium.metrics.reader {#monium-metrics-reader}

Роль `monium.metrics.reader` позволяет читать [метрики](../monium/metrics/quickstart.md), их значения и [метки](../resource-manager/concepts/labels.md).

Роль можно назначить на весь проект Monium или на [отдельный кластер, сервис или шард](../monium/security/index.md#granular-access).

#### monium.metrics.writer {#monium-metrics-writer}

Роль `monium.metrics.writer` позволяет записывать [метрики](../monium/metrics/quickstart.md).

Роль можно назначить на весь проект Monium или на [отдельный кластер, сервис или шард](../monium/security/index.md#granular-access).

#### monium.logs.reader {#monium-logs-reader}

Роль `monium.logs.reader` позволяет читать [логи](../monium/logs/quickstart.md) и просматривать статистику ошибок по логам.

#### monium.logs.writer {#monium-logs-writer}

Роль `monium.logs.writer` позволяет записывать [логи](../monium/logs/quickstart.md) на платформе Monium.

#### monium.traces.reader {#monium-traces-reader}

Роль `monium.traces.reader` позволяет просматривать данные [распределенных трассировок](../monium/traces/index.md).

Роль можно назначить на весь проект Monium или на [отдельный кластер, сервис или шард](../monium/security/index.md#granular-access).

#### monium.traces.sensitiveAttributesReader {#monium-traces-sensitiveattributesreader}

Роль `monium.traces.sensitiveAttributesReader` позволяет просматривать значения [чувствительных атрибутов спанов](../monium/traces/operations/sensitive-attributes.md) и использовать эти атрибуты при поиске [распределенных трассировок](../monium/traces/index.md).

Для поиска и просмотра трейсов дополнительно нужна роль `monium.traces.reader` или другая роль, которая включает ее разрешения.

#### monium.traces.writer {#monium-traces-writer}

Роль `monium.traces.writer` позволяет записывать [распределенные трассировки](../monium/traces/index.md).

#### monium.telemetry.reader {#monium-telemetry-reader}

Роль `monium.telemetry.reader` позволяет читать все виды телеметрии платформы Monium: [метрики](../monium/metrics/quickstart.md), [логи](../monium/logs/quickstart.md) и [распределенные трассировки](../monium/traces/index.md).

Включает разрешения, предоставляемые ролями `monium.metrics.reader`, `monium.logs.reader` и `monium.traces.reader`.

#### monium.telemetry.writer {#monium-telemetry-writer}

Роль `monium.telemetry.writer` позволяет записывать все виды телеметрии на платформе Monium: [метрики](../monium/metrics/quickstart.md), [логи](../monium/logs/quickstart.md) и [распределенные трассировки](../monium/traces/index.md).

Включает разрешения, предоставляемые ролями `monium.metrics.writer`, `monium.logs.writer` и `monium.traces.writer`.

#### monium.auditor {#monium-auditor}

Роль `monium.auditor` позволяет просматривать информацию о ресурсах платформы Monium без возможности чтения телеметрии.

Пользователи с этой ролью могут:
* просматривать информацию о [проектах](../monium/concepts/glossary.md#project) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать [дашборды](../monium/concepts/visualization/dashboard.md) и их [виджеты](../monium/concepts/visualization/widget.md);
* просматривать настроенные контекстные ссылки на [графиках](../monium/concepts/visualization/widget.md#chart) дашбордов;
* просматривать список настроенных [быстрых ссылок](../monium/concepts/glossary.md#project-menu) и информацию о них в меню проектов;
* просматривать информацию о [шардах](../monium/concepts/glossary.md#shard), [кластерах](../monium/concepts/glossary.md#cluster), [сервисах](../monium/concepts/glossary.md#service) и их квотах;
* просматривать список [алертов](../monium/concepts/alerting/alert.md), а также их настройки и историю срабатываний;
* просматривать настроенные [SLO](../monium/slo/index.md) (Service Level Objectives);
* просматривать список и информацию о [каналах уведомлений](../monium/concepts/alerting/notification-channel.md) для алертов;
* просматривать список и настройки [политик эскалации](../monium/concepts/alerting/escalations.md#intro) для алертов;
* просматривать информацию об уведомлениях и [эскалациях](../monium/concepts/alerting/escalations.md) для алертов;
* просматривать [мьюты](../monium/alerts/mutes.md) — правила временного отключения [уведомлений](../monium/concepts/alerting/notification-channel.md) для алертов;
* просматривать [лейблы](../monium/traces/operations/traces-explorer.md), привязанные к ошибкам в логах;
* просматривать информацию о [правилах](../monium/operations/prometheus/recording-rules.md) Yandex Managed Service for Prometheus®.

Включает разрешения, предоставляемые ролями `monium.dashboards.viewer`, `monium.shards.viewer`, `monium.contextLinks.viewer`, `monium.quickLinks.viewer`, `monium.alerts.viewer`, `monium.serviceLevelObjectives.viewer`, `monium.channels.viewer`, `monium.escalationPolicies.viewer`, `monium.escalations.viewer`, `monium.mutes.viewer` и `monium.logErrorLabels.viewer`.

#### monium.viewer {#monium-viewer}

Роль `monium.viewer` позволяет просматривать информацию о ресурсах платформы Monium с возможностью чтения всех видов телеметрии.

Пользователи с этой ролью могут:

* просматривать информацию о [проектах](../monium/concepts/glossary.md#project) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* читать все виды телеметрии платформы Monium: [метрики](../monium/metrics/quickstart.md), [логи](../monium/logs/quickstart.md) и [распределенные трассировки](../monium/traces/index.md);
* просматривать [дашборды](../monium/concepts/visualization/dashboard.md) и их [виджеты](../monium/concepts/visualization/widget.md);
* просматривать настроенные контекстные ссылки на [графиках](../monium/concepts/visualization/widget.md#chart) дашбордов;
* просматривать список настроенных [быстрых ссылок](../monium/concepts/glossary.md#project-menu) и информацию о них в меню проектов;
* просматривать информацию о [шардах](../monium/concepts/glossary.md#shard), [кластерах](../monium/concepts/glossary.md#cluster), [сервисах](../monium/concepts/glossary.md#service) и их квотах;
* просматривать список [алертов](../monium/concepts/alerting/alert.md), а также их настройки и историю срабатываний;
* просматривать настроенные [SLO](../monium/slo/index.md) (Service Level Objectives);
* просматривать список и информацию о [каналах уведомлений](../monium/concepts/alerting/notification-channel.md) для алертов;
* просматривать список и настройки [политик эскалации](../monium/concepts/alerting/escalations.md#intro) для алертов;
* просматривать информацию об уведомлениях и [эскалациях](../monium/concepts/alerting/escalations.md) для алертов;
* просматривать [мьюты](../monium/alerts/mutes.md) — правила временного отключения [уведомлений](../monium/concepts/alerting/notification-channel.md) для алертов;
* просматривать [лейблы](../monium/traces/operations/traces-explorer.md), привязанные к ошибкам в логах;
* просматривать информацию о [правилах](../monium/operations/prometheus/recording-rules.md) Yandex Managed Service for Prometheus®;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `monium.auditor` и `monium.telemetry.reader`.

#### monium.editor {#monium-editor}

Роль `monium.editor` позволяет управлять ресурсами платформы Monium, просматривать и записывать все виды телеметрии.

Пользователи с этой ролью могут:
* просматривать информацию о [проектах](../monium/concepts/glossary.md#project) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также настраивать проекты;
* читать и записывать все виды телеметрии платформы Monium: [метрики](../monium/metrics/quickstart.md), [логи](../monium/logs/quickstart.md) и [распределенные трассировки](../monium/traces/index.md);
* просматривать [дашборды](../monium/concepts/visualization/dashboard.md) и их [виджеты](../monium/concepts/visualization/widget.md), а также создавать, изменять и удалять дашборды;
* просматривать настроенные контекстные ссылки на [графиках](../monium/concepts/visualization/widget.md#chart) дашбордов, а также создавать, изменять и удалять контекстные ссылки;
* просматривать список настроенных [быстрых ссылок](../monium/concepts/glossary.md#project-menu) и информацию о них в меню [проекта](../monium/concepts/glossary.md#project), а также создавать, изменять и удалять быстрые ссылки;
* просматривать информацию о [шардах](../monium/concepts/glossary.md#shard), [кластерах](../monium/concepts/glossary.md#cluster), [сервисах](../monium/concepts/glossary.md#service) и их квотах, а также создавать, изменять и удалять шарды;
* просматривать список [алертов](../monium/concepts/alerting/alert.md), их настройки и историю срабатываний, а также создавать, изменять и удалять алерты;
* просматривать настроенные [SLO](../monium/slo/index.md) (Service Level Objectives), а также создавать, изменять и удалять SLO;
* просматривать список и информацию о [каналах уведомлений](../monium/concepts/alerting/notification-channel.md) для алертов, а также создавать, изменять и удалять каналы уведомлений;
* просматривать список и настройки [политик эскалации](../monium/concepts/alerting/escalations.md#intro) для алертов, а также создавать, изменять и удалять политики эскалации;
* просматривать информацию об уведомлениях и [эскалациях](../monium/concepts/alerting/escalations.md) для алертов, а также создавать, изменять и удалять эскалации;
* просматривать, а также создавать, изменять и удалять [мьюты](../monium/alerts/mutes.md) — правила временного отключения [уведомлений](../monium/concepts/alerting/notification-channel.md) для алертов;
* просматривать, а также добавлять новые, редактировать и удалять существующие [лейблы](../monium/traces/operations/traces-explorer.md) к ошибкам в логах;
* просматривать информацию о [правилах](../monium/operations/prometheus/recording-rules.md) Yandex Managed Service for Prometheus®, а также создавать, изменять и удалять такие правила;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `monium.viewer`, `monium.telemetry.writer`, `monium.dashboards.editor`, `monium.shards.editor`, `monium.contextLinks.editor`, `monium.quickLinks.editor`, `monium.alerts.editor`, `monium.serviceLevelObjectives.editor`, `monium.channels.editor`, `monium.escalationPolicies.editor`, `monium.escalations.editor`, `monium.mutes.editor` и `monium.logErrorLabels.editor`.

#### monium.admin {#monium-admin}

Роль `monium.admin` позволяет управлять ресурсами платформы Monium, просматривать и записывать все виды телеметрии, а также управлять проектами и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о [проектах](../monium/concepts/glossary.md#project), а также создавать, настраивать и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к проектам и изменять такие права доступа;
* читать и записывать все виды телеметрии платформы Monium: [метрики](../monium/metrics/quickstart.md), [логи](../monium/logs/quickstart.md) и [распределенные трассировки](../monium/traces/index.md);
* просматривать [дашборды](../monium/concepts/visualization/dashboard.md) и их [виджеты](../monium/concepts/visualization/widget.md), а также создавать, изменять и удалять дашборды;
* просматривать настроенные контекстные ссылки на [графиках](../monium/concepts/visualization/widget.md#chart) дашбордов, а также создавать, изменять и удалять контекстные ссылки;
* просматривать список настроенных [быстрых ссылок](../monium/concepts/glossary.md#project-menu) и информацию о них в меню [проекта](../monium/concepts/glossary.md#project), а также создавать, изменять и удалять быстрые ссылки;
* просматривать информацию о [шардах](../monium/concepts/glossary.md#shard), [кластерах](../monium/concepts/glossary.md#cluster), [сервисах](../monium/concepts/glossary.md#service) и их квотах, а также создавать, изменять и удалять шарды;
* просматривать список [алертов](../monium/concepts/alerting/alert.md), их настройки и историю срабатываний, а также создавать, изменять и удалять алерты;
* просматривать настроенные [SLO](../monium/slo/index.md) (Service Level Objectives), а также создавать, изменять и удалять SLO;
* просматривать список и информацию о [каналах уведомлений](../monium/concepts/alerting/notification-channel.md) для алертов, а также создавать, изменять и удалять каналы уведомлений;
* просматривать список и настройки [политик эскалации](../monium/concepts/alerting/escalations.md#intro) для алертов, а также создавать, изменять и удалять политики эскалации;
* просматривать информацию об уведомлениях и [эскалациях](../monium/concepts/alerting/escalations.md) для алертов, а также создавать, изменять и удалять эскалации;
* просматривать, а также создавать, изменять и удалять [мьюты](../monium/alerts/mutes.md) — правила временного отключения [уведомлений](../monium/concepts/alerting/notification-channel.md) для алертов;
* просматривать, а также добавлять новые, редактировать и удалять существующие [лейблы](../monium/traces/operations/traces-explorer.md) к ошибкам в логах;
* просматривать информацию о [правилах](../monium/operations/prometheus/recording-rules.md) Yandex Managed Service for Prometheus®, а также создавать, изменять и удалять такие правила;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `monium.editor`.

Подробнее в [Управление доступом в Monium](../monium/security/index.md).


## Yandex Network Load Balancer {#network-load-balancer-roles}

#### load-balancer.auditor {#load-balancer-auditor}

Роль `load-balancer.auditor` позволяет просматривать список целевых групп и сетевых балансировщиков, а также информацию о них и о квотах сервиса.

Пользователи с этой ролью могут:
* просматривать список [целевых групп](../network-load-balancer/concepts/target-resources.md) и информацию о них;
* просматривать список [сетевых балансировщиков](../network-load-balancer/concepts/index.md) и информацию о них;
* просматривать список операций с ресурсами сервиса Network Load Balancer;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [квотах](../network-load-balancer/concepts/limits.md#load-balancer-quotas) сервиса Network Load Balancer.

#### load-balancer.viewer {#load-balancer-viewer}

Роль `load-balancer.viewer` позволяет просматривать список целевых групп и сетевых балансировщиков, информацию о них и список операций с ними, а также информацию о каталоге, облаке и квотах сервиса.

Пользователи с этой ролью могут:
* просматривать список [целевых групп](../network-load-balancer/concepts/target-resources.md) и информацию о них;
* просматривать список [сетевых балансировщиков](../network-load-balancer/concepts/index.md) и информацию о них;
* просматривать список операций с ресурсами сервиса Network Load Balancer;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [квотах](../network-load-balancer/concepts/limits.md#load-balancer-quotas) сервиса Network Load Balancer.

Включает разрешения, предоставляемые ролью `load-balancer.auditor`.

#### load-balancer.privateAdmin {#load-balancer-private-admin}

Роль `load-balancer.privateAdmin` позволяет управлять внутренними сетевыми балансировщиками нагрузки и целевыми группами, а также просматривать информацию о них и об облачных сетях, подсетях, таблицах маршрутизации, шлюзах, группах безопасности и IP-адресах.

Пользователи с этой ролью могут:
* просматривать список [сетевых балансировщиков](../network-load-balancer/concepts/index.md) и информацию о них, а также создавать внутренние сетевые балансировщики (в т.ч. с UDP-обработчиком), изменять, удалять, запускать и останавливать их;
* просматривать список [целевых групп](../network-load-balancer/concepts/target-resources.md) и информацию о них, а также создавать, изменять, удалять и использовать целевые группы;
* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также использовать подсети;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах в подсетях, а также создавать [внутренние адреса](../vpc/concepts/address.md#internal-addresses);
* просматривать информацию об операциях с ресурсами сервисов Virtual Private Cloud и Compute Cloud;
* просматривать список операций с ресурсами сервиса Network Load Balancer;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о квотах сервисов [Network Load Balancer](../network-load-balancer/concepts/limits.md#load-balancer-quotas) и [Virtual Private Cloud](../vpc/concepts/limits.md#vpc-quotas).

Включает разрешения, предоставляемые ролями `load-balancer.viewer` и `vpc.viewer`.

#### load-balancer.editor {#load-balancer-editor}

Роль `load-balancer.editor` позволяет управлять внутренними и внешними сетевыми балансировщиками нагрузки и целевыми группами, а также просматривать информацию о них и об облачных сетях, подсетях, таблицах маршрутизации, шлюзах, группах безопасности и IP-адресах. Роль не позволяет создавать публичные IP-адреса.

Пользователи с этой ролью могут:
* просматривать список [сетевых балансировщиков](../network-load-balancer/concepts/index.md) и информацию о них;
* создавать внутренние и внешние сетевые балансировщики, а также сетевые балансировщики с UDP-обработчиками, изменять, удалять, запускать и останавливать их;
* просматривать список [целевых групп](../network-load-balancer/concepts/target-resources.md) и информацию о них, а также создавать, изменять, удалять и использовать целевые группы;
* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также настраивать внешний доступ к облачным сетям;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также использовать подсети;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах, а также создавать [внутренние](../vpc/concepts/address.md#internal-addresses) адреса и использовать их;
* просматривать информацию об операциях с ресурсами сервисов Virtual Private Cloud и Compute Cloud;
* просматривать список операций с ресурсами сервиса Network Load Balancer;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о квотах сервисов [Network Load Balancer](../network-load-balancer/concepts/limits.md#load-balancer-quotas) и [Virtual Private Cloud](../vpc/concepts/limits.md#vpc-quotas).

Включает разрешения, предоставляемые ролью `load-balancer.privateAdmin`.

#### load-balancer.admin {#load-balancer-admin}

Роль `load-balancer.admin` позволяет управлять внутренними и внешними сетевыми балансировщиками нагрузки и целевыми группами, а также просматривать информацию о них и об облачных сетях, подсетях, таблицах маршрутизации, шлюзах, группах безопасности и IP-адресах.

Пользователи с этой ролью могут:
* просматривать список [сетевых балансировщиков](../network-load-balancer/concepts/index.md) и информацию о них;
* создавать внутренние и внешние сетевые балансировщики, а также сетевые балансировщики с UDP-обработчиками, изменять, удалять, запускать и останавливать их;
* просматривать список [целевых групп](../network-load-balancer/concepts/target-resources.md) и информацию о них, а также создавать, изменять, удалять и использовать целевые группы;
* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также настраивать внешний доступ к облачным сетям;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также использовать подсети;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах, а также создавать [внутренние](../vpc/concepts/address.md#internal-addresses) и [публичные](../vpc/concepts/address.md#public-addresses) адреса и использовать их;
* просматривать информацию об операциях с ресурсами сервисов Virtual Private Cloud и Compute Cloud;
* просматривать список операций с ресурсами сервиса Network Load Balancer;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о квотах сервисов [Network Load Balancer](../network-load-balancer/concepts/limits.md#load-balancer-quotas) и [Virtual Private Cloud](../vpc/concepts/limits.md#vpc-quotas).

Включает разрешения, предоставляемые ролью `load-balancer.editor`.

Подробнее в [Управление доступом в Network Load Balancer](../network-load-balancer/security/index.md).


## Yandex Object Storage {#storage-roles}

#### storage.viewer {#storage-viewer}

Роль `storage.viewer` позволяет читать данные в бакетах, просматривать информацию о бакетах и объектах в них, а также о каталоге и квотах сервиса Object Storage.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [бакетов](../storage/concepts/bucket.md);
* просматривать списки [объектов](../storage/concepts/object.md) в бакетах, информацию о таких объектах и их содержимое;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к бакетам и объектам в них;
* просматривать информацию о конфигурации [CORS](../storage/concepts/cors.md) бакетов;
* просматривать информацию о конфигурации [хостинга статических сайтов](../storage/concepts/hosting.md) бакетов;
* просматривать информацию о [протоколе](../storage/concepts/bucket.md#bucket-https) обращения к бакету;
* просматривать настройки [логирования](../storage/concepts/server-logs.md) действий с бакетами;
* просматривать настройки [версионирования](../storage/concepts/versioning.md) бакетов;
* просматривать настройки [шифрования](../storage/concepts/encryption.md) бакетов;
* просматривать информацию о [классе хранилища](../storage/concepts/storage-class.md#default-storage-class) по умолчанию для бакета;
* просматривать [метки](../storage/concepts/tags.md) бакетов;
* просматривать информацию о регионе, в котором расположен бакет;
* просматривать информацию о конфигурации [жизненных циклов](../storage/concepts/lifecycles.md) объектов;
* просматривать списки версий объектов и информацию о таких версиях;
* просматривать информацию о [блокировках версий объектов](../storage/concepts/object-lock.md);
* просматривать [метки](../storage/concepts/tags.md#object-tags) объектов и версий объектов;
* просматривать информацию о текущих [составных загрузках](../storage/concepts/multipart.md) объектов и их частях;
* просматривать статистику [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталога](../resource-manager/concepts/resources-hierarchy.md#folder) и сервиса Object Storage;
* просматривать информацию о [квотах](../storage/concepts/limits.md#storage-quotas) сервиса Object Storage;
* просматривать информацию о каталоге.

{% endcut %}

#### storage.configViewer {#storage-config-viewer}

Роль `storage.configViewer` позволяет просматривать информацию о настройках бакетов и объектов в них, но не позволяет просматривать данные внутри бакета.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [бакетов](../storage/concepts/bucket.md) и списки [объектов](../storage/concepts/object.md) в бакетах без доступа к содержимому объектов;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к бакетам и объектам в них;
* просматривать информацию о [политиках доступа](../storage/concepts/policy.md) к бакетам;
* просматривать информацию о конфигурации [CORS](../storage/concepts/cors.md) бакетов;
* просматривать информацию о конфигурации [хостинга статических сайтов](../storage/concepts/hosting.md) бакетов;
* просматривать информацию о [протоколе](../storage/concepts/bucket.md#bucket-https) обращения к бакету;
* просматривать настройки [логирования](../storage/concepts/server-logs.md) действий с бакетами;
* просматривать настройки [версионирования](../storage/concepts/versioning.md) бакетов;
* просматривать информацию о регионе, в котором расположен бакет;
* просматривать информацию о [блокировках версий объектов](../storage/concepts/object-lock.md);
* просматривать списки версий объектов в бакетах;
* просматривать настройки [шифрования](../storage/concepts/encryption.md) бакетов;
* просматривать информацию о [классе хранилища](../storage/concepts/storage-class.md#default-storage-class) по умолчанию для бакета;
* просматривать [метки](../storage/concepts/tags.md) бакетов;
* просматривать информацию о конфигурации [жизненных циклов](../storage/concepts/lifecycles.md) объектов;
* просматривать информацию о текущих [составных загрузках](../storage/concepts/multipart.md) объектов и их частях;
* просматривать статистику [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталога](../resource-manager/concepts/resources-hierarchy.md#folder) и сервиса Object Storage;
* просматривать информацию о каталоге.

{% endcut %}

#### storage.configurer {#storage-configurer}

Роль `storage.configurer` позволяет управлять настройками жизненных циклов объектов, хостинга статических сайтов, политики доступа и CORS. Не позволяет управлять настройками списка управления доступом (ACL) и настройками публичного доступа. Не предоставляет доступа к данным в бакете.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [политиках доступа](../storage/concepts/policy.md) к бакетам, а также создавать, изменять и удалять такие политики;
* просматривать информацию о конфигурации [CORS](../storage/concepts/cors.md) бакетов и изменять конфигурацию CORS;
* просматривать информацию о конфигурации [хостинга статических сайтов](../storage/concepts/hosting.md) бакетов и изменять конфигурацию хостинга статических сайтов;
* просматривать информацию о [протоколе](../storage/concepts/bucket.md#bucket-https) обращения к бакету, а также изменять протокол обращения;
* просматривать настройки [логирования](../storage/concepts/server-logs.md) действий с бакетами и изменять настройки логирования;
* просматривать настройки [шифрования](../storage/concepts/encryption.md) бакетов и изменять настройки шифрования;
* просматривать информацию о регионе, в котором расположен бакет;
* просматривать информацию о конфигурации [жизненных циклов](../storage/concepts/lifecycles.md) объектов и изменять конфигурацию жизненных циклов;
* просматривать настройки [версионирования](../storage/concepts/versioning.md) бакетов;
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

#### storage.uploader {#storage-uploader}

Роль `storage.uploader` позволяет загружать объекты в бакеты, в том числе перезаписывать загруженные ранее, а также читать данные в бакетах, просматривать информацию о бакетах и объектах в них, а также о каталоге и квотах сервиса Object Storage. Не позволяет удалять объекты и конфигурировать бакеты.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [бакетов](../storage/concepts/bucket.md);
* просматривать списки [объектов](../storage/concepts/object.md) в бакетах, информацию о таких объектах и их содержимое;
* загружать объекты в бакет;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к бакетам и объектам в них;
* просматривать информацию о конфигурации [CORS](../storage/concepts/cors.md) бакетов;
* просматривать информацию о конфигурации [хостинга статических сайтов](../storage/concepts/hosting.md) бакетов;
* просматривать информацию о [протоколе](../storage/concepts/bucket.md#bucket-https) обращения к бакету;
* просматривать настройки [логирования](../storage/concepts/server-logs.md) действий с бакетами;
* просматривать настройки [версионирования](../storage/concepts/versioning.md) бакетов;
* просматривать настройки [шифрования](../storage/concepts/encryption.md) бакетов;
* просматривать информацию о [классе хранилища](../storage/concepts/storage-class.md#default-storage-class) по умолчанию для бакета;
* просматривать [метки](../storage/concepts/tags.md) бакетов;
* просматривать информацию о регионе, в котором расположен бакет;
* просматривать информацию о конфигурации [жизненных циклов](../storage/concepts/lifecycles.md) объектов;
* просматривать списки версий объектов и информацию о таких версиях;
* просматривать информацию о [блокировках версий объектов](../storage/concepts/object-lock.md) и настраивать такие блокировки;
* просматривать [метки](../storage/concepts/tags.md#object-tags) объектов и версий объектов, а также изменять такие метки;
* просматривать информацию о текущих [составных загрузках](../storage/concepts/multipart.md) объектов и их частях, а также удалять частично загруженные объекты;
* просматривать статистику [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталога](../resource-manager/concepts/resources-hierarchy.md#folder) и сервиса Object Storage;
* просматривать информацию о [квотах](../storage/concepts/limits.md#storage-quotas) сервиса Object Storage;
* просматривать информацию о каталоге.

{% endcut %}

Включает разрешения, предоставляемые ролью `storage.viewer`.

#### storage.editor {#storage-editor}

Роль `storage.editor` позволяет выполнять любые операции с бакетами и объектами: создавать, удалять и изменять их. Не позволяет управлять настройками списка управления доступом (ACL), а также создавать публично доступные бакеты.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [бакетов](../storage/concepts/bucket.md), а также создавать и удалять бакеты;
* просматривать списки [объектов](../storage/concepts/object.md) в бакетах, информацию о таких объектах и их содержимое;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к бакетам и объектам в них;
* загружать объекты в бакет, а также удалять объекты и версии объектов;
* просматривать информацию о конфигурации [CORS](../storage/concepts/cors.md) бакетов и изменять конфигурацию CORS;
* просматривать информацию о конфигурации [хостинга статических сайтов](../storage/concepts/hosting.md) бакетов и изменять конфигурацию хостинга статических сайтов;
* просматривать информацию о [протоколе](../storage/concepts/bucket.md#bucket-https) обращения к бакету, а также изменять протокол обращения;
* просматривать настройки [логирования](../storage/concepts/server-logs.md) действий с бакетами и изменять настройки логирования;
* просматривать настройки [версионирования](../storage/concepts/versioning.md) бакетов;
* просматривать настройки [шифрования](../storage/concepts/encryption.md) бакетов и изменять настройки шифрования;
* просматривать информацию о [классе хранилища](../storage/concepts/storage-class.md#default-storage-class) по умолчанию для бакета, а также изменять класс хранилища по умолчанию;
* просматривать [метки](../storage/concepts/tags.md) бакетов и изменять такие метки;
* просматривать информацию о регионе, в котором расположен бакет;
* просматривать информацию о конфигурации [жизненных циклов](../storage/concepts/lifecycles.md) объектов и изменять конфигурацию жизненных циклов;
* просматривать списки версий объектов и информацию о таких версиях;
* восстанавливать версии объектов в версионируемых бакетах;
* просматривать информацию о [блокировках версий объектов](../storage/concepts/object-lock.md) и настраивать такие блокировки;
* просматривать [метки](../storage/concepts/tags.md#object-tags) объектов и версий объектов, а также изменять и удалять такие метки;
* просматривать информацию о текущих [составных загрузках](../storage/concepts/multipart.md) объектов и их частях, а также удалять частично загруженные объекты;
* просматривать статистику [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталога](../resource-manager/concepts/resources-hierarchy.md#folder) и сервиса Object Storage;
* просматривать информацию о [квотах](../storage/concepts/limits.md#storage-quotas) сервиса Object Storage;
* просматривать информацию о каталоге.

{% endcut %}

Включает разрешения, предоставляемые ролью `storage.uploader`.

#### storage.admin {#storage-admin}

Роль `storage.admin` позволяет управлять сервисом Object Storage.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [бакетов](../storage/concepts/bucket.md);
* создавать бакеты, в том числе доступные публично, и удалять бакеты;
* просматривать списки [объектов](../storage/concepts/object.md) в бакетах, информацию о таких объектах и их содержимое;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к бакетам и объектам в них, а также изменять назначенные права доступа к бакетам и объектам;
* просматривать информацию о [политиках доступа](../storage/concepts/policy.md) к бакетам, а также создавать, изменять и удалять такие политики;
* назначать [список управления доступом](../storage/concepts/acl.md) (ACL);
* настраивать доступ к бакету через [сервисное подключение](../vpc/concepts/private-endpoint.md) из Virtual Private Cloud;
* загружать объекты в бакет, а также удалять объекты и версии объектов;
* просматривать информацию о конфигурации [CORS](../storage/concepts/cors.md) бакетов и изменять конфигурацию CORS;
* просматривать информацию о конфигурации [хостинга статических сайтов](../storage/concepts/hosting.md) бакетов и изменять конфигурацию хостинга статических сайтов;
* просматривать информацию о [протоколе](../storage/concepts/bucket.md#bucket-https) обращения к бакету, а также изменять протокол обращения;
* просматривать настройки [логирования](../storage/concepts/server-logs.md) действий с бакетами и изменять настройки логирования;
* просматривать настройки [версионирования](../storage/concepts/versioning.md) бакетов и изменять настройки версионирования;
* просматривать настройки [шифрования](../storage/concepts/encryption.md) бакетов и изменять настройки шифрования;
* просматривать информацию о [классе хранилища](../storage/concepts/storage-class.md#default-storage-class) по умолчанию для бакета, а также изменять класс хранилища по умолчанию;
* просматривать [метки](../storage/concepts/tags.md) бакетов и изменять такие метки;
* просматривать информацию о регионе, в котором расположен бакет;
* просматривать информацию о конфигурации [жизненных циклов](../storage/concepts/lifecycles.md) объектов и изменять конфигурацию жизненных циклов;
* просматривать списки версий объектов и информацию о таких версиях;
* восстанавливать версии объектов в версионируемых бакетах;
* просматривать информацию о [блокировках версий объектов](../storage/concepts/object-lock.md) и настраивать такие блокировки;
* обходить [временную управляемую блокировку](../storage/concepts/object-lock.md#types) (governance-mode retention);
* просматривать [метки](../storage/concepts/tags.md#object-tags) объектов и версий объектов, а также изменять и удалять такие метки;
* просматривать информацию о текущих [составных загрузках](../storage/concepts/multipart.md) объектов и их частях, а также удалять частично загруженные объекты;
* просматривать статистику [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталога](../resource-manager/concepts/resources-hierarchy.md#folder) и сервиса Object Storage;
* просматривать информацию о [квотах](../storage/concepts/limits.md#storage-quotas) сервиса Object Storage;
* просматривать информацию о каталоге.

{% endcut %}

Включает разрешения, предоставляемые ролями `storage.editor`, `storage.configViewer` и `storage.configurer`.

Подробнее в [Управление доступом с помощью Yandex Identity and Access Management](../storage/security/index.md).


## Yandex Resource Manager {#resource-manager-roles}

#### resource-manager.auditor {#resource-manager-auditor}

Роль `resource-manager.auditor` позволяет просматривать метаинформацию облаков и каталогов, а также информацию о назначенных правах доступа к облакам и каталогам.

Пользователи с этой ролью могут:
* просматривать информацию об [облаках](../resource-manager/concepts/resources-hierarchy.md#cloud) и их настройках, а также о назначенных [правах доступа](concepts/access-control/index.md) к облакам;
* просматривать информацию о [каталогах](../resource-manager/concepts/resources-hierarchy.md#folder) и их настройках, а также о назначенных правах доступа к каталогам;
* просматривать [политики авторизации](concepts/access-control/access-policies.md), назначенные на облака и каталоги;
* просматривать информацию о [квотах](../resource-manager/concepts/limits.md#resmgr-quotas) сервиса Resource Manager.

#### resource-manager.viewer {#resource-manager-viewer}

Роль `resource-manager.viewer` позволяет просматривать информацию об облаках и каталогах, а также о назначенных правах доступа к облакам и каталогам.

Пользователи с этой ролью могут:
* просматривать информацию об [облаках](../resource-manager/concepts/resources-hierarchy.md#cloud) и их настройках, а также о назначенных [правах доступа](concepts/access-control/index.md) к облакам;
* просматривать информацию о [каталогах](../resource-manager/concepts/resources-hierarchy.md#folder) и их настройках, а также о назначенных правах доступа к каталогам;
* просматривать [политики авторизации](concepts/access-control/access-policies.md), назначенные на облака и каталоги;
* просматривать информацию о [квотах](../resource-manager/concepts/limits.md#resmgr-quotas) сервиса Resource Manager.

Включает разрешения, предоставляемые ролью `resource-manager.auditor`.

#### resource-manager.editor {#resource-manager-editor}

Роль `resource-manager.editor` позволяет управлять облаками и каталогами, а также просматривать информацию о назначенных правах доступа к облакам и каталогам.

Пользователи с этой ролью могут:
* просматривать информацию об [облаках](../resource-manager/concepts/resources-hierarchy.md#cloud), их настройках и назначенных [правах доступа](concepts/access-control/index.md) к облакам, а также создавать, изменять и удалять облака;
* просматривать информацию о [каталогах](../resource-manager/concepts/resources-hierarchy.md#folder), их настройках и назначенных правах доступа к каталогам, а также создавать, изменять и удалять каталоги;
* просматривать [политики авторизации](concepts/access-control/access-policies.md), назначенные на облака и каталоги;
* просматривать информацию о [квотах](../resource-manager/concepts/limits.md#resmgr-quotas) сервиса Resource Manager.

Включает разрешения, предоставляемые ролью `resource-manager.viewer`.

#### resource-manager.admin {#resource-manager-admin}

Роль `resource-manager.admin` позволяет управлять облаками и каталогами, а также доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [облакам](../resource-manager/concepts/resources-hierarchy.md#cloud) и изменять такие права доступа;
* просматривать информацию об облаках и их настройках, а также создавать, изменять и удалять облака;
* просматривать информацию о назначенных правах доступа к [каталогам](../resource-manager/concepts/resources-hierarchy.md#folder) и изменять такие права доступа;
* просматривать [политики авторизации](concepts/access-control/access-policies.md), назначенные на облака и каталоги, а также назначать такие политики на облака и каталоги и отзывать их;
* просматривать информацию о каталогах и их настройках, а также создавать, изменять и удалять каталоги;
* просматривать информацию о [квотах](../resource-manager/concepts/limits.md#resmgr-quotas) сервиса Resource Manager.

Включает разрешения, предоставляемые ролью `resource-manager.editor`.

#### resource-manager.clouds.member {#resource-manager-clouds-member}

Роль `resource-manager.clouds.member` позволяет просматривать информацию об облаке и обращаться в техническую поддержку Yandex Cloud.

Можно назначить только на облако.

Пользователи с этой ролью могут:
* просматривать список [обращений](../support/overview.md#response-time) в техническую поддержку и информацию о них, а также создавать и закрывать такие обращения, оставлять в них комментарии и прикреплять файлы;
* просматривать информацию об [облаках](../resource-manager/concepts/resources-hierarchy.md#cloud) и их настройках.

#### resource-manager.clouds.owner {#resource-manager-clouds-owner}

Роль `resource-manager.clouds.owner` позволяет совершать любые действия в [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) и дочерних [ресурсах](../resource-manager/concepts/resources-hierarchy.md).

Роль также позволяет управлять привязкой облака к [платежному аккаунту](../billing/concepts/billing-account.md), для этого у пользователя должны быть права на этот платежный аккаунт. Подробнее об управлении доступом к платежному аккаунту смотрите в [документации Yandex Cloud Billing](../billing/security/index.md#billing-account).

По умолчанию пользователи с этой ролью получают [уведомления](../resource-manager/concepts/notify.md) о событиях в облаке и его каталогах.

Роль можно назначить только на облако. Пользователю, создающему облако, автоматически назначается данная роль на это облако.

Включает разрешения, предоставляемые ролями `admin` и `resource-manager.clouds.member`.

Подробнее в [Управление доступом в Resource Manager](../resource-manager/security/index.md).

## Yandex Search API {#search-api-roles}

#### search-api.executor {#search-api-executor}

Роль `search-api.executor` использовалась для работы с устаревшим Yandex Search API v1 и позволяет выполнять поисковые запросы с помощью актуальной версии Yandex Search API.

Роль `search-api.executor` устарела и больше не используется.

#### search-api.webSearch.user {#search-api-webSearch-user}

Роль `search-api.webSearch.user` позволяет выполнять [поисковые запросы](https://aistudio.yandex.ru/docs/ru/search-api/quickstart/) с помощью Yandex Search API, а также просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](https://aistudio.yandex.ru/docs/ru/search-api/concepts/limits#search-api-quotas) Yandex Search API.

#### search-api.auditor {#search-api-auditor}

Роль `search-api.auditor` использовалась для работы с устаревшим Yandex Search API v1.

Роль `search-api.auditor` устарела и больше не используется.

#### search-api.viewer {#search-api-viewer}

Роль `search-api.viewer` использовалась для работы с устаревшим Yandex Search API v1.

Роль `search-api.viewer` устарела и больше не используется.

#### search-api.editor {#search-api-editor}

Роль `search-api.editor` использовалась для работы с устаревшим Yandex Search API v1 и позволяет выполнять поисковые запросы с помощью актуальной версии Yandex Search API.

Роль `search-api.editor` устарела и больше не используется.

#### search-api.admin {#search-api-admin}

Роль `search-api.admin` использовалась для работы с устаревшим Yandex Search API v1 и позволяет выполнять поисковые запросы с помощью актуальной версии Yandex Search API.

Роль `search-api.admin` устарела и больше не используется.

Подробнее в [Управление доступом в Yandex Search API](https://aistudio.yandex.ru/docs/ru/search-api/security/index).


## Yandex Security Deck {#security-deck-roles}

### Общие роли Security Deck {#general-sd-roles}

#### security-deck.worker {#security-deck-worker}

Роль `security-deck.worker` позволяет просматривать информацию об области сканирования модуля DSPM и контролируемых ресурсах модулей KSPM, CSPM и TD в Security Deck.

Пользователи с этой ролью могут:

* просматривать информацию об [организации](../organization/concepts/organization.md), просматривать список [облаков](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталогов](../resource-manager/concepts/resources-hierarchy.md#folder) и [бакетов](../storage/concepts/bucket.md) в заданной пользователем модуля DSPM [области сканирования](../security-deck/concepts/dspm.md#data-source) и информацию о них, а также просматривать данные в сканируемых бакетах;
* просматривать список облаков и каталогов и информацию о них в составе контролируемых ресурсов [окружения](../security-deck/concepts/workspace.md) Security Deck для [модуля KSPM](../security-deck/concepts/kspm.md);
* просматривать список кластеров Kubernetes, информацию о них и их настройках в составе контролируемых ресурсов окружения Security Deck для модуля KSPM;
* просматривать информацию об организации, просматривать список облаков и каталогов и информацию о них в составе контролируемых ресурсов окружения Security Deck для [модуля CSPM](../security-deck/concepts/cspm.md);
* просматривать логи, регистрируемые в инфраструктуре клиента, с помощью сервиса [Yandex Audit Trails](../audit-trails/index.md) для [модуля TD](../security-deck/concepts/threat-detector.md).

Роль выдается [сервисному аккаунту](concepts/users/service-accounts.md), от имени которого будет выполняться [сканирование](../security-deck/concepts/dspm.md#scanning) DSPM, проверка KSPM, CSPM или TD. Роль назначается на организацию, облако, каталог или (при использовании [модуля DSPM](../security-deck/concepts/dspm.md)) бакет.

Роль не позволяет просматривать данные в [зашифрованных бакетах](../storage/concepts/encryption.md). Для сканирования зашифрованного бакета дополнительно назначьте сервисному аккаунту [роль](../kms/security/index.md#kms-keys-encrypter) `kms.keys.decrypter` на соответствующий [ключ шифрования](../kms/concepts/key.md), либо на каталог, облако или организацию, в которой находится этот ключ.

Включает разрешения, предоставляемые ролями `dspm.worker`, `kspm.worker`, `cspm.worker` и `td.worker`.

{% note info %}

Роль не может гарантировать доступа к бакету, если к бакету применена [политика доступа](../storage/security/policy.md) Yandex Object Storage.

{% endnote %}

#### security-deck.auditor {#security-deck-auditor}

Роль `security-deck.auditor` позволяет просматривать информацию о ресурсах модулей DSPM, CSPM, KSPM, VM и TD, а также об алертах и приемниках алертов, о заданиях сканирования и количестве найденных угроз безопасности. Роль не позволяет просматривать замаскированные и необработанные данные.

Пользователи с этой ролью могут:
* просматривать информацию о профилях DSPM;
* просматривать информацию об [источниках данных](../security-deck/concepts/dspm.md#data-source) DSPM и их областях сканирований;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации в модуле DSPM;
* просматривать информацию о типах и [категориях](../security-deck/concepts/dspm.md#data-categories) данных;
* просматривать информацию о сканированиях на наличие чувствительной информации в модуле DSPM;
* просматривать информацию о результатах и ошибках сканирований на наличие чувствительной информации в модуле DSPM (только незамаскированные данные);
* скачивать и экспортировать результаты сканирований на наличие чувствительной информации в модуле DSPM (только незамаскированные данные);
* просматривать информацию о результатах [анализа данных](../security-deck/concepts/dspm.md#discovery-mode) модуля DSPM;
* просматривать информацию об [окружениях](../security-deck/concepts/workspace.md) Security Deck и контролируемых в них ресурсах, а также о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [коннекторах](../security-deck/concepts/workspace.md#connectors);
* просматривать информацию о проверках инфраструктуры на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards), а также о заданиях таких проверок, указанных в настройках [модуля CSPM](../security-deck/concepts/cspm.md);
* просматривать информацию о настройках [модуля KSPM](../security-deck/concepts/kspm.md) и операциях в модуле, а также список исключений из правил;
* просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks) и назначенных правах доступа к ним;
* просматривать результаты сканирования [модуля VM](../security-deck/concepts/vulnerability-management.md);
* просматривать информацию о правилах контроля безопасности [модуля TD](../security-deck/concepts/threat-detector.md) и назначенных правах доступа к нему.

Включает разрешения, предоставляемые ролями `dspm.auditor`, `cspm.auditor`, `kspm.auditor`, `security-deck.alertSinks.auditor`, `vulnerability-manager.auditor` и `threat-detector.auditor`.

Для экспорта результатов сканирований на наличие чувствительной информации в модуле DSPM дополнительно необходимы роли `storage.uploader` на бакет, в котором будут сохранены результаты, и `kms.keys.encrypter` на ключ шифрования, если бакет зашифрован.

#### security-deck.viewer {#security-deck-viewer}

Роль `security-deck.viewer` позволяет просматривать информацию о событиях доступа к ресурсам организации со стороны сотрудников Yandex Cloud, информацию о ресурсах модулей DSPM, CSPM, KSPM, VM и TD, а также об алертах и приемниках алертов, о заданиях сканирования и количестве найденных угроз безопасности. Роль не позволяет просматривать замаскированные и необработанные данные.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список событий доступа к ресурсам организации со стороны сотрудников Yandex Cloud;
* выражать согласие или несогласие с результатами подготовленного нейросетью анализа событий доступа к ресурсам организации со стороны сотрудников Yandex Cloud;
* просматривать информацию о профилях DSPM;
* просматривать информацию об [источниках данных](../security-deck/concepts/dspm.md#data-source) DSPM и их областях сканирований;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации в модуле DSPM;
* просматривать информацию о типах и [категориях](../security-deck/concepts/dspm.md#data-categories) данных;
* просматривать информацию о сканированиях на наличие чувствительной информации в модуле DSPM;
* просматривать информацию о результатах и ошибках [непрерывных сканирований изменений](../security-deck/concepts/dspm.md#change-scaning) и [регулярных сканирований](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации в модуле DSPM (только незамаскированные данные);
* скачивать и экспортировать результаты сканирований на наличие чувствительной информации в модуле DSPM (только незамаскированные данные);
* рассчитывать примерную стоимость использования модуля DSPM (на основании метаданных бакетов Yandex Object Storage в источниках данных);
* просматривать информацию об [окружениях](../security-deck/concepts/workspace.md) Security Deck и контролируемых в них ресурсах, а также о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию о [коннекторах](../security-deck/concepts/workspace.md#connectors);
* просматривать информацию о проверках инфраструктуры на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards) и их результатах, а также о заданиях таких проверок и [исключениях](../security-deck/concepts/cspm.md#exceptions) из правил проверок, указанных в настройках [модуля CSPM](../security-deck/concepts/cspm.md);
* просматривать информацию о настройках [модуля KSPM](../security-deck/concepts/kspm.md), [кластерах](../managed-kubernetes/concepts/index.md#kubernetes-cluster) Managed Service for Kubernetes, подключенных к KSPM, исключениях из правил, исключениях из области контроля, пользователях KSPM и операциях в модуле;
* просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks) и назначенных правах доступа к ним;
* просматривать информацию об [алертах](../security-deck/concepts/alerts.md) и назначенных правах доступа к ним;
* просматривать дополнительную информацию об алертах и их источниках, а также перечень затронутых ресурсов и рекомендации по устранению проблем;
* просматривать полный список плейбуков в Yandex Security Deck;
* просматривать информацию о заданиях сканирования [модуля VM](../security-deck/concepts/vulnerability-management.md) и результаты сканирования в рамках этих заданий;
* просматривать информацию о правилах контроля безопасности [модуля TD](../security-deck/concepts/threat-detector.md) и назначенных правах доступа к нему.

{% endcut %}

Включает разрешения, предоставляемые ролями `access-transparency.viewer`, `dspm.viewer`, `cspm.viewer`, `kspm.viewer`, `security-deck.alertSinks.viewer`, `vulnerability-manager.viewer`, `threat-detector.viewer` и `soar.viewer`.

Для экспорта результатов сканирований на наличие чувствительной информации в модуле DSPM дополнительно необходимы роли `storage.uploader` на бакет, в котором будут сохранены результаты, и `kms.keys.encrypter` на ключ шифрования, если бакет зашифрован.

#### security-deck.editor {#security-deck-editor}

Роль `security-deck.editor` позволяет управлять подписками на события доступа к ресурсам организации со стороны сотрудников Yandex Cloud, управлять окружениями, алертами и приемниками алертов, а также ресурсами модулей DSPM, CSPM, KSPM, VM и TD. Роль не позволяет просматривать замаскированные и необработанные данные.

{% cut "Пользователи с этой ролью могут:" %}

* выбирать [платежный аккаунт](../billing/concepts/billing-account.md) в модуле Access Transparency;
* просматривать информацию о подписках на события доступа к ресурсам организации со стороны сотрудников Yandex Cloud, а также создавать, удалять и отменять удаление таких подписок;
* просматривать список событий доступа к ресурсам организации со стороны сотрудников Yandex Cloud;
* выражать согласие или несогласие с результатами подготовленного нейросетью анализа событий доступа к ресурсам организации со стороны сотрудников Yandex Cloud;
* просматривать информацию о профилях DSPM и использовать их;
* просматривать информацию об [источниках данных](../security-deck/concepts/dspm.md#data-source) DSPM и их областях сканирований, а также создавать, изменять, использовать и удалять такие источники;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/dspm.md#scanning) DSPM на наличие чувствительной информации, а также создавать, запускать, приостанавливать, возобновлять, изменять и удалять такие задания;
* просматривать информацию о сканированиях на наличие чувствительной информации, а также создавать, приостанавливать, возобновлять, изменять и удалять их;
* просматривать информацию о результатах и ошибках [непрерывных сканирований изменений](../security-deck/concepts/dspm.md#change-scaning) и [регулярных сканирований](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации в модуле DSPM (только незамаскированные данные);
* скачивать и экспортировать результаты сканирований на наличие чувствительной информации в модуле DSPM (только незамаскированные данные);
* просматривать информацию о типах и [категориях](../security-deck/concepts/dspm.md#data-categories) данных DSPM;
* рассчитывать примерную стоимость использования модуля DSPM (на основании метаданных бакетов Yandex Object Storage в источниках данных);
* просматривать метаданные [бакетов](../storage/concepts/bucket.md);
* просматривать информацию об [окружениях](../security-deck/concepts/workspace.md) Security Deck и контролируемых в них ресурсах, а также о назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, изменять и удалять окружения Security Deck;
* просматривать информацию о [коннекторах](../security-deck/concepts/workspace.md#connectors), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о проверках инфраструктуры на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards), заданным в настройках [модуля CSPM](../security-deck/concepts/cspm.md), а также удалять проверки;
* просматривать информацию о заданиях проверок модуля CSPM;
* запускать проверку на соответствие правилам контроля безопасности модуля CSPM вручную;
* просматривать результаты проверок безопасности модуля CSPM;
* создавать, приостанавливать, возобновлять, изменять и удалять задания проверок модуля CSPM;
* просматривать заданные [исключения](../security-deck/concepts/cspm.md#exceptions) из правил проверок модуля CSPM, а также создавать и удалять такие исключения;
* задействовать, настраивать и отключать [модуль KSPM](../security-deck/concepts/kspm.md), создавать, изменять и удалять исключения из правил, а также исключения из области контроля;
* просматривать информацию о [кластерах](../managed-kubernetes/concepts/index.md#kubernetes-cluster) Managed Service for Kubernetes, подключенных к KSPM, пользователях KSPM и операциях в модуле;
* просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks) и назначенных правах доступа к ним;
* создавать, использовать, изменять и удалять приемники алертов;
* просматривать информацию об [алертах](../security-deck/concepts/alerts.md) и назначенных правах доступа к ним;
* просматривать дополнительную информацию об алертах и их источниках, а также перечень затронутых ресурсов и рекомендации по устранению проблем;
* просматривать полный список плейбуков, а также включать и выключать плейбуки в Yandex Security Deck;
* создавать, изменять и удалять алерты;
* просматривать список комментариев к алертам, а также создавать, изменять и удалять комментарии;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/vulnerability-management.md#scanning) модуля Управление уязвимостями, а также редактировать такие задания;
* запускать задания сканирования [модуля Управление уязвимостями](../security-deck/concepts/vulnerability-management.md) и просматривать их результаты;
* просматривать информацию о правилах контроля безопасности [модуля TD](../security-deck/concepts/threat-detector.md), а также создавать исключения из правил контроля безопасности;
* просматривать информацию о назначенных правах доступа к модулю TD.

{% endcut %}

Включает разрешения, предоставляемые ролями `access-transparency.editor`, `dspm.editor`, `cspm.editor`, `kspm.editor`, `security-deck.alertSinks.editor`, `vulnerability-manager.editor`, `threat-detector.editor` и `soar.editor`.

Для экспорта результатов сканирований на наличие чувствительной информации в модуле DSPM дополнительно необходимы роли `storage.uploader` на бакет, в котором будут сохранены результаты, и `kms.keys.encrypter` на ключ шифрования, если бакет зашифрован.

#### security-deck.admin {#security-deck-admin}

Роль `security-deck.admin` позволяет управлять подписками на события доступа к ресурсам организации со стороны сотрудников Yandex Cloud, управлять окружениями, алертами и приемниками алертов, а также ресурсами модулей DSPM, CSPM, KSPM, VM и TD. Роль позволяет просматривать замаскированные и необработанные данные в результатах сканирования.

{% cut "Пользователи с этой ролью могут:" %}

* выбирать [платежный аккаунт](../billing/concepts/billing-account.md) в модуле Access Transparency;
* просматривать информацию о подписках на события доступа к ресурсам организации со стороны сотрудников Yandex Cloud, а также создавать, удалять и отменять удаление таких подписок;
* просматривать список событий доступа к ресурсам организации со стороны сотрудников Yandex Cloud;
* выражать согласие или несогласие с результатами подготовленного нейросетью анализа событий доступа к ресурсам организации со стороны сотрудников Yandex Cloud;
* просматривать информацию о профилях DSPM и использовать их;
* просматривать информацию об [источниках данных](../security-deck/concepts/dspm.md#data-source) DSPM и их областях сканирований, а также создавать, изменять, использовать и удалять такие источники;
* использовать ресурсы Yandex Cloud в источниках данных DSPM;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/dspm.md#scanning) DSPM на наличие чувствительной информации, а также создавать, запускать, приостанавливать, возобновлять, изменять и удалять такие задания;
* просматривать информацию о сканированиях на наличие чувствительной информации, а также создавать, приостанавливать, возобновлять, изменять и удалять их;
* просматривать информацию о результатах и ошибках [непрерывных сканирований изменений](../security-deck/concepts/dspm.md#change-scaning) и [регулярных сканирований](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации в модуле DSPM, в том числе замаскированные и необработанные данные;
* скачивать и экспортировать результаты сканирований на наличие чувствительной информации в модуле DSPM, в том числе замаскированные и необработанные данные;
* просматривать информацию о типах и [категориях](../security-deck/concepts/dspm.md#data-categories) данных DSPM;
* рассчитывать примерную стоимость использования модуля DSPM (на основании метаданных бакетов Yandex Object Storage в источниках данных);
* просматривать метаданные [бакетов](../storage/concepts/bucket.md);
* просматривать информацию об [окружениях](../security-deck/concepts/workspace.md) Security Deck и контролируемых в них ресурсах, а также создавать, изменять и удалять окружения Security Deck;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к окружениям Security Deck и изменять такие права доступа;
* просматривать информацию о [коннекторах](../security-deck/concepts/workspace.md#connectors), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о проверках инфраструктуры на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards), заданным в настройках [модуля CSPM](../security-deck/concepts/cspm.md), а также удалять проверки;
* просматривать информацию о заданиях проверок модуля CSPM;
* запускать проверку на соответствие правилам контроля безопасности модуля CSPM вручную;
* просматривать результаты проверок безопасности модуля CSPM;
* создавать, приостанавливать, возобновлять, изменять и удалять задания проверок модуля CSPM;
* просматривать заданные [исключения](../security-deck/concepts/cspm.md#exceptions) из правил проверок модуля CSPM, а также создавать и удалять такие исключения;
* задействовать, настраивать и отключать [модуль KSPM](../security-deck/concepts/kspm.md), создавать, изменять и удалять исключения из правил, а также исключения из области контроля;
* просматривать информацию о [кластерах](../managed-kubernetes/concepts/index.md#kubernetes-cluster) Managed Service for Kubernetes, подключенных к KSPM, пользователях KSPM и операциях в модуле;
* просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о назначенных правах доступа к приемникам алертов и изменять такие права доступа;
* просматривать информацию об [алертах](../security-deck/concepts/alerts.md), а также создавать, изменять и удалять их;
* просматривать информацию о назначенных правах доступа к алертам и изменять такие права доступа;
* просматривать дополнительную информацию об алертах и их источниках, а также перечень затронутых ресурсов и рекомендации по устранению проблем;
* просматривать полный список плейбуков, а также включать и выключать плейбуки в Yandex Security Deck;
* просматривать список комментариев к алертам, а также создавать, изменять и удалять комментарии;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/vulnerability-management.md#scanning) модуля Управление уязвимостями, а также редактировать такие задания;
* запускать задания сканирования [модуля Управление уязвимостями](../security-deck/concepts/vulnerability-management.md) и просматривать их результаты;
* просматривать информацию о правилах контроля безопасности [модуля TD](../security-deck/concepts/threat-detector.md), а также создавать исключения из правил контроля безопасности;
* просматривать информацию о назначенных правах доступа к модулю TD, а также изменять их.

{% endcut %}

Включает разрешения, предоставляемые ролями `access-transparency.admin`, `dspm.admin`, `cspm.admin`, `kspm.admin`, `security-deck.alertSinks.admin`, `vulnerability-manager.admin` и `threat-detector.admin`.

Для экспорта результатов сканирований на наличие чувствительной информации в модуле DSPM дополнительно необходимы роли `storage.uploader` на бакет, в котором будут сохранены результаты, и `kms.keys.encrypter` на ключ шифрования, если бакет зашифрован.

Подробнее в [Общие роли Yandex Security Deck](../security-deck/security/index.md).

### Сервисные роли для контроля данных (DSPM) {#dspm-roles}

#### dspm.worker {#dspm-worker}

Роль `dspm.worker` позволяет просматривать информацию об [организации](../organization/concepts/organization.md), просматривать список [облаков](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталогов](../resource-manager/concepts/resources-hierarchy.md#folder) и [бакетов](../storage/concepts/bucket.md) в заданной пользователем [области сканирования](../security-deck/concepts/dspm.md#data-source) и информацию о них, а также просматривать данные в сканируемых бакетах.

Роль выдается [сервисному аккаунту](concepts/users/service-accounts.md), от имени которого будет выполняться [сканирование](../security-deck/concepts/dspm.md#scanning), и назначается на организацию, облако, каталог или бакет.

Роль не позволяет просматривать данные в [зашифрованных бакетах](../storage/concepts/encryption.md). Для сканирования зашифрованного бакета дополнительно назначьте сервисному аккаунту [роль](../kms/security/index.md#kms-keys-encrypter) `kms.keys.decrypter` на соответствующий [ключ шифрования](../kms/concepts/key.md), либо на каталог, облако или организацию, в которой находится этот ключ.

{% note info %}

Роль не может гарантировать доступа к бакету, если к бакету применена [политика доступа](../storage/security/policy.md) Yandex Object Storage.

{% endnote %}

#### dspm.auditor {#dspm-auditor}

Роль `dspm.auditor` позволяет просматривать информацию о ресурсах сервиса DSPM, а также о заданиях сканирования и количестве найденных угроз безопасности. Роль не позволяет просматривать замаскированные и необработанные данные.

Пользователи с этой ролью могут:
* просматривать информацию о профилях DSPM;
* просматривать информацию о результатах [анализа данных](../security-deck/concepts/dspm.md#discovery-mode) модуля DSPM;
* просматривать информацию об [источниках данных](../security-deck/concepts/dspm.md#data-source) DSPM и их областях сканирований;
* просматривать информацию о типах и [категориях данных](../security-deck/concepts/dspm.md#data-categories) DSPM;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации;
* просматривать информацию о сканированиях на наличие чувствительной информации;
* просматривать информацию о результатах и ошибках сканирований на наличие чувствительной информации (только незамаскированные данные);
* скачивать и экспортировать результаты сканирований на наличие чувствительной информации (только незамаскированные данные).

Для экспорта результатов сканирований дополнительно необходимы роли `storage.uploader` на бакет, в котором будут сохранены результаты, и `kms.keys.encrypter` на ключ шифрования, если бакет зашифрован.

#### dspm.viewer {#dspm-viewer}

Роль `dspm.viewer` позволяет просматривать информацию о ресурсах сервиса DSPM, а также о заданиях сканирования и количестве найденных угроз безопасности. Роль не позволяет просматривать замаскированные и необработанные данные.

Пользователи с этой ролью могут:
* просматривать информацию о профилях DSPM;
* просматривать информацию об [источниках данных](../security-deck/concepts/dspm.md#data-source) DSPM и их областях сканирований;
* просматривать информацию о типах и [категориях данных](../security-deck/concepts/dspm.md#data-categories) DSPM;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации;
* просматривать информацию о сканированиях на наличие чувствительной информации;
* просматривать информацию о результатах и ошибках [непрерывных сканирований изменений](../security-deck/concepts/dspm.md#change-scaning) и [регулярных сканирований](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации (только незамаскированные данные);
* скачивать и экспортировать результаты сканирований на наличие чувствительной информации (только незамаскированные данные);
* рассчитывать примерную стоимость использования модуля DSPM (на основании метаданных бакетов Yandex Object Storage в источниках данных).

Включает разрешения, предоставляемые ролью `dspm.auditor`.

Для экспорта результатов сканирований дополнительно необходимы роли `storage.uploader` на бакет, в котором будут сохранены результаты, и `kms.keys.encrypter` на ключ шифрования, если бакет зашифрован.

#### dspm.editor {#dspm-editor}

Роль `dspm.editor` позволяет использовать профили DSPM, управлять источниками данных и сканированием на наличие чувствительной информации. Роль не позволяет просматривать замаскированные и необработанные данные.

Пользователи с этой ролью могут:
* просматривать информацию о профилях DSPM и использовать их;
* просматривать информацию об [источниках данных](../security-deck/concepts/dspm.md#data-source) DSPM и их областях сканирований, а также создавать, изменять, использовать и удалять такие источники;
* просматривать информацию о типах и [категориях данных](../security-deck/concepts/dspm.md#data-categories) DSPM;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации, а также создавать, запускать, приостанавливать, возобновлять, изменять и удалять такие задания;
* просматривать информацию о сканированиях на наличие чувствительной информации, а также создавать, приостанавливать, возобновлять, изменять и удалять их;
* просматривать информацию о результатах и ошибках [непрерывных сканирований изменений](../security-deck/concepts/dspm.md#change-scaning) и [регулярных сканирований](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации (только незамаскированные данные);
* скачивать и экспортировать результаты сканирований на наличие чувствительной информации (только незамаскированные данные);
* рассчитывать примерную стоимость использования модуля DSPM (на основании метаданных бакетов Yandex Object Storage в источниках данных).

Включает разрешения, предоставляемые ролью `dspm.viewer`.

Для экспорта результатов сканирований дополнительно необходимы роли `storage.uploader` на бакет, в котором будут сохранены результаты, и `kms.keys.encrypter` на ключ шифрования, если бакет зашифрован.

#### dspm.admin {#dspm-admin}

Роль `dspm.admin` позволяет использовать профили DSPM, управлять источниками данных и сканированием на наличие чувствительной информации, в том числе просматривать замаскированные и необработанные данные в результатах сканирования.

Пользователи с этой ролью могут:
* просматривать информацию о профилях DSPM и использовать их;
* просматривать информацию об [источниках данных](../security-deck/concepts/dspm.md#data-source) DSPM и их областях сканирований, а также создавать, изменять, использовать и удалять такие источники;
* использовать ресурсы Yandex Cloud в источниках данных DSPM;
* просматривать информацию о типах и [категориях данных](../security-deck/concepts/dspm.md#data-categories) DSPM;
* просматривать информацию о заданиях [сканирования](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации, а также создавать, запускать, приостанавливать, возобновлять, изменять и удалять такие задания;
* просматривать информацию о сканированиях на наличие чувствительной информации, а также создавать, приостанавливать, возобновлять, изменять и удалять их;
* просматривать информацию о результатах и ошибках [непрерывных сканирований изменений](../security-deck/concepts/dspm.md#change-scaning) и [регулярных сканирований](../security-deck/concepts/dspm.md#scanning) на наличие чувствительной информации, в том числе замаскированные и необработанные данные;
* скачивать и экспортировать результаты сканирований на наличие чувствительной информации, в том числе замаскированные и необработанные данные;
* рассчитывать примерную стоимость использования модуля DSPM (на основании метаданных бакетов Yandex Object Storage в источниках данных).

Включает разрешения, предоставляемые ролью `dspm.editor`.

Для экспорта результатов сканирований дополнительно необходимы роли `storage.uploader` на бакет, в котором будут сохранены результаты, и `kms.keys.encrypter` на ключ шифрования, если бакет зашифрован.

Подробнее в [Управление доступом в DSPM](../security-deck/security/dspm-roles.md).

### Сервисные роли для модуля Контроль Kubernetes® (KSPM) {#kspm-roles}

#### kspm.worker {#kspm-worker}

Роль `kspm.worker` позволяет просматривать информацию о [кластерах](../managed-kubernetes/concepts/index.md#kubernetes-cluster) Managed Service for Kubernetes и устанавливать в них компоненты [модуля KSPM](../security-deck/concepts/kspm.md).

Роль выдается [сервисному аккаунту](concepts/users/service-accounts.md), от имени которого будут выполняться проверки кластера, и назначается на организацию, облако или каталог. Этот сервисный аккаунт указывается при [создании](../security-deck/operations/workspaces/create.md) окружения.

#### kspm.auditor {#kspm-auditor}

Роль `kspm.auditor` позволяет просматривать информацию о настройках [модуля KSPM](../security-deck/concepts/kspm.md), операциях в модуле и списке исключений из правил.

#### kspm.viewer {#kspm-viewer}

Роль `kspm.viewer` позволяет просматривать информацию о настройках [модуля KSPM](../security-deck/concepts/kspm.md), [кластерах](../managed-kubernetes/concepts/index.md#kubernetes-cluster) Managed Service for Kubernetes, подключенных к KSPM, исключениях из правил, исключениях из области контроля, пользователях KSPM и операциях в модуле.

Включает разрешения, предоставляемые ролью `kspm.auditor`.

#### kspm.editor {#kspm-editor}

Роль `kspm.editor` позволяет задействовать, настраивать и отключать [модуль KSPM](../security-deck/concepts/kspm.md), создавать, изменять и удалять исключения из правил, а также исключения из области контроля, просматривать информацию о [кластерах](../managed-kubernetes/concepts/index.md#kubernetes-cluster) Managed Service for Kubernetes, подключенных к KSPM, пользователях KSPM и операциях в модуле.

Включает разрешения, предоставляемые ролью `kspm.viewer`.

#### kspm.admin {#kspm-admin}

Роль `kspm.admin` позволяет задействовать, настраивать и отключать [модуль KSPM](../security-deck/concepts/kspm.md), создавать, изменять и удалять исключения из правил, а также исключения из области контроля, просматривать информацию о [кластерах](../managed-kubernetes/concepts/index.md#kubernetes-cluster) Managed Service for Kubernetes, подключенных к KSPM, пользователях KSPM и операциях в модуле.

Включает разрешения, предоставляемые ролью `kspm.editor`.

Подробнее в [Управление доступом в KSPM](../security-deck/security/kspm-roles.md).

### Сервисные роли для модуля Контроль конфигурации (CSPM) {#cspm-roles}

#### cspm.worker {#cspm-worker}

Роль `cspm.worker` позволяет просматривать информацию об [организации](../organization/concepts/organization.md), просматривать список [облаков](../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталогов](../resource-manager/concepts/resources-hierarchy.md#folder), а также информацию о них в составе контролируемых ресурсов [окружения](../security-deck/concepts/workspace.md) Security Deck.

Роль выдается [сервисному аккаунту](concepts/users/service-accounts.md), от имени которого будет выполняться проверка на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards), заданным в настройках [модуля CSPM](../security-deck/concepts/cspm.md), и назначается на организацию, облако или каталог.

#### cspm.auditor {#cspm-auditor}

Роль `cspm.auditor` позволяет просматривать информацию о проверках инфраструктуры на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards), а также о заданиях таких проверок, указанных в настройках [модуля CSPM](../security-deck/concepts/cspm.md).

#### cspm.viewer {#cspm-viewer}

Роль `cspm.viewer` позволяет просматривать информацию о проверках инфраструктуры на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards) и их результатах, а также о заданиях таких проверок и [исключениях](../security-deck/concepts/cspm.md#exceptions) из правил проверок, указанных в настройках [модуля CSPM](../security-deck/concepts/cspm.md).

Включает разрешения, предоставляемые ролью `cspm.auditor`.

#### cspm.editor {#cspm-editor}

Роль `cspm.editor` позволяет управлять заданиями проверок инфраструктуры на соответствие стандартам безопасности модуля CSPM и исключениями из правил проверок, а также запускать такие проверки вручную.

Пользователи с этой ролью могут:
* просматривать информацию о проверках инфраструктуры на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards), заданным в настройках [модуля CSPM](../security-deck/concepts/cspm.md), а также удалять проверки;
* просматривать информацию о заданиях проверок модуля CSPM;
* запускать проверку на соответствие правилам контроля безопасности модуля CSPM вручную;
* просматривать результаты проверок безопасности модуля CSPM;
* создавать, приостанавливать, возобновлять, изменять и удалять задания проверок модуля CSPM;
* просматривать заданные [исключения](../security-deck/concepts/cspm.md#exceptions) из правил проверок модуля CSPM, а также создавать и удалять такие исключения.

Включает разрешения, предоставляемые ролью `cspm.viewer`.

#### cspm.admin {#cspm-admin}

Роль `cspm.admin` позволяет управлять заданиями проверок инфраструктуры на соответствие стандартам безопасности модуля CSPM и исключениями из правил проверок, а также запускать такие проверки вручную.

Пользователи с этой ролью могут:
* просматривать информацию о проверках инфраструктуры на соответствие [стандартам безопасности](../security-deck/concepts/cspm.md#standards), заданным в настройках [модуля CSPM](../security-deck/concepts/cspm.md), а также удалять проверки;
* просматривать информацию о заданиях проверок модуля CSPM;
* запускать проверку на соответствие правилам контроля безопасности модуля CSPM вручную;
* просматривать результаты проверок безопасности модуля CSPM;
* создавать, приостанавливать, возобновлять, изменять и удалять задания проверок модуля CSPM;
* просматривать заданные [исключения](../security-deck/concepts/cspm.md#exceptions) из правил проверок модуля CSPM, а также создавать и удалять такие исключения.

Включает разрешения, предоставляемые ролью `cspm.editor`.

Подробнее в [Управление доступом в CSPM](../security-deck/security/cspm-roles.md).

### Сервисные роли для модуля Обнаружение угроз (TD) {#td-roles}

#### threat-detector.worker {#threat-detector-worker}

Роль `threat-detector.worker` позволяет просматривать логи, регистрируемые в инфраструктуре клиента, с помощью сервиса [Yandex Audit Trails](../audit-trails/index.md).

Роль выдается [сервисному аккаунту](concepts/users/service-accounts.md), от имени которого будет выполняться контроль безопасности с использованием модуля Обнаружение угроз, и назначается на организацию, облако или каталог. Этот сервисный аккаунт указывается при [создании](../security-deck/operations/workspaces/create.md) окружения.

#### threat-detector.auditor {#threat-detector-auditor}

Роль `threat-detector.auditor` позволяет просматривать информацию о правилах контроля безопасности [модуля Обнаружение угроз](../security-deck/concepts/threat-detector.md) и назначенных [правах доступа](concepts/access-control/index.md) к нему.

#### threat-detector.viewer {#threat-detector-viewer}

Роль `threat-detector.viewer` позволяет просматривать информацию о правилах контроля безопасности [модуля Обнаружение угроз](../security-deck/concepts/threat-detector.md) и назначенных [правах доступа](concepts/access-control/index.md) к нему.

Включает разрешения, предоставляемые ролью `threat-detector.auditor`.

#### threat-detector.editor {#threat-detector-editor}

Роль `threat-detector.editor` позволяет просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к [модулю Обнаружение угроз](../security-deck/concepts/threat-detector.md) и правилах контроля безопасности этого модуля, а также создавать исключения из правил контроля безопасности.

Включает разрешения, предоставляемые ролью `threat-detector.viewer`.

#### threat-detector.admin {#threat-detector-admin}

Роль `threat-detector.admin` позволяет просматривать информацию о правилах контроля безопасности [модуля Обнаружение угроз](../security-deck/concepts/threat-detector.md), создавать исключения из правил контроля безопасности, а также просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к модулю Обнаружение угроз и изменять их.

Включает разрешения, предоставляемые ролью `threat-detector.editor`.

Подробнее в [Управление доступом в TD](../security-deck/security/td-roles.md).

### Сервисные роли для модуля Управление уязвимостями (VM) {#vm-roles}

#### vulnerability-manager.auditor {#vulnerability-manager-auditor}

Роль `vulnerability-manager.auditor` позволяет просматривать результаты сканирования [модуля Управление уязвимостями](../security-deck/concepts/vulnerability-management.md).

#### vulnerability-manager.viewer {#vulnerability-manager-viewer}

Роль `vulnerability-manager.viewer` позволяет просматривать информацию о заданиях сканирования [модуля Управление уязвимостями](../security-deck/concepts/vulnerability-management.md) и результаты сканирования в рамках этих заданий.

Включает разрешения, предоставляемые ролью `vulnerability-manager.auditor`.

#### vulnerability-manager.editor {#vulnerability-manager-editor}

Роль `vulnerability-manager.editor` позволяет просматривать информацию о заданиях сканирования [модуля Управление уязвимостями](../security-deck/concepts/vulnerability-management.md), запускать и изменять такие задания, а также просматривать результаты их выполнения.

Включает разрешения, предоставляемые ролью `vulnerability-manager.viewer`.

#### vulnerability-manager.admin {#vulnerability-manager-admin}

Роль `vulnerability-manager.admin` позволяет просматривать информацию о заданиях сканирования [модуля Управление уязвимостями](../security-deck/concepts/vulnerability-management.md), запускать и изменять такие задания, а также просматривать результаты их выполнения.

Включает разрешения, предоставляемые ролью `vulnerability-manager.editor`.

Подробнее в [Управление доступом в VM](../security-deck/security/vm-roles.md).

### Сервисные роли для анализа данных Access Transparency {#access-transparency-roles}

#### access-transparency.viewer {#access-transparency-viewer}

Роль `access-transparency.viewer` позволяет просматривать список событий доступа к ресурсам организации со стороны сотрудников Yandex Cloud, а также выражать согласие или несогласие с результатами подготовленного нейросетью анализа таких событий.

#### access-transparency.editor {#access-transparency-editor}

Роль `access-transparency.editor` позволяет выбирать платежный аккаунт в модуле Access Transparency, управлять подписками организации на события доступа к ресурсам организации со стороны сотрудников Yandex Cloud, просматривать список таких событий, а также выражать согласие или несогласие с результатами подготовленного нейросетью анализа таких событий.

Включает разрешения, предоставляемые ролями `access-transparency.billingProvider` и `access-transparency.subscriptionManager`.

#### access-transparency.admin {#access-transparency-admin}

Роль `access-transparency.admin` позволяет выбирать платежный аккаунт в модуле Access Transparency, управлять подписками организации на события доступа к ресурсам организации со стороны сотрудников Yandex Cloud, просматривать список таких событий, а также выражать согласие или несогласие с результатами подготовленного нейросетью анализа таких событий.

Включает разрешения, предоставляемые ролью `access-transparency.editor`.

#### access-transparency.billingProvider {#access-transparency-billingProvider}

Роль `access-transparency.billingProvider` позволяет выбирать платежный аккаунт в модуле Access Transparency.

#### access-transparency.subscriptionManager {#access-transparency-subscriptionManager}

Роль `access-transparency.subscriptionManager` позволяет управлять подписками организации на события доступа к ресурсам организации со стороны сотрудников Yandex Cloud, просматривать список таких событий, а также выражать согласие или несогласие с результатами подготовленного нейросетью анализа таких событий.

Включает разрешения, предоставляемые ролью `access-transparency.viewer`.

Подробнее в [Управление доступом в Access Transparency](../security-deck/security/access-transparency-roles.md).

### Сервисные роли для модуля Алерты {#alerts-roles}

#### security-deck.alertSinks.user {#security-deck-alertSinks-user}

Роль `security-deck.alertSinks.user` позволяет просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks) и использовать их.

#### security-deck.alertSinks.auditor {#security-deck-alertSinks-auditor}

Роль `security-deck.alertSinks.auditor` позволяет просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks) и назначенных [правах доступа](concepts/access-control/index.md) к ним.

#### security-deck.alertSinks.viewer {#security-deck-alertSinks-viewer}

Роль `security-deck.alertSinks.viewer` позволяет просматривать информацию об алертах и приемниках алертов, а также о назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию об [алертах](../security-deck/concepts/alerts.md) и назначенных правах доступа к ним;
* просматривать дополнительную информацию об алертах и их источниках, а также перечень затронутых ресурсов и рекомендации по устранению проблем.

Включает разрешения, предоставляемые ролью `security-deck.alertSinks.auditor`.

#### security-deck.alertSinks.editor {#security-deck-alertSinks-editor}

Роль `security-deck.alertSinks.editor` позволяет управлять приемниками алертов, алертами и комментариями в них.

Пользователи с этой ролью могут:
* просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks) и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* создавать, использовать, изменять и удалять приемники алертов;
* просматривать информацию об [алертах](../security-deck/concepts/alerts.md) и назначенных правах доступа к ним;
* просматривать дополнительную информацию об алертах и их источниках, а также перечень затронутых ресурсов и рекомендации по устранению проблем;
* создавать, изменять и удалять алерты;
* просматривать список комментариев к алертам, а также создавать, изменять и удалять комментарии.

Включает разрешения, предоставляемые ролями `security-deck.alertSinks.viewer` и `security-deck.alertSinks.user`.

#### security-deck.alertSinks.admin {#security-deck-alertSinks-admin}

Роль `security-deck.alertSinks.admin` позволяет управлять приемниками алертов и алертами, а также доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о [приемниках алертов](../security-deck/concepts/workspace.md#alert-sinks), а также создавать, использовать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к приемникам алертов и изменять такие права доступа;
* просматривать информацию об [алертах](../security-deck/concepts/alerts.md), а также создавать, изменять и удалять их;
* просматривать информацию о назначенных правах доступа к алертам и изменять такие права доступа;
* просматривать дополнительную информацию об алертах и их источниках, а также перечень затронутых ресурсов и рекомендации по устранению проблем;
* просматривать список комментариев к алертам, а также создавать, изменять и удалять комментарии.

Включает разрешения, предоставляемые ролью `security-deck.alertSinks.editor`.

#### soar.viewer {#soar-viewer}

Роль `soar.viewer` позволяет просматривать полный список [плейбуков](../security-deck/concepts/playbook.md) в Yandex Security Deck.

#### soar.editor {#soar-editor}

Роль `soar.editor` позволяет просматривать полный список [плейбуков](../security-deck/concepts/playbook.md), а также включать и выключать плейбуки в Yandex Security Deck.

Включает разрешения, предоставляемые ролью `soar.viewer`.

Подробнее в [Управление доступом в модуле Алерты](../security-deck/security/alerts-roles.md).


## Yandex Serverless Containers {#serverless-containers-roles}

#### serverless-containers.auditor {#serverless-containers-auditor}

Роль `serverless-containers.auditor` позволяет просматривать информацию о [контейнерах](../serverless-containers/concepts/container.md), кроме информации о [переменных](../serverless-containers/concepts/runtime.md#environment-variables) окружения [ревизии](../serverless-containers/concepts/container.md#revision).

#### serverless-containers.viewer {#serverless-containers-viewer}

Роль `serverless-containers.viewer` позволяет просматривать информацию о контейнерах, а также об облаке и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о [контейнерах](../serverless-containers/concepts/container.md), в том числе о [переменных](../serverless-containers/concepts/runtime.md#environment-variables) окружения [ревизии](../serverless-containers/concepts/container.md#revision);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к контейнерам;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `serverless-containers.auditor`.

#### serverless-containers.editor {#serverless-containers-editor}

Роль `serverless-containers.editor` позволяет управлять контейнерами и просматривать информацию о них, а также об облаке и каталоге.

Пользователи с этой ролью могут:
* создавать, вызывать, изменять и удалять [контейнеры](../serverless-containers/concepts/container.md);
* просматривать информацию о контейнерах, в том числе о [переменных](../serverless-containers/concepts/runtime.md#environment-variables) окружения [ревизии](../serverless-containers/concepts/container.md#revision), а также о назначенных [правах доступа](concepts/access-control/index.md) к контейнерам;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `serverless-containers.viewer`.

#### serverless-containers.admin {#serverless-containers-admin}

Роль `serverless-containers.admin` позволяет управлять контейнерами и доступом к ним, а также просматривать информацию о контейнерах, облаке и каталоге.

Пользователи с этой ролью могут:
* создавать, вызывать, изменять и удалять [контейнеры](../serverless-containers/concepts/container.md);
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к контейнерам и изменять права доступа;
* просматривать информацию о контейнерах, в том числе о [переменных](../serverless-containers/concepts/runtime.md#environment-variables) окружения [ревизии](../serverless-containers/concepts/container.md#revision);
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `serverless-containers.editor`.

#### serverless-containers.containerInvoker {#serverless-containers-containerinvoker}

Роль `serverless-containers.containerInvoker` позволяет вызывать [контейнеры](../serverless-containers/concepts/container.md).

Подробнее в [Управление доступом в Serverless Containers](../serverless-containers/security/index.md).


## Yandex SIEM {#yandex-siem-roles}

#### ycem.inspector {#ycem-inspector}

Роль `ycem.inspector` позволяет управлять запросами, расследованиями и датасетами.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [расследованиях](../siem/concepts/investigations.md), а также создавать, обновлять, удалять и выполнять расследования;
* просматривать информацию о [датасетах](../siem/concepts/investigations.md#datasets-schema), а также создавать, обновлять и удалять датасеты;
* просматривать информацию о [запросах](../siem/concepts/queries.md), а также создавать, обновлять, удалять и выполнять запросы;
* просматривать информацию об [инстансах](../siem/concepts/index.md) Yandex SIEM.

{% endcut %}

#### ycem.executor {#ycem-executor}

Роль `ycem.executor` позволяет управлять запросами, расследованиями, датасетами, а также правилами корреляции.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [расследованиях](../siem/concepts/investigations.md), а также создавать, обновлять, удалять и выполнять расследования;
* просматривать информацию о [датасетах](../siem/concepts/investigations.md#datasets-schema) и их содержимом, а также создавать, обновлять и удалять датасеты;
* просматривать информацию о [запросах](../siem/concepts/queries.md), а также создавать, обновлять, удалять и выполнять запросы;
* просматривать информацию о [правилах корреляции](../siem/concepts/correlation-rules.md#correlation-rules), а также обновлять правила корреляции;
* просматривать информацию об [исключениях](../siem/concepts/correlation-rules.md#exceptions), а также список запросов, которые используют эти исключения;
* просматривать информацию об [инстансах](../siem/concepts/index.md) Yandex SIEM и версии их компонентов.

{% endcut %}

Включает разрешения, предоставляемые ролью `ycem.inspector`.

Подробнее в [Управление доступом в Yandex SIEM](../siem/security/index.md).


## Yandex SmartCaptcha {#captcha-roles}

#### smart-captcha.auditor {#smart-captcha-auditor}

Роль `smart-captcha.auditor` позволяет просматривать информацию о [капчах](../smartcaptcha/concepts/validation.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним.

#### smart-captcha.viewer {#smart-captcha-viewer}

Роль `smart-captcha.viewer` позволяет просматривать информацию о [капчах](../smartcaptcha/concepts/validation.md) и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также получать [ключи](../smartcaptcha/concepts/keys.md) капчи.

Включает разрешения, предоставляемые ролью `smart-captcha.auditor`.

#### smart-captcha.editor {#smart-captcha-editor}

Роль `smart-captcha.editor` позволяет управлять капчами, просматривать информацию о них и получать ключи капчи.

Пользователи с этой ролью могут:
* просматривать информацию о [капчах](../smartcaptcha/concepts/validation.md), а также создавать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к капчам;
* получать [ключи капчи](../smartcaptcha/concepts/keys.md).

Включает разрешения, предоставляемые ролью `smart-captcha.viewer`.

#### smart-captcha.admin {#smart-captcha-admin}

Роль `smart-captcha.admin` позволяет управлять капчами и доступом к ним, а также получать ключи капчи.

Пользователи с этой ролью могут:
* просматривать информацию о [капчах](../smartcaptcha/concepts/validation.md), а также создавать, изменять и удалять их;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к капчам и изменять такие права доступа;
* получать [ключи капчи](../smartcaptcha/concepts/keys.md).

Включает разрешения, предоставляемые ролью `smart-captcha.editor`.

Подробнее в [Управление доступом в SmartCaptcha](../smartcaptcha/security/index.md).


## Yandex Smart Web Security {#sws-roles}

#### smart-web-security.auditor {#smart-web-security-auditor}

Роль `smart-web-security.auditor` позволяет просматривать метаданные ресурсов сервиса Smart Web Security, а также информацию об облаке и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о [профилях безопасности](../smartwebsecurity/concepts/profiles.md);
* просматривать список [ресурсов](../smartwebsecurity/operations/host-connect.md), к которым подключен профиль безопасности;
* просматривать информацию о [профилях WAF](../smartwebsecurity/concepts/waf.md);
* просматривать информацию о [профилях ARL](../smartwebsecurity/concepts/arl.md);
* просматривать информацию о [прокси-серверах](../smartwebsecurity/concepts/domain-protect.md#proxy);
* просматривать информацию о [списках](../smartwebsecurity/concepts/lists.md);
* просматривать информацию о [шаблонах страниц ответов](../smartwebsecurity/concepts/response-templates.md);
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Назначить роль `smart-web-security.auditor` может пользователь с ролью `admin` в облаке или `smart-web-security.admin` в каталоге.

#### smart-web-security.viewer {#smart-web-security-viewer}

Роль `smart-web-security.viewer` позволяет просматривать информацию о ресурсах сервиса Smart Web Security, а также об облаке и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о [профилях безопасности](../smartwebsecurity/concepts/profiles.md);
* просматривать список [ресурсов](../smartwebsecurity/operations/host-connect.md), к которым подключен профиль безопасности;
* просматривать информацию о [профилях WAF](../smartwebsecurity/concepts/waf.md);
* просматривать информацию о [профилях ARL](../smartwebsecurity/concepts/arl.md);
* просматривать информацию о [прокси-серверах](../smartwebsecurity/concepts/domain-protect.md#proxy);
* просматривать информацию о [списках](../smartwebsecurity/concepts/lists.md);
* просматривать информацию о [шаблонах страниц ответов](../smartwebsecurity/concepts/response-templates.md);
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `smart-web-security.auditor`.

Назначить роль `smart-web-security.viewer` может пользователь с ролью `admin` в облаке или `smart-web-security.admin` в каталоге.

#### smart-web-security.user {#smart-web-security-user}

Роль `smart-web-security.user` позволяет просматривать информацию о ресурсах сервиса Smart Web Security, а также подключать профили безопасности к защищаемым ресурсам.

Пользователи с этой ролью могут:
* просматривать информацию о [профилях безопасности](../smartwebsecurity/concepts/profiles.md) Smart Web Security и подключать их к защищаемым ресурсам;
* просматривать список [ресурсов](../smartwebsecurity/operations/host-connect.md), к которым подключен профиль безопасности;
* просматривать информацию о [профилях WAF](../smartwebsecurity/concepts/waf.md);
* просматривать информацию о [профилях ARL](../smartwebsecurity/concepts/arl.md);
* просматривать информацию о [прокси-серверах](../smartwebsecurity/concepts/domain-protect.md#proxy);
* просматривать информацию о [списках](../smartwebsecurity/concepts/lists.md);
* просматривать информацию о [шаблонах страниц ответов](../smartwebsecurity/concepts/response-templates.md);
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `smart-web-security.viewer`.

Назначить роль `smart-web-security.user` может пользователь с ролью `admin` в облаке или `smart-web-security.admin` в каталоге.

#### smart-web-security.editor {#smart-web-security-editor}

Роль `smart-web-security.editor` позволяет использовать ресурсы сервиса Smart Web Security и управлять ими.

Пользователи с этой ролью могут:
* просматривать информацию о [профилях безопасности](../smartwebsecurity/concepts/profiles.md) Smart Web Security, создавать, изменять и удалять их, а также подключать профили безопасности к защищаемым ресурсам;
* просматривать список [ресурсов](../smartwebsecurity/operations/host-connect.md), к которым подключен профиль безопасности;
* просматривать информацию о [профилях WAF](../smartwebsecurity/concepts/waf.md), а также создавать, изменять, использовать и удалять их;
* просматривать информацию о [профилях ARL](../smartwebsecurity/concepts/arl.md), а также создавать, изменять, использовать и удалять их;
* просматривать информацию о [прокси-серверах](../smartwebsecurity/concepts/domain-protect.md#proxy), а также создавать, изменять и удалять их;
* просматривать информацию о [списках](../smartwebsecurity/concepts/lists.md), а также создавать, изменять, использовать и удалять их;
* просматривать информацию о [шаблонах страниц ответов](../smartwebsecurity/concepts/response-templates.md), а также создавать, изменять, использовать и удалять их;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `smart-web-security.user`.

Назначить роль `smart-web-security.editor` может пользователь с ролью `admin` в облаке или `smart-web-security.admin` в каталоге.

#### smart-web-security.admin {#smart-web-security-admin}

Роль `smart-web-security.admin` позволяет использовать ресурсы сервиса Smart Web Security и управлять ими.

Пользователи с этой ролью могут:
* просматривать информацию о [профилях безопасности](../smartwebsecurity/concepts/profiles.md) Smart Web Security, создавать, изменять и удалять их, а также подключать профили безопасности к защищаемым ресурсам;
* просматривать список [ресурсов](../smartwebsecurity/operations/host-connect.md), к которым подключен профиль безопасности;
* просматривать информацию о [профилях WAF](../smartwebsecurity/concepts/waf.md), а также создавать, изменять, использовать и удалять их;
* просматривать информацию о [профилях ARL](../smartwebsecurity/concepts/arl.md), а также создавать, изменять, использовать и удалять их;
* просматривать информацию о [прокси-серверах](../smartwebsecurity/concepts/domain-protect.md#proxy), а также создавать, изменять и удалять их;
* просматривать информацию о [списках](../smartwebsecurity/concepts/lists.md), а также создавать, изменять, использовать и удалять их;
* просматривать информацию о [шаблонах страниц ответов](../smartwebsecurity/concepts/response-templates.md), а также создавать, изменять, использовать и удалять их;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `smart-web-security.editor`.

Назначить роль `smart-web-security.admin` может пользователь с ролью `admin` в облаке.

Подробнее в [Управление доступом в Smart Web Security](../smartwebsecurity/security/index.md).


## Yandex SpeechKit {#speechkit-roles}

#### ai.speechkit-stt.user {#ai-speechkit-stt-user}

Роль `ai.speechkit-stt.user` позволяет использовать функциональность [распознавания речи](https://aistudio.yandex.ru/docs/ru/speechkit/stt/) в сервисе Yandex AI Studio, а также просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](https://aistudio.yandex.ru/docs/ru/speechkit/concepts/limits#speechkit-quotas) сервиса.

#### ai.speechkit-tts.user {#ai-speechkit-tts-user}

Роль `ai.speechkit-tts.user` позволяет использовать функциональность [синтеза речи](https://aistudio.yandex.ru/docs/ru/speechkit/tts/) в сервисе Yandex AI Studio, а также просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](https://aistudio.yandex.ru/docs/ru/speechkit/concepts/limits#speechkit-quotas) сервиса.

Подробнее в [Управление доступом в SpeechKit](https://aistudio.yandex.ru/docs/ru/speechkit/security/index).


## Yandex SpeechSense {#speechsense-roles}

#### speech-sense.auditor {#speechsense-auditor}

Роль `speech-sense.auditor` позволяет просматривать название, описание и список участников [проекта](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#project) или [пространства](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#space) и всех его проектов. Роль не дает доступа к данным проекта.

#### speech-sense.viewer {#speechsense-viewer}

Роль `speech-sense.viewer` позволяет просматривать характеристики [проекта](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#project) или [пространства](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#space), список участников, список [подключений](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#connection) и дашборды.

Включает разрешения, предоставляемые ролью `speech-sense.auditor`.

#### speech-sense.editor {#speechsense-editor}

Роль `speech-sense.editor` позволяет редактировать [проект](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#project), его описание, дашборды и алерты, создавать и редактировать его классификаторы и запускать анализ. Назначенная на [пространство](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#space) роль позволяет редактировать пространство и создавать в нем проекты, [подключения](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#connection) и [словари](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/dictionaries).

Включает разрешения, предоставляемые ролями `speech-sense.viewer` и `speech-sense.spaces.creator`.

#### speech-sense.admin {#speechsense-admin}

Роль `speech-sense.admin`, назначенная на [пространство](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#space) или [проект](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#project), позволяет выполнять любые действия в нем: просматривать [диалоги](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/dialogs), редактировать [подключения](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#connection), запускать [анализ](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/assistants#analysis). Роль дает право назначать роли другим пользователям.

Включает разрешения, предоставляемые ролями `speech-sense.editor` и `speech-sense.data.editor`.

#### speech-sense.spaces.creator {#speechsense-spaces-creator}

Роль `speech-sense.spaces.creator` позволяет создавать [пространства](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#space) в SpeechSense.

#### speech-sense.data.viewer {#speechsense-data-viewer}

Роль `speech-sense.data.viewer` позволяет просматривать название и описание [проекта](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#project), список [подключений](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#connection) и дашборды, список участников проекта, а также дает возможность искать по документам, прослушивать [диалоги](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/dialogs) и просматривать текстовые [расшифровки](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/dialogs#contents). При назначении роли на пространство дает возможность просматривать все проекты этого [пространства](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#space), но не дает права редактировать их.

#### speech-sense.data.editor {#speechsense-data-editor}

Роль `speech-sense.data.editor` позволяет загружать [диалоги](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/dialogs) в [подключения](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#connection) [проекта](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#project) или [пространства](https://aistudio.yandex.ru/docs/ru/speechsense/concepts/resources-hierarchy#space), оценивать диалоги и писать комментарии к ним в системе.

Включает разрешения, предоставляемые ролью `speech-sense.data.viewer`.

Пользователи с ролями вида `speech-sense.data.*` могут просматривать и оценивать содержимое документов, но не имеют доступа к агрегированной информации.

Подробнее в [Управление доступом в SpeechSense](https://aistudio.yandex.ru/docs/ru/speechsense/security/).


## Yandex Translate {#translate-roles}

#### ai.translate.user {#translate-user}

Роль `ai.translate.user` позволяет использовать функциональность [перевода текста](https://aistudio.yandex.ru/docs/ru/translate/concepts/) в сервисе Yandex AI Studio, а также просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits) сервиса.

Подробнее в [Управление доступом в Translate](https://aistudio.yandex.ru/docs/ru/translate/security/index).


## Yandex Virtual Private Cloud {#vpc-roles}

#### vpc.auditor {#vpc-auditor}

Роль `vpc.auditor` позволяет просматривать метаданные сервиса, в том числе информацию об облачных сетях, подсетях, таблицах маршрутизации, шлюзах, группах безопасности и IP-адресах, а также о квотах и операциях с ресурсами сервиса.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

#### vpc.viewer {#vpc-viewer}

Роль `vpc.viewer` позволяет просматривать информацию об облачных сетях, подсетях, таблицах маршрутизации, шлюзах, группах безопасности и IP-адресах, а также о квотах и операциях с ресурсами сервиса.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `vpc.auditor`.

#### vpc.user {#vpc-user}

Роль `vpc.user` позволяет использовать облачные сети, подсети, таблицы маршрутизации, шлюзы, группы безопасности и IP-адреса, получать информацию об этих ресурсах, а также о квотах и операциях с ресурсами сервиса.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также использовать облачные сети;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также использовать подсети;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них, а также использовать такие адреса;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них, а также использовать таблицы маршрутизации;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них, а также использовать группы безопасности;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md) и подключать их к таблицам маршрутизации;
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `vpc.viewer`.

#### vpc.externalAddresses.user {#vpc-externalAddresses-user}

Роль `vpc.externalAddresses.user` позволяет просматривать список [внутренних](../vpc/concepts/address.md#internal-addresses) и [публичных](../vpc/concepts/address.md#public-addresses) адресов облачных ресурсов и информацию об этих адресах, использовать их, а также управлять внешней сетевой связностью.

#### vpc.admin {#vpc-admin}

Роль `vpc.admin` позволяет управлять облачными сетями, подсетями, таблицами маршрутизации, NAT-шлюзами, группами безопасности, внутренними и публичными IP-адресами, а также внешней сетевой связностью.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также создавать, изменять и удалять облачные сети;
* настраивать внешний доступ к облачным сетям;
* управлять связностью нескольких облачных сетей;
* управлять мультиинтерфейсными ВМ, обеспечивающими связность между несколькими сетями;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также создавать, изменять и удалять подсети;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них, а также создавать, изменять и удалять таблицы маршрутизации;
* привязывать таблицы маршрутизации к подсетям;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md), а также создавать, изменять и удалять их;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них, а также создавать, изменять и удалять группы безопасности;
* создавать и удалять в [облачных сетях](../vpc/concepts/network.md#network) группы безопасности по умолчанию;
* создавать и удалять [правила](../vpc/concepts/security-groups.md#security-groups-rules) групп безопасности, изменять их метаданные;
* настраивать [DHCP](../vpc/concepts/dhcp-options.md) в подсетях;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них, а также создавать, изменять и удалять внутренние и публичные IP-адреса;
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролями `vpc.privateAdmin`, `vpc.publicAdmin` и `vpc.securityGroups.admin`.

#### vpc.bridgeAdmin {#vpc-bridge-admin}

Роль `vpc.bridgeAdmin` позволяет использовать подсети и управлять связностью нескольких облачных сетей. Роль также позволяет просматривать информацию об облачных сетях, подсетях, таблицах маршрутизации, шлюзах, группах безопасности и IP-адресах, а также о квотах и операциях с ресурсами сервиса.

{% cut "Пользователи с этой ролью могут:" %}

* управлять связностью нескольких облачных сетей;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также использовать подсети;
* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `vpc.viewer`.

#### vpc.privateAdmin {#vpc-private-admin}

Роль `vpc.privateAdmin` позволяет управлять облачными сетями, подсетями и таблицами маршрутизации, а также просматривать информацию о квотах, ресурсах и операциях с ресурсами сервиса. Роль позволяет управлять сетевой связностью внутри Yandex Cloud, но не из интернета.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также создавать, изменять и удалять облачные сети;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также создавать, изменять и удалять подсети;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них, а также создавать, изменять и удалять таблицы маршрутизации;
* привязывать таблицы маршрутизации к подсетям;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них, а также создавать в облачных сетях группы безопасности по умолчанию;
* настраивать [DHCP](../vpc/concepts/dhcp-options.md) в подсетях;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них, а также создавать внутренние IP-адреса;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `vpc.viewer`.

#### vpc.publicAdmin {#vpc-public-admin}

Роль `vpc.publicAdmin` позволяет управлять NAT-шлюзами, публичными IP-адресами и внешней сетевой связностью, а также просматривать информацию о квотах, ресурсах и операциях с ресурсами сервиса. Роль предоставляет права администратора мультиинтерфейсных ВМ, обеспечивающих связность между несколькими сетями.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать список [облачных сетей](../vpc/concepts/network.md#network) и информацию о них, а также настраивать внешний доступ к облачным сетям;
* управлять связностью нескольких облачных сетей;
* управлять мультиинтерфейсными ВМ, обеспечивающими связность между несколькими сетями;
* просматривать список [подсетей](../vpc/concepts/network.md#subnet) и информацию о них, а также изменять подсети;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md), а также создавать, изменять и удалять их;
* просматривать список [адресов облачных ресурсов](../vpc/concepts/address.md) и информацию о них, а также создавать, изменять и удалять публичные IP-адреса;
* просматривать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и информацию о них, а также привязывать таблицы маршрутизации к подсетям;
* просматривать список [групп безопасности](../vpc/concepts/security-groups.md) и информацию о них;
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `vpc.viewer`.

Роль можно назначить на облако или каталог.

{% note warning %}

Если сеть и подсеть находятся в разных каталогах, то наличие роли `vpc.publicAdmin` проверяется на том каталоге, в котором находится сеть.

{% endnote %}

#### vpc.gateways.viewer {#vpc-gw-viewer}

Роль `vpc.gateways.viewer` позволяет просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md).

#### vpc.gateways.user {#vpc-gw-user}

Роль `vpc.gateways.user` позволяет просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md) и подключать их к [таблицам маршрутизации](../vpc/concepts/routing.md#rt-vpc).

#### vpc.gateways.editor {#vpc-gw-editor}

Роль `vpc.gateways.editor` позволяет просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md), а также создавать, изменять и удалять их.

#### vpc.securityGroups.user {#vpc-sg-user}

Роль `vpc.securityGroups.user` позволяет назначать группы безопасности сетевым интерфейсам и просматривать информацию о ресурсах сервиса, а также о квотах и операциях с ресурсами сервиса.

{% cut "Пользователи с этой ролью могут:" %}

* назначать группы безопасности сетевым интерфейсам виртуальных машин;
* получать список [облачных сетей](../vpc/concepts/network.md#network) и просматривать информацию о них;
* получать список [подсетей](../vpc/concepts/network.md#subnet) и просматривать информацию о них;
* получать список [адресов облачных ресурсов](../vpc/concepts/address.md) и просматривать информацию о них;
* получать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и просматривать информацию о них;
* получать список [групп безопасности](../vpc/concepts/security-groups.md) и просматривать информацию о них;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `vpc.viewer`.

#### vpc.securityGroups.admin {#vpc-sg-admin}

Роль `vpc.securityGroups.admin` позволяет управлять группами безопасности и просматривать информацию о ресурсах сервиса, а также о квотах и операциях с ресурсами сервиса.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию о [группах безопасности](../vpc/concepts/security-groups.md), а также создавать, изменять и удалять их;
* создавать и удалять в [облачных сетях](../vpc/concepts/network.md#network) группы безопасности по умолчанию;
* создавать и удалять [правила](../vpc/concepts/security-groups.md#security-groups-rules) групп безопасности, изменять их метаданные;
* получать список облачных сетей и просматривать информацию о них;
* получать список [подсетей](../vpc/concepts/network.md#subnet) и просматривать информацию о них;
* получать список [адресов облачных ресурсов](../vpc/concepts/address.md) и просматривать информацию о них;
* получать список [таблиц маршрутизации](../vpc/concepts/routing.md#rt-vpc) и просматривать информацию о них;
* просматривать информацию о [NAT-шлюзах](../vpc/concepts/gateways.md);
* просматривать информацию об использованных IP-адресах в подсетях;
* просматривать информацию о [квотах](../vpc/concepts/limits.md#vpc-quotas) сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Virtual Private Cloud;
* просматривать информацию об операциях с ресурсами сервиса Compute Cloud;
* просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder).

{% endcut %}

Включает разрешения, предоставляемые ролью `vpc.viewer`.

#### vpc.privateEndpoints.viewer {#vpc-privateEndpoints-viewer}

Роль `vpc.privateEndpoints.viewer` позволяет просматривать информацию о [сервисных подключениях](../vpc/concepts/private-endpoint.md).

#### vpc.privateEndpoints.editor {#vpc-privateEndpoints-editor}

Роль `vpc.privateEndpoints.editor` позволяет просматривать информацию о [сервисных подключениях](../vpc/concepts/private-endpoint.md), а также создавать, изменять и удалять сервисные подключения.

Включает разрешения, предоставляемые ролью `vpc.privateEndpoints.viewer`.

#### vpc.privateEndpoints.admin {#vpc-privateEndpoints-admin}

Роль `vpc.privateEndpoints.admin` позволяет просматривать информацию о [сервисных подключениях](../vpc/concepts/private-endpoint.md), а также создавать, изменять и удалять сервисные подключения.

Включает разрешения, предоставляемые ролью `vpc.privateEndpoints.editor`.

Подробнее в [Управление доступом в Virtual Private Cloud](../vpc/security/index.md).


## Yandex Vision OCR {#vision-roles}

#### ai.vision.user {#vision-user}

Роль `ai.vision.user` позволяет использовать функциональность [распознавания текста](https://aistudio.yandex.ru/docs/ru/vision/concepts/ocr/) на изображениях в сервисе Yandex AI Studio, а также просматривать информацию об [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud), [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) и [квотах](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/limits) сервиса.

Подробнее в [Управление доступом в Vision OCR](https://aistudio.yandex.ru/docs/ru/vision/security/index).


## Yandex WebSQL {#websql-roles}

#### websql.executedQueries.auditor {#websql-executedQueries-auditor}

Роль `websql.executedQueries.auditor` позволяет просматривать метаданные опубликованного запроса из истории и информацию о назначенных [правах доступа](concepts/access-control/index.md) к нему.

#### websql.savedQueries.auditor {#websql-savedQueries-auditor}

Роль `websql.savedQueries.auditor` позволяет просматривать метаданные опубликованного сохраненного запроса и информацию о назначенных [правах доступа](concepts/access-control/index.md) к нему.

#### websql.executedQueries.viewer {#websql-executedQueries-viewer}

Роль `websql.executedQueries.viewer` позволяет просматривать информацию об опубликованном запросе из истории и назначенных [правах доступа](concepts/access-control/index.md) к нему.

Включает разрешения, предоставляемые  ролью `websql.executedQueries.auditor`.

#### websql.savedQueries.viewer {#websql-savedQueries-viewer}

Роль `websql.savedQueries.viewer` позволяет просматривать информацию об опубликованном сохраненном запросе и назначенных [правах доступа](concepts/access-control/index.md) к нему.

Включает разрешения, предоставляемые  ролью `websql.savedQueries.auditor`.

#### websql.executedQueries.editor {#websql-executedQueries-editor}

Роль `websql.executedQueries.editor` позволяет просматривать информацию об опубликованном запросе из истории и удалять его.

Пользователи с этой ролью могут:
* просматривать информацию об опубликованном запросе из истории и удалять его;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к опубликованному запросу из истории.

Включает разрешения, предоставляемые  ролью `websql.executedQueries.viewer`.

#### websql.savedQueries.editor {#websql-savedQueries-editor}

Роль `websql.savedQueries.editor` позволяет изменять и удалять опубликованный сохраненный запрос. 

Пользователи с этой ролью могут:
* просматривать информацию об опубликованном сохраненном запросе, а также изменять и удалять его;
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к опубликованному сохраненному запросу.

Включает разрешения, предоставляемые ролью `websql.savedQueries.viewer`.

#### websql.executedQueries.admin {#websql-executedQueries-admin}

Роль `websql.executedQueries.admin` позволяет управлять опубликованным запросом из истории и доступом к нему.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к опубликованному запросу из истории и изменять такие права доступа;
* просматривать информацию об опубликованном запросе из истории и удалять его.

Включает разрешения, предоставляемые  ролью `websql.executedQueries.editor`.

#### websql.savedQueries.admin {#websql-savedQueries-admin}

Роль `websql.savedQueries.admin` позволяет управлять опубликованным сохраненным запросом и доступом к нему.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к опубликованному сохраненному запросу и изменять такие права доступа;
* просматривать информацию об опубликованном сохраненном запросе, а также изменять и удалять его.

Включает разрешения, предоставляемые  ролью `websql.savedQueries.editor`.

#### websql.auditor {#websql-auditor}

Роль `websql.auditor` позволяет просматривать метаданные всех опубликованных запросов в сервисе WebSQL и информацию о назначенных [правах доступа](concepts/access-control/index.md) к ним.

Включает разрешения, предоставляемые  ролями `websql.savedQueries.auditor` и `websql.executedQueries.auditor`.

#### websql.viewer {#websql-viewer}

Роль `websql.viewer` позволяет просматривать информацию обо всех опубликованных запросах в сервисе WebSQL и назначенных правах доступа к ним.

Пользователи с этой ролью могут:
* просматривать информацию об опубликованных сохраненных запросах и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* просматривать информацию об опубликованных запросах из истории и назначенных правах доступа к ним.

Включает разрешения, предоставляемые  ролями `websql.savedQueries.viewer` и `websql.executedQueries.viewer`.

#### websql.user {#websql-user}

Роль `websql.user` позволяет просматривать информацию об опубликованных запросах в сервисе WebSQL, а также создавать, изменять и удалять приватные запросы.

Пользователи с этой ролью могут:
* просматривать информацию об опубликованных сохраненных запросах и назначенных [правах доступа](concepts/access-control/index.md) к ним;
* приватно сохранять запросы, а также изменять и удалять приватные сохраненные запросы;
* просматривать информацию об опубликованных запросах из истории и назначенных правах доступа к ним;
* сохранять исполненные запросы в приватную историю и удалять такие запросы из истории.

Включает разрешения, предоставляемые  ролью `websql.viewer`.

#### websql.editor {#websql-editor}

Роль `websql.editor` позволяет управлять опубликованными и приватными запросами в сервисе WebSQL.

Пользователи с этой ролью могут:
* просматривать информацию об опубликованных сохраненных запросах и назначенных [правах доступа](concepts/access-control/index.md) к ним, а также изменять и удалять опубликованные сохраненные запросы;
* приватно сохранять запросы, а также изменять, удалять и публиковать приватные сохраненные запросы;
* просматривать информацию об опубликованных запросах из истории и назначенных правах доступа к ним, а также удалять опубликованные запросы из истории;
* сохранять исполненные запросы в приватную историю, а также публиковать приватные запросы из истории и удалять их.

Включает разрешения, предоставляемые  ролями `websql.user`, `websql.savedQueries.editor` и `websql.executedQueries.editor`.

#### websql.admin {#websql-admin}

Роль `websql.admin` позволяет управлять приватными запросами и публиковать их, а также управлять опубликованными запросами и доступом к ним.

Пользователи с этой ролью могут:
* просматривать информацию о назначенных [правах доступа](concepts/access-control/index.md) к опубликованным сохраненным запросам и изменять такие права доступа;
* просматривать информацию об опубликованных сохраненных запросах, а также изменять и удалять их;
* приватно сохранять запросы, а также изменять, удалять и публиковать приватные сохраненные запросы;
* просматривать информацию о назначенных правах доступа к опубликованным запросам из истории и изменять такие права доступа;
* просматривать информацию об опубликованных запросах из истории и удалять их;
* сохранять исполненные запросы в приватную историю, а также публиковать приватные запросы из истории и удалять их.

Включает разрешения, предоставляемые  ролями `websql.editor`, `websql.savedQueries.admin` и `websql.executedQueries.admin`.

Подробнее в [Управление доступом в WebSQL](../websql/security/index.md).


## Яндекс Вики {#wiki-roles}

#### wiki.viewer {#wiki-viewer}

Роль `wiki.viewer` назначается на организацию.

Дает право читать страницы в Yandex Wiki организации.

#### wiki.admin {#wiki-admin}

Роль `wiki.admin` назначается на организацию.

Дает право редактировать страницы, настраивать права доступа для других пользователей, изменять список авторов и назначать владельца страницы.


## Устаревшие роли {#deprecated-roles}

#### audit-trails.configViewer {#at-configviewer}

Роль `audit-trails.configViewer` позволяет просматривать список трейлов и информацию о них, а также об облаке, каталоге и квотах сервиса Audit Trails.

Роль `audit-trails.configViewer` устарела и больше не используется. Используйте роль `audit-trails.auditor`.

#### data-sphere.admin {#data-sphere-admin}

Роль `data-sphere.admin` позволяет управлять сообществами, проектами сообществ DataSphere и доступом к ним, а также использовать облачные сети и ресурсы сервиса Virtual Private Cloud.

Роль `data-sphere.admin` устарела и больше не используется.

#### data-sphere.user {#data-sphere-user}

Роль `data-sphere.user` позволяет запускать в проектах исполнение ячеек с кодом, просматривать информацию о проектах и квотах сервиса DataSphere, а также об облаке и каталоге.

Роль `data-sphere.user` устарела и больше не используется.

#### datasphere.admin {#datasphere-admin}

Роль `datasphere.admin` позволяет управлять сообществами, проектами сообществ DataSphere и доступом к ним, а также использовать облачные сети и ресурсы сервиса Virtual Private Cloud.

Роль `datasphere.admin` устарела и больше не используется.

#### datasphere.user {#datasphere-user}

Роль `datasphere.user` позволяет запускать в проектах исполнение ячеек с кодом, просматривать информацию о проектах и квотах сервиса DataSphere, а также об облаке и каталоге.

Роль `datasphere.user` устарела и больше не используется.

#### dspm.inspector {#dspm-inspector}

Роль `dspm.inspector` позволяет создавать источники данных DSPM с использованием заданных ресурсов Yandex Cloud.

Роль `dspm.inspector` устарела и больше не используется.

#### iot.auditor {#iot-auditor}

Роль `iot.auditor` позволяет просматривать метаинформацию об устройствах и реестрах устройств, а также о брокерах и квотах в Yandex IoT Core.

Роль `iot.auditor` устарела и больше не используется.

#### iot.devices.writer {#iot-devices-writer}

Роль `iot.devices.writer` позволяет отправлять gRPC-сообщения в Yandex IoT Core от имени устройства.

Роль `iot.devices.writer` устарела и больше не используется.

#### iot.editor {#iot-editor}

Роль `iot.editor` позволяет создавать, редактировать и удалять все ресурсы Yandex IoT Core.

Роль `iot.editor` устарела и больше не используется.

#### iot.registries.writer {#iot-registries-writer}

Роль `iot.registries.writer` позволяет отправлять gRPC-сообщения в Yandex IoT Core от имени реестра.

Роль `iot.registries.writer` устарела и больше не используется.

#### iot.viewer {#iot-viewer}

Роль `iot.viewer` позволяет просматривать все ресурсы Yandex IoT Core.

Роль `iot.viewer` устарела и больше не используется.


#### logging.admin {#logging-admin}

Роль `logging.admin` позволяет управлять ресурсами сервиса и доступом к ним, а также просматривать и добавлять записи в лог-группы.

Роль `logging.admin` устарела и больше не используется.

#### logging.editor {#logging-editor}

Роль `logging.editor` позволяет просматривать информацию о ресурсах сервиса и управлять ими.

Роль `logging.editor` устарела и больше не используется.

#### logging.reader {#logging-reader}

Роль `logging.reader` позволяет просматривать записи в лог-группах и информацию о ресурсах сервиса, а также метаинформацию облака и каталога.

Роль `logging.reader` устарела и больше не используется.

#### logging.viewer {#logging-viewer}

Роль `logging.viewer` позволяет просматривать информацию о лог-группах, приемниках логов и назначенных правах доступа к ним, а также об облаке и каталоге.

Роль `logging.viewer` устарела и больше не используется.

#### logging.writer {#logging-writer}

Роль `logging.writer` позволяет добавлять записи в лог-группы и просматривать информацию о ресурсах сервиса, а также об облаке и каталоге.

Роль `logging.writer` устарела и больше не используется.

#### mdb.dataproc.agent {#mdb-dataproc-agent}

Роль `mdb.dataproc.agent` позволяет сервисному аккаунту, привязанному к кластеру Yandex Data Processing, сообщать сервису о состоянии хостов кластера.

Роль `mdb.dataproc.agent` устарела и больше не используется. Используйте роль `dataproc.agent`.

#### monitoring.admin {#monitoring-admin}

Роль `monitoring.admin` позволяет управлять дашбордами и виджетами, загружать и выгружать метрики, а также просматривать историю уведомлений, информацию о квотах сервиса и метаданные каталога.

Роль `monitoring.admin` устарела и больше не используется.

#### monitoring.editor {#monitoring-editor}

Роль `monitoring.editor` позволяет управлять дашбордами и виджетами, загружать и выгружать метрики, а также просматривать историю уведомлений и информацию о квотах сервиса.

Роль `monitoring.editor` устарела и больше не используется.

#### monitoring.viewer {#monitoring-viewer}

Роль `monitoring.viewer` позволяет выгружать метрики, а также просматривать информацию о метриках, дашбордах и виджетах.

Роль `monitoring.viewer` устарела и больше не используется.

#### search-api.admin {#search-api-admin}

Роль `search-api.admin` использовалась для работы с устаревшим Yandex Search API v1 и позволяет выполнять поисковые запросы с помощью актуальной версии Yandex Search API.

Роль `search-api.admin` устарела и больше не используется.

#### search-api.auditor {#search-api-auditor}

Роль `search-api.auditor` использовалась для работы с устаревшим Yandex Search API v1.

Роль `search-api.auditor` устарела и больше не используется.

#### search-api.editor {#search-api-editor}

Роль `search-api.editor` использовалась для работы с устаревшим Yandex Search API v1 и позволяет выполнять поисковые запросы с помощью актуальной версии Yandex Search API.

Роль `search-api.editor` устарела и больше не используется.

#### search-api.executor {#search-api-executor}

Роль `search-api.executor` использовалась для работы с устаревшим Yandex Search API v1 и позволяет выполнять поисковые запросы с помощью актуальной версии Yandex Search API.

Роль `search-api.executor` устарела и больше не используется.

#### search-api.viewer {#search-api-viewer}

Роль `search-api.viewer` использовалась для работы с устаревшим Yandex Search API v1.

Роль `search-api.viewer` устарела и больше не используется.

#### serverless.containers.admin {#serverless-containers-admin-deprecated}

Роль `serverless.containers.admin` позволяет управлять контейнерами и доступом к ним, а также просматривать информацию о контейнерах, облаке и каталоге.

Роль `serverless.containers.admin` устарела и больше не используется. Используйте роль `serverless-containers.admin`.

#### serverless.containers.editor {#serverless-containers-editor-deprecated}

Роль `serverless.containers.editor` позволяет управлять контейнерами и просматривать информацию о них, а также об облаке и каталоге.

Роль `serverless.containers.editor` устарела и больше не используется. Используйте роль `serverless-containers.editor`.

#### serverless.containers.invoker {#serverless-containers-invoker-deprecated}

Роль `serverless.containers.invoker` позволяет вызывать контейнеры.

Роль `serverless.containers.invoker` устарела и больше не используется. Используйте роль `serverless-containers.containerInvoker`.

#### serverless.containers.viewer {#serverless-containers-viewer-deprecated}

Роль `serverless.containers.viewer` позволяет просматривать информацию о контейнерах, а также об облаке и каталоге.

Роль `serverless.containers.viewer` устарела и больше не используется. Используйте роль `serverless-containers.viewer`.

#### serverless.eventrouter.admin {#serverless-eventrouter-admin}

Роль `serverless.eventrouter.admin` позволяет управлять шинами, коннекторами, правилами и доступом к ним, а также отправлять в шины пользовательские и аудитные события.

Роль `serverless.eventrouter.admin` устарела и больше не используется.

#### serverless.eventrouter.auditor {#serverless-eventrouter-auditor}

Роль `serverless.eventrouter.auditor` позволяет просматривать информацию о шинах, коннекторах и правилах, а также о назначенных правах доступа к ним.

Роль `serverless.eventrouter.auditor` устарела и больше не используется.

#### serverless.eventrouter.editor {#serverless-eventrouter-editor}

Роль `serverless.eventrouter.editor` позволяет управлять шинами, коннекторами и правилами, а также отправлять в шины пользовательские и аудитные события.

Роль `serverless.eventrouter.editor` устарела и больше не используется.

#### serverless.eventrouter.supplier {#serverless-eventrouter-supplier}

Роль `serverless.eventrouter.supplier` позволяет отправлять пользовательские события в шины, а также передавать события аудита.

Роль `serverless.eventrouter.supplier` устарела и больше не используется.

#### serverless.eventrouter.viewer {#serverless-eventrouter-viewer}

Роль `serverless.eventrouter.viewer` позволяет просматривать информацию о шинах, коннекторах и правилах, а также о назначенных правах доступа к ним.

Роль `serverless.eventrouter.viewer` устарела и больше не используется.

#### serverless.functions.admin {#serverless-functions-admin}

Роль `serverless.functions.admin` позволяет управлять функциями, триггерами, API-шлюзами и подключениями к управляемым БД, а также доступом к ним.

Роль `serverless.functions.admin` устарела и больше не используется. Используйте роль `functions.admin`.

#### serverless.functions.invoker {#serverless-functions-invoker}

Роль `serverless.functions.invoker` позволяет вызывать функции.

Роль `serverless.functions.invoker` устарела и больше не используется. Используйте роль `functions.functionInvoker`.

#### serverless.mdbProxies.user {#serverless-mdbProxies-user}

Роль `serverless.mdbProxies.user` позволяет подключаться к управляемым БД из функций Cloud Functions.

Роль `serverless.mdbProxies.user` устарела и больше не используется. Используйте роль `functions.mdbProxiesUser`.

#### vdi.admin {#vdi-admin}

Роль `vdi.admin` позволяет управлять группами рабочих столов и доступом к ним, а также управлять рабочими столами и использовать их.

Роль `vdi.admin` устарела и больше не используется.

#### vdi.auditor {#vdi-auditor}

Роль `vdi.auditor` позволяет просматривать информацию о рабочих столах и группах рабочих столов.

Роль `vdi.auditor` устарела и больше не используется.

#### vdi.desktopGroups.maintainer {#vdi-desktopGroups-maintainer}

Роль `vdi.desktopGroups.maintainer` позволяет использовать любые рабочие столы в группе рабочих столов.

Роль `vdi.desktopGroups.maintainer` устарела и больше не используется.

#### vdi.desktopGroups.user {#vdi-desktopGroups-user}

Роль `vdi.desktopGroups.user` позволяет использовать свои рабочие столы.

Роль `vdi.desktopGroups.user` устарела и больше не используется.

#### vdi.editor {#vdi-editor}

Роль `vdi.editor` позволяет управлять группами рабочих столов и рабочими столами, а также использовать свои рабочие столы.

Роль `vdi.editor` устарела и больше не используется.

#### vdi.viewer {#vdi-viewer}

Роль `vdi.viewer` позволяет просматривать информацию о рабочих столах и группах рабочих столов.

Роль `vdi.viewer` устарела и больше не используется.

#### yq.admin {#query-admin}

Роль `yq.admin` позволяет управлять любыми ресурсами Yandex Query, в том числе помеченными как приватные.

Роль `yq.admin` устарела и больше не используется.

#### yq.auditor {#query-auditor}

Роль `yq.auditor` позволяет просматривать метаданные сервиса Yandex Query, в том числе информацию о каталоге, соединениях, привязках, запросах и запусках.

Роль `yq.auditor` устарела и больше не используется.

#### yq.editor {#query-editor}

Роль `yq.editor` позволяет пользователю управлять соединениями и запросами Yandex Query, которые им созданы. 

Роль `yq.editor` устарела и больше не используется.

#### yq.invoker {#query-invoker}

Роль `yq.invoker` позволяет создавать и запускать запросы Yandex Query, использовать соединения и привязки, а также просматривать информацию о каталоге и запросах, включая их текст и результаты.

Роль `yq.invoker` устарела и больше не используется.

#### yq.viewer {#query-viewer}

Роль `yq.viewer` позволяет просматривать метаданные сервиса Yandex Query, в том числе информацию о каталоге, соединениях, привязках, запросах и запусках, включая текст запросов и их результаты.

Роль `yq.viewer` устарела и больше не используется.

_ClickHouse® является зарегистрированным товарным знаком [ClickHouse, Inc](https://clickhouse.com)._