# Telecom Network Simulation

Cisco Packet Tracer ile temel Ethernet ağlarını ve IPv4 yönlendirmesini uygulamalı olarak inceleyen bir laboratuvar projesi. Laboratuvarlar temel LAN iletişiminden IPv4 yönlendirme, VLAN segmentasyonu ve Router-on-a-Stick mimarisiyle VLAN’lar arası iletişime uzanır.

## Laboratuvarlar

| Laboratuvar | Konu | Teknik belge | Simülasyon |
| --- | --- | --- | --- |
| 00 — Basic LAN Topology | Aynı subnet’te iletişim, ARP, ICMP, MAC tablosu ve STP | [Lab 00 belgesi](docs/00-basic-lan-topology.md) | [Lab 00 .pkt](simulations/00-basic-lan-topology.pkt) |
| 01 — Inter-Network Routing | İki subnet, default gateway ve doğrudan bağlı rotalar | [Lab 01 belgesi](docs/01-inter-network-routing.md) | [Lab 01 .pkt](simulations/01-inter-network-routing.pkt) |
| 02 — VLAN Segmentation | VLAN 10, 20, 30, access portları ve 802.1Q trunk | [Lab 02 belgesi](docs/02-vlan-segmentation.md) | [Lab 02 .pkt](simulations/02-vlan-segmentation.pkt) |
| 03 — Inter-VLAN Routing | Router-on-a-Stick, alt arayüzler, gateway, ARP ve VLAN arıza giderme | [Lab 03 belgesi](docs/03-inter-vlan-routing.md) | [Lab 03 .pkt](simulations/03-inter-vlan-routing.pkt) |

## Laboratuvarı çalıştırma

Çalışma ortamı Cisco Packet Tracer 8.2.2 ve macOS ARM64’tür.

1. İlgili `.pkt` dosyasını Cisco Packet Tracer’da açın.
2. Teknik belgedeki topolojiyi ve IP adresleme tablosunu cihazlarla karşılaştırın.
3. PC üzerinde **Desktop → Command Prompt** bölümünden belgedeki `ping` komutlarını çalıştırın. Lab 01 ve 03’te router CLI üzerinden `show ip route` ile bağlı ağları kontrol edin. Lab 02 ve 03’te switch CLI üzerinden `show vlan brief` ve `show interfaces trunk` komutlarını kullanın.

## Test durumu

- **Lab 00:** PC0’dan PC1’e, R1’e ve SW1 yönetim adresine ICMP yanıtları alındı. SW1 testindeki ilk timeout için ARP olası bir açıklama. Paket yakalamasıyla doğrulama bekliyor.
- **Lab 01:** R1’in iki connected ve iki local rotası doğrulandı. Kullanıcı ilk timeout’un ardından ping yanıtı aldığını bildirdi. Nicel ping sonuçları, `tracert` ve tekrar ping için çıktı kaydı bekleniyor.
- **Lab 02:** VLAN segmentasyonu laboratuvarı tamamlandı; aynı VLAN iletişimi ve farklı VLAN izolasyonu test edildi.
- **Lab 03:** Hatalı access port VLAN atamaları ve eksik gateway adresleri giderildi. Kullanıcı tarafından bildirilen nihai test sonuçları: 3/3 gateway, 3/3 aynı switch, 9/9 farklı switch ve 1/1 traceroute; toplam **16/16 (%100)** başarılı.
- Kayıtlı `.pkt` dosyalarının bağımsız yeniden açılış testleri ayrıca doğrulanabilir.

## Proje dizinleri

- [docs/](docs/) — Topolojiler, adresleme tabloları, IOS komutları ve test kayıtları.
- [simulations/](simulations/) — Packet Tracer laboratuvar dosyaları.
- [screenshots/](screenshots/) — Laboratuvar topolojilerinin ekran görüntüleri.

## Sprint yol haritası

Projenin VLAN, yönlendirme, ağ servisleri, güvenlik, VoIP ve son entegrasyon planı [sprint yol haritasında](https://github.com/EmreBEYS/Telecom-Network-Simulation/blob/main/docs/SPRINT_ROADMAP.md) yer alır.
