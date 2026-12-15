[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > [Пошаговые инструкции](../index.md) > AI Studio generic 3.0 > Отключить AI Studio

# Отключить AI Studio generic 3.0

В AI Studio generic 3.0 отключение приостанавливает приложения. Оператор и конфигурация `AIStudioInstance/main` сохраняются. При политике по умолчанию `spec.databases.policy: Retain` базы данных и необходимые им сервисы продолжают работать.

Для прежних модулей Agent Atelier и Model Gallery действует отдельный [порядок отключения при переустановке](configure.md#reinstall).

1. Проверьте политику баз данных у текущего экземпляра:

   ```bash
   kubectl get aistudioinstance main -o jsonpath='{.spec.databases.policy}{"\n"}'
   ```

   Следующие шаги описывают приостановку с политикой `Retain`.

1. Отключите компонент:

   ```bash
   kubectl patch aistudioconfig main --type=merge -p '{"spec":{"enabled":false}}'
   ```

1. Дождитесь завершения приостановки:

   ```bash
   kubectl wait --for=delete componentinstallation/ai-studio-main --timeout=30m
   kubectl describe aistudioinstance main
   ```

   После остановки приложений условие `Ready` экземпляра принимает значение `False` с причиной `Disabled`. Если время ожидания истекло, проверьте сообщение в этом условии.

Чтобы возобновить работу с теми же настройками, включите компонент и дождитесь фазы `Ready`:

```bash
kubectl patch aistudioconfig main --type=merge -p '{"spec":{"enabled":true}}'
kubectl get componentinstallation ai-studio-main
```