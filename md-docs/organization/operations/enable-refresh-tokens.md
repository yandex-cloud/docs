[Документация Yandex Cloud](../../index.md) > [Yandex Identity Hub](../index.md) > [Пошаговые инструкции](index.md) > Аутентификация > Включить refresh-токены

# Включить возможность использования refresh-токенов в Yandex Cloud CLI

[Refresh-токен](../../iam/concepts/authorization/refresh-token.md) — это тип учетных данных, позволяющий OAuth-приложению по истечении срока действия [IAM-токена](../../iam/concepts/authorization/iam-token.md) пользователя автоматически получать новый IAM-токен.

Чтобы пользователи могли использовать refresh-токены в [Yandex Cloud CLI](../../cli/index.md), включите эту функциональность на уровне организации Yandex Identity Hub:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в [Cloud Center](https://center.yandex.cloud) с учетной записью администратора или владельца организации.

      При необходимости [переключитесь](manage-organizations.md#switch-to-another-org) на нужную организацию.
  1. В верхней части экрана выберите **Security**.
  1. На панели слева выберите ![sliders](../../_assets/console-icons/sliders.svg) **Настройки безопасности**.
  1. Перейдите на вкладку **Другие параметры**.
  1. В блоке **Настройки аутентификации** включите опцию **Разрешить использовать refresh-токены**.
  1. (Опционально) Если вы хотите использовать усиленную [защиту](../../iam/concepts/authorization/refresh-token.md#dpop-verification) refresh-токенов с помощью DPoP-ключей с обязательным их сохранением на [устройстве YubiKey](https://developers.yubico.com/Passkeys/), включите опцию **Разрешить хранение DPoP-ключей только на устройствах YubiKey**.

      Если эта опция отключена, для защиты refresh-токенов можно будет использовать DPoP-ключи, сохраненные как на устройстве YubiKey, так и в файловой системе на компьютере пользователя.

      {% note warning %}

      Для пользователей с [аккаунтом на Яндексе](../../iam/concepts/users/accounts.md#passport) в нескольких организациях всегда действует самая строгая настройка refresh-токенов. Если одна организация разрешает хранить DPoP-ключи в файловой системе, а другая требует только YubiKey, пользователь сможет использовать только YubiKey при входе в любую из этих организаций.

      {% endnote %}

{% endlist %}

Чтобы пользователи могли использовать refresh-токены в Yandex Cloud CLI, после включения этой функциональности на уровне организации каждый пользователь должен выполнить [инициализацию DPoP-защиты](../../iam/concepts/authorization/refresh-token.md#enabling-dpop).