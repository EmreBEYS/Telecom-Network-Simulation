# Lab 00-02 — VLAN and Network Segmentation

**Proje:** Telecom Network Simulation  
**Tarih:** 09.12.2026  
**Simülasyon ortamı:** Cisco Packet Tracer  
**Durum:** Başarıyla tamamlandı


## Network Topology

![VLAN Network Segmentation](/screenshots/02-vlan-segmentation.png)

*Şekil 1: VLAN ve 802.1Q Trunk ağ topolojisi.*

## 1. Amaç

Telekomünikasyon ağlarında fiziksel ağ altyapısının VLAN teknolojisi kullanılarak mantıksal olarak bölümlere ayrılması, ağ izolasyonunun sağlanması ve switchler arasında 802.1Q trunk bağlantısının oluşturulması.

## 2. Kullanılan Ağ Ekipmanları

- 1 adet Cisco 2911 Router
- 2 adet Cisco 2960 Switch
- 6 adet PC
- Ethernet bağlantı kabloları

Router, sonraki Inter-VLAN Routing simülasyonu için topolojiye eklenmiştir.

## 3. VLAN Planlaması

| VLAN ID | VLAN Adı | Ağ Adresi |
|---|---|---|
| 10 | ABONELER | 192.168.10.0/24 |
| 20 | PERSONEL | 192.168.20.0/24 |
| 30 | YONETIM | 192.168.30.0/24 |

## 4. IP Adresleme Tablosu

| Cihaz | IP Adresi | VLAN |
|---|---|---|
| PC0 | 192.168.10.10 | 10 |
| PC1 | 192.168.20.10 | 20 |
| PC2 | 192.168.30.10 | 30 |
| PC3 | 192.168.10.20 | 10 |
| PC4 | 192.168.20.20 | 20 |
| PC5 | 192.168.30.20 | 30 |

Subnet Mask: 255.255.255.0

## 5. Kullanılan Teknolojiler

- Virtual Local Area Network (VLAN)
- IEEE 802.1Q
- Dynamic Trunking Protocol (DTP)
- Cisco Discovery Protocol (CDP)
- Address Resolution Protocol (ARP)
- Internet Control Message Protocol (ICMP)
- Layer 2 Switching

## 6. Trunk Yapılandırması

İki switch arasındaki FastEthernet0/5 portları trunk olarak yapılandırılmıştır. Trunk bağlantısı üzerinden yalnızca VLAN 10, VLAN 20 ve VLAN 30 trafiğinin taşınmasına izin verilmiştir.

## 7. Karşılaşılan Problemler ve Çözümleri

### Problem 1 — Switchler Arası Fiziksel Bağlantı

**Belirti:** Aynı VLAN içerisindeki bilgisayarların haberleşememesi.

**Neden:** Switchler arasında doğrudan Layer 2 bağlantısının bulunmaması.

**Çözüm:** Switchler arasında FastEthernet0/5 portları üzerinden bağlantı oluşturulmuştur.

### Problem 2 — Yanlış Trunk Portu

**Belirti:** `show interfaces trunk` komutunun boş sonuç döndürmesi.

**Neden:** Trunk yapılandırmasının fiziksel bağlantı portuyla uyuşmaması.

**Çözüm:** FastEthernet0/5 portları trunk olarak yapılandırılmıştır.

### Problem 3 — Dinamik Trunk Yapılandırması

**Belirti:** Switchlerden birinin trunk modunun auto olarak görünmesi.

**Neden:** DTP üzerinden dinamik trunk anlaşması gerçekleştirilmesi.

**Çözüm:** Her iki switch üzerinde manuel trunk yapılandırması uygulanmış ve izin verilen VLAN'lar sınırlandırılmıştır.

### Problem 4 — Yanlış VLAN Port Ataması

**Belirti:** PC2 ve PC5 arasındaki ICMP isteklerinin timeout vermesi.

**Neden:** Bilgisayarların FastEthernet0/4 portuna bağlı olmasına rağmen VLAN 30 atamasının FastEthernet0/3 portuna yapılması.

**Çözüm:** FastEthernet0/4 portları VLAN 30 içerisine alınmıştır.

## 8. Test Sonuçları

| Kaynak | Hedef | Beklenen | Gerçekleşen |
|---|---|---|---|
| PC0 | PC3 | Başarılı | Başarılı |
| PC1 | PC4 | Başarılı | Başarılı |
| PC2 | PC5 | Başarılı | Başarılı |
| PC0 | PC1 | Başarısız | Başarısız |
| PC0 | PC5 | Başarısız | Başarısız |

- Toplam test: 5
- Beklenen sonucu veren test: 5
- Test başarı oranı: %100

## 9. Teknik Kazanımlar

- Mantıksal ağ segmentasyonu
- Access ve trunk port yönetimi
- VLAN tabanlı trafik izolasyonu
- Fiziksel port doğrulama
- Cisco IOS yapılandırması
- Layer 2 ağ hata giderme
- ICMP ile bağlantı doğrulama

## 10. Telekomünikasyon Sektöründeki Kullanımı

VLAN teknolojisi telekomünikasyon altyapılarında abone, personel ve yönetim ağlarının ayrılması, yayın alanlarının sınırlandırılması ve ağ kaynaklarının daha kontrollü yönetilmesi amacıyla kullanılmaktadır.

## 11. Sonuç

VLAN tabanlı ağ segmentasyonu başarıyla gerçekleştirilmiştir. Aynı VLAN içerisindeki cihazların farklı switchler üzerinden haberleşebildiği, farklı VLAN içerisindeki cihazların ise yönlendirme olmadan haberleşemediği doğrulanmıştır.

Karşılaşılan fiziksel bağlantı, trunk ve VLAN üyeliği problemleri giderilmiştir.

## 12. Sonraki Lab

**Lab 00-03 — Inter-VLAN Routing**

- Router-on-a-Stick
- Subinterface yapılandırması
- 802.1Q encapsulation
- Default Gateway yapılandırması
- VLAN'lar arası yönlendirme
- Layer 3 paket analizi