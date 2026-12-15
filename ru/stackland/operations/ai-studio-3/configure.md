---
alternate:
  - href: ru/stackland/operations/ai-studio-3/configure.md
    type: text/markdown
    title: Markdown version
---
# Включить {{ ai-studio-name }} generic 3.0

Инструкция предназначена для релизов {{ stackland-name }} с {{ ai-studio-name }} generic 3.0. Если вы устанавливаете {{ ai-studio-name }} впервые, после подготовки кластера [включите компонент](#enable).

## Перед началом работы {#before-you-begin}

1. Убедитесь, что на [сервере лицензий](../../concepts/licensing.md) активна лицензия {{ ai-studio-name }}.
1. Убедитесь, что образы набора `ai-studio` доступны в реестре кластера. Для изолированного кластера [загрузите образы в локальный реестр](install-images.md).
1. Проверьте готовность [зависимостей {{ ai-studio-name }}](../../concepts/components/ai-studio-3.md#dependencies) командой `kubectl get componentinstallation`. Установки зависимостей должны быть в фазе `Ready`.
1. Выберите [профиль установки](../../concepts/components/ai-studio-3.md#configuration). Сверьте ресурсы кластера с [требованиями к CPU, RAM, дискам и GPU](../../concepts/components/ai-studio-3.md#infrastructure) для выбранных сервисов, моделей и сессий Code Interpreter.

## Перейти с {{ model-gallery-name }} и {{ agent-atelier-name }} {#reinstall}

Обновление прежних модулей до generic 3.0 на месте не поддерживается. Чтобы перейти на новую версию, [подготовьте кластер](#before-you-begin), отключите прежние модули и установите {{ ai-studio-name }} заново.

{% note warning %}

При отключении модулей их бакеты очищаются. Данные на постоянных томах с политикой `Delete` удаляются, а с политикой `Retain` сохраняются. Данные и настройки не переносятся автоматически. До отключения сохраните их за пределами прежней установки и проверьте резервные копии.

{% endnote %}

Выполните следующие шаги только для установленных модулей. Оставьте их зависимости включенными до завершения удаления.

1. Отключите {{ agent-atelier-name }} и дождитесь удаления его установки:

   {% include notitle [Команды](../../_includes/scripts/operations/ai-studio/disable-agent-atelier.md) %}

1. Если {{ speechsense-name }} или другие сервисы используют {{ model-gallery-name }}, оставьте {{ model-gallery-name }} включенным и пропустите этот шаг. В остальных случаях отключите {{ model-gallery-name }} и дождитесь удаления его установки.

   {% include notitle [Команды](../../_includes/scripts/operations/ai-studio/disable-model-gallery.md) %}

Если ожидание завершилось по таймауту, проверьте `PHASE` и `MESSAGE` командой `kubectl get componentinstallation`. Продолжайте переустановку после завершения удаления.

## Включить компонент {#enable}

1. Сохраните манифест в файл `aistudioconfig.yaml`. Пример включает приложения и веб-интерфейс без локальных моделей:

   ```yaml
   apiVersion: stackland.yandex.cloud/v1alpha1
   kind: AIStudioConfig
   metadata:
     name: main
   spec:
     enabled: true
     settings:
       profile: without-inference
   ```

1. Примените манифест:

   ```bash
   kubectl apply -f aistudioconfig.yaml
   ```

1. Проверьте состояние установки:

   ```bash
   kubectl get componentinstallation ai-studio-main
   ```

   Дождитесь значения `Ready` в поле `PHASE`. Если установка не готова, проверьте поле `MESSAGE`. Подробное состояние сервисов доступно в выводе команды `kubectl describe aistudioinstance main`.

## Открыть веб-интерфейс {#open-ui}

Если веб-интерфейс включен, откройте `https://aistudio.<домен_кластера>` и войдите с учетной записью {{ iam-name }}. Чтобы узнать адрес, выполните `kubectl -n stackland-ai-studio get ingress`.

## Включить локальную модель {#configure}

Для одной реплики модели `alice` нужны свободный GPU H100 и том на 39 ГиБ для весов. Используйте контекст kubeconfig и каталог конфигурации целевого кластера (в примере — `config/`).

Для загрузки весов нужен доступ к реестру образов. Проверьте права учетной записи из kubeconfig.

* На уровне кластера нужны права на `AIStudioInstance/main` — `get` для загрузки весов и `patch` для включения модели.
* В пространстве имен компонента `models` (в примере — `stackland-ai-studio`) нужны `get` на ConfigMap `models-weight-catalog` и Secret с учетными данными S3, а также `list` на `secrets` для поиска последней ревизии релиза Helm `models`.

1. Убедитесь, что компонент `models` включен и опубликовал каталог весов:

   ```bash
   kubectl -n stackland-ai-studio get configmap models-weight-catalog
   ```

1. Проверьте доступ к образу и бакету, затем загрузите веса модели в {{ objstorage-name }}.

   ```bash
   sladm aistudio upload-weights --instance main --config config/ --model alice --check-access
   sladm aistudio upload-weights --instance main --config config/ --model alice
   ```

1. После загрузки включите модель в существующем экземпляре:

   ```bash
   kubectl patch aistudioinstance main --type=merge \
     -p '{"spec":{"components":{"models":{"values":{"instances":{"alice":{"enabled":true}}}}}}}'
   ```

1. Проверьте готовность измененного экземпляра:

   ```bash
   kubectl describe aistudioinstance main
   ```

   В разделе `Conditions` дождитесь условия `Ready` со значением `True` и `Observed Generation`, равным текущему `metadata.generation`.

## Что дальше {#whats-next}

* [{#T}](disable.md)
* [{{ ai-studio-name }}](../../concepts/components/ai-studio-3.md)
