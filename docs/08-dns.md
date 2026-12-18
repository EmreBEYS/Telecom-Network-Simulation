# Lab 08 — Merkezi DNS ve HTTP erişimi

18 Aralık 2026 · Cisco Packet Tracer 8.2.2 · [Simülasyonu aç](../simulations/08-dns.pkt)

Üç LAN’daki istemciler aynı adı kullanarak LAN10’daki web sunucusuna erişir. R1, DHCP yanıtında DNS sunucusunun adresini verir. İstemci daha sonra DNS sorgusunu doğrudan Server0’a gönderir. R2 ve R3 üzerindeki DHCP relay ayarları ile OSPF Area 0 korunur.

## Kurulum

1. Lab 07 topolojisinin kopyasında Server0 FastEthernet0 arayüzünü Switch0 Fa0/4 portuna bağlayın.
2. Server0 → Desktop → IP Configuration altında Static seçin. IPv4 adresini `192.168.10.10`, maskeyi `255.255.255.0`, ağ geçidini `192.168.10.1` ve DNS adresini `192.168.10.10` yapın. Sunucu LAN10’daki .100–.200 kiralama aralığının dışındadır.
3. Services → DNS altında On seçin. `www.telekom.test` için `192.168.10.10` adresli A kaydını Add ile ekleyin. Services → HTTP altında HTTP açık olmalıdır.
4. R1’de mevcut havuzlara DNS seçeneğini ekleyin.

```cisco
enable
configure terminal
ip dhcp pool LAN10
 dns-server 192.168.10.10
 exit
ip dhcp pool LAN20
 dns-server 192.168.10.10
 exit
ip dhcp pool LAN30
 dns-server 192.168.10.10
 exit
end
write memory
show running-config
```

## Ölçülen sonuçlar

R1 üzerinde üç havuzda da DNS satırı doğrulandı. Her ağdan bir istemci seçildi. Desktop → Command Prompt üzerinden `ping www.telekom.test` çalıştırıldı. Üçü de adı `192.168.10.10` olarak çözdü.

| İstemci | DHCP adresi | Ağ geçidi | Yanıt | TTL |
|---|---|---|---:|---:|
| PC0 | 192.168.10.101 | 192.168.10.1 | 4/4 | 128 |
| PC2 | 192.168.20.100 | 192.168.20.1 | 4/4 | 126 |
| PC4 | 192.168.30.100 | 192.168.30.1 | 4/4 | 126 |

PC4 → Desktop → Web Browser üzerinden `http://www.telekom.test` açıldığında Cisco Packet Tracer karşılama sayfası görüntülendi. Bu adres yalnızca simülasyon içindeki DNS sunucusunda tanımlıdır.

## Arıza ayırma

- Yeniden başlatma sırasında PC4 geçici olarak 169.254.106.88 aldı. Bağlantılar hazır olduğunda Desktop → IP Configuration üzerinden Static ve ardından DHCP seçilince 192.168.30.100 kiralandı. Yeni açılışta kiralar farklı olabilir.
- PC0’dan IP ile ping 4/4 başarılıyken ad çözümleme başarısız oldu. Server0’da A kaydı duruyordu ancak DNS hizmeti kapalıydı. On seçildikten sonra isimle ping başarılı oldu.
- Yerel erişim çalışırken uzak ağdan yanıt gelmiyorsa Server0’ın varsayılan ağ geçidini kontrol edin. Denemede sunucunun kendi IP’si yerine R1’in 192.168.10.1 adresi girilerek dönüş yolu düzeltildi.
