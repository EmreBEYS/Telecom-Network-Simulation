# Telecom Network Simulation

Cisco Packet Tracer kullanılarak telekomünikasyon ağlarının tasarımı, yapılandırılması, yönlendirilmesi, test edilmesi ve ağ arızalarının giderilmesi üzerine geliştirilen uygulamalı ağ mühendisliği projesidir.

Proje, temel yerel ağ iletişiminden çok bölgeli telekomünikasyon omurgalarına kadar farklı ağ mimarilerini aşamalı olarak ele almaktadır.

## Proje Amaçları

- Telekomünikasyon ağ mimarilerini öğrenmek.
- Cisco IOS komutlarını uygulamalı olarak kullanmak.
- IPv4 adreslendirme ve subnetting gerçekleştirmek.
- VLAN ve ağ segmentasyonu oluşturmak.
- Statik ve dinamik yönlendirme protokollerini uygulamak.
- Ağ trafiğini analiz etmek.
- Ağ arızalarını tespit etmek ve gidermek.
- Teknik dokümantasyon ve test raporları hazırlamak.

## Geliştirme Ortamı

| Bileşen | Teknoloji |
|---|---|
| Ağ simülatörü | Cisco Packet Tracer |
| İşletim sistemleri | Windows / macOS ARM64 |
| Router | Cisco 2911 |
| Switch | Cisco 2960-24TT |
| Yapılandırma | Cisco IOS CLI |
| Ağ protokolü | IPv4 |
| Test araçları | ICMP, Ping, Traceroute |
| Versiyon kontrolü | Git & GitHub |
| Dokümantasyon | Markdown |

## Tamamlanan Laboratuvarlar

| Lab | Konu | Durum | Teknik Belge | Simülasyon |
|---|---|---|---|---|
| 00 | Basic LAN Topology | ✅ Completed | [Documentation](docs/00-basic-lan-topology.md) | [Simulation](simulations/00-basic-lan-topology.pkt) |
| 01 | Inter-Network Routing | ✅ Completed | [Documentation](docs/01-inter-network-routing.md) | [Simulation](simulations/01-inter-network-routing.pkt) |
| 02 | VLAN Segmentation | ✅ Completed | [Documentation](docs/02-vlan-segmentation.md) | [Simulation](simulations/02-vlan-segmentation.pkt) |
| 03 | Inter-VLAN Routing | ✅ Completed | [Documentation](docs/03-inter-vlan-routing.md) | [Simulation](simulations/03-inter-vlan-routing.pkt) |
| 04 | Static Routing | ✅ Completed | [Documentation](docs/04-static-routing.md) | [Simulation](simulations/04-static-routing.pkt) |
| 05 | Dynamic Routing (RIPv2) | ✅ Completed | [Documentation](docs/05-dynamic-routing-ripv2.md) | [Simulation](simulations/05-dynamic-routing-ripv2.pkt) |
| 06 | Lab 06 OSPF Topology | ✅ Completed | [Documentation](docs/06-ospf-single-area.md) | [Simulation](simulations/06-ospf-single-area.pkt) 

**Son güncelleme: 14 Aralık 2026**

## Laboratuvar Açıklamaları

### Lab 00 — Basic LAN Topology

- Ethernet bağlantıları
- ARP protokolü
- ICMP iletişimi
- MAC adres tablosu
- Temel switch yapılandırması

### Lab 01 — Inter-Network Routing

- Farklı IPv4 ağları
- Default gateway
- Router arayüz yapılandırması
- Directly connected routes
- Ağlar arası paket iletimi

### Lab 02 — VLAN Segmentation

- VLAN 10, 20 ve 30
- Access port yapılandırması
- IEEE 802.1Q trunk
- Broadcast domain segmentasyonu
- VLAN izolasyonu

### Lab 03 — Inter-VLAN Routing

- Router-on-a-Stick
- Router subinterfaces
- VLAN'lar arası iletişim
- Gateway yapılandırması
- Trunk bağlantıları
- VLAN arıza analizi

### Lab 04 — Static Routing

- Üç router ve üç bölgesel yerel ağ
- Telekomünikasyon omurga ağı
- Point-to-point WAN bağlantılarıgi
- /24 LAN ve /30 WAN adreslendirmesi
- Statik yönlendirme tabloları
- Uçtan uca bağlantı testleri
- Traceroute analizi
- WAN bağlantı kesintisi simülasyonu
- Ağ bağlantısının yeniden sağlanması
- Simülatör çökmesi sonrası konfigürasyon kurtarma

![Lab 04 Static Routing Topology](screenshots/04-static-routing.png)


### Lab 05 — Dynamic Routing (RIPv2)

- Üçgen WAN topolojisi
- RIPv2 dinamik yönlendirme
- Distance Vector Routing
- Hop Count ve Administrative Distance
- Otomatik rota öğrenme
- Passive-interface yapılandırması
- Routing table analizi
- Network Redundancy
- WAN bağlantı kesintisi simülasyonu
- Automatic Failover
- Network Convergence
- Network Restoration
- Default Gateway arıza analizi

