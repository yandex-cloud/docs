---
editable: false
alternate:
  - href: en/datalens/function-ref/URL.md
    type: text/markdown
    title: Markdown version
---

# URL



#### Syntax {#syntax}


```
URL( address, text )
```

```
URL( address, text, target )
```

#### Description {#description}
Turns `text` into a link to `address`. The optional `target` argument controls where the link opens.

- `"_blank"` (`NEW_TAB`) opens the link in a new tab.
- `"_self"` (`THIS_TAB`) opens the link in the current tab.
- `"_auto"` (`AUTO_TAB`, the default) always opens links from embedded dashboards and charts in a new tab. Elsewhere, relative links and links to the same host open in the current tab. Links to other hosts open in a new tab.

You can use a string field or expression to set `target` for each row. An invalid string literal causes a formula validation error. If a field or expression returns an invalid value, the link is hidden for that row.

**Argument types:**
- `address` — `String`
- `text` — `Markup | String`
- `target` — `String`


**Return type**: `Markup`

#### Examples {#examples}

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


#### Data source support {#data-source-support}

`ClickHouse 21.8`, `Files`, `Google Sheets`, `Microsoft SQL Server 2017 (14.0)`, `MySQL 5.7`, `Oracle Database 12c (12.1)`, `PostgreSQL 9.3`, `Trino`, `Yandex Documents`, `YDB`.
