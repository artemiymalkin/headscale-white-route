# white-route

Простой Python CLI для управления `advertise-routes` на текущей RU subnet-router ноде Tailscale/Headscale.

## Установка

```bash
sudo install -m 755 white-route /usr/local/bin/white-route
sudo mkdir -p /etc/white-route
```

Для server-side approve тулзы:

```bash
sudo install -m 755 server-routes /usr/local/bin/server-routes
```

## Файлы состояния

- `/etc/white-route/routes.txt`
- `/etc/white-route/domains.txt`
- `/var/log/white-route.log`

## Примеры использования

```bash
sudo white-route add https://rsa.stg.ozonru.me/
sudo white-route add ozon.ru
sudo white-route add ozon.ru, yandex.ru
sudo white-route add-cidr 185.73.192.0/22
sudo white-route add-cidr 2001:db8::/32
sudo white-route refresh
sudo white-route list
sudo white-route apply
sudo white-route remove ozon.ru
sudo white-route remove 185.73.192.0/22
sudo white-route remove 2001:db8::/32
sudo white-route status
```

## server-routes

CLI для Headscale-сервера. Он только approves маршруты, уже предложенные нодами через Headscale; ACL и настройки Tailscale node он не меняет.

### Использование

```bash
sudo server-routes list
sudo server-routes approve 41
sudo server-routes approve agnx
sudo server-routes approve-all --yes
```

### Dry-run

```bash
sudo server-routes --dry-run approve 41
sudo server-routes --dry-run approve-all
```

### Что делает server-routes

- `list` — читает `headscale nodes list-routes`, парсит таблицу и показывает только pending routes (`available - approved`)
- `approve <identifier>` — ищет ноду по ID или hostname и вызывает `headscale nodes approve-routes`
- `approve-all --yes` — отдельно approves все ноды с pending routes по их numeric ID
- `--dry-run` — показывает точную команду Headscale без выполнения

## Dry-run

Поддерживается для команд `add`, `refresh`, `apply`, `remove`, `add-cidr`:

```bash
sudo white-route add --dry-run ozon.ru
sudo white-route refresh --dry-run
sudo white-route apply --dry-run
```

## Что делает CLI

- `add` — добавляет домены/URL, резолвит IPv4 и IPv6, обновляет `domains.txt` и `routes.txt`, затем вызывает `tailscale set --advertise-routes=...`
- `refresh` — заново резолвит все домены из `domains.txt`, добавляет только новые маршруты и заново применяет advertise-routes
- `list` — показывает сохранённые домены и маршруты
- `apply` — перечитывает `routes.txt` и повторно применяет advertise-routes
- `remove <domain>` — удаляет домен только из `domains.txt`, существующие IPv4/IPv6 маршруты не трогает
- `remove <cidr>` — удаляет CIDR из `routes.txt` и заново применяет advertise-routes
- `add-cidr` — вручную добавляет CIDR в `routes.txt` и применяет advertise-routes
- `status` — показывает маршруты из `routes.txt` и пытается прочитать текущие advertised routes через `tailscale debug prefs`

## Примечания

- `white-route` **не** реализует approve маршрутов в Headscale; для этого используется `server-routes`.
- Скрипт **не** управляет ACL в Headscale.
- Скрипт **не** меняет exit-node.
- В коде есть `KNOWN_NETWORKS`: если IP попадает в одну из этих подсетей, в advertise-routes добавляется вся известная подсеть, а не `/32` или `/128`.
- По умолчанию `KNOWN_NETWORKS` пустой; туда можно добавлять как IPv4, так и IPv6 подсети.
- IPv6 поддерживается end-to-end: AAAA-записи, CIDR в `routes.txt`, `add-cidr`, `remove` и `status`.
