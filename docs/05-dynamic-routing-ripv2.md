
# Lab 05 — Dynamic Routing (RIPv2)

## 1. Laboratuvar Bilgileri

- Proje: Telecom Network Simulation
- Laboratuvar: 05
- Konu: Dynamic Routing — RIPv2
- Geliştirici: Emre Kul
- Tarih: 15 Aralık 2026
- Durum: Completed
- Simülatör: Cisco Packet Tracer

## 2. Laboratuvarın Amacı

Bu laboratuvarın amacı, statik yönlendirme yerine
dinamik yönlendirme protokolü kullanarak farklı
IPv4 ağları arasında otomatik iletişim sağlamaktır.

RIPv2 protokolü kullanılarak rota öğrenme, hop count,
network convergence, network redundancy ve
automatic failover mekanizmaları incelenmiştir.

## 3. Kullanılan Cihazlar

| Cihaz | Model | Adet |
|---|---|---:|
| Router | Cisco 2911 | 3 |
| Switch | Cisco 2960-24TT | 3 |
| Bilgisayar | PC-PT | 6 |

## 4. Ağ Topolojisi

Üç router arasında üçgen WAN topolojisi
oluşturulmuştur. Her router farklı bir yerel
ağa hizmet vermektedir.

Router'lar arasındaki alternatif bağlantılar,
WAN kesintisi durumunda ağ iletişiminin
yeniden sağlanmasına olanak tanımaktadır.

![Lab 05 Topology](../screenshots/05-dynamic-routing-ripv2.png)

## 5. IPv4 Adreslendirme Planı

### Router Arayüzleri

| Router | Interface | IP Address | Prefix |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | /24 |
| R1 | G0/1 | 10.0.12.1 | /30 |
| R1 | G0/2 | 10.0.13.1 | /30 |
| R2 | G0/0 | 10.0.12.2 | /30 |
| R2 | G0/1 | 192.168.20.1 | /24 |
| R2 | G0/2 | 10.0.23.1 | /30 |
| R3 | G0/0 | 10.0.13.2 | /30 |
| R3 | G0/1 | 192.168.30.1 | /24 |
| R3 | G0/2 | 10.0.23.2 | /30 |

### Uç Cihazlar

| Device | IP Address | Subnet Mask | Gateway |
|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |
| PC4 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC5 | 192.168.30.20 | 255.255.255.0 | 192.168.30.1 |

## 6. RIPv2 Configuration

### R1

```cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
description LAN-10
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
description WAN-R1-R2
ip address 10.0.12.1 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/2
description WAN-R1-R3
ip address 10.0.13.1 255.255.255.252
no shutdown
exit

router rip
version 2
no auto-summary
network 192.168.10.0
network 10.0.0.0
passive-interface gigabitEthernet 0/0
exit

end
write memory
```

### R2

```cisco
enable
configure terminal
hostname R2

interface gigabitEthernet 0/0
description WAN-R2-R1
ip address 10.0.12.2 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/1
description LAN-20
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/2
description WAN-R2-R3
ip address 10.0.23.1 255.255.255.252
no shutdown
exit

router rip
version 2
no auto-summary
network 192.168.20.0
network 10.0.0.0
passive-interface gigabitEthernet 0/1
exit

end
write memory
```

### R3

```cisco
enable
configure terminal
hostname R3

interface gigabitEthernet 0/0
description WAN-R3-R1
ip address 10.0.13.2 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/1
description LAN-30
ip address 192.168.30.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/2
description WAN-R3-R2
ip address 10.0.23.2 255.255.255.252
no shutdown
exit

router rip
version 2
no auto-summary
network 192.168.30.0
network 10.0.0.0
passive-interface gigabitEthernet 0/1
exit

end
write memory
```

## 7. RIPv2 Protokol Özellikleri

| Parametre | Değer |
|---|---|
| Protocol | RIPv2 |
| Algorithm | Distance Vector |
| Metric | Hop Count |
| Administrative Distance | 120 |
| Maximum Reachable Hop Count | 15 |
| Unreachable Metric | 16 |
| Update Timer | 30 seconds |
| Invalid Timer | 180 seconds |
| Hold-down Timer | 180 seconds |
| Flush Timer | 240 seconds |
| Transport Protocol | UDP |
| Port | 520 |
| Multicast Address | 224.0.0.9 |
| Auto Summary | Disabled |

## 8. Routing Table Verification

Aşağıdaki Cisco IOS komutları kullanılmıştır.

```cisco
show ip interface brief
show ip route
show ip route rip
show ip protocols
show ip arp
```

### Dinamik LAN Rotaları

| Router | Destination | Next Hop | Metric |
|---|---|---|---|
| R1 | 192.168.20.0/24 | 10.0.12.2 | 1 |
| R1 | 192.168.30.0/24 | 10.0.13.2 | 1 |
| R2 | 192.168.10.0/24 | 10.0.12.1 | 1 |
| R2 | 192.168.30.0/24 | 10.0.23.2 | 1 |
| R3 | 192.168.10.0/24 | 10.0.13.1 | 1 |
| R3 | 192.168.20.0/24 | 10.0.23.1 | 1 |

Tüm router'ların uzak LAN ağlarını dinamik
olarak öğrendiği doğrulanmıştır.

## 9. WAN Failure and Automatic Failover

### Senaryo 1 — Normal Network Operation

