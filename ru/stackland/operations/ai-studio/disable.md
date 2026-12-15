---
alternate:
  - href: ru/stackland/operations/ai-studio/disable.md
    type: text/markdown
    title: Markdown version
---
# Отключить {{ model-gallery-name }} и {{ agent-atelier-name }}

{% note warning "Устарело" %}

Эта страница относится к прежним модулям {{ model-gallery-name }} и {{ agent-atelier-name }}. Чтобы [отключить {{ ai-studio-name }} generic 3.0](../ai-studio-3/disable.md), воспользуйтесь отдельной инструкцией. Для перехода с прежних модулей требуется [переустановка](../ai-studio-3/configure.md#reinstall).

{% endnote %}

Сначала отключите {{ agent-atelier-name }}. Отключайте {{ model-gallery-name }}, только если от него больше не зависят другие сервисы.

{% note warning %}

При отключении модулей их бакеты очищаются. Данные на постоянных томах с политикой `Delete` удаляются, а с политикой `Retain` сохраняются. Повторное включение не восстанавливает удаленные данные. До отключения сохраните необходимые данные и настройки за пределами {{ ai-studio-name }} и проверьте резервные копии.

{% endnote %}

## Отключить {{ agent-atelier-name }} {#disable-agent-atelier}

Установите `spec.enabled: false` в ресурсе `AgentAtelierConfig/main` и дождитесь удаления установки.

{% include notitle [Команды](../../_includes/scripts/operations/ai-studio/disable-agent-atelier.md) %}

Время удаления зависит в том числе от объема данных. Если ожидание завершилось по таймауту, проверьте состояние установки командой `kubectl get componentinstallation agent-atelier-main`. Не отключайте {{ model-gallery-name }} до завершения отключения {{ agent-atelier-name }}.

## Отключить {{ model-gallery-name }} {#disable-model-gallery}

Если {{ speechsense-name }} или другие сервисы используют {{ model-gallery-name }}, оставьте {{ model-gallery-name }} включенным и пропустите этот шаг.

Установите `spec.enabled: false` в ресурсе `ModelGalleryConfig/main` и дождитесь удаления установки.

{% include notitle [Команды](../../_includes/scripts/operations/ai-studio/disable-model-gallery.md) %}

При необходимости проверьте состояние установки командой `kubectl get componentinstallation model-gallery-main`.

До завершения отключения {{ ai-studio-name }} оставьте {{ objstorage-name }}, {{ iam-name }} и {{ mpg-name }} включенными. Эти компоненты также могут использоваться другими сервисами кластера.

## Что дальше {#whats-next}

* [{#T}](configure.md)
* [{{ ai-studio-name }}](../../concepts/components/ai-studio.md)
