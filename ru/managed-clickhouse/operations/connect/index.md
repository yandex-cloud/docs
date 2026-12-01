---
title: Предварительная настройка подключения к кластеру {{ CH }} в {{ mch-full-name }}
description: Следуя данной инструкции, вы сможете подготовиться к подключению к базе данных в кластере {{ CH }}.
alternate:
  - href: ru/managed-clickhouse/operations/connect/index.md
    type: text/markdown
    title: Markdown version
---

# Предварительная настройка для подключения к кластеру {{ CH }}


К хостам кластера {{ mch-name }} можно подключиться:

* Через интернет, если вы [настроили](../../../managed-clickhouse/operations/hosts.md#update) публичный доступ для нужного хоста. К таким хостам подключиться можно только используя SSL-соединение.

* С виртуальных машин {{ yandex-cloud }}, расположенных в той же [облачной сети](../../../vpc/concepts/network.md). Если к хосту нет публичного доступа, для подключения с таких виртуальных машин необязательно использовать SSL-соединение.


К кластеру можно подключиться как с использованием шифрования — через порты `{{ port-mch-cli }}` для [clickhouse-client]({{ ch.docs }}{{ lang }}/interfaces/cli) и `{{ port-mch-http }}` для [HTTP-интерфейса]({{ ch.docs }}{{ lang }}/interfaces/http), так и без него — через порты `9000` и `8123` соответственно.


## Настройка групп безопасности {#configuring-security-groups}

{% include [sg-rules](../../../_includes/mdb/sg-rules-connect.md) %}

Настройки правил будут различаться в зависимости от выбранного способа подключения:

{% list tabs group=connection_method %}

- Через интернет {#internet}

  [Настройте все группы безопасности](../../../vpc/operations/security-group-add-rule.md) кластера так, чтобы они разрешали входящий трафик с любых IP-адресов на порты 8443, 9440. Для этого создайте следующие правила для входящего трафика:

    * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `8443`, `9440`.
    * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.common.label_tcp }}`.
    * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
    * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}** — `0.0.0.0/0`.

  На каждый порт создается отдельное правило.

  {% note warning %}

  Чтобы повысить безопасность кластера, укажите в поле **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}** только доверенные IP-адреса или подсети.

  {% endnote %}

- С ВМ в {{ yandex-cloud }} {#cloud}

    1. [Настройте все группы безопасности](../../../vpc/operations/security-group-add-rule.md) кластера так, чтобы они разрешали входящий трафик из группы безопасности, в которой находится ВМ, на порты 8123, 8443, 9000, 9440. Для этого создайте в этих группах следующие правила для входящего трафика:

        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `8123` (или другой порт из перечисленных).
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.common.label_tcp }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-sg }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-sg-type }}** — если кластер и ВМ находятся в одной и той же группе безопасности, выберите значение `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-sg-type-self }}` (`Self`). В противном случае укажите группу безопасности ВМ.

       На каждый порт создается отдельное правило.

    1. [Настройте группу безопасности](../../../vpc/operations/security-group-add-rule.md), в которой находится ВМ так, чтобы можно было подключаться к ВМ и был разрешен трафик между ВМ и хостами кластера.

       Пример правил для ВМ:

        * Для входящего трафика:
            * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `22`.
            * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.common.label_tcp }}`.
            * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
            * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}** — `0.0.0.0/0`.

          Это правило позволяет [подключаться](../../../compute/operations/vm-connect/ssh.md#vm-connect) к ВМ по протоколу [SSH](../../../glossary/ssh-keygen.md).

        * Для исходящего трафика:
            * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `{{ port-any }}`.
            * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}` (`Any`).
            * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
            * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}** — `0.0.0.0/0`.

          Это правило разрешает любой исходящий трафик, что позволяет не только подключаться к кластеру, но и устанавливать на ВМ необходимые для этого сертификаты и утилиты.

{% endlist %}

{% note info %}

Вы можете задать более детальные правила для групп безопасности, например, разрешающие трафик только в определенных подсетях.

Группы безопасности должны быть корректно настроены для всех подсетей, в которых будут размещены хосты кластера. При неполных или некорректных настройках групп безопасности можно потерять доступ к кластеру.

{% endnote %}

Подробнее о группах безопасности в разделе [Сеть и кластеры БД](../../concepts/network.md#security-groups).


## Получение SSL-сертификата {#get-ssl-cert}

Чтобы использовать шифрованное соединение, получите SSL-сертификат:

{% include [install-certificate](../../../_includes/mdb/mch/install-certificate.md) %}

{% include [ide-ssl-cert](../../../_includes/mdb/mdb-ide-ssl-cert.md) %}

## Получение промежуточных SSL-сертификатов для подключения через ODBC {#get-ssl-intermediate-cert}

При [подключении к кластеру через ODBC](code-examples.md#odbc) может потребоваться установка промежуточных SSL-сертификатов. Чтобы установить их, выполните команду:


{% list tabs group=operating_system %}

- Linux (Bash) {#linux}

  ```bash
  sudo mkdir --parents {{ crt-local-dir }} && \
  sudo wget "{{ crt-web-path-root }}" \
       --output-document {{ crt-local-dir }}{{ crt-local-file-root }} && \
  sudo wget "{{ crt-web-path-int }}" \
       --output-document {{ crt-local-dir }}{{ crt-local-file-int }} && \
  sudo wget "https://storage.yandexcloud.net/cloud-certs/IntermediateCA-2033.pem" \
       --output-document {{ crt-local-dir }}IntermediateCA-2033.crt && \
  sudo chmod 655 \
       {{ crt-local-dir }}{{ crt-local-file-root }} \
       {{ crt-local-dir }}{{ crt-local-file-int }} \
       {{ crt-local-dir }}IntermediateCA-2033.crt && \
  sudo update-ca-certificates
  ```

  Сертификаты будут сохранены в файлах:

  * `{{ crt-local-dir }}{{ crt-local-file-root }}`
  * `{{ crt-local-dir }}{{ crt-local-file-int }}`
  * `{{ crt-local-dir }}IntermediateCA-2033.crt`

- Windows (PowerShell) {#windows}

  ```powershell
  mkdir -Force $HOME\AppData\Roaming\.yandex; `
  curl.exe {{ crt-web-path-root }} `
    --output $HOME\AppData\Roaming\.yandex\{{ crt-local-file-root }}; `
  curl.exe {{ crt-web-path-int }} `
    --output $HOME\AppData\Roaming\.yandex\{{ crt-local-file-int }}; `
  curl.exe https://storage.yandexcloud.net/cloud-certs/IntermediateCA-2033.pem `
    --output $HOME\AppData\Roaming\.yandex\IntermediateCA-2033.crt; `
  Import-Certificate `
    -FilePath $HOME\AppData\Roaming\.yandex\{{ crt-local-file-root }} `
    -CertStoreLocation cert:\CurrentUser\CA; `
  Import-Certificate `
    -FilePath $HOME\AppData\Roaming\.yandex\{{ crt-local-file-int }} `
    -CertStoreLocation cert:\CurrentUser\CA; `
  Import-Certificate `
    -FilePath $HOME\AppData\Roaming\.yandex\IntermediateCA-2033.crt `
    -CertStoreLocation cert:\CurrentUser\CA
  ```

  Корпоративные политики и антивирус могут блокировать скачивание сертификатов. Подробнее в разделе [Вопросы и ответы](../../../managed-clickhouse/qa/connection.md#get-ssl-error).

  Сертификаты будут сохранены в файлах:

  * `$HOME\AppData\Roaming\.yandex\{{ crt-local-file-root }}`
  * `$HOME\AppData\Roaming\.yandex\{{ crt-local-file-int }}`
  * `$HOME\AppData\Roaming\.yandex\IntermediateCA-2033.crt`

{% endlist %}


## Что дальше {#whats-next}

* [Получите FQDN хоста](fqdn.md), к которому будете подключаться.
* [Подключитесь](clients.md) к кластеру из браузера, графической IDE или интерфейса командной строки.
* [Интегрируйте](code-examples.md) подключение к кластеру в код вашего приложения.

## Полезные ссылки {#see-also}

* [Подключение к {{ CH }} — вопросы и ответы](../../qa/connection.md)

{% include [clickhouse-disclaimer](../../../_includes/clickhouse-disclaimer.md) %}