R1 ile R3 arasındaki doğrudan WAN bağlantısı
üzerinden iletişim gerçekleştirilmiştir.

- Route: R1 → R3
- Expected Metric: 1
- Result: Successful

### Senaryo 2 — WAN Link Failure

R1 üzerindeki GigabitEthernet0/2 arayüzü
devre dışı bırakılmıştır.

```cisco
enable
configure terminal
interface gigabitEthernet 0/2
shutdown
end
```

RIPv2 protokolünün alternatif yol üzerinden
iletişimi yeniden sağladığı gözlemlenmiştir.

- Failed Link: R1 — R3
- Alternative Route: R1 → R2 → R3
- Expected Metric: 2
- Automatic Failover: Successful

Herhangi bir manuel statik rota eklenmemiştir.

### Senaryo 3 — Network Restoration

Devre dışı bırakılan WAN bağlantısı tekrar
etkinleştirilmiştir.

```cisco
configure terminal
interface gigabitEthernet 0/2
no shutdown
end
```

RIPv2 yakınsaması sonucunda ağ normal
yönlendirme yoluna geri dönmüştür.

- Restored Route: R1 → R3
- Expected Metric: 1
- Network Restoration: Successful

Yakınsama süresi sayısal olarak ölçülmemiştir.

## 10. Network Troubleshooting Report

### Incident 05-01 — Incorrect Default Gateway

#### Problem Description

PC0 cihazının farklı LAN bölgelerindeki
bilgisayarlara gönderdiği ICMP paketleri
Request Timed Out hatası üretmiştir.

Etkilenen bağlantılardan bazıları:

- PC0 → PC2
- PC0 → PC5
- PC2 → PC0

#### Diagnostic Process

- Router arayüzleri kontrol edilmiştir.
- RIPv2 yönlendirme tabloları incelenmiştir.
- Router ARP tabloları doğrulanmıştır.
- R1 üzerinden uzak bilgisayarlara ping atılmıştır.
- R2 ve R3 üzerinden yerel bilgisayarlar test edilmiştir.
- PC2 ve PC5 arasındaki iletişim doğrulanmıştır.
- PC1 üzerinden bağlantı testleri gerçekleştirilmiştir.
- PC0 IP konfigürasyonu incelenmiştir.

RIPv2 yönlendirme mekanizmasının doğru
çalıştığı tespit edilmiştir.

#### Root Cause

PC0 cihazının Default Gateway değeri,
kendi IPv4 adresi olarak tanımlanmıştır.

| Parameter | Incorrect | Correct |
|---|---|---|
| Default Gateway | 192.168.10.10 | 192.168.10.1 |

#### Resolution

PC0 cihazının Default Gateway adresi
192.168.10.1 olarak düzeltilmiştir.

Router konfigürasyonlarında herhangi bir
değişiklik yapılmasına gerek kalmamıştır.

#### Final Status

- Root Cause Identified: Yes
- Incident Resolved: Yes
- Network Communication: Restored
- OSI Layer: Layer 3 — Network

## 11. Test Results

| Test | Result |
|---|---|
| Router Interface Verification | 9/9 Passed |
| Dynamic LAN Route Learning | 6/6 Passed |
| R1 to PC2 ICMP | 5/5 Passed |
| R1 to PC5 ICMP | 5/5 Passed |
| R2 to PC2 ICMP | 5/5 Passed |
| R3 to PC5 ICMP | 5/5 Passed |
| ARP Verification | Passed |
| RIPv2 Configuration | Passed |
| End-to-End Connectivity | Passed |
| Incorrect Gateway Detection | Passed |
| Gateway Correction | Passed |
| WAN Link Failure | Passed |
| Automatic Failover | Passed |
| Network Restoration | Passed |

## 12. Static vs Dynamic Routing

| Feature | Static Routing | RIPv2 |
|---|---|---|
| Route Configuration | Manual | Dynamic |
| Route Learning | Manual | Automatic |
| Topology Adaptation | Not automatic by default | Automatic |
| Metric | Configured route | Hop Count |
| Routing Updates | None | Periodic / Triggered |
| Administrative Distance | 1 by default | 120 by default |

## 13. Kazanılan Teknik Yetkinlikler

- Dynamic Routing
- RIPv2 Configuration
- Distance Vector Routing
- Hop Count Analysis
- Routing Table Verification
- Network Redundancy
- Automatic Failover
- Network Convergence
- WAN Failure Simulation
- Network Restoration
- ARP Analysis
- Layer 3 Troubleshooting
- Root Cause Analysis
- Cisco IOS Configuration

## 14. Conclusion

Bu laboratuvarda üç router, üç switch ve altı
uç cihazdan oluşan yedekli bir telekomünikasyon
ağı oluşturulmuştur.

RIPv2 protokolü kullanılarak uzak ağların
otomatik öğrenilmesi sağlanmıştır.

WAN bağlantı kesintisi durumunda alternatif
rota üzerinden iletişimin yeniden sağlandığı
ve bağlantı restorasyonu sonrasında ağın
normal çalışma düzenine döndüğü doğrulanmıştır.

Tespit edilen hatalı Default Gateway problemi
başarıyla giderilmiştir.

## 15. Simulation File

[Download Packet Tracer Simulation](../simulations/05-dynamic-routing-ripv2.pkt)

## 16. Laboratory Status

Completed
