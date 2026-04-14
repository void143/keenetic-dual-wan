# Keenetic: два провайдера на одном WAN-порту (нетегированный + тегированный VLAN)

Настройка роутера Keenetic для работы с **двумя провайдерами на одном физическом WAN-порту** — один нетегированный (основной, как правило DHCP/CGNAT) и один тегированный (второй провайдер со статическим IP, например VLAN 1234) — с маршрутизацией по политикам, чтобы разные Wi-Fi сети или LAN-сегменты выходили через разных провайдеров.

---

## Задача

| Сегмент | SSID / Интерфейс | WAN-выход | IP |
|---|---|---|---|
| Домашняя сеть | `The_Predtech` | Основной провайдер (CGNAT) | динамический |
| Frankfurt | `Goethestrasse` | Второй провайдер через VLAN 1234 | 203.0.113.10 |

---

## Необходимые условия

- Роутер Keenetic с KeeneticOS 4.x или 5.x
- Порт на стороне провайдера настроен в режиме **hybrid** (гибридный):
  - **Нетегированные** кадры → основное подключение (DHCP/CGNAT)
  - **Тегированные VLAN N** → второй провайдер со статическим IP
- Блок статических IP от второго провайдера

> **Важно:** Не добавляйте VLAN-тег на стороне роутера, если порт провайдера работает в режиме **Access** (только нетегированный трафик). VLAN-тегирование нужно только при использовании режима **Hybrid/Trunk** на стороне провайдера.

---

## Архитектура

```
Интернет
    │
    ├─── GigabitEthernet1 (нетегированный) ──→ Основной провайдер (DHCP, CGNAT)
    │         │
    │         └─── GigabitEthernet1/Vlan1234 (тег VLAN 1234) ──→ Второй провайдер (статический IP)
    │
    │  Внутренний коммутатор роутера
    │
    ├─── Bridge0 (Home)      192.168.6.0/24
    │       ├── GigabitEthernet0/Vlan1  (LAN-порты, без тега)
    │       ├── WifiMaster0/AccessPoint0  "The_Predtech" 2.4 ГГц
    │       └── WifiMaster1/AccessPoint0  "The_Predtech" 5 ГГц
    │                    ↓ политика: по умолчанию (все WAN)
    │
    └─── Bridge2 (Frankfurt) 192.168.7.0/24
            ├── GigabitEthernet0/Vlan1234  (LAN-порты, тег — для проводных узлов mesh)
            ├── WifiMaster0/AccessPoint2  "Goethestrasse" 2.4 ГГц
            └── WifiMaster1/AccessPoint2  "Goethestrasse" 5 ГГц
                         ↓ политика: Policy1 → только GigabitEthernet1/Vlan1234
```

---

## Пошаговая настройка

### 1. Создать VLAN-подинтерфейс для второго WAN

В веб-интерфейсе: **Интернет → Добавить подключение → Проводное (IPoE)**, указать VLAN ID и статический IP.

Через CLI (Telnet/SSH):

```
interface GigabitEthernet1/Vlan1234
  description "Второй провайдер"
  security-level public
  ip address 203.0.113.10 255.255.255.240
  ip gateway 203.0.113.1
  ip name-server 203.0.113.53
  ip name-server 8.8.8.8
  ip mtu 1500
  ip global 175
  up
done
```

Добавить статический маршрут по умолчанию:

```
ip route default 203.0.113.1 GigabitEthernet1/Vlan1234
```

### 2. DNS для второго подключения

```
ip name-server 203.0.113.53 "" on GigabitEthernet1/Vlan1234
ip name-server 8.8.8.8 "" on GigabitEthernet1/Vlan1234
```

### 3. Настройка внутреннего коммутатора (для проводного доступа ко второму сегменту)

Разрешить передачу кадров VLAN 1234 через LAN-порты в режиме trunk:

```
interface GigabitEthernet0/0
  switchport mode trunk
  switchport trunk vlan 1234

interface GigabitEthernet0/Vlan1234
  ip dhcp client dns-routes
  up
```