![Lab 05 Dynamic Routing Topology](screenshots/05-dynamic-routing-ripv2.png)


| Lab 05 | Router arayüz doğrulaması | 9/9 başarılı |
| Lab 05 | Dinamik LAN rota öğrenme | 6/6 başarılı |
| Lab 05 | RIPv2 yapılandırması | Başarılı |
| Lab 05 | Uçtan uca iletişim | Başarılı |
| Lab 05 | Default Gateway arıza çözümü | Başarılı |
| Lab 05 | WAN kesintisi simülasyonu | Başarılı |
| Lab 05 | Automatic Failover | Başarılı |
| Lab 05 | Network Restoration | Başarılı |


| Hatalı Default Gateway | PC0 gateway adresinin düzeltilmesi |
| Dinamik ağda WAN kesintisi | RIPv2 alternatif rota öğrenme ve yakınsama |


## Test ve Doğrulama Sonuçları

| Laboratuvar | Test kapsamı | Sonuç |
|---|---|---|
| Lab 00 | LAN, ARP ve ICMP iletişimi | Başarılı |
| Lab 01 | Ağlar arası yönlendirme | Başarılı |
| Lab 02 | VLAN iletişimi ve izolasyonu | Başarılı |
| Lab 03 | Gateway, VLAN iletişimi ve traceroute | 16/16 başarılı |
| Lab 04 | Statik yönlendirme | 6/6 başarılı |
| Lab 04 | Uçtan uca ping testleri | 15/15 başarılı |
| Lab 04 | Traceroute | Başarılı |
| Lab 04 | WAN kesintisi simülasyonu | Başarılı |
| Lab 04 | Ağ restorasyonu | Başarılı |
| Lab 04 | Konfigürasyon kurtarma | Başarılı |

Lab 00 ve Lab 01 için ayrıntılı sayısal test kayıtlarının tamamlanması gerekmektedir. Kaydedilen simülasyon dosyalarının bağımsız yeniden açılış testleri ayrıca gerçekleştirilebilir.

## Ağ Arıza Analizi

Proje kapsamında yalnızca çalışan ağ topolojileri oluşturulmamış, aynı zamanda çeşitli ağ sorunları incelenerek çözülmüştür.

| Problem | Çözüm |
|---|---|
| Hatalı VLAN port ataması | Access port yapılandırmasının düzeltilmesi |
| Eksik default gateway | Uç cihaz IP yapılandırmasının düzeltilmesi |
| Geçersiz IOS komutu | Doğru cihaz ve CLI modunun kullanılması |
| Statik rota kaybı | Yönlendirme tablolarının yeniden yapılandırılması |
| WAN bağlantı kesintisi | Arayüz ve yönlendirme tablosu analizi |
| Simülatör çökmesi | Konfigürasyon doğrulama ve kurtarma |

## Kullanılan Cisco IOS Komutları

```cisco
show ip interface brief
show ip route
show running-config
show startup-config
show vlan brief
show interfaces trunk
show mac address-table
ip route
shutdown
no shutdown
write memory
```

## Proje Dizin Yapısı

```text
Telecom-Network-Simulation/
├── docs/
│   ├── 00-basic-lan-topology.md
│   ├── 01-inter-network-routing.md
│   ├── 02-vlan-segmentation.md
│   ├── 03-inter-vlan-routing.md
│   └── 04-static-routing.md
│
├── screenshots/
│
├── simulations/
│   ├── 00-basic-lan-topology.pkt
│   ├── 01-inter-network-routing.pkt
│   ├── 02-vlan-segmentation.pkt
│   ├── 03-inter-vlan-routing.pkt
│   └── 04-static-routing.pkt
│
└── README.md
```

## Laboratuvarların Çalıştırılması

1. Cisco Packet Tracer uygulamasını kurun.
2. GitHub deposunu bilgisayarınıza klonlayın.
3. `simulations` klasöründen ilgili `.pkt` dosyasını açın.
4. `docs` klasöründeki teknik dokümantasyonu inceleyin.
5. Router ve switch yapılandırmalarını doğrulayın.
6. Ping ve traceroute testlerini gerçekleştirin.

## Kazanılan Teknik Yetkinlikler

- Network Engineering
- Telecommunications Fundamentals
- Network Topology Design
- IPv4 Addressing & Subnetting
- Cisco IOS Configuration
- Layer 2 Switching
- Layer 3 Routing
- VLAN & Trunk Configuration
- Static Routing
- Network Troubleshooting
- Network Failure Analysis
- Configuration Recovery
- Technical Documentation
- Git Version Control

## Gelecek Geliştirmeler

- Dynamic Routing
- RIP
- OSPF
- DHCP
- DNS
- NAT/PAT
- Access Control Lists
- Network Security
- VoIP
- Network Redundancy
- Integrated Telecommunications Network

## Geliştirici

**Emre Kul**

Computer Engineering — İnönü University

GitHub: [EmreBEYS](https://github.com/EmreBEYS)

## Project Status

🟢 Active Development
