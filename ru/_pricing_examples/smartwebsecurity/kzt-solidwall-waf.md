Во всех примерах выбран тариф «{{ ui-key.yacloud.smart-web-security.solidWallBasicTariff_hB5xS }}» с полосой 300 RPS. В профиле одно приложение, оно включено в тариф. Суммы указаны с НДС.

##### Без трафика {#solidwall-kzt-example-no-traffic}

Профиль существует весь месяц, но запросов через него не было. Плата за SolidWall WAF за месяц не начисляется: **0 ₸**.

Прокси-сервер из 6 ресурсных единиц работал весь декабрь без масштабирования. Его стоимость рассчитывается отдельно:

> 6 × 744 × {{ sku|KZT|sws.proxy-server.v1|string }} = {% calc [currency=KZT] 6 × 744 × {{ sku|KZT|sws.proxy-server.v1|number }} %}, вкл. НДС.

Где:

* 744 — количество часов в декабре (31 день).
* {{ sku|KZT|sws.proxy-server.v1|string }} — стоимость одной ресурсной единицы прокси-сервера в час.

##### Первый неполный месяц с трафиком {#solidwall-kzt-example-partial-month}

Первый трафик через профиль появился 20 декабря в 00:00. До 1 января следующего года остается 12 суток из 31.

> 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|string }} × 12 / 31 = {% calc [currency=KZT] 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 12 / 31 %}, вкл. НДС.

Где:

* 300 — выбранная полоса RPS.
* {{ sku|KZT|sws.solidwall.t1.rps.300|string }} — стоимость 1 RPS в месяц для полосы 300 RPS.
* 12 / 31 — доля декабря со дня первого трафика до конца месяца включительно.

Если в январе трафика нет, стоимость SolidWall WAF за январь — 0 ₸. Обязательной оплаты следующего полного месяца нет.

##### Первый неполный месяц и удаление профиля {#solidwall-kzt-example-delete}

Первый трафик появился 20 декабря в 00:00. Стоимость зависит от того, когда удален профиль и был ли трафик в январе:

#|
|| **Когда удален профиль** | **За декабрь** | **За январь** | **Итого за два месяца** ||
|| 25 декабря | {% calc [currency=KZT] round((300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 12 / 31) × 100) / 100 %} | 0 ₸ | {% calc [currency=KZT] round((300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 12 / 31) × 100) / 100 %} ||
|| 15 января, трафика в январе не было | {% calc [currency=KZT] round((300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 12 / 31) × 100) / 100 %} | 0 ₸ | {% calc [currency=KZT] round((300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 12 / 31) × 100) / 100 %} ||
|| 15 января, в январе был трафик | {% calc [currency=KZT] round((300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 12 / 31) × 100) / 100 %} | {% calc [currency=KZT] 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} %} | {% calc [currency=KZT] round((300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 12 / 31 + 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }}) × 100) / 100 %} ||
|#

В первом месяце плата сохраняется за период от первого трафика до конца месяца, даже если профиль удален раньше. Если в следующем месяце был трафик, начисляется полная месячная плата.

##### Новый профиль SolidWall WAF {#solidwall-kzt-example-new-profile}

Начало оплаты определяется отдельно для каждого профиля. Первый профиль получает трафик с 1 декабря, 00:00. Второй профиль создан 10 декабря, его первый трафик появился 25 декабря в 00:00. До конца месяца остается 7 суток.

* Первый профиль: 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|string }} = {% calc [currency=KZT] 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} %}, вкл. НДС.
* Новый профиль: 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|string }} × 7 / 31 = {% calc [currency=KZT] round((300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 7 / 31) × 100) / 100 %}, вкл. НДС.

**Общая стоимость за декабрь:** {% calc [currency=KZT] round((300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} + 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} × 7 / 31) × 100) / 100 %}, вкл. НДС.

Если новый профиль был создан раньше, но трафик через него пошел 25 декабря, расчет будет таким же. Если профиль создали и удалили без единого запроса, его стоимость — 0 ₸.

##### Полный месяц с трафиком {#solidwall-kzt-example-full-month}

Трафик через профиль идет с 1 декабря, 00:00, до конца месяца. Выбрано 300 RPS, p95 легитимного RPS за декабрь составил 200 RPS. Для оплаты используется выбранная полоса:

> 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|string }} = {% calc [currency=KZT] 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} %}, вкл. НДС.

Первое приложение включено в эту сумму.

##### Превышение выбранной полосы {#solidwall-kzt-example-exceed}

Профиль работает весь декабрь. Выбрано 300 RPS, но p95 легитимного RPS за месяц составил 450 RPS:

* Выбранная полоса: 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|string }} = {% calc [currency=KZT] 300 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} %}, вкл. НДС.
* Превышение: (450 - 300) × {{ sku|KZT|sws.solidwall.t1.rps.300|string }} = {% calc [currency=KZT] (450 - 300) × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} %}, вкл. НДС.
* Всего: 450 × {{ sku|KZT|sws.solidwall.t1.rps.300|string }} = **{% calc [currency=KZT] 450 × {{ sku|KZT|sws.solidwall.t1.rps.300|number }} %}**, вкл. НДС.

Для превышения сохраняется ставка выбранной полосы. Автоматического перехода на ставку полосы 500 RPS не происходит. На стоимость влияет p95 за расчетный период, а отдельный кратковременный пик выше 300 RPS сам по себе доплату не создает.
