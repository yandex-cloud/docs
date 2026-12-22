---
alternate:
  - href: ru/monium/collector/project.md
    type: text/markdown
    title: Markdown version
---
# Создание и настройка проекта

Проект — это логическая единица организации телеметрии в {{ monium-name }}. Телеметрия в {{ monium-name }} организована по иерархии «проект → кластер → сервис». Данные хранятся в шардах по парам «сервис-кластер».

**Проект** — верхний уровень иерархии. Передается в заголовке `x-monium-project` при отправке данных.
  
По умолчанию при создании облака и каталога создаются два проекта:
* `cloud__<идентификатор_облака>` — для телеметрии на уровне облака
* `folder__<идентификатор_каталога>` — для телеметрии на уровне каталога
  
Вы можете создать свои проекты для сбора телеметрии из разных источников и разделения ответственности между командами. Если данные команд хранятся в разных шардах одного проекта, [разграничьте доступ к метрикам и трейсам](../security/index.md#granular-access) на уровне шардов.

## Создание проекта {#project-create}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. На главной странице [{{ monium-name }}]({{ link-monium }}) слева вверху нажмите название текущего проекта.
  1. В открывшемся меню нажмите **Создать проект**.
  1. Введите имя проекта и нажмите **Продолжить**.
  1. Выберите существующий платежный аккаунт или создайте новый.
  1. Нажмите **Привязать платежный аккаунт**.

{% endlist %}

Теперь в меню **Проекты** появится новый проект.

## Настройка проекта {#project-settings}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. На главной странице [{{ monium-name }}]({{ link-monium }}) слева выберите ![alt](../../_assets/console-icons/sliders.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.configure }}** → ![alt](../../_assets/console-icons/flag.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.project.title }}**.
  1. Слева вверху нажмите название текущего проекта и выберите нужный проект.
  1. На вкладке **{{ ui-key.yacloud_monitoring.project.tab.info.title }}** посмотрите информацию о проекте.

{% endlist %}

На вкладке **{{ ui-key.yacloud_monitoring.project.tab.access.title }}** можно [назначить роли](#project-access) на проект или его отдельные ресурсы.

На вкладке **Ключи приложений** можно [создать ключ](../security/application-keys.md#create) для записи телеметрии из приложений и агентов в проект.

На вкладке **Настройка чувствительных данных в трейсах** можно [ограничить доступ к значениям отдельных атрибутов спанов](../traces/operations/sensitive-attributes.md#configure), сохранив доступ к остальным данным трейса.

Для перехода к связанным ресурсам настройте [быстрые ссылки](../concepts/visualization/context-links.md#quick-links) в меню проекта или [контекстные ссылки](../concepts/visualization/context-links.md#context-links) на графиках.


## Назначение роли {#project-access}

Роль можно назначить на проект, а для ролей `monium.metrics.reader`, `monium.metrics.writer` и `monium.traces.reader` можно выбрать отдельный кластер, сервис или шард.

Управлять доступом может пользователь с ролью [monium.admin](../security/index.md#monium-admin) на проект.

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. Откройте [настройки проекта](#project-settings) и перейдите на вкладку **{{ ui-key.yacloud_monitoring.project.tab.access.title }}**.
  1. Нажмите **{{ ui-key.yacloud_monitoring.project-access.configure-access-button }}**.
  1. Выберите пользователя, сервисный аккаунт или группу и укажите [роль](../security/index.md#roles-list).
  1. Для ролей `monium.metrics.reader`, `monium.metrics.writer` и `monium.traces.reader` можно выбрать [отдельный ресурс](../security/index.md#granular-access). Для этого рядом с ролью нажмите ![Настройки роли](../../_assets/console-icons/gear.svg), выберите тип ресурса и укажите его имя. Нажмите **{{ ui-key.yacloud_monitoring.actions.common.apply }}**.

     ![Выбор сервиса __compute__ для роли monium.metrics.reader в окне выдачи доступа](../../_assets/monium/project-access.png)

  1. Нажмите **{{ ui-key.yacloud_monitoring.project-access.modal.save-button }}**.
  1. В списке назначений наведите указатель на роль и проверьте ее область действия в подсказке.

{% endlist %}
