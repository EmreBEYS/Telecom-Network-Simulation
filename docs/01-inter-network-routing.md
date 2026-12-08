# 01 — Inter-Network Routing

## 1. Çalışmanın amacı

Bu laboratuvarın amacı iki farklı IPv4 subnet'i tek bir router üzerinden birbirine bağlamak, router'ın doğrudan bağlı ağlar için oluşturduğu connected/local rotaları incelemek ve inter-network routing mantığını gözlemlemektir.

Laboratuvar Cisco Packet Tracer **8.2.2** üzerinde, **macOS ARM64** ortamında hazırlanmıştır.

## 2. Teorik altyapı

- Aynı subnet içindeki trafik switch tarafından Layer 2 seviyesinde iletilir.
- Hedef IP farklı bir subnet'teyse uç cihaz frame'i kendi **default gateway** adresine gönderir.
- R1, `G0/0` ve `G0/1` arayüzleri doğrudan bağlı ve aktif olduğunda ilgili ağları routing table'a otomatik olarak **C (Connected)** rotalar şeklinde ekler.
- Router'ın arayüz IP'leri ayrıca `/32` **L (Local)** rotalar olarak görünür.
- Bu laboratuvarda yalnızca doğrudan bağlı iki ağ bulunduğu için static route veya default route gerekmez.

## 3. Kullanılan teknolojiler ve cihazlar

| Bileşen | Değer |
|---|---|
| Simülatör | Cisco Packet Tracer 8.2.2 |
| İşletim sistemi | macOS ARM64 |
| Router | Cisco 2911, `R1` |
| Switch'ler | Cisco 2960, `SW1` ve `SW2` |
| Uç cihazlar | `PC0`, `PC1`, `PC2`, `PC3` |
| Protokoller | Ethernet, IPv4, ARP, ICMP |

## 4. Ağ topolojisi

![Packet Tracer’da R1 üzerinden birbirine bağlanan iki LAN ve dört bilgisayar](../screenshots/01-inter-network-routing.png)

*Şekil 1. Packet Tracer çalışma alanındaki Router0, Switch0 ve Switch1 etiketleri, bu belgede sırasıyla R1, SW1 ve SW2 olarak geçer.*

```text
192.168.1.0/24                              192.168.2.0/24

PC0 ──┐                                         ┌── PC2
      ├── SW1 ── R1 G0/0   R1 G0/1 ── SW2 ────┤
PC1 ──┘          .1          .1                 └── PC3
```

R1 iki broadcast domain arasında Layer 3 sınırı oluşturur. Çalışma sırasında tüm link'lerin yeşil olduğu gözlemlenmiştir. Exact switch port–cihaz eşleşmeleri mevcut kayıtta doğrulanmamıştır.

## 5. IP adresleme tablosu

| Cihaz | Arayüz | IPv4 adresi | Subnet mask | Default gateway |
|---|---|---:|---:|---:|
| R1 | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | — |
| R1 | GigabitEthernet0/1 | 192.168.2.1 | 255.255.255.0 | — |
| SW1 | VLAN 1 (SVI) | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| SW2 | VLAN 1 (SVI) | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | FastEthernet0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | FastEthernet0 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |

## 6. Cisco IOS yapılandırması

Aşağıdaki komutlar belgelenen adresleme planını yeniden üretir. `.pkt` dosyasından `show running-config` export'u alınmadığı için bunlar kayıtlı yapılandırmanın bire bir doğrulanmış dökümü değil, yapılandırma referansıdır.

### R1

```ios
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit
end
write memory
```

### SW1

```ios
enable
configure terminal
hostname SW1
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.1.1
end
write memory
```

### SW2

```ios
enable
configure terminal
hostname SW2
interface Vlan1
 ip address 192.168.2.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.2.1
end
write memory
```

PC adresleri Packet Tracer'da **Desktop → IP Configuration** ekranından statik olarak girilmiştir.

## 7. Test komutları ve gözlemlenen sonuçlar

### Arayüz durumunu kontrol etme

R1 üzerinde:

```ios
show ip interface brief
```

Çalışma kaydında bütün fiziksel link'lerin yeşil olduğu görülmüştür. Bununla birlikte komutun tam text çıktısı kaydedilmediği için arayüz durum satırları burada yeniden üretilmemiştir.

### Routing table kontrolü

R1 privileged EXEC modunda (`R1#`):

```ios
show ip route
```

Doğrulanan rotalar:

```text
C 192.168.1.0/24 is directly connected, GigabitEthernet0/0
L 192.168.1.1/32 is directly connected, GigabitEthernet0/0
C 192.168.2.0/24 is directly connected, GigabitEthernet0/1
L 192.168.2.1/32 is directly connected, GigabitEthernet0/1
```

| Kod | Anlam | Doğrulanan kayıt |
|---|---|---|
| C | Connected network | `192.168.1.0/24` via G0/0; `192.168.2.0/24` via G0/1 |
| L | Local interface address | `192.168.1.1/32` via G0/0; `192.168.2.1/32` via G0/1 |

