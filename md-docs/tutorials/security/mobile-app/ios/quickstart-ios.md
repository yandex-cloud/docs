[Документация Yandex Cloud](../../../../index.md) > [Практические руководства](../../../index.md) > [Безопасность](../../index.md) > Сценарии использования SmartCaptcha > Капча в приложении iOS

# Yandex SmartCaptcha в приложении на iOS

Чтобы встроить [SmartCaptcha](../../../../smartcaptcha/index.md) в приложение на iOS:
1. [Настройте JS часть сайта](#customize-js-part).
1. [Настройте нативную часть сайта](#customize-native-part).


## Перед началом работы {#before-begin}

1. [Разместите HTML-код](../../../../smartcaptcha/tutorials/mobile-app/website.md) для работы SmartCaptcha (или воспользуйтесь готовым `https://smartcaptcha.cloud.yandex.ru/webview`).
1. Создайте капчу по [инструкции](../../../../smartcaptcha/operations/create-captcha.md).
1. [Получите ключи](../../../../smartcaptcha/operations/get-keys.md) капчи. Скопируйте значения полей **Ключ клиента** и **Ключ сервера** на вкладке **Обзор** созданной вами капчи. **Ключ клиента** понадобится для загрузки страницы с капчей, **Ключ сервера** — для получения результата прохождения капчи.


## Настройте JS часть сайта {#customize-js-part}

Если вы не используете `https://smartcaptcha.cloud.yandex.ru/webview`, то выполните следующие действия:
1. [Добавьте виджет](../../../../smartcaptcha/quickstart.md#add-widget) SmartCaptcha на страницу сайта.
1. Создайте метод для взаимодействия с нативной частью приложения:

   ```js
   function sendIos(...args) {
     if (args.length == 0) {
       return;
     }
     const message = {
       method: args[0],
       data: args[1] !== undefined ? args[1] : ""
     };

     // Проверка на вызов из WKWebView.
     if (window.webkit) {
       window.webkit.messageHandlers.NativeClient.postMessage(message);
     }
   }
   ```

   С форматом сообщения:

   ```js
   {
     method: "captchaDidFinish" | "challengeDidAppear" | "challengeDidDisappear"
     data: "tokenName" | ""
   }
   ```

   Метод возвращает:
   * `captchaDidFinish` — успешная валидация пользователя.
   * `challengeDidAppear` — открытие всплывающего окна с заданием.
   * `challengeDidDisappear` — закрытие всплывающего окна с заданием.


## Настройте нативную часть сайта {#customize-native-part}

1. В **WKUserContentController** зарегистрируйте обработчик `WKScriptMessageHandler` для ключа `NativeClient`.
1. В обработчике реализуйте метод:

   ```swift
   func userContentController(_ userContentController: WKUserContentController, didReceive message: WKScriptMessage) {
     guard let jsData = message.body as? [String: String] else { return }
       guard let methodName = jsData["method"] else { return }
         doSomething(name: methodName, params: jsData["data"])
   }
   ```

1. После получения токена из метода `captchaDidFinish` отправьте его из приложения на свой бэкенд POST-запросом. В примере ниже используется эндпоинт `/validate-captcha`, который принимает JSON:

   ```json
   {"token": "<токен>"}
   ```

1. На бэкенде отправьте POST-запрос на адрес `https://smartcaptcha.cloud.yandex.ru/validate`, передав параметры в формате `x-www-form-urlencoded`:

   * `secret` — [ключ сервера](../../../../smartcaptcha/concepts/keys.md);
   * `token` — одноразовый токен, полученный после прохождения проверки;
   * `ip` — IP-адрес пользователя, с которого пришел запрос на проверку токена. Этот параметр не обязателен, однако мы просим передавать IP-адрес пользователя при запросах. Это помогает улучшить качество работы SmartCaptcha.

   {% note info %}

   Серверный ключ `secret` храните только на бэкенде. Не добавляйте его в код или ресурсы iOS-приложения. IP-адрес пользователя определяйте на бэкенде по входящему запросу.

   {% endnote %}

1. На бэкенде обработайте [ответ сервиса](../../../../smartcaptcha/concepts/validation.md#service-response) и верните приложению JSON с полем `status`. Разрешайте защищаемое действие на бэкенде только после успешной проверки токена. Приложение должно считать проверку успешной только при значении `status`, равном `ok`.

   Пример серверного обработчика `/validate-captcha` приведен в разделе [Создайте и запустите серверное приложение](../../../../smartcaptcha/tutorials/mobile-app/android/quickstart-android-flutter.md#run-server-app). Для подключения iOS-приложения обеспечьте доступ к своему бэкенду по HTTPS.


### Метод challengeDidAppear для невидимой капчи {#challengeDidAppear-method}

Капча [не будет отображаться в HTML-коде страницы](../../../../smartcaptcha/concepts/invisible-captcha.md), если она была вызвана с параметром `invisible`. **WKWebView** должен быть загружен, но недоступен пользователю до момента вызова метода `challengeDidAppear`. Один из способов сделать это:

```swift
UIApplication.shared.windows.first?.addSubview(webControllerView)
```

Если в результате проверки появляется `captchaDidFinish`, удалите `webControllerView` из иерархии. Если в результате нет `captchaDidFinish`, переместите `webControllerView` в иерархию для показа пользователю.


### Метод challengeDidDisappear для невидимой капчи {#challengeDidDisappear-method}

Если пользователь "смахнул" капчу с экрана, восстановить самостоятельно ее не получится. Вызовите перезагрузку контента в **WKWebView** по событию `challengeDidDisappear`:

```swift
webControllerView.reload()
```


## Пример реализации на Swift с использованием https://smartcaptcha.cloud.yandex.ru/webview {#ios-example}

В этой секции описаны шаги, необходимые для создания приложения с капчей для iOS. Пример настройки WebView и обмена сообщениями: [Yandex SmartCaptcha for iOS](https://github.com/yandex-cloud-examples/yc-smartcaptcha-ios-example/tree/main). Для проверки токена через свой бэкенд используйте реализацию `CaptchaValidator`, приведенную ниже.
1. Создайте класс, который будет хранить **WKWebView**:

   ```swift
   final class WebNativeBridge: NSObject {

     private(set) var view: WKWebView?
     private var userContentController = WKUserContentController()

     func load(_ request: URLRequest?) {
       guard let request = request else { return }
       view?.load(request)
     }

     func reload() {
       view?.reload()
     }

     private func close() {
       view?.removeFromSuperview()
     }

     private func getConfiguration() -> WKWebViewConfiguration {
       let configuration = WKWebViewConfiguration()
       configuration.userContentController = userContentController
       return configuration
     }
   }
   ```

1. Добавьте свойство, где будет храниться обработчик для **WKUserContentController**:

   ```swift
   private var handlers = [String: WebContentHandlerBase]()

     func setup(handlers: [String: WebContentHandlerBase]) {
       handlers.forEach { userContentController.add($1, name: $0) }
       view = WKWebView(frame: .zero, configuration: getConfiguration())
     }
   ```

1. Создайте реализацию обработчика для методов страницы SmartCaptcha:

   ```swift
   class WebContentHandlerBase: NSObject, WKScriptMessageHandler {
     var handlerName: String { "" }
     func execMethod(name: String, params: Any?...) {}

     func userContentController(_ userContentController: WKUserContentController, didReceive message: WKScriptMessage) {
       guard let jsData = message.body as? [String: String] else { return }
       guard let methodName = jsData["method"] else { return }
       execMethod(name: methodName, params: jsData["data"])
     }
   }

   final class CaptchaHandler: WebContentHandlerBase {
     private enum Methods: String {
       case captchaDidFinish
       case challengeDidAppear
       case challengeDidDisappear
     }

     override var handlerName: String {
       "NativeClient"
     }

     weak var delegate: CaptchaHandlerDelegate?
     private var validator: CaptchaValidatorProtocol

     init(_ validator: CaptchaValidatorProtocol) {
       self.validator = validator
     }

     override func execMethod(name: String, params: Any?...) {
       guard let method = Methods(rawValue: name) else { return }
       switch method {
         case .captchaDidFinish:
           guard let token = params.first as? String else { return }
           onSuccess(token: token)
         case .challengeDidDisappear:
           onChallengeHide()
         case .challengeDidAppear:
           onChallengeVisible()
       }
     }

     private func onSuccess(token: String) {
       validator.validateCaptcha(token: token) { result in
         DispatchQueue.main.async {
           switch result {
             case .success(_):
               self.delegate?.onSuccess()
             case .failure(let err):
               self.delegate?.onError(err)
           }
         }
       }
     }

     private func onChallengeVisible() {
       delegate?.onShow()
     }

     private func onChallengeHide() {
       delegate?.onHide()
     }
   }
   ```

1. Создайте класс, который отправляет токен SmartCaptcha на ваш бэкенд и обрабатывает результат проверки. В параметре `host` передайте HTTPS-адрес эндпоинта вашего бэкенда, например `https://<домен_бэкенда>/validate-captcha`:

   ```swift
   final class CaptchaValidator: CaptchaValidatorProtocol {
     private struct ValidationResponse: Decodable {
       let status: String
       let message: String?
     }

     private let host: String
     private let session: URLSession

     init(host: String) {
       self.host = host
       session = URLSession(configuration: .default)
     }

     func validateCaptcha(token: String, callback: @escaping (Result<String, Error>) -> Void) {
       guard let url = URL(string: host), url.scheme == "https", url.host != nil else {
         callback(.failure(URLError(.badURL)))
         return
       }

       var request = URLRequest(url: url)
       request.httpMethod = "POST"
       request.setValue("application/json", forHTTPHeaderField: "Content-Type")
       do {
         request.httpBody = try JSONSerialization.data(withJSONObject: ["token": token])
       } catch {
         callback(.failure(error))
         return
       }

       let task = session.dataTask(with: request) { data, response, error in
         if let error = error {
           callback(.failure(error))
           return
         }
         guard let response = response as? HTTPURLResponse, response.statusCode == 200,
           let data = data else {
           callback(.failure(URLError(.badServerResponse)))
           return
         }

         do {
           let result = try JSONDecoder().decode(ValidationResponse.self, from: data)
           if result.status == "ok" {
             callback(.success("ok"))
           } else {
             callback(.failure(NSError(
               domain: "CaptchaValidation",
               code: 1,
               userInfo: [NSLocalizedDescriptionKey: result.message ?? "Captcha validation failed"]
             )))
           }
         } catch {
           callback(.failure(error))
         }
       }
       task.resume()
     }
   }
   ```