Повторить для остальных LAN-портов при необходимости.

### 4. Создать второй LAN-сегмент (Bridge)

```
interface Bridge2
  rename Frankfurt
  description "Goethestrasse (второй провайдер)"
  include GigabitEthernet0/Vlan1234
  include WifiMaster0/AccessPoint2
  include WifiMaster1/AccessPoint2
  security-level private
  ip address 192.168.7.1 255.255.255.0
  ip mtu 1500
  band-steering
  up
```

Включить NAT:

```
ip nat Frankfurt
```

### 5. Создать вторую точку доступа Wi-Fi

```
interface WifiMaster0/AccessPoint2
  ssid Goethestrasse
  authentication wpa-psk
  encryption wpa2 wpa3
  up

interface WifiMaster1/AccessPoint2
  ssid Goethestrasse
  follow WifiMaster0/AccessPoint2
  up
```

### 6. DHCP для второго сегмента

**Обязательно указывайте `default-router` и `dns-server` явно** — без этого клиенты не получают адрес DNS-сервера и «не видят интернет», хотя маршрутизация работает корректно.

```
ip dhcp pool Frankfurt
  range 192.168.7.100 192.168.7.200
  default-router 192.168.7.1
  dns-server 8.8.4.4 203.0.113.53
  lease 86400
  bind Frankfurt
  enable
```

### 7. Создать политику для второго WAN

```
ip policy Policy1
  description Frankfurt-NetOne
  permit global GigabitEthernet1/Vlan1234
  no permit global ISP
```

> **Примечание:** При создании нового WAN-интерфейса Keenetic автоматически добавляет его во **все** существующие политики. Строка `no permit global ISP` явно исключает основного провайдера из этой политики. Это штатное поведение — не удаляйте авто-добавленный интерфейс из основной политики, это может сломать маршрутизацию.

### 8. Привязать политику к сегменту

```
ip hotspot
  policy Frankfurt Policy1
```

### 9. Сохранить конфигурацию

```
system configuration save
```

---

## Диагностика

### Нет интернета во втором сегменте (IP-адрес получен, подключение по IP работает)

**Симптом:** Устройства получают адрес 192.168.7.x, видят «Нет подключения к интернету», но подключение к серверу по IP-адресу работает.

**Причина 1 — Нет DNS в пуле DHCP.**  
В пуле DHCP обязательно должна быть строка `dns-server`. Без неё клиенты не получают DNS-сервер. Решение: добавить `dns-server 8.8.8.8 8.8.4.4` в пул и переподключить клиентов.

**Причина 2 — ARP шлюза не разрешается.**  
Провайдер ещё не завершил настройку своей стороны. Проверьте:
```
show ip arp
```
Если шлюз (например, 203.0.113.1) отсутствует — ожидайте провайдера. Добавьте статический маршрут:
```
ip route default 203.0.113.1 GigabitEthernet1/Vlan1234
```
Он принудительно добавит маршрут в таблицу политики даже без ARP.

**Причина 3 — Неверный маршрут по умолчанию в политике.**  
Проверьте:
```
show ip route policy Policy1
```
Строка `0.0.0.0/0` должна указывать на `GigabitEthernet1/Vlan1234`. Если указан основной провайдер — добавьте статический маршрут (см. выше).

### Ping-check зелёный, но второй WAN не работает

Проверка ping-check идёт через активный маршрут по умолчанию. Если ARP шлюза второго WAN не разрешён, пинги уходят через основного провайдера и показывают успех. Для диагностики используйте `show ip arp`.

### LAN-порты пропали из домашнего сегмента

При добавлении LAN-порта ко второму сегменту через веб-интерфейс (без тега) коммутатор меняет native VLAN порта и убирает его из домашнего сегмента (VLAN 1). Может создаться лишний VLAN-интерфейс (например, `GigabitEthernet0/Vlan2`).

**Исправление через CLI:**
```
interface GigabitEthernet0/0
  switchport access vlan 1

interface Bridge2
  no include GigabitEthernet0/Vlan2

no interface GigabitEthernet0/Vlan2

system configuration save
```

