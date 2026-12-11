---
title: Начало работы с {{ data-catalog-full-name }} для управляющего метаданными
description: Следуя данному руководству, вы начнете работу с {{ data-catalog-name }} в роли управляющего метаданными.
alternate:
  - href: ru/metadata-hub/quickstart/data-steward-quickstart.md
    type: text/markdown
    title: Markdown version
---

# Начало работы для управляющего метаданными



{% include notitle [preview](../../_includes/note-preview.md) %}



Работая с {{ data-catalog-full-name }} в роли управляющего метаданными, вы можете собирать и систематизировать метаданные об объектах {{ yandex-cloud }} и связях между ними.

{{ data-catalog-name }} поддерживает получение метаданных из следующих сервисов:

{% include notitle [sources](../../_includes/metadata-hub/data-catalog-sources.md) %}

Чтобы начать работу с сервисом:

1. [Создайте каталог метаданных](#create-catalog).
1. [Создайте источник метаданных](#create-source).
1. [Создайте загрузки данных](#create-source) из источников по расписанию.
1. [Проверьте загруженные метаданные](#test-data-ingestion).
1. [Создайте классификацию и теги](#classification).
1. [Создайте домен и поддомены](#domains).
1. [Создайте глоссарий и термины](#glossary).
1. [Разметьте полученные данные](#metadata-markup).

## Необходимые платные ресурсы {#paid-resources}

В стоимость поддержки инфраструктуры входит плата за вычислительные ресурсы, объем хранилища и резервных копий кластера {{ mpg-full-name }} ([тарифы {{ mpg-name }}](../../managed-postgresql/pricing.md)).

## Перед началом работы {#before-you-begin}

1. Перейдите в [консоль управления]({{ link-console-main }}), затем войдите в {{ yandex-cloud }} или зарегистрируйтесь, если вы еще не зарегистрированы.

1. Если у вас еще нет каталога ресурсов, создайте его:

   {% include [create-folder](../../_includes/create-folder.md) %}

1. [Назначьте](../../iam/operations/roles/grant.md) вашему аккаунту в {{ yandex-cloud }} роли на каталог ресурсов:

    * `data-catalog.dataSteward` — чтобы создавать ресурсы Data Catalog и управлять ими;
    * [{{ roles-vpc-user }}](../../vpc/security/index.md#vpc-user) — чтобы работать с [сетью](../../vpc/concepts/network.md#network) кластера.

    {% include [note-managing-roles](../../_includes/mdb/note-managing-roles.md) %}

1. [Создайте кластер](../../managed-postgresql/operations/cluster-create.md#create-cluster) {{ mpg-name }}, из которого будут поставляться данные в качестве тестовой нагрузки.

## Создайте каталог метаданных {#create-catalog}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [подготовленный ранее](#before-you-begin) каталог ресурсов.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.action_create-catalog }}**.
  1. Задайте **{{ ui-key.yacloud.common.name }}** [каталога метаданных](*каталог).
  1. Задайте **{{ ui-key.yacloud.common.description }}** каталога метаданных.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

    {% include [ai-on](../../_includes/metadata-hub/data-catalog-ai-markup-on.md) %}

{% endlist %}

## Создайте источник и загрузку метаданных {#create-source}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.layout.label.sources-new-layout_N6vT1 }}** и нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-source-button }}**.
  1. Задайте **{{ ui-key.yacloud.common.name }}** [источника](*источник).
  1. Задайте **{{ ui-key.yacloud.common.description }}** источника.
  1. Выберите **{{ ui-key.yacloud.data-catalog.label_source-database-type }}** — **PostgreSQL**.
  1. В блоке **{{ ui-key.data-catalog.console.form.postgresql_source_create.PostgreSQLSourceCreate.title }}** задайте параметры:

     * **{{ ui-key.data-catalog.console.form.postgresql_source_create.PostgreSQLSourceCreate.folder_id.title }}** — каталог ресурсов, в котором создан кластер {{ mpg-name }}.
     * **{{ ui-key.data-catalog.console.form.postgresql_source_create.PostgreSQLSourceCreate.connection_types.title }}** — **{{ ui-key.data-catalog.console.form.postgresql_source_create.PostgreSQLSourceCreate.ConnectionType.managed.title }}**.
     * **{{ ui-key.data-catalog.console.form.postgresql_source_create.PostgreSQLSourceCreate.ConnectionType.ManagedConnection.cluster_id.title }}** — созданный ранее кластер {{ mpg-name }}.
     * **{{ ui-key.data-catalog.console.form.postgresql_source_create.PostgreSQLSourceCreate.ConnectionType.ManagedConnection.connection_id.title }}** — подключение к созданному ранее кластеру {{ mpg-name }} в сервисе {{ connection-manager-full-name }}.
     * **{{ ui-key.data-catalog.console.form.postgresql_source_create.PostgreSQLSourceCreate.database_name.title }}** в созданном ранее кластере {{ mpg-name }}.
     * (Опционально) **{{ ui-key.data-catalog.console.form.postgresql_source_create.PostgreSQLSourceCreate.ingest_all.title }}** — включите опцию, если необходимо выгружать данные из всех баз данных.
     * **Идентификатор сети** — укажите идентификатор сети.


  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**. 
  1. После этого вам откроется страница со списком источников в каталоге метаданных. В строке с только что созданным источником будет отображаться сообщение **{{ ui-key.yacloud.data-catalog.label_empty-ingestion-count-short }}**.
  1. Наведите курсор на это сообщение и в отобразившемся окне нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-ingestion-action }}**.
  1. Задайте **{{ ui-key.yacloud.common.name }}** [загрузки](*загрузка).
  1. Задайте **{{ ui-key.yacloud.common.description }}** загрузки.  
  1. В поле **{{ ui-key.data-catalog.console.form.ingestion.PostgresConfigForm.cron.title }}** выберите **{{ ui-key.data-catalog.console.form.cron.Cron.day.title }}**.
  1. В полях **{{ ui-key.data-catalog.console.form.cron.HoursInterval.start.title }}** и **{{ ui-key.data-catalog.console.form.cron.HoursInterval.end.title }}** задайте время работы загрузки.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

## Проверьте загруженные метаданные {#test-data-ingestion}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.layout.label.search-new-layout_Y7pK2 }}**.

     В открывшемся списке отобразятся метаданные, полученные из созданного ранее кластера {{ mpg-name }}.

{% endlist %}

{% note tip %}

Загруженные из источника метаданные также отобразятся на вкладке **{{ ui-key.yacloud.data-catalog.label_source-data-tab }}** в этом источнике.

{% endnote %}

## Создайте классификацию и теги {#classification}

### Создайте классификацию {#create-classification}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_tags-and-classification }}** и нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-classification-action }}**.
  1. Задайте **{{ ui-key.yacloud.common.name }}** [классификации](*классификация).
  1. Задайте **{{ ui-key.yacloud.common.description }}** классификации.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Создайте теги {#create-tags}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_tags-and-classification }}** и откройте [созданную ранее](#create-classification) классификацию.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-tag-action }}**.
  1. В открывшемся окне задайте **{{ ui-key.yacloud.common.name }}** [тега](*тег).
  1. Задайте **{{ ui-key.yacloud.common.description }}** тега.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

## Создайте домен и поддомены {#domains}

### Создайте домен {#create-domain}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_domains }}** и нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-domain-action }}**.
  1. Задайте **{{ ui-key.yacloud.common.name }}** [домена](*домен).
  1. Задайте **{{ ui-key.yacloud.common.description }}** домена.
  1. Добавьте один или несколько [созданных ранее](#create-tags) тегов.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Создайте поддомен {#create-subdomain}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_domains }}** и выберите [созданный ранее](#create-domain) домен.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_add-subdomain-action }}**.
  1. Задайте **{{ ui-key.yacloud.common.name }}** [поддомена](*поддомен).
  1. Задайте **{{ ui-key.yacloud.common.description }}** поддомена.
  1. Добавьте один или несколько [созданных ранее](#create-tags) тегов.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

## Создайте глоссарий и термины {#glossary}

### Создайте глоссарий {#create-glossary}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_terms-and-glossaries }}** и нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-glossary-action }}**.
  1. Задайте **{{ ui-key.yacloud.common.name }}** [глоссария](*глоссарий).
  1. Задайте **{{ ui-key.yacloud.common.description }}** глоссария.
  1. Добавьте один или несколько [созданных ранее](#create-tags) тегов.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Создайте термины {#create-terms}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_terms-and-glossaries }}** и выберите [созданный ранее](#create-glossary) глоссарий.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-term-action }}**.
  1. Задайте **{{ ui-key.yacloud.common.name }}** [термина](*термин).
  1. Задайте **{{ ui-key.yacloud.common.description }}** термина.
  1. Укажите синонимы для термина.
  1. Добавьте один или несколько [созданных ранее](#create-tags) тегов.
  1. Добавьте связанные термины.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

## Разметьте полученные данные {#metadata-markup}

{% list tabs group=instructions %}

- Консоль управления

  1. В [консоли управления]({{ link-console-main }}) выберите [созданный ранее](#create-catalog) каталог метаданных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.layout.label.search-new-layout_Y7pK2 }}**.
  1. В строке с выбранным набором данных нажмите ![image](../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.data-catalog.action_set-domain }}**, **{{ ui-key.yacloud.data-catalog.label_add-tags }}** или **{{ ui-key.yacloud.data-catalog.label_add-terms }}**.
  1. В открывшемся окне выберите объект в иерархии доменов, тегов или терминов. При необходимости воспользуйтесь поиском.
  1. Добавьте выбранные объекты.

{% endlist %}

## Что дальше {#what-is-next}

* [Создайте термин](../operations/data-catalog/create-term.md) в глоссарии.
* [Создайте дочерний термин](../operations/data-catalog/create-term-child.md).
* [Измените глоссарий](../operations/data-catalog/update-glossary.md).
* [Измените термин в глоссарии](../operations/data-catalog/update-term.md).
* [Создайте тег](../operations/data-catalog/create-tag.md) в классификации.
* [Измените классификацию](../operations/data-catalog/update-classification.md).
* [Измените тег](../operations/data-catalog/update-tag.md) в классификации.

#### Полезные ссылки {#see-also}

[{#T}](./data-analyst-quickstart.md)

[*глоссарий]: {% include notitle [glossary](../../_popups/metadata-hub/data-catalog.md#glossary) %}

[*домен]: {% include notitle [domain](../../_popups/metadata-hub/data-catalog.md#domain) %}

[*загрузка]: {% include notitle [ingestion](../../_popups/metadata-hub/data-catalog.md#ingestion) %}

[*источник]: {% include notitle [source](../../_popups/metadata-hub/data-catalog.md#source) %}

[*каталог]: {% include notitle [catalog](../../_popups/metadata-hub/data-catalog.md#catalog) %}

[*классификация]: {% include notitle [classification](../../_popups/metadata-hub/data-catalog.md#classification) %}

[*поддомен]: {% include notitle [subdomain](../../_popups/metadata-hub/data-catalog.md#subdomain) %}

[*тег]: {% include notitle [tag](../../_popups/metadata-hub/data-catalog.md#tag) %}

[*термин]: {% include notitle [term](../../_popups/metadata-hub/data-catalog.md#term) %}

[*хранилище]: {% include notitle [data-store](../../_popups/metadata-hub/data-catalog.md#data-store) %}
