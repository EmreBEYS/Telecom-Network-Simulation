# Telecom Network Simulation

**9 laboratuvar tamamlandı** · Aktif geliştirme · Son güncelleme 18 Aralık 2026

Bu proje, Cisco Packet Tracer üzerinde tek bir yerel ağdan üç yönlendiricili bir WAN omurgasına geçişi adım adım gösterir. Her laboratuvarın teknik belgesinde yapılandırma adımları ve testler, simülasyon dosyasında ise çalıştırılabilir ağ bulunur.

Lab 05–07 arasında aynı fiziksel ağ kullanıldı. Lab 05 ve 06’da bir WAN hattı kesildiğinde RIPv2 ve OSPFv2’nin nasıl alternatif yol seçtiği incelendi. Lab 07’de aynı omurga üzerinden üç yerel ağa tek merkezden IP adresi dağıtıldı. Lab 08’de LAN10’a bir DNS ve HTTP sunucusu eklendi.

## Tamamlanan laboratuvarlar

| Lab | Konu | Uygulama | Teknik belge | Simülasyon |
|---|---|---|---|---|
| 00 | Basic LAN Topology | Ethernet, ARP, ICMP ve MAC adres tablosu | [Lab 00](docs/00-basic-lan-topology.md) | [.pkt](simulations/00-basic-lan-topology.pkt) |
| 01 | Inter-Network Routing | Varsayılan ağ geçidi ve doğrudan bağlı ağlar | [Lab 01](docs/01-inter-network-routing.md) | [.pkt](simulations/01-inter-network-routing.pkt) |
| 02 | VLAN Segmentation | VLAN 10/20/30, access portları, 802.1Q trunk ve izolasyon | [Lab 02](docs/02-vlan-segmentation.md) | [.pkt](simulations/02-vlan-segmentation.pkt) |
| 03 | Inter-VLAN Routing | Router-on-a-Stick ile VLAN’lar arası yönlendirme | [Lab 03](docs/03-inter-vlan-routing.md) | [.pkt](simulations/03-inter-vlan-routing.pkt) |
| 04 | Static Routing | Üç bölge arasında statik rotalar ve WAN kesintisi | [Lab 04](docs/04-static-routing.md) | [.pkt](simulations/04-static-routing.pkt) |
| 05 | Dynamic Routing (RIPv2) | Atlama sayısına göre rota seçimi ve yedek yol | [Lab 05](docs/05-dynamic-routing-ripv2.md) | [.pkt](simulations/05-dynamic-routing-ripv2.pkt) |
| 06 | Single-Area OSPFv2 | Area 0 komşulukları, rota maliyeti ve hat kurtarma | [Lab 06](docs/06-ospf-single-area.md) | [.pkt](simulations/06-ospf-single-area.pkt) |
| 07 | Centralized DHCP & DHCP Relay | Üç adres havuzu, iki DHCP aktarıcısı ve altı istemci | [Lab 07](docs/07-dhcp-relay.md) | [.pkt](simulations/07-dhcp-relay.pkt) |
| 08 | DNS ve HTTP | DHCP ile DNS dağıtımı ve üç LAN’dan ad çözümleme | [Lab 08](docs/08-dns.md) | [.pkt](simulations/08-dns.pkt) |

## Simülasyonları çalıştırma

1. Depoyu klonlayın ve Cisco Packet Tracer’ı açın. Lab 06, 07 ve 08 için 8.2.2 sürümü kullanıldı.
2. Tablodan seçtiğiniz laboratuvarın `simulations/` altındaki `.pkt` dosyasını açın. Aynı adlı teknik belgeyi `docs/` altında bulabilirsiniz.
3. Yönlendiricilerde `show ip interface brief` ve `show ip route` komutlarıyla arayüzleri ve rotaları kontrol edin. Dinamik yönlendirme kullanılıyorsa rotaların öğrenilmesini bekleyin.
4. Uç cihazda **Desktop → Command Prompt** üzerinden `ipconfig` ile adresi doğrulayın. Belgedeki hedefleri `ping` ve `tracert` ile test edin.

## Topolojiler ve deneyler

### Lab 04 — Statik yönlendirme

Üç yönlendirici, /24 yerel ağları /30 noktadan noktaya WAN bağlantıları üzerinden birbirine bağlar. Statik rotalar eklendikten sonra uçtan uca erişim, paketlerin izlediği yol ve hat kesintisinin etkisi test edildi.

![Lab 04 statik yönlendirme topolojisi](screenshots/04-static-routing.png)

### Lab 05–07 — Ortak üçgen WAN topolojisi

![Üç yönlendirici, üç anahtar ve altı bilgisayardan oluşan ortak topoloji](screenshots/05-dynamic-routing-ripv2.png)

*Görsel Lab 05’e aittir. Lab 06 ve 07’de fiziksel bağlantılar korunmuştur.*

#### Lab 05 — RIPv2

RIPv2, üç yerel ağın rotalarını otomatik olarak öğrendi. R1–R3 bağlantısı kesildiğinde trafik R2 üzerinden geçti. Hat geri geldiğinde yönlendiriciler doğrudan yolu yeniden seçti.

#### Lab 06 — OSPFv2 Area 0

Üç yönlendirici aynı alanda çalıştı. Her yönlendiricide iki komşu `FULL` durumuna ulaştı. R1’den PC4’e (`192.168.30.10`) yapılan ölçümlerde rota maliyeti ve sonraki atlama birlikte değişti.

| R1–R3 hattı | İzlenen yol | Sonraki atlama | OSPF maliyeti | Ping |
|---|---|---|---:|---:|
| Açık | R1 → R3 | 10.0.13.2 | 2 | 5/5 |
| Kapalı | R1 → R2 → R3 | 10.0.12.2 | 3 | 5/5 |
| Yeniden açık | R1 → R3 | 10.0.13.2 | 2 | 5/5 |

