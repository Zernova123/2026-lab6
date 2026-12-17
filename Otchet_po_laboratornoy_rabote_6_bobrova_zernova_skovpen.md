# Отчет по лабораторной работе №6

**Выполнили:** Сковпень, Боброва,Зернова, гр. 439

## Ответы на вопросы

### Вопрос 1

LLDP на устройстве по умолчанию выключен, поэтому `show lldp neighbors` выдаёт сообщение `% LLDP is not enabled`. Информацию о соседях через LLDP собрать нельзя. Команда `show cdp neighbors` также не показывает соседей.

| Команда | Результат |
|---|---|
| `show ip int br` | Gi0/0 — 192.168.3.1, up/up; Gi0/1 — 209.165.200.10, up/up; Vlan1 — administratively down |
| `show cdp neighbors` | соседи не отображаются |
| `show lldp neighbors` | `% LLDP is not enabled` |

```text
RBO-Edge#show lldp neig
% LLDP is not enabled
```

---

### Вопрос 2

После включения LLDP командой `lldp run` на RBO-Edge обнаружены соседние устройства. Во внешней сети находится ISP, во внутренней — RBO-Firewall. Для внешнего интерфейса LLDP не показывает ISP, так как LLDP на внешнем интерфейсе отключён.

| Device ID | Local Intf | Hold-time | Capability | Port ID |
|---|---|---|---:|---|
| ISP | Gig0/1 | 120 | R | Gig0/0 |
| RBO-Firewall | Gig0/0 | 120 | R | Gig0/1 |

```text
RBO-Edge#show lldp neig
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other
Device ID           Local Intf     Hold-time  Capability      Port ID
ISP                 Gig0/1         120        R               Gig0/0
RBO-Firewall        Gig0/0         120        R               Gig0/1

Total entries displayed: 2
```

Детальный вывод LLDP по соседу RBO-Firewall:

| Параметр | Значение |
|---|---|
| Chassis id | `0001.96A3.2B02` |
| Port id | `Gig0/1` |
| Port Description | `GigabitEthernet0/1` |
| System Name | `RBO-Firewall` |
| System Description | Cisco IOS Software, C2900 Software, Version 15.1(4)M4 |
| System Capabilities | `R` |
| Enabled Capabilities | `R` |
| Management Addresses | not advertised |
| Auto Negotiation | supported, enabled |
| Physical media capabilities | `1000BaseT(FD)`, `1000BaseT(HD)` |
| Media Attachment Unit type | `10` |
| VLAN ID | `1` |
| Total entries displayed | `1` |

В таблицу адресации вносится:

| Устройство | Интерфейс | IP-адрес | Маска | Сосед |
|---|---|---:|---:|---|
| RBO-Edge | Gi0/1 | 192.168.3.249 | /30 | Edge - Gi0/1 |

---

### Вопрос 3

При сканировании внутренней сети `ping 192.168.4.0` обнаружены три активных устройства:

- `192.168.4.252`
- `192.168.4.253`
- `192.168.4.254`

Вывод `show ip arp` на RBO-Firewall:

| Protocol | Address | Age (min) | Hardware Addr | Type | Interface |
|---|---|---:|---|---|---|
| Internet | 192.168.3.1 | 3 | `0009.7CB5.B201` | ARPA | GigabitEthernet0/1 |
| Internet | 192.168.3.2 | - | `0001.96A3.2B02` | ARPA | GigabitEthernet0/1 |
| Internet | 192.168.4.1 | - | `0001.96A3.2B01` | ARPA | GigabitEthernet0/0 |
| Internet | 192.168.4.252 | 0 | `000D.BD0B.DAAD` | ARPA | GigabitEthernet0/0 |
| Internet | 192.168.4.253 | 0 | `0090.2125.BDBC` | ARPA | GigabitEthernet0/0 |
| Internet | 192.168.4.254 | 0 | `000C.CF38.01C9` | ARPA | GigabitEthernet0/0 |

```text
RBO-Firewall#show ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.3.1             3   0009.7CB5.B201  ARPA   GigabitEthernet0/1
Internet  192.168.3.2             -   0001.96A3.2B02  ARPA   GigabitEthernet0/1
Internet  192.168.4.1             -   0001.96A3.2B01  ARPA   GigabitEthernet0/0
Internet  192.168.4.252           0   000D.BD0B.DAAD  ARPA   GigabitEthernet0/0
Internet  192.168.4.253           0   0090.2125.BDBC  ARPA   GigabitEthernet0/0
Internet  192.168.4.254           0   000C.CF38.01C9  ARPA   GigabitEthernet0/0
```

---

### Вопрос 4

Через CDP на RBO-Firewall обнаружен сосед `sw-rbo-1`.

| Поле | Значение |
|---|---|
| Device ID | `sw-rbo-1` |
| IP address | `192.168.4.254` |
| Platform | `cisco 2960` |
| Capabilities | `Switch` |
| Interface | `GigabitEthernet0/0` |
| Port ID (outgoing port) | `GigabitEthernet0/1` |
| Holdtime | `144` |
| Version | Cisco IOS Software, C2960 Software, Version 15.0(2)SE4 |
| advertisement version | `2` |
| Duplex | `full` |