Для включения LAN-портов во второй сегмент используйте режим **trunk** (тегированный VLAN), а не access. Второй сегмент использует интерфейс `GigabitEthernet0/Vlan1234`.

### Узлы mesh не видят второй SSID

Каждый узел mesh-сети нужно настраивать отдельно:
1. Создайте точку доступа с тем же SSID и паролем
2. Добавьте её в bridge с IAPP-ключом, совпадающим с ключом Bridge2 главного роутера
3. Либо подключите узел к LAN-порту с trunk для VLAN 1234

---

## Сравнение режимов порта провайдера

| Режим порта ISP | Настройка на роутере | Интерфейс Keenetic |
|---|---|---|
| **Access** (только нетег.) | Без VLAN-тега | Статический IP на `GigabitEthernet1` |
| **Hybrid** (нетег. + тег.) | VLAN-подинтерфейс | `GigabitEthernet1/VlanN` для второго провайдера |
| **Trunk** (всё тегировано) | VLAN для каждого ISP | `GigabitEthernet1/VlanM` + `GigabitEthernet1/VlanN` |

---

## Рабочий конфиг (полный фрагмент)

```
! ── WAN ─────────────────────────────────────────────────────────────────────

interface GigabitEthernet1
    rename ISP
    security-level public
    ip dhcp client hostname Main
    ip mtu 1500
    ip global 350
    up

interface GigabitEthernet1/Vlan1234
    description "Frankfurt NetOne"
    security-level public
    ip address 203.0.113.10 255.255.255.240
    ip mtu 1500
    ip global 175
    ping-check profile _WEBADMIN_GigabitEthernet1/Vlan1234
    up

! ── LAN-коммутатор — trunk VLAN 1234 через физические порты ─────────────────

interface GigabitEthernet0/0
    switchport mode access
    switchport mode trunk
    switchport access vlan 1
    switchport trunk vlan 1234
    up

interface GigabitEthernet0/Vlan1
    description "Home VLAN"
    up

interface GigabitEthernet0/Vlan1234
    up

! ── Bridges ──────────────────────────────────────────────────────────────────

interface Bridge0
    rename Home
    include GigabitEthernet0/Vlan1
    include AccessPoint
    include AccessPoint_5G
    security-level private
    ip address 192.168.6.1 255.255.255.0
    up

interface Bridge2
    rename Frankfurt
    include GigabitEthernet0/Vlan1234
    include WifiMaster0/AccessPoint2
    include WifiMaster1/AccessPoint2
    security-level private
    ip address 192.168.7.1 255.255.255.0
    up

! ── Маршруты по умолчанию ────────────────────────────────────────────────────

ip route default 192.0.2.1 ISP
ip route default 203.0.113.1 GigabitEthernet1/Vlan1234

! ── DHCP — явное указание DNS обязательно ────────────────────────────────────

ip dhcp pool Frankfurt
    range 192.168.7.100 192.168.7.200
    default-router 192.168.7.1
    dns-server 8.8.4.4 203.0.113.53
    lease 86400
    bind Frankfurt
    enable

! ── DNS для второго WAN ───────────────────────────────────────────────────────

ip name-server 203.0.113.53 "" on GigabitEthernet1/Vlan1234
ip name-server 8.8.8.8 "" on GigabitEthernet1/Vlan1234

! ── Политики маршрутизации ───────────────────────────────────────────────────

ip policy Policy1
    description Frankfurt-NetOne
    permit global GigabitEthernet1/Vlan1234
    no permit global ISP

! ── NAT ──────────────────────────────────────────────────────────────────────

ip nat Home
ip nat Frankfurt

! ── Hotspot (сегмент → политика) ─────────────────────────────────────────────

ip hotspot
    policy Home permit
    policy Frankfurt Policy1
```

---

*Проверено на Keenetic Hopper SE (KN-3812), KeeneticOS 5.00.C.8.0-1*
