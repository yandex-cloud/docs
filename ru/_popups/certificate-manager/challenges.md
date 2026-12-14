---
title: Проверки прав на домен в {{ certificate-manager-full-name }}
description: Краткие пояснения проверок HTTP и DNS в {{ certificate-manager-name }}.
---

#### {#http}

Провайдер проверяет файл на вашем веб-сервере. Файл должен быть доступен из интернета по HTTP. Проверка не подходит для доменов с маской, например `*.example.com`. Подробнее о [проверке через HTTP](../../certificate-manager/concepts/challenges.md#http).

#### {#dns}

Провайдер проверяет запись в публичном DNS. Доступ к веб-серверу не нужен. Для Let's Encrypt этот способ подходит и для доменов с маской, например `*.example.com`. Подробнее о [проверке через DNS](../../certificate-manager/concepts/challenges.md#dns).