```text
RBO-Firewall#show cdp neighbors detail

Device ID: sw-rbo-1
Entry address(es):
  IP address : 192.168.4.254
Platform: cisco 2960, Capabilities: Switch
Interface: GigabitEthernet0/0, Port ID (outgoing port): GigabitEthernet0/1
Holdtime: 144
```

Обнаруженное устройство — коммутатор `sw-rbo-1`, подключён к интерфейсу `GigabitEthernet0/0` устройства RBO-Firewall через свой порт `GigabitEthernet0/1`. IP-адрес `192.168.4.254` присутствует в выводе ping и в ARP-таблице.

Через CDP на Edge обнаруживается сосед — Admin PC, конечное устройство (host). Его IP-адрес берётся из строки `IP address:` в выводе `show cdp neighbors detail`; наличие этого адреса в выводе `show ip arp` после ping проверяется и указывается в отчёте по фактическому результату.

---

### Вопрос 5

При заходе на соседние коммутаторы через CDP получены следующие данные.

**sw-rbo-2:**

| Device ID | IP address | Platform | Capabilities | Local Interface | Port ID |
|---|---|---|---:|---|---|
| sw-rbo-3 | 192.168.4.252 | cisco 2960 | Switch | FastEthernet0/2 | FastEthernet0/2 |
| sw-rbo-1 | 192.168.4.254 | cisco 2960 | Switch | FastEthernet0/1 | FastEthernet0/1 |

**sw-rbo-3:**

| Device ID | IP address | Platform | Capabilities | Local Interface | Port ID |
|---|---|---|---:|---|---|
| sw-rbo-2 | 192.168.4.253 | cisco 2960 | Switch | FastEthernet0/2 | FastEthernet0/2 |
| sw-rbo-1 | 192.168.4.254 | cisco 2960 | Switch | FastEthernet0/1 | FastEthernet0/2 |

```text
sw-rbo-2>show cdp neighbors detail

Device ID: sw-rbo-3
Entry address(es):
  IP address : 192.168.4.252
Platform: cisco 2960, Capabilities: Switch
Interface: FastEthernet0/2, Port ID (outgoing port): FastEthernet0/2

Device ID: sw-rbo-1
Entry address(es):
  IP address : 192.168.4.254
Platform: cisco 2960, Capabilities: Switch
Interface: FastEthernet0/1, Port ID (outgoing port): FastEthernet0/1
```

```text
sw-rbo-3>show cdp neighbors detail

Device ID: sw-rbo-2
Entry address(es):
  IP address : 192.168.4.253
Platform: cisco 2960, Capabilities: Switch
Interface: FastEthernet0/2, Port ID (outgoing port): FastEthernet0/2

Device ID: sw-rbo-1
Entry address(es):
  IP address : 192.168.4.254
Platform: cisco 2960, Capabilities: Switch
Interface: FastEthernet0/1, Port ID (outgoing port): FastEthernet0/2
```

---

## Итоговая таблица адресации и связей

| Устройство | Интерфейс | IP-адрес | Маска подсети | Подключённый сосед и интерфейс |
|---|---|---|---|---|
| Edge | Gi0/0 | 209.165.200.2 | /30 | ISP - Gi0/1 |
| Edge | Gi0/0 | 192.168.3.1 | /24 | Admin PC - Fa0 |
| RBO-Edge | Gi0/1 | 192.168.3.249 | /30 | Edge - Gi0/1 |
| RBO-Edge | Gi0/0 | 192.168.3.1 | /30 | RBO-Firewall - Gi0/1 |
| RBO-Edge | Gi0/1 | 209.165.200.10 | /30 | ISP - Gi0/0 |
| RBO-Firewall | Gi0/0 | 192.168.4.1 | /24 | sw-rbo-1 - Gi0/1 |
| RBO-Firewall | Gi0/1 | 192.168.3.2 | /30 | RBO-Edge - Gi0/0 |
| sw-rbo-1 | Vlan1 | 192.168.4.254 | /24 | — |
| sw-rbo-1 | Gi0/1 | — | — | RBO-Firewall - Gi0/0 |
| sw-rbo-1 | Fa0/1 | — | — | sw-rbo-2 - Fa0/1 |
| sw-rbo-1 | Fa0/2 | — | — | sw-rbo-3 - Fa0/1 |
| sw-rbo-2 | Vlan1 | 192.168.4.253 | /24 | — |
| sw-rbo-2 | Fa0/1 | — | — | sw-rbo-1 - Fa0/1 |
| sw-rbo-2 | Fa0/2 | — | — | sw-rbo-3 - Fa0/2 |
| sw-rbo-3 | Vlan1 | 192.168.4.252 | /24 | — |
| sw-rbo-3 | Fa0/1 | — | — | sw-rbo-1 - Fa0/2 |
| sw-rbo-3 | Fa0/2 | — | — | sw-rbo-2 - Fa0/2 |