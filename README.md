# Билец Никита

**Стажёр — сетевой инженер** · студент 3 курса НИТУ МИСИС

**Локация и формат:** Москва · стажировка (офис / гибрид / удалённо)  
**Стек:** `Cisco IOS` · `Huawei VRP` · `Linux` · `Packet Tracer` · `eNSP` · `Python` · `Git`  
**Контакты:** Telegram [@dadadadabebebebe](https://t.me/dadadadabebebebe) · Email herbert0101schildt@gmail.com · GitHub [Nick808080](https://github.com/Nick808080)

---

## Цель

Стажировка сетевым инженером или старт в направлении NOC / эксплуатации сетей. Отрабатываю маршрутизацию, коммутацию и диагностику на лабораторных Cisco и Huawei, готовлюсь к CCNA и HCIA-Datacom и хочу применять эти навыки в боевой инфраструктуре.

## Образование

**НИТУ МИСИС**, Москва — бакалавриат, 09.03.01 «Информатика и вычислительная техника», кафедра АСУ, 3 курс (**2024–2028**).

**Дополнительное образование**

- **Cisco CCNA** — профильный курс и лабораторный практикум, в процессе (2026)
- **Huawei HCIA-Datacom** — подготовка к сертификации и лабораторные в eNSP (2026)

## Практика

**Учебная летняя практика, лето 2026** — настройка VPN и сетевых стендов Huawei HCIA-Datacom.

- Настраивал VPN-подключения и базовые конфигурации сетевых устройств на Huawei VRP в среде eNSP, проверял сквозную связность между узлами.
- Оформил воспроизводимые конфигурации и техническую документацию в репозиториях: [vpn-conf-practice](https://github.com/Nick808080/vpn-conf-practice), [hcia-datacom-labs](https://github.com/Nick808080/hcia-datacom-labs).

## Проекты

| Проект | Что сделано |
|---|---|
| **CCNA-labs: OSPF и Floating Static Routes** (Packet Tracer) | Анализ таблиц маршрутизации OSPF (`AD`/`Cost`) и выбора маршрута (Longest Prefix Match, default route), настройка резервных статических маршрутов (Floating Static Routes с повышенной AD) и транзитной маршрутизации через резервный канал провайдера, проверка отказоустойчивости при отключении основного линка через `ping` и `tracert` |
| **CCNA-labs: EtherChannel и балансировка** (Packet Tracer) | Агрегирование L2-транков по LACP (`active`) и PAgP (`desirable`), настройка статического L3 EtherChannel (`no switchport`, `mode on`) и статической маршрутизации между подсетями, перевод алгоритма балансировки с `src-mac` на `src-dst-ip` |
| **CCNA-labs: PVST+ и Rapid PVST+ (RSTP)** (Packet Tracer) | Балансировка Primary/Secondary Root Bridge для разных VLAN, влияние `cost` и `port-priority` на выбор Root Port, настройка типов линков RSTP (`point-to-point`/`shared`), анализ `Backup`-порта на Root Bridge, настройка PortFast и BPDU Guard |
| **CCNA-labs: VLAN, транки, ROAS и SVI** (Packet Tracer) | Сегментация на VLAN 10/20/30, 802.1Q-транки с фильтрацией `allowed VLAN` и выделенным `native VLAN`, межвлановая маршрутизация через ROAS и L3-коммутатор (SVI, routed port `no switchport`, default route), проверка широковещательных доменов |
| **CCNA-labs: проектирование подсетей** (Packet Tracer) | Разбиение IPv4-сети `/24` на подсети по VLSM (`/25`, `/26`, `/27`, `/28` и `/30` для point-to-point), статическая маршрутизация на R1–R2, проверка связности между всеми подсетями |
| **CCNA-labs: маршрутизация и диагностика** (Packet Tracer) | Статическая маршрутизация на R1–R3, проверка связности по `ping` и `TTL`; поиск и устранение неверных `next-hop`, IP-адресов, отсутствующих обратных маршрутов и потерь на L2 (отсутствие ARP-ответа) |
| **CCNA-labs: коммутаторы** (Packet Tracer) | Настройка `speed`/`duplex`, описаний и отключение неиспользуемых портов; выявление и устранение `duplex mismatch` на портах доступа |
| **Лабораторные Huawei HCIA-Datacom** (eNSP, VRP) | Базовая конфигурация маршрутизаторов и сетевых топологий на Huawei VRP: [hcia-datacom-labs](https://github.com/Nick808080/hcia-datacom-labs), [huawei-vrp-basic-config](https://github.com/Nick808080/huawei-vrp-basic-config) |
| **Техническая документация** (GitHub) | Оформление `README.md` к каждой лабораторной в [CCNA-labs](https://github.com/Nick808080/CCNA-labs): схема топологии, таблица адресации, конфигурации и скриншоты проверки |
| **Курсовая работа, МИСИС, 2026** (Python) | Алгоритмы и структуры данных: подсчёт числа остовных деревьев графа с помощью матрицы Кирхгофа (Python, NumPy) |

## Как ищу неисправности

Понимаю, как трафик проходит по уровням модели OSI, и локализую проблему послойно: `speed`/`duplex`, VLAN/802.1Q-транки, STP/RSTP (роли портов, стоимость пути, блокировки), EtherChannel (LACP/PAgP, агрегация линков) и ARP на **L1–L2**; адресация, маски, SVI, статические и динамические маршруты (OSPF, AD, Floating Static Routes), `next-hop`, `ping` и `tracert` на **L3**.

## Навыки

| | |
|---|---|
| **Сети** | TCP/IP, OSI, IPv4, VLSM, VLAN, 802.1Q (Trunk, Native VLAN), Inter-VLAN Routing (ROAS, SVI, L3-коммутация), STP (PVST+, Rapid PVST+ / RSTP, PortFast, BPDU Guard), EtherChannel (LACP, PAgP, L3 Static, load-balancing), статическая маршрутизация, Floating Static Routes (AD), OSPF, ARP, TTL, `tracert`, speed/duplex, VPN |
| **Оборудование и ОС** | Cisco IOS, Cisco Packet Tracer, Huawei VRP, Huawei eNSP, Linux (Ubuntu / Debian, bash, systemd) |
| **Инструменты и код** | Python, SQL (T-SQL), Git, GitHub, Markdown, техническая документация |
| **Языки** | Русский — родной; английский — B1 (чтение технической документации) |