[Документация Yandex Cloud](../../index.md) > [Yandex DataLens](../index.md) > Вычисляемые поля > Справочник функций > Функции разметки > URL

# URL



#### Синтаксис {#syntax}


```
URL( address, text )
```

```
URL( address, text, target )
```

#### Описание {#description}
Преобразует `text` в ссылку на `address`. Необязательный аргумент `target` определяет, где откроется ссылка.

- `"_blank"` (`NEW_TAB`) — в новой вкладке.
- `"_self"` (`THIS_TAB`) — в текущей вкладке.
- `"_auto"` (`AUTO_TAB`, по умолчанию) — во встроенных дашбордах и чартах ссылка всегда открывается в новой вкладке. В остальных случаях относительные ссылки и ссылки на тот же хост открываются в текущей вкладке, а ссылки на другие хосты — в новой.

Чтобы выбрать вкладку для каждой строки, передайте в `target` строковое поле или выражение. Если указать недопустимый строковый литерал, формула не пройдет проверку. Если поле или выражение вернет недопустимое значение, ссылка в этой строке не отобразится.

**Типы аргументов:**
- `address` — `Строка`
- `text` — `Разметка | Строка`
- `target` — `Строка`


**Возвращаемый тип**: `Разметка`

#### Примеры {#examples}

```
URL('https://yandex.ru/search/?text=buy+a+' + [Product Name], [Product Name])
```

```
URL('https://example.com/report', 'Report')
```

```
URL('https://example.com/report', 'Report', NEW_TAB)
```

```
URL('https://example.com/report', 'Report', '_blank')
```

```
URL([Address], [Title], [Target])
```


#### Поддержка источников данных {#data-source-support}

`ClickHouse 21.8`, `Файлы`, `Google Sheets`, `Microsoft SQL Server 2017 (14.0)`, `MySQL 5.7`, `Oracle Database 12c (12.1)`, `PostgreSQL 9.3`, `Trino`, `Яндекс Документы`, `YDB`.