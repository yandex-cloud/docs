[Документация Yandex Cloud](../../../index.md) > [Yandex Managed Service for ClickHouse®](../../index.md) > [Пошаговые инструкции](../index.md) > Подключение > Предварительная настройка

# Предварительная настройка для подключения к кластеру ClickHouse®


К хостам кластера Managed Service for ClickHouse® можно подключиться:

* Через интернет, если вы [настроили](../hosts.md#update) публичный доступ для нужного хоста. К таким хостам подключиться можно только используя SSL-соединение.

* С виртуальных машин Yandex Cloud, расположенных в той же [облачной сети](../../../vpc/concepts/network.md). Если к хосту нет публичного доступа, для подключения с таких виртуальных машин необязательно использовать SSL-соединение.


К кластеру можно подключиться как с использованием шифрования — через порты `9440` для [clickhouse-client](https://clickhouse.com/docs/ru/interfaces/cli) и `8443` для [HTTP-интерфейса](https://clickhouse.com/docs/ru/interfaces/http), так и без него — через порты `9000` и `8123` соответственно.


## Настройка групп безопасности {#configuring-security-groups}

Для подключения к кластеру необходимо, чтобы [группы безопасности](../../../vpc/concepts/security-groups.md) содержали правила, которые разрешают трафик с определенных портов, IP-адресов или из других групп безопасности.

Настройки правил будут различаться в зависимости от выбранного способа подключения:

{% list tabs group=connection_method %}

- Через интернет {#internet}

  [Настройте все группы безопасности](../../../vpc/operations/security-group-add-rule.md) кластера так, чтобы они разрешали входящий трафик с любых IP-адресов на порты 8443, 9440. Для этого создайте следующие правила для входящего трафика:

    * **Диапазон портов** — `8443`, `9440`.
    * **Протокол** — `TCP`.
    * **Источник** — `Диапазон адресов`.
    * **IPv4 CIDR** — `0.0.0.0/0`.

  На каждый порт создается отдельное правило.

  {% note warning %}

  Чтобы повысить безопасность кластера, укажите в поле **IPv4 CIDR** только доверенные IP-адреса или подсети.

  {% endnote %}

- С ВМ в Yandex Cloud {#cloud}

    1. [Настройте все группы безопасности](../../../vpc/operations/security-group-add-rule.md) кластера так, чтобы они разрешали входящий трафик из группы безопасности, в которой находится ВМ, на порты 8123, 8443, 9000, 9440. Для этого создайте в этих группах следующие правила для входящего трафика:

        * **Диапазон портов** — `8123` (или другой порт из перечисленных).
        * **Протокол** — `TCP`.
        * **Источник** — `Группа безопасности`.
        * **Группа безопасности** — если кластер и ВМ находятся в одной и той же группе безопасности, выберите значение `Текущая` (`Self`). В противном случае укажите группу безопасности ВМ.

       На каждый порт создается отдельное правило.

    1. [Настройте группу безопасности](../../../vpc/operations/security-group-add-rule.md), в которой находится ВМ так, чтобы можно было подключаться к ВМ и был разрешен трафик между ВМ и хостами кластера.

       Пример правил для ВМ:

        * Для входящего трафика:
            * **Диапазон портов** — `22`.
            * **Протокол** — `TCP`.
            * **Источник** — `Диапазон адресов`.
            * **IPv4 CIDR** — `0.0.0.0/0`.

          Это правило позволяет [подключаться](../../../compute/operations/vm-connect/ssh.md#vm-connect) к ВМ по протоколу [SSH](../../../glossary/ssh-keygen.md).

        * Для исходящего трафика:
            * **Диапазон портов** — `0-65535`.
            * **Протокол** — `Любой` (`Any`).
            * **Назначение** — `Диапазон адресов`.
            * **IPv4 CIDR** — `0.0.0.0/0`.

          Это правило разрешает любой исходящий трафик, что позволяет не только подключаться к кластеру, но и устанавливать на ВМ необходимые для этого сертификаты и утилиты.

{% endlist %}

{% note info %}

Вы можете задать более детальные правила для групп безопасности, например, разрешающие трафик только в определенных подсетях.

Группы безопасности должны быть корректно настроены для всех подсетей, в которых будут размещены хосты кластера. При неполных или некорректных настройках групп безопасности можно потерять доступ к кластеру.

{% endnote %}

Подробнее о группах безопасности в разделе [Сеть и кластеры БД](../../concepts/network.md#security-groups).


## Получение SSL-сертификата {#get-ssl-cert}

Чтобы использовать шифрованное соединение, получите SSL-сертификат:

{% list tabs group=operating_system %}

- Linux (Bash) {#linux}

   ```bash
   sudo mkdir --parents /usr/local/share/ca-certificates/Yandex/ && \
   sudo wget "https://storage.yandexcloud.net/cloud-certs/RootCA.pem" \
        --output-document /usr/local/share/ca-certificates/Yandex/RootCA.crt && \
   sudo chmod 655 \
        /usr/local/share/ca-certificates/Yandex/RootCA.crt && \
   sudo update-ca-certificates
   ```

   Сертификат будет сохранен в файле `/usr/local/share/ca-certificates/Yandex/RootCA.crt`.

- macOS (Zsh) {#macos}

   ```bash
   sudo mkdir -p /usr/local/share/ca-certificates/Yandex/ && \
   sudo wget "https://storage.yandexcloud.net/cloud-certs/RootCA.pem" \
        --output-document /usr/local/share/ca-certificates/Yandex/RootCA.crt && \
   sudo chmod 655 \
        /usr/local/share/ca-certificates/Yandex/RootCA.crt && \
   security import /usr/local/share/ca-certificates/Yandex/RootCA.crt -k ~/Library/Keychains/login.keychain
   ```

   Сертификат будет сохранен в файле `/usr/local/share/ca-certificates/Yandex/RootCA.crt`.

- Windows (PowerShell) {#windows}

   1. Скачайте и импортируйте сертификат:

      ```powershell
      mkdir -Force $HOME\AppData\Roaming\.yandex; `
      curl.exe https://storage.yandexcloud.net/cloud-certs/RootCA.pem `
        --output $HOME\AppData\Roaming\.yandex\RootCA.crt; `
      Import-Certificate `
        -FilePath $HOME\AppData\Roaming\.yandex\RootCA.crt `
        -CertStoreLocation cert:\CurrentUser\Root
      ```

      Корпоративные политики и антивирус могут блокировать скачивание сертификата. Подробнее в разделе [Вопросы и ответы](../../qa/connection.md#get-ssl-error).

   1. Подтвердите согласие с установкой сертификата в хранилище «Доверенные корневые центры сертификации».

   Сертификат будет сохранен в файле `$HOME\AppData\Roaming\.yandex\RootCA.crt`.

{% endlist %}

Для использования графических IDE [сохраните сертификат](https://storage.yandexcloud.net/cloud-certs/RootCA.pem) в локальную папку и укажите путь к нему в настройках подключения.

## Получение промежуточных SSL-сертификатов для подключения через ODBC {#get-ssl-intermediate-cert}

При [подключении к кластеру через ODBC](code-examples.md#odbc) может потребоваться установка промежуточных SSL-сертификатов. Чтобы установить их, выполните команду:


{% list tabs group=operating_system %}

- Linux (Bash) {#linux}

  ```bash
  sudo mkdir --parents /usr/local/share/ca-certificates/Yandex/ && \
  sudo wget "https://storage.yandexcloud.net/cloud-certs/RootCA.pem" \
       --output-document /usr/local/share/ca-certificates/Yandex/RootCA.crt && \
  sudo wget "https://storage.yandexcloud.net/cloud-certs/IntermediateCA.pem" \
       --output-document /usr/local/share/ca-certificates/Yandex/IntermediateCA.crt && \
  sudo wget "https://storage.yandexcloud.net/cloud-certs/IntermediateCA-2033.pem" \
       --output-document /usr/local/share/ca-certificates/Yandex/IntermediateCA-2033.crt && \
  sudo chmod 655 \
       /usr/local/share/ca-certificates/Yandex/RootCA.crt \
       /usr/local/share/ca-certificates/Yandex/IntermediateCA.crt \
       /usr/local/share/ca-certificates/Yandex/IntermediateCA-2033.crt && \
  sudo update-ca-certificates
  ```

  Сертификаты будут сохранены в файлах:

  * `/usr/local/share/ca-certificates/Yandex/RootCA.crt`
  * `/usr/local/share/ca-certificates/Yandex/IntermediateCA.crt`
  * `/usr/local/share/ca-certificates/Yandex/IntermediateCA-2033.crt`

- Windows (PowerShell) {#windows}

  ```powershell
  mkdir -Force $HOME\AppData\Roaming\.yandex; `
  curl.exe https://storage.yandexcloud.net/cloud-certs/RootCA.pem `
    --output $HOME\AppData\Roaming\.yandex\RootCA.crt; `
  curl.exe https://storage.yandexcloud.net/cloud-certs/IntermediateCA.pem `
    --output $HOME\AppData\Roaming\.yandex\IntermediateCA.crt; `
  curl.exe https://storage.yandexcloud.net/cloud-certs/IntermediateCA-2033.pem `
    --output $HOME\AppData\Roaming\.yandex\IntermediateCA-2033.crt; `
  Import-Certificate `
    -FilePath $HOME\AppData\Roaming\.yandex\RootCA.crt `
    -CertStoreLocation cert:\CurrentUser\CA; `
  Import-Certificate `
    -FilePath $HOME\AppData\Roaming\.yandex\IntermediateCA.crt `
    -CertStoreLocation cert:\CurrentUser\CA; `
  Import-Certificate `
    -FilePath $HOME\AppData\Roaming\.yandex\IntermediateCA-2033.crt `
    -CertStoreLocation cert:\CurrentUser\CA
  ```

  Корпоративные политики и антивирус могут блокировать скачивание сертификатов. Подробнее в разделе [Вопросы и ответы](../../qa/connection.md#get-ssl-error).

  Сертификаты будут сохранены в файлах:

  * `$HOME\AppData\Roaming\.yandex\RootCA.crt`
  * `$HOME\AppData\Roaming\.yandex\IntermediateCA.crt`
  * `$HOME\AppData\Roaming\.yandex\IntermediateCA-2033.crt`

{% endlist %}


## Что дальше {#whats-next}

* [Получите FQDN хоста](fqdn.md), к которому будете подключаться.
* [Подключитесь](clients.md) к кластеру из браузера, графической IDE или интерфейса командной строки.
* [Интегрируйте](code-examples.md) подключение к кластеру в код вашего приложения.

## Полезные ссылки {#see-also}

* [Подключение к ClickHouse® — вопросы и ответы](../../qa/connection.md)

_ClickHouse® является зарегистрированным товарным знаком [ClickHouse, Inc](https://clickhouse.com)._