---
title: Как проверить позиции сайта в разных регионах с помощью Yandex Search API
description: Соберите выдачу по трем запросам для Москвы и Санкт-Петербурга, сохраните результаты в CSV и сравните два замера с помощью Python и SQLite.
---

# Как проверить позиции сайта в разных регионах с помощью Yandex Search API

Если вчера сайт занимал восьмое место, а сегодня в отчете пустая строка, проверьте, пришел ли ответ от API. Когда поиск еще не завершился, делать вывод о потере позиции рано.

В этом примере вы проверите, на каком месте впервые встречается `yandex.cloud` или его поддомен среди первых 20 документов. Скрипт сохранит в CSV фактическое число документов, позицию и адрес страницы. Для Москвы и Санкт-Петербурга в отчете будут отдельные строки. Позиции относятся к выдаче API с заданными параметрами и могут отличаться от тех, что вы видите в браузере.

## Подготовьтесь к проверке {#prepare}

1. Установите Python 3.10 или новее с модулем `sqlite3`.
1. По [инструкции для веб-поиска](https://aistudio.yandex.ru/ru/docs/search-api/operations/web-search) подготовьте каталог, назначьте сервисному аккаунту роль `search-api.webSearch.user` на каталог и создайте API-ключ.
1. Задайте переменные окружения `FOLDER_ID` и `API_KEY` с идентификатором каталога и ключом. Не добавляйте ключ в файл скрипта.

На один замер потребуется 3 запроса × 2 региона × 1 страница = 6 платных поисковых запросов. На два замера запланируйте 12 запросов. Перед запуском проверьте [тарифы](https://aistudio.yandex.ru/ru/docs/search-api/pricing) для отложенного поиска и [квоты](https://aistudio.yandex.ru/ru/docs/search-api/concepts/limits). Скрипт делает паузу в одну секунду перед каждым обращением. Если каталог используют другие приложения, увеличьте паузу с учетом общей нагрузки.

## Сохраните очередь и получите выдачу {#collect}

Сохраните код в файл `positions.py`. В списке `regions` код `213` соответствует Москве, `2` соответствует Санкт-Петербургу. Чтобы проверить свой сайт, замените домен и запросы до первого запуска. Для другого проекта используйте отдельную папку.

```python
import base64
import csv
import json
import os
import sqlite3
import sys
import time
import xml.etree.ElementTree as ET
from datetime import datetime, timezone
from urllib.parse import urlsplit
from urllib.request import Request, urlopen

domain = "yandex.cloud"
queries = ["облачные вычисления", "объектное хранилище", "облачные базы данных"]
regions = ["213", "2"]
run = sys.argv[1]
folder = os.environ["FOLDER_ID"]
headers = {"Authorization": "Api-Key " + os.environ["API_KEY"],
           "Content-Type": "application/json"}
db = sqlite3.connect("positions.db")
db.execute("""CREATE TABLE IF NOT EXISTS jobs (
    run TEXT, query TEXT, region TEXT, started TEXT, state TEXT,
    operation TEXT, depth INTEGER, position INTEGER, url TEXT,
    PRIMARY KEY (run, query, region))""")


def request(url, body=None):
    data = json.dumps(body).encode() if body is not None else None
    time.sleep(1)
    with urlopen(Request(url, data, headers), timeout=30) as reply:
        return json.load(reply)


def parse(raw):
    root = ET.fromstring(base64.b64decode(raw))
    docs = root.findall(".//grouping/group/doc")
    if root.find(".//error") is not None or not docs:
        raise ValueError("Ошибка поиска или нет документов")
    urls = [(doc.findtext("url") or "").strip() for doc in docs]
    hosts = [urlsplit(url).hostname for url in urls]
    if not all(hosts):
        raise ValueError("В выдаче есть документ без адреса сайта")
    for pos, host in enumerate(hosts, 1):
        if host == domain or host.endswith("." + domain):
            return "found", len(urls), pos, urls[pos - 1]
    return "absent", len(urls), None, None


for query in queries:
    for region in regions:
        key = (run, query, region)
        with db:
            new = db.execute("""INSERT OR IGNORE INTO jobs
                (run, query, region, started, state)
                VALUES (?, ?, ?, ?, 'sending')""",
                (*key, datetime.now(timezone.utc).isoformat())).rowcount
        if not new:
            continue
        body = {
            "query": {"searchType": "SEARCH_TYPE_RU", "queryText": query,
                      "page": "0"},
            "groupSpec": {"groupMode": "GROUP_MODE_FLAT",
                          "groupsOnPage": "20", "docsInGroup": "1"},
            "folderId": folder, "region": region, "responseFormat": "FORMAT_XML"
        }
        try:
            op = request("https://searchapi.api.cloud.yandex.net/v2/web/searchAsync",
                         body)["id"]
            if not op:
                raise ValueError("Нет идентификатора операции")
        except (OSError, ValueError, KeyError) as error:
            print(key, error)
            continue
        with db:
            db.execute("""UPDATE jobs SET state='pending', operation=?
                WHERE run=? AND query=? AND region=?""", (op, *key))

pending = db.execute("""SELECT rowid, operation FROM jobs
    WHERE run=? AND state='pending'""", (run,)).fetchall()
for row, op in pending:
    try:
        result = request("https://operation.api.cloud.yandex.net/operations/" + op)
        if not result.get("done"):
            continue
        if "error" in result:
            print(op, result["error"])
            values = ("error", None, None, None)
        else:
            values = parse(result["response"]["rawData"])
    except OSError as error:
        print(op, error)
        continue
    except (ValueError, KeyError, ET.ParseError) as error:
        print(op, error)
        values = ("error", None, None, None)
    with db:
        db.execute("""UPDATE jobs SET state=?, depth=?, position=?, url=?
            WHERE rowid=?""", (*values, row))

with open(run + ".csv", "w", encoding="utf-8", newline="") as output:
    writer = csv.writer(output)
    writer.writerow(["started_utc", "query", "region", "state", "depth", "position", "url"])
    writer.writerows(db.execute("""SELECT started, query, region, state, depth, position, url
        FROM jobs WHERE run=? ORDER BY query, region""", (run,)))
db.close()
```

Запустите первый замер:

```bash
python3 positions.py before
```

Откройте `before.csv`. Время в первом столбце показывает начало отправки запроса в UTC. Посмотрите на столбец `state`:

* `found`. Сайт найден. Например, `depth=20` и `position=8` означают, что первый документ с нужного сайта занимает восьмое место из двадцати.
* `absent`. Среди полученных документов сайта нет. Если `depth=7`, проверены только семь мест.
* `pending`, `sending` или `error`. Достоверной позиции пока нет.

## Продолжите прерванный замер {#resume}

Чтобы проверить восстановление очереди, дождитесь появления в CSV строк `pending` и повторите команду `python3 positions.py before` через минуту. Скрипт прочитает идентификаторы операций из `positions.db`, проверит их состояние и обновит CSV. Повторяйте команду, пока есть строки `pending`. Если прервать скрипт во время опроса сочетанием клавиш **Ctrl** + **C**, продолжить можно той же командой из той же папки.

Если связь оборвалась после отправки запроса, но до сохранения идентификатора, строка останется в состоянии `sending`. Сервер мог принять запрос. Скрипт пропустит эту строку при перезапуске, чтобы избежать повторной оплаты. Проверьте сообщение в терминале и расход запросов. Если нужен новый замер, учтите, что новое имя запустит все шесть поисков заново.

Состояние `error` означает, что операция завершилась с ошибкой или скрипт не смог разобрать выдачу. Найдите сообщение по идентификатору операции в терминале. Сохраните базу данных до окончания сравнения.

## Сравните два замера {#compare}

В другой день запустите `python3 positions.py after` с теми же настройками. Дождитесь результатов, как для первого замера. Сохраните следующий код в `compare.py` и выполните `python3 compare.py` в той же папке:

```python
import sqlite3

db = sqlite3.connect("positions.db")
rows = db.execute("""
    SELECT a.query, a.region, a.position, b.position, b.depth, a.url, b.url
    FROM jobs AS a JOIN jobs AS b USING (query, region)
    WHERE a.run='before' AND b.run='after'
      AND a.state IN ('found', 'absent') AND b.state IN ('found', 'absent')
""")
for query, region, old, new, depth, first, second in rows:
    if old and old <= 10 and (new > 10 if new else depth >= 10):
        print(query, region, "Выход из первой десятки:", old, "->",
              new or f"нет среди первых {depth}")
    if first and second and first != second:
        print(query, region, "Смена URL:", first, "->", second)
db.close()
```

Например, для запроса `объектное хранилище` в Москве сайт переместился с 8-го места на 12-е, а вместо главной страницы появилась страница сервиса. Скрипт выведет две строки:

```text
объектное хранилище 213 Выход из первой десятки: 8 -> 12
объектное хранилище 213 Смена URL: https://yandex.cloud/ -> https://yandex.cloud/ru/services/storage
```

Если в Санкт-Петербурге пришло только семь документов и сайта среди них нет, скрипт не сообщит о выходе из десятки. Сайт по-прежнему может занимать восьмое, девятое или десятое место. При смене URL проверьте обе ссылки вручную: адреса могут отличаться только параметрами.
