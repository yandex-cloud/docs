[Документация Yandex Cloud](../../../../index.md) > [Практические руководства](../../../index.md) > [Безопасность](../../index.md) > Сценарии использования SmartCaptcha > Капча в приложении Android

# Yandex SmartCaptcha в приложении на Android

Чтобы встроить [SmartCaptcha](../../../../smartcaptcha/index.md) в приложение на Android:
1. [Создайте JavaScript Interface](#create-js-interface).
1. [Настройте WebView для работы с капчей](#customize-webview).
1. [Получите результат прохождения капчи](#get-result).

## Перед началом работы {#before-begin}

1. [Разместите HTML-страницу](../../../../smartcaptcha/tutorials/mobile-app/website.md) на своем сервере или воспользуйтесь страницей на сервере Yandex Cloud — `https://smartcaptcha.cloud.yandex.ru/webview`.
1. [Создайте капчу](../../../../smartcaptcha/operations/create-captcha.md).

   {% note info %}
   
   Чтобы использовать страницу `https://smartcaptcha.cloud.yandex.ru/webview` на сервере Yandex Cloud, при создании капчи отключите [проверку домена](../../../../smartcaptcha/concepts/domain-validation.md).
   
   В этом случае проверяйте поле `host` в [ответе сервиса](../../../../smartcaptcha/concepts/validation.md#service-response) на бэкенде и отклоняйте результаты из неожиданных источников. Для страницы `https://smartcaptcha.cloud.yandex.ru/webview` ожидаемое значение `host` — `smartcaptcha.cloud.yandex.ru`.
   
   {% endnote %}

1. На вкладке **Обзор** [получите ключи капчи](../../../../smartcaptcha/operations/get-keys.md):
   * **Ключ клиента** — для загрузки страницы с капчей;
   * **Ключ сервера** — для получения результата прохождения капчи.

## Создайте JavaScript Interface {#create-js-interface}

1. Создайте [класс](../../../../smartcaptcha/concepts/js-interface.md), который будет принимать сообщения с помощью функции обратного вызова от веб-страницы с капчей.
1. Определите метод `onGetToken(token: String)` с аннотацией `@JavascriptInterface`. Он вызывается, когда веб-страница возвращает токен прохождения капчи:

   ```kotlin
   class WebJsInterface {

     @JavascriptInterface
     fun onGetToken(token: String) {
       //Ваш код.
     }
   }
   ```

## Настройте WebView для работы с капчей {#customize-webview}

1. Создайте **WebView** и добавьте его на экран. Получите ссылку на **WebView** в коде Activity:

   ```kotlin
   val webView = findViewById<WebView>(R.id.webViewCaptcha)
   ```

1. Включите выполнение JavaScript и добавьте в **WebView** созданный JavaScript Interface. Укажите вторым параметром `NativeClient` — это имя, на которое веб-страница будет отправлять сообщения с помощью функции обратного вызова:

   ```kotlin
   webView.settings.javaScriptEnabled = true
   webView.addJavascriptInterface(WebJsInterface(), "NativeClient")
   ```

1. Загрузите в **WebView** URL веб-страницы с капчей, добавив [query-параметр](../../../../smartcaptcha/concepts/widget-methods.md#methods) `sitekey=<ключ_клиентской_части>`:

   ```kotlin
   webView.loadUrl("<URL_страницы_с_капчей>?sitekey=<ключ_клиентской_части>")
   ```

## Получите результат прохождения капчи {#get-result}

1. Сохраните токен прохождения капчи. Он вернется в методе `onGetToken(token: String)`, когда сервис обработает попытку.
1. Для проверки токена отправьте POST-запрос на адрес `https://smartcaptcha.cloud.yandex.ru/validate`, передав параметры в формате `x-www-form-urlencoded`:

   * `secret` — [ключ сервера](../../../../smartcaptcha/concepts/keys.md);
   * `token` — одноразовый токен, полученный после прохождения проверки;
   * `ip` — IP-адрес пользователя, с которого пришел запрос на проверку токена. Этот параметр не обязателен, однако мы просим передавать IP-адрес пользователя при запросах. Это помогает улучшить качество работы SmartCaptcha.

   {% note info %}

   Данная логика должна выполняться на бэкенде. В само Android-приложение секретный ключ `secret` попасть не должен.

   {% endnote %}

   >Пример запроса:
   >
   >```bash
   >curl \
   >  --data "secret=<ключ_сервера>" \
   >  --data "ip=<IP-адрес_пользователя>" \
   >  --data "token=<токен>" \
   >  https://smartcaptcha.cloud.yandex.ru/validate
   >```
   >
   >Параметры также можно передавать в query-string POST-запроса.

1. Получите [ответ с сервера](../../../../smartcaptcha/concepts/validation.md). Он содержит JSON-объект с полями `status` и `message`, а при успешной проверке — также `host`.

   >Например:
   >
   >* Это человек:
   >
   >  ```json
   >  {
   >    "status": "ok",
   >    "host": "smartcaptcha.cloud.yandex.ru",
   >    "message": ""
   >  }
   >```
   >
   >* Это робот:
   >
   >  ```json
   >  {
   >    "status": "failed",
   >    "message": ""
   >  }
   >```