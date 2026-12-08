> Рассчитаем стоимость Network Protection за декабрь (31 день, 744 часа) по формуле:
> {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × max(p95, средняя скорость) × T / M, вкл. НДС.

Где:

* {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} — цена за 1 Мбит/с тарифицируемой полосы.
* max(p95, средняя скорость) — тарифицируемая полоса, Мбит/с.
* T — длительность подключения прокси-сервера к защите в расчетном месяце, включая интервалы без трафика.
* M — длительность календарного месяца.

В примерах тарифицируется очищенный входящий трафик, пропущенный Network Protection, в том числе трафик, который затем заблокирован на уровне L7.

##### Без трафика {#np-example-no-traffic}

Прокси-сервер подключен к защите весь декабрь, но входящего трафика нет. p95 и средняя скорость равны нулю.

**Стоимость:** {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 0 × 31 / 31 = **{% calc [currency=KZT] {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 0 × 31 / 31 %}**, вкл. НДС.

##### Неполный месяц {#np-example-partial-month}

Прокси-сервер создан и подключен к защите 16 декабря в 12:00. До конца месяца он постоянно получает 120 Мбит/с. Период подключения составляет 15,5 дня; p95 и средняя скорость за этот период равны 120 Мбит/с.

**Стоимость:** {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 15,5 / 31 = **{% calc [currency=KZT] {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 15,5 / 31 %}**, вкл. НДС.

##### Остановка и повторный запуск {#np-example-stop-restart}

**Запуск того же прокси-сервера.** Прокси-сервер подключен к защите весь декабрь. С 10 декабря 00:00 до 20 декабря 00:00 он остановлен и не получает трафик. В остальное время скорость постоянна и составляет 120 Мбит/с.

Период подключения к защите составляет 31 день. p95 равен 120 Мбит/с, средняя скорость — `120 × 21 / 31 ≈ 81,29 Мбит/с`. Для тарификации используется p95.

**Стоимость:** {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 31 / 31 = **{% calc [currency=KZT] {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 31 / 31 %}**, вкл. НДС.

В этом примере остановка и повторный запуск не уменьшают итоговую стоимость.

**Создание нового прокси-сервера с сохранением старого.** Старый прокси-сервер получает 120 Мбит/с с начала декабря. В 12:00 16 декабря его останавливают и переводят весь трафик на новый прокси-сервер с той же скоростью. Старый остается под защитой до конца месяца, трафика на нем больше нет.

У старого прокси-сервера половина пятиминутных значений равна 120 Мбит/с, вторая половина — нулю. Средняя скорость равна 60 Мбит/с, но p95 остается равным 120 Мбит/с. Период защиты составляет 31 день.

У нового прокси-сервера p95 и средняя скорость равны 120 Мбит/с, период защиты — 15,5 дня.

* Старый прокси-сервер: {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 31 / 31 = **{% calc [currency=KZT] {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 31 / 31 %}**, вкл. НДС.
* Новый прокси-сервер: {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 15,5 / 31 = **{% calc [currency=KZT] {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 15,5 / 31 %}**, вкл. НДС.

**Общая стоимость:** {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 31 / 31 + {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 15,5 / 31 = **{% calc [currency=KZT] {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 31 / 31 + {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 15,5 / 31 %}**, вкл. НДС.

**Удаление старого прокси-сервера и создание нового.** Условия те же, но в 12:00 16 декабря старый прокси-сервер удаляют и сразу создают новый. Период защиты каждого составляет 15,5 дня, p95 и средняя скорость каждого — 120 Мбит/с.

**Общая стоимость:** {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 15,5 / 31 + {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 15,5 / 31 = **{% calc [currency=KZT] {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 15,5 / 31 + {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 15,5 / 31 %}**, вкл. НДС.

##### Полный месяц {#np-example-full-month}

**Постоянный трафик.** Прокси-сервер подключен к защите весь декабрь и постоянно получает 120 Мбит/с. p95 и средняя скорость равны 120 Мбит/с.

**Стоимость:** {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × 120 × 31 / 31 = **{% calc [currency=KZT] {{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × 120 × 31 / 31 %}**, вкл. НДС.

**Трафик с короткими пиками.** Прокси-сервер подключен к защите весь декабрь. Из 744 часов он получает 120 Мбит/с в течение 714 часов и 300 Мбит/с в течение 30 часов. Границы изменения скорости совпадают с границами пятиминутных интервалов.

p95 остается равным 120 Мбит/с. Средняя скорость выше:

`(120 × 714 + 300 × 30) / 744 ≈ 127,2581 Мбит/с`.

Для тарификации используется средняя скорость. Стоимость считаем без предварительного округления средней:

**Стоимость:** {{ sku|KZT|sws.antiddos_network.protected_bandwidth|string }} × (120 × 714 + 300 × 30) / 744 = **{% calc [currency=KZT] round(({{ sku|KZT|sws.antiddos_network.protected_bandwidth|number }} × (120 × 714 + 300 × 30) / 744) × 100) / 100 %}**, вкл. НДС.
