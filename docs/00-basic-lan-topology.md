# 00 — Basic LAN Topology

## 1. Çalışmanın amacı

Bu laboratuvarın amacı tek bir IPv4 yerel alan ağı (LAN) kurmak; aynı subnet içindeki uç cihaz iletişimini, router ve switch yönetim adreslerine erişimi, ARP/ICMP davranışını, switch MAC address table öğrenmesini ve gözlemlenen STP trafiğini incelemektir.

Laboratuvar Cisco Packet Tracer **8.2.2** üzerinde, **macOS ARM64** ortamında hazırlanmıştır.

## 2. Teorik altyapı

- **Switch (Layer 2)**, Ethernet frame'lerini hedef MAC adresine göre iletir ve kaynak MAC adreslerini MAC address table'a dinamik olarak öğrenir.
- **Router (Layer 3)**, farklı IP ağları arasında yönlendirme yapar. Bu topolojide yalnızca tek subnet bulunduğundan R1'in `G0/0` arayüzü LAN'ın default gateway adresidir.
- **ARP**, aynı yayın alanında bir IPv4 adresinin MAC adresini çözmek için kullanılır.
- **ICMP Echo Request/Reply**, `ping` ile erişilebilirlik kontrolü sağlar.
- **STP**, Layer 2 döngülerini önlemek amacıyla switch'lerin BPDU üretmesini sağlar. Tek switch bulunan bu topolojide de BPDU trafiği görülebilir.

## 3. Kullanılan teknolojiler ve cihazlar

| Bileşen | Değer |
|---|---|
| Simülatör | Cisco Packet Tracer 8.2.2 |
| İşletim sistemi | macOS ARM64 |
| Router | Cisco 2911, `R1` |
| Switch | Cisco 2960, `SW1` |
| Uç cihazlar | `PC0`, `PC1` |
| Protokoller | Ethernet, IPv4, ARP, ICMP, STP |

## 4. Ağ topolojisi

![Packet Tracer’da bir router, bir switch ve iki bilgisayardan oluşan Lab 00 topolojisi](../screenshots/00-basic-lan-topology.png)

*Şekil 1. Packet Tracer çalışma alanındaki Router0 ve Switch0 etiketleri, bu belgede R1 ve SW1 olarak geçer.*

```text
PC0 ──┐
      ├── SW1 (2960) ── R1 G0/0
PC1 ──┘                  192.168.1.1/24
```

Tüm cihazlar `192.168.1.0/24` ağı içindedir. Fiziksel switch portlarının cihazlarla bire bir eşleşmesi bu çalışma kaydında doğrulanmadığı için belirtilmemiştir.

## 5. IP adresleme tablosu

| Cihaz | Arayüz | IPv4 adresi | Subnet mask | Default gateway |
|---|---|---:|---:|---:|
| R1 | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | — |
| SW1 | VLAN 1 (SVI) | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | FastEthernet0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |

## 6. Cisco IOS yapılandırması

Aşağıdaki komutlar laboratuvarın adresleme planını yeniden üretir. Kayıtlı `.pkt` dosyasından çalışan yapılandırma (`show running-config`) dökümü alınmadığı için komutlar doğrulanmış bir bire bir export değil, yapılandırma referansıdır.

### R1

