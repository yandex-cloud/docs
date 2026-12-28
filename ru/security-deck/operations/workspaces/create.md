---
title: Создание окружения в {{ sd-full-name }}
description: Из этой инструкции вы узнаете, как в {{ sd-full-name }} создать окружение для контроля соответствия облачной инфраструктуры отраслевым стандартам.
alternate:
  - href: ru/security-deck/operations/workspaces/create.md
    type: text/markdown
    title: Markdown version
---

# Создать окружение {{ sd-name }}

Перед созданием [окружения](../../concepts/workspace.md):

1. Убедитесь, что у вас есть необходимые [права](../../security/index.md) для работы с модулями {{ sd-name }}. Оптимальные роли для работы:

   * `security-deck.admin` на [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будут храниться ресурсы {{ sd-name }} и его модули.
   * `auditor` на [организацию](../../../organization/concepts/organization.md), [облако](../../../resource-manager/concepts/resources-hierarchy.md#cloud) или каталог, безопасность в которых будет контролироваться окружением.
1. [Создайте](../../../iam/operations/sa/create.md) сервисный аккаунт и [назначьте](../../../iam/operations/sa/assign-role-for-sa.md) ему [роль](../../security/index.md#security-deck-worker) `security-deck.worker` на организацию, облако или каталог, безопасность в которых будет контролироваться окружением.

Чтобы создать окружение {{ sd-name }}:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. В блоке **Окружения Security Deck** нажмите кнопку **{{ ui-key.yacloud_org.security.workspaces.WorkspacesPlaceholder.createWorkspace_8yAnK }}**.

      Если у вас уже есть окружение и вы хотите создать дополнительное, нажмите кнопку **{{ ui-key.yacloud_org.common.more }}** и выберите **{{ ui-key.yacloud_org.security.workspaces.WorkspacesPlaceholder.createWorkspace_8yAnK }}**.
  1. {% include [workspace-create-step1](../../../_includes/security-deck/workspace-create-step1.md) %}
  1. {% include [workspace-create-step2](../../../_includes/security-deck/workspace-create-step2.md) %}
  1. {% include [workspace-create-step3](../../../_includes/security-deck/workspace-create-step3.md) %}
  1. {% include [workspace-create-step4](../../../_includes/security-deck/workspace-create-step4.md) %}

{% endlist %}

   
   <iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplvcyzqac2tpj2rjrjq?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/workspace.md)
* [{#T}](./view-dashboard.md)
* [{#T}](./update.md)
* [{#T}](./manage-access.md)
* [{#T}](./deactivate-activate.md)
* [{#T}](./delete.md)