İlk normal ping 4/5, tekrarı 5/5 sonuç verdi. Tablodaki ölçümler rota kararlı hâle geldikten sonra alındı. Yakınsama süresi ölçülmedi.

#### Lab 07 — Merkezi DHCP ve DHCP Relay

R1, üç ağın DHCP sunucusudur. R2 ve R3, kendi LAN arayüzlerindeki `ip helper-address 192.168.10.1` ayarıyla DHCP isteklerini R1’e iletir. Her /24 ağda .100 ile .200 arasındaki 101 adres dağıtıma ayrıldı.

| Havuz | İstemciler | Ağ geçidi | Testte kiralanan adresler |
|---|---|---|---|
| LAN10 | PC0, PC1 | 192.168.10.1 | 192.168.10.100 ve 192.168.10.101 |
| LAN20 | PC2, PC3 | 192.168.20.1 | 192.168.20.100 ve 192.168.20.101 |
| LAN30 | PC4, PC5 | 192.168.30.1 | 192.168.30.100 ve 192.168.30.101 |

R1’in kiralama tablosunda altı otomatik kayıt görüldü. PC0’dan hem `192.168.20.100` hem de `192.168.30.100` hedefine ilk denemede 3/4, tekrarda 4/4 yanıt alındı. İlk kayıpların nedeni belirlenmedi. Yeniden açılışta adresler istek sırasına göre değişebilir.

## Test ve doğrulama özeti

| Lab | Test kapsamı | Sonuç |
|---|---|---|
| 00 | LAN, ARP ve ICMP | Başarılı |
| 01 | Ağlar arası yönlendirme | Başarılı |
| 02 | VLAN içi iletişim ve VLAN izolasyonu | Başarılı |
| 03 | Ağ geçidi, VLAN’lar arası erişim ve traceroute | 16/16 |
| 04 | Statik rotalar ve uçtan uca ping | 6/6 rota, 15/15 ping |
| 04 | Traceroute, hat kesintisi, bağlantı ve yapılandırma kurtarma | Başarılı |
| 05 | Arayüzler ve RIPv2 ile öğrenilen uzak LAN rotaları | 9/9 arayüz, 6/6 rota |
| 05 | Uçtan uca erişim, yedek yola geçiş ve geri dönüş | Başarılı |
| 06 | OSPF komşulukları ve R1–R3 kesintisi | Her yönlendiricide 2 FULL komşu, maliyet 2 → 3 → 2 |
| 07 | DHCP kiralamaları ve uzak ağlara erişim | 6/6 istemci, iki hedefte de tekrarda 4/4 ping |
| 08 | www.telekom.test üzerinden erişim | PC0, PC2 ve PC4 toplam 12/12 ping, PC4 HTTP başarılı |

Lab 00 ve 01 için ayrıntılı sayısal kayıtlar eksiktir. Tüm simülasyonların bağımsız yeniden açılış testleri henüz tamamlanmadı.

## Ağ arıza analizi

| Belirti veya senaryo | Uygulanan işlem |
|---|---|
| Hatalı VLAN port ataması | Access portu doğru VLAN’a atandı. |
| Eksik veya hatalı ağ geçidi | Uç cihazın IP ayarları kontrol edildi. Lab 05’te PC0’ın ağ geçidi düzeltildi. |
| Geçersiz IOS komutu | Cihaz türü ve CLI modu kontrol edildi. |
| Simülatör çökmesi sonrası rota kaybı | Arayüzler ve statik rotalar yeniden yapılandırıldı. |
| R1–R3 bağlantısının kesilmesi | Lab 05 ve 06’da R2 üzerinden erişim ve hat açıldığında doğrudan rotaya dönüş doğrulandı. |
| DHCP seçildikten sonra eski statik adresin görünmesi | PC0’da önce Static, sonra DHCP seçilerek istek yenilendi. R1’in kiralama tablosu kontrol edildi. |

## Cisco IOS doğrulama komutları

| Kontrol | Komutlar |
|---|---|
| Arayüzler ve rotalar | `show ip interface brief`, `show ip route` |
| Çalışan ve kayıtlı yapılandırma | `show running-config`, `show startup-config` |
| Anahtarlama ve VLAN | `show mac address-table`, `show vlan brief`, `show interfaces trunk` |
| Dinamik yönlendirme | `show ip protocols`, `show ip route rip` |
| OSPF | `show ip ospf neighbor`, `show ip route ospf` |
| DHCP | `show ip dhcp pool`, `show ip dhcp binding` |

## Geliştirme ortamı ve depo yapısı

Cisco Packet Tracer üzerinde Cisco 2911 yönlendiriciler ve Cisco 2960-24TT anahtarlar kullanılır. Yapılandırmalar Cisco IOS CLI ile yapılır. Proje Windows ve macOS ARM64 ortamlarında geliştirilir ve Git ile sürümlenir.

| Konum | İçerik |
|---|---|
| [docs/](docs/) | Laboratuvarlara göre adres planları, komutlar ve test kayıtları |
| [simulations/](simulations/) | Lab 00–08 için dokuz Packet Tracer dosyası |
| [screenshots/](screenshots/) | Topoloji görselleri |

## Planlanan çalışmalar

- NAT/PAT ile adres çevirisi
- Erişim kontrol listeleri (ACL) ve ağ güvenliği
- VoIP ve gelişmiş ağ yedekliliği
- Entegre telekomünikasyon ağı

## Geliştirici

[Emre Kul](https://github.com/EmreBEYS) · İnönü Üniversitesi, Bilgisayar Mühendisliği
