---
title: Как создать профиль в {{ yandex-cloud }} CLI
description: Следуя данной инструкции, вы сможете создать профиль в CLI.
alternate:
  - href: ru/cli/operations/profile/profile-create.md
    type: text/markdown
    title: Markdown version
---

# Создание профиля {{ yandex-cloud }} CLI

Создать профиль можно двумя способами:

- [Интерактивное создание профиля с базовыми параметрами](#interactive-create).

    CLI будет поэтапно предлагать задать базовые параметры профиля. С помощью этого способа можно переопределить параметры уже существующего профиля. Способ не подходит для сервисных аккаунтов.

- [Создание пустого профиля и добавление параметров вручную](#create).

    Будет создан и активирован пустой профиль — все необходимые [параметры нужно задать отдельно](manage-properties.md).

## Интерактивное создание профиля с базовыми параметрами {#interactive-create}

При интерактивном создании профиля CLI будет поэтапно предлагать задать базовые параметры:
* Имя профиля.
* Облако, в котором у вас есть права доступа.
* Каталог по умолчанию.
* Зона доступности по умолчанию, в которой будут создаваться ресурсы сервиса {{ compute-full-name }}.

Вы можете прервать процесс создания профиля в любой момент. В профиле будут сохранены настройки, которые вы успели задать до прерывания.


Если вы еще не подключены к консоли управления, войдите в [консоль]({{ link-console-main }}) и примите пользовательское соглашение (нажмите **Войти**).

{% include [note-auth-without-gui](../../../_includes/cli/note-auth-without-gui.md) %}


{% note tip %}

{% include [cli-proxy-setup](../../../_includes/cli/cli-proxy-setup.md) %}

{% endnote %}



{% list tabs group=authentication %}

- Аккаунт на Яндексе {#yandex-account}

    {% include [include](../../../_includes/cli/passport-profile-create.md) %}

- Федеративный аккаунт {#federated-account}

    {% include [include](../../../_includes/cli/auth-federated-user.md) %}

- Аккаунт локального пользователя {#local-account}

    {% include [include](../../../_includes/cli/auth-local-user.md) %}

{% endlist %}

## Создание пустого профиля и добавление параметров вручную {#create}

Создайте профиль с именем `test`:
1. Выполните команду: 
  
   ```bash
   yc config profile create test
   ```

   Результат:

   ```text
   Profile 'test' created and activated
   ```


1. Добавьте необходимые параметры профиля, например, каталог:

    ```bash
    yc config set folder-id <ID каталога>
    ```

    Ознакомьтесь с полным [списком параметров](../../concepts/core-properties.md) профиля, а также как ими [управлять](manage-properties.md).