Routing table'da **`Gateway of last resort is not set`** görülmüştür. Bu beklenen bir durumdur: topoloji dışındaki bilinmeyen ağlara yönlendirme yapacak bir default route yapılandırılmamıştır.

### Subnet'ler arası ping

Örnek test komutları:

```text
PC0> ping 192.168.2.10
PC0> ping 192.168.2.11
PC2> ping 192.168.1.10
```

Kullanıcı ilk ping isteğinde timeout, devamında reply gördüğünü bildirmiştir. Ancak Lab 01 için hedef başına gönderilen/alınan paket sayısı, süre ve TTL değerlerini içeren exact çıktılar sağlanmadığından nicel başarı tablosu oluşturulmamıştır. İlk timeout ARP öğrenmesiyle uyumlu olabilir; packet capture bulunmadığı için kesin neden olarak kabul edilmemiştir.

## 8. Karşılaşılan durumlar ve çözümleri

### `show ip route` komutunda invalid input

Komut ilk olarak `SW1` üzerinde çalıştırılmaya çalışılmıştır. Cisco 2960 bu topolojide Layer 2 switch'tir; routing table doğrulaması R1 üzerinde yapılmalıdır.

Doğru işlem:

```ios
R1> enable
R1# show ip route
```

Komut R1 üzerinde çalıştırıldıktan sonra iki connected ve iki local rota doğrulanmıştır.

### İlk ping timeout'u

İlk denemenin timeout olup sonraki denemelerin yanıt alması, uç cihazların gateway MAC adreslerini ve router'ın hedef LAN'daki cihaz MAC adreslerini ARP ile öğrenme sürecine uyabilir. Bu laboratuvarda Simulation Mode capture veya ARP table öncesi/sonrası karşılaştırması kaydedilmediği için açıklama olasılık olarak tutulmuştur.

## 9. Mühendislik gözlemleri

- İki subnet'in R1'e doğrudan bağlı olması, ek bir static route olmadan iletişim kurulabilmesini sağlar.
- Uç cihazlardaki doğru default gateway, subnet'ler arası trafiğin R1'e gönderilmesi için zorunludur.
- Switch'ler Ethernet frame'lerini LAN içinde taşır fakat bu topolojide IP routing yapmaz.
- `C` rotalar ağ prefix'lerini, `L` rotalar router arayüzlerinin kendi host adreslerini temsil eder.
- Default route bulunmaması, yalnızca bilinen iki bağlı ağdan oluşan kapalı laboratuvar için hata değildir.
- Yeşil link fiziksel/data-link durumunun uygun olduğuna işaret eder; tek başına end-to-end IP iletişimini kanıtlamaz.

## 10. Gerçek telekom altyapılarındaki kullanım alanları

Inter-network routing; müşteri VLAN'ları, kurumsal departman ağları, erişim ve dağıtım katmanları ile servis ağlarının birbirine bağlanmasının temelidir. Gerçek telekom ağlarında aynı prensipler daha büyük router/switch platformları, dinamik routing protokolleri, MPLS/VRF, yedeklilik ve trafik politikalarıyla genişletilir.

## 11. Siber güvenlik değerlendirmesi

- Farklı subnet'ler broadcast domain'leri ayırır; ancak tek başına güvenlik sınırı oluşturmaz.
- Ağlar arası erişim üretimde ACL, firewall ve segmentasyon politikalarıyla sınırlandırılmalıdır.
- Yönetim SVI'ları kullanıcı trafiğinden ayrı bir management VLAN/VRF içinde tutulmalıdır.
- Kullanılmayan switch ve router portları kapatılmalı; cihaz yönetiminde SSH, AAA ve merkezi loglama tercih edilmelidir.
- Default route veya ileride eklenecek static route'lar gereğinden geniş erişim oluşturmamalıdır.

## 12. Sonuç ve doğrulama sınırları

R1 üzerinde `192.168.1.0/24` ve `192.168.2.0/24` ağlarının connected rotaları ile iki arayüzün local rotaları doğrulanmıştır. Tüm link'lerin yeşil olduğu ve ilk ping timeout'undan sonra yanıtların geldiği bildirilmiştir. Exact Lab 01 ping istatistikleri mevcut değildir.

Aşağıdakiler mevcut kanıtlarla doğrulanmış sayılmamıştır:

- `tracert 192.168.2.10` komutunun çalıştırılması ve exact çıktısı
- Subnet'ler arası ping'in hedef başına paket kaybı, ortalama süre ve TTL değerleri
- İlk başarılı iletişimden sonra repeat ping ile ikinci ölçüm
- ARP tablolarının veya Simulation Mode packet capture'ın incelenmesi
- `simulations/01-inter-network-routing.pkt` dosyasının bu dokümantasyon sırasında Packet Tracer'da ayrı olarak açılıp yeniden test edilmesi
- `show running-config`, exact kablo/port eşleşmeleri ve switch MAC address table çıktıları

