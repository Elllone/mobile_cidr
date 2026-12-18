# mobile_cidr

CIDR-списки мобильных операторов РФ (МТС, МегаФон, Билайн, T2) для правил роутинга. GitHub Actions ежедневно и при push в `data/sources.yaml`/`scripts/` запускает `scripts/fetch.py` и `scripts/build_geoip.py` и перезаливает release `latest`. Имена артефактов (`mobile.dat`, `mobile-ru.dat`, `all-mobile-ru.{txt,json}`, `<slug>.{txt,json}`) не меняются: на них по стабильному URL ссылаются профили друзей.

В git только вход (`data/sources.yaml`) и код. Всё под `data/` кроме него генерируется и игнорируется.

- `./scripts/fetch.py` (uv) — RIPEstat → `data/{raw,cidrs,combined}/`
- `./scripts/build_geoip.py` — `data/geoip/mobile.dat` (+ копия `mobile-ru.dat`), теги `geoip:<slug>` и `geoip:mobile` (объединение всех операторов)
- `./scripts/lookup.py <ip>...` — чей IP

## Правила с причинами

- ASN в `sources.yaml` сверяй с RIPE (`as-overview`): операторы реструктуризируются. Критерии отбора записаны в шапке файла. `fetch.py` печатает `MISMATCH`, если holder в RIPE изменился.
- Источник — RIPEstat. bgp.he.net для автоматизации не годится: у него нет API, только UI.
- Только IPv4: IPv6 потребители (xray/Keenetic) не используют, `fetch.py` его отбрасывает.
- Инверсия делается только правилом `ext:mobile.dat:!mobile`. xray читает из .dat лишь список CIDR и игнорирует `reverse_match`, поэтому `_NOT`-теги внутри .dat сработали бы как обычные.
- Не разделяй backbone и сотовые префиксы: RIPEstat отдаёт все анонсы AS, а отделить мобильные без данных оператора нельзя.
- Если один CIDR анонсируют двое, в JSON фиксируются оба, а в `.txt` остаётся одна строка.

Проверка .dat: `V2RAY_LOCATION_ASSET=$PWD/data/geoip v2ray test -c <config>`.
