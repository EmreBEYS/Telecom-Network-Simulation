# Lab 07 — Merkezi DHCP ve DHCP Relay

16 Aralık 2026 · Yunus Emre Kul · Cisco Packet Tracer 8.2.2

Lab 06’daki OSPF Area 0 topolojisi korunarak altı bilgisayar statik IPv4 adreslemeden DHCP’ye geçirildi. R1 üç LAN için adres dağıtıyor. R2 ve R3 istemcilerden gelen yayınları kendi LAN arayüzlerinde alıp R1’in 192.168.10.1 adresine iletiyor. R1, uzak ağ için havuzu seçerken iletici yönlendiricinin eklediği ağ geçidi adresini (giaddr) kullanıyor.

![Lab 05 ile ortak fiziksel topoloji](../screenshots/05-dynamic-routing-ripv2.png)

## Adres planı

| Havuz | İstemciler | Dağıtım aralığı | Ağ geçidi | İstek yolu |
|---|---|---|---|---|
| LAN10 | PC0, PC1 | 192.168.10.100–200 | 192.168.10.1 | Doğrudan R1 |
| LAN20 | PC2, PC3 | 192.168.20.100–200 | 192.168.20.1 | R2 G0/1 → R1 |
| LAN30 | PC4, PC5 | 192.168.30.100–200 | 192.168.30.1 | R3 G0/1 → R1 |

Her ağ /24 maskeli. İlk 99 adres ile .201–.254 aralığı dağıtıma kapalı. Havuz başına 101 adres kullanılabilir. Bu çalışmada DNS sunucusu tanımlanmadı.

## Lab 06 kopyasına uygulanan komutlar

### R1 — DHCP sunucusu

```cisco
enable
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.99
ip dhcp excluded-address 192.168.10.201 192.168.10.254
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 exit
ip dhcp excluded-address 192.168.20.1 192.168.20.99
ip dhcp excluded-address 192.168.20.201 192.168.20.254
ip dhcp pool LAN20
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 exit
ip dhcp excluded-address 192.168.30.1 192.168.30.99
ip dhcp excluded-address 192.168.30.201 192.168.30.254
ip dhcp pool LAN30
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 exit

end
write memory
```

### R2 ve R3 — Her iki cihazda ayrı ayrı

```cisco
enable
configure terminal
interface GigabitEthernet0/1
 ip helper-address 192.168.10.1
 exit
end
write memory
```

### PC0–PC5

Desktop → IP Configuration → FastEthernet0 bölümünde IPv4 için DHCP seçilir. Eski statik adres görünmeye devam ederse Static ve ardından DHCP seçilerek yeni istek başlatılır. IP adresi, maske ve ağ geçidi kontrol edilir.

## Doğrulama

R1 üzerinde `show ip ospf neighbor` çıktısında R2 ve R3 FULL durumundaydı. `show ip dhcp binding` çıktısında altı Automatic kaydı görüldü.

| Havuz | Kiralanan adresler | Kayıt sayısı |
|---|---|---:|
| LAN10 | 192.168.10.100 ve 192.168.10.101 | 2 |
| LAN20 | 192.168.20.100 ve 192.168.20.101 | 2 |
| LAN30 | 192.168.30.100 ve 192.168.30.101 | 2 |

PC0 (192.168.10.100) üzerinden ölçülen sonuçlar aşağıdadır.

| Komut | İlk deneme | Tekrar |
|---|---:|---:|
| `ping 192.168.20.100` | 3/4 | 4/4 |
| `ping 192.168.30.100` | 3/4 | 4/4 |

İlk paket kayıplarının nedeni ayrıca ölçülmedi. Dosya yeniden açıldığında OSPF komşuluklarının kurulmasını bekleyin. DHCP adresleri istek sırasına göre değişebilir. Testleri tekrarlarken hedef adresleri `ipconfig` ile doğrulayın.
