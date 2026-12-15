[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > [Пошаговые инструкции](../index.md) > Model Gallery и Agent Atelier (устарело) > Отключить модули

# Отключить Model Gallery и Agent Atelier

{% note warning "Устарело" %}

Эта страница относится к прежним модулям Model Gallery и Agent Atelier. Чтобы [отключить AI Studio generic 3.0](../ai-studio-3/disable.md), воспользуйтесь отдельной инструкцией. Для перехода с прежних модулей требуется [переустановка](../ai-studio-3/configure.md#reinstall).

{% endnote %}

Сначала отключите Agent Atelier. Отключайте Model Gallery, только если от него больше не зависят другие сервисы.

{% note warning %}

При отключении модулей их бакеты очищаются. Данные на постоянных томах с политикой `Delete` удаляются, а с политикой `Retain` сохраняются. Повторное включение не восстанавливает удаленные данные. До отключения сохраните необходимые данные и настройки за пределами AI Studio и проверьте резервные копии.

{% endnote %}

## Отключить Agent Atelier {#disable-agent-atelier}

Установите `spec.enabled: false` в ресурсе `AgentAtelierConfig/main` и дождитесь удаления установки.

```bash
kubectl patch agentatelierconfig main --type=merge -p '{"spec":{"enabled":false}}'
kubectl wait --for=delete componentinstallation/agent-atelier-main --timeout=30m
```

Время удаления зависит в том числе от объема данных. Если ожидание завершилось по таймауту, проверьте состояние установки командой `kubectl get componentinstallation agent-atelier-main`. Не отключайте Model Gallery до завершения отключения Agent Atelier.

## Отключить Model Gallery {#disable-model-gallery}

Если SpeechSense или другие сервисы используют Model Gallery, оставьте Model Gallery включенным и пропустите этот шаг.

Установите `spec.enabled: false` в ресурсе `ModelGalleryConfig/main` и дождитесь удаления установки.

```bash
kubectl patch modelgalleryconfig main --type=merge -p '{"spec":{"enabled":false}}'
kubectl wait --for=delete componentinstallation/model-gallery-main --timeout=30m
```

При необходимости проверьте состояние установки командой `kubectl get componentinstallation model-gallery-main`.

До завершения отключения AI Studio оставьте Object Storage, Identity and Access Management и Managed Service for PostgreSQL включенными. Эти компоненты также могут использоваться другими сервисами кластера.

## Что дальше {#whats-next}

* [Включить Model Gallery и Agent Atelier](configure.md)
* [AI Studio](../../concepts/components/ai-studio.md)