```ios
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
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

PC adresleri Packet Tracer'da **Desktop → IP Configuration** ekranından statik olarak girilmiştir.

## 7. Test komutları ve sonuçları

### PC0 → PC1

```text
PC> ping 192.168.1.11
```

| Sonuç | Değer |
|---|---:|
| Başarılı yanıt | 4/4 |
| Ortalama süre | 4 ms |
| TTL | 128 |

Bu sonuç aynı subnet içindeki iki uç cihazın SW1 üzerinden haberleştiğini gösterir.

### PC0 → R1

```text
PC> ping 192.168.1.1
```

| Sonuç | Değer |
|---|---:|
| Başarılı yanıt | 4/4 |
| Ortalama süre | 0 ms |
| TTL | 255 |

R1'in LAN arayüzü erişilebilirdir. Packet Tracer'daki 0 ms değeri simülasyon ortamına aittir; fiziksel bir ağ için gecikme ölçümü olarak genellenmemelidir.

### PC0 → SW1 yönetim adresi

```text
PC> ping 192.168.1.2
```

| Sonuç | Değer |
|---|---:|
| Başarılı yanıt | 3/4 |
| Ortalama süre | 6 ms |
| TTL | 255 |
| İlk deneme | Timeout |

İlk paketin zaman aşımına uğraması ARP çözümleme süreciyle uyumludur; ancak bu laboratuvarda ilgili paket exchange'i capture ile doğrulanmadığından kesin neden olarak kaydedilmemiştir.

### Switch üzerinde yararlı doğrulama komutları

```ios
show ip interface brief
show mac address-table
show spanning-tree
```

Gözlemlenen dinamik VLAN 1 MAC address table girdileri:

| VLAN | MAC adresi | Tür | Port |
|---:|---|---|---|
| 1 | `0001.4214.a0e8` | DYNAMIC | Fa0/1 |
| 1 | `0001.9753.3901` | DYNAMIC | Fa0/3 |

Bu kayıtta MAC adresleri ilgili cihaz kimlikleriyle ayrıca doğrulanmadığı için cihaz–MAC eşleştirmesi yapılmamıştır.

## 8. Karşılaşılan durumlar ve açıklamaları

### İlk ping paketinin zaman aşımına uğraması

PC0'dan SW1 yönetim adresine gönderilen ilk ICMP isteği timeout olmuş, sonraki üç istek yanıt almıştır. Bu davranış ilk iletişim öncesindeki ARP öğrenmesiyle açıklanabilir. Yine de capture bulunmadığı için ifade **muhtemel açıklama** düzeyindedir.

### STP BPDU gözlemi

Switch'ten PC yönüne, hedef MAC adresi `0180.C200.0000` olan bir STP BPDU görülmüştür. Bu adres IEEE bridge group için ayrılmış multicast MAC adresidir. BPDU'nun uç cihaz bağlantısında görünmesi, switch'in port üzerinde STP kontrol trafiği üretmesiyle uyumludur; bu bir kullanıcı verisi paketi değildir.

## 9. Mühendislik gözlemleri

- PC0 ve PC1 aynı `/24` ağında olduğundan aralarındaki trafik router üzerinden geçmez; SW1 tarafından Layer 2 seviyesinde iletilir.
- SW1'in VLAN 1 adresi veri iletimi için değil, switch yönetimi içindir.
- R1 ve SW1 yanıtlarında gözlenen TTL 255, Cisco ağ cihazlarının başlangıç TTL davranışıyla; PC yanıtındaki TTL 128 ise Packet Tracer PC davranışıyla uyumludur.
- MAC address table dinamik girdileri, switch'in frame kaynak adreslerinden öğrenme yaptığını gösterir.
- Tek bir ölçümdeki Packet Tracer gecikmeleri gerçek donanım performansını temsil etmez.

## 10. Gerçek telekom altyapılarındaki kullanım alanları

Bu temel yapı; erişim katmanı switch'leri, müşteri/kurum LAN'ları, ağ cihazlarının yönetim adresleri ve bir üst Layer 3 cihaza çıkış gibi telekom ağlarında daha büyük ölçekte kullanılan kavramların küçük bir modelidir. Üretim ortamlarında VLAN ayrımı, yedeklilik, erişim kontrolü ve merkezi izleme gibi ek bileşenler gerekir.

## 11. Siber güvenlik değerlendirmesi

- VLAN 1'in yönetim amacıyla kullanılması eğitim ortamında basittir; üretimde ayrı bir management VLAN tercih edilmelidir.
- Switch portlarında Port Security, kullanılmayan portların kapatılması, BPDU Guard ve erişim kontrol politikaları değerlendirilebilir.
- ARP kimlik doğrulaması sağlamaz; ARP spoofing riskine karşı DHCP Snooping ve Dynamic ARP Inspection gibi kontroller daha ileri laboratuvarlarda ele alınmalıdır.
- Yönetim erişimi gerekiyorsa Telnet yerine SSH ve güçlü kimlik doğrulama kullanılmalıdır.

## 12. Sonuç ve doğrulama sınırları

PC0–PC1, PC0–R1 ve PC0–SW1 erişimi gözlemlenmiştir. MAC address table ve STP BPDU gözlemleri kaydedilmiştir.

Aşağıdakiler mevcut kanıtlarla doğrulanmış sayılmamıştır:

- İlk timeout'un ARP capture ile kesinleştirilmesi
- `tracert` çıktısı
- Ping testinin daha sonra tekrarlanarak ikinci bir ölçüm alınması
- `simulations/00-basic-lan-topology.pkt` dosyasının bu dokümantasyon sırasında Packet Tracer'da ayrı olarak açılıp yeniden test edilmesi
- `show running-config` ve eksiksiz port–cihaz eşleştirmesi

