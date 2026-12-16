# Lab 06 — Tek alanlı OSPFv2

16 Aralık 2026 · Yunus Emre Kul · Cisco Packet Tracer 8.2.2

Lab 05’in üç Cisco 2911, üç 2960 ve altı bilgisayardan oluşan üçgen topolojisinde RIPv2 kaldırıldı. Üç yönlendirici de OSPF süreç 1 ve Area 0 kullanıyor. LAN portları pasif olduğundan bu ağlar duyurulurken bilgisayarlara OSPF Hello paketleri gönderilmiyor.

## Ölçüm sonuçları

R1 üzerinden PC4’e (192.168.30.10) ping ve traceroute uygulandı. Her aşamada rota tablosu kontrol edildi.

| Durum | Traceroute ile gözlenen yol | OSPF maliyeti | Ping |
|---|---|---:|---:|
| Normal | 10.0.13.2 → 192.168.30.10 | 2 | 5/5 |
| R1 G0/2 kapalı | 10.0.12.2 → 10.0.23.2 → 192.168.30.10 | 3 | 5/5 |
| R1 G0/2 tekrar açık | 10.0.13.2 → 192.168.30.10 | 2 | 5/5 |

İlk normal ping 4/5, tekrarı 5/5 sonuç verdi. Kesinti ve geri dönüş ölçümleri rota değiştikten sonra alındı. Simülasyon saati hızlandırıldığı için yakınsama süresi ölçülmedi. PC’den PC’ye ayrıca test yapılmadı.

Son durumda her yönlendiricide iki FULL komşuluk görüldü. R1’in 192.168.30.0/24 rotasındaki [110/2] ifadesinde 110 yönetim mesafesi, 2 toplam OSPF maliyetidir. Kesintide yalnızca maliyet değişerek 3 oldu ve sonraki atlama R2’ye geçti.

## Lab 05 adres planı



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


## Lab 05 kopyasından geçiş komutları

### R1

```cisco
enable
configure terminal
no router rip
router ospf 1
router-id 1.1.1.1
passive-interface GigabitEthernet0/0
network 192.168.10.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.13.0 0.0.0.3 area 0
end
write memory
```

### R2

```cisco
enable
configure terminal
no router rip
router ospf 1
router-id 2.2.2.2
passive-interface GigabitEthernet0/1
network 192.168.20.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0
end
write memory
```

### R3

```cisco
enable
configure terminal
no router rip
router ospf 1
router-id 3.3.3.3
passive-interface GigabitEthernet0/1
network 192.168.30.0 0.0.0.255 area 0
network 10.0.13.0 0.0.0.3 area 0
network 10.0.23.0 0.0.0.3 area 0
end
write memory
```


## Testi tekrarlama

R1 üzerinde ilk ölçümü al. Her komutun tamamlanmasını bekle.

```cisco
show ip ospf neighbor
show ip route ospf
ping 192.168.30.10
traceroute 192.168.30.10
```

R1–R3 hattını kapat. Rota R2’ye geçince ölçümleri tekrarla.

```cisco
configure terminal
interface GigabitEthernet0/2
shutdown
end
```

Hattı geri aç. 3.3.3.3 komşusu FULL olduğunda son ölçümü al ve doğrudan rotayı doğrula.

```cisco
configure terminal
interface GigabitEthernet0/2
no shutdown
end
show ip ospf neighbor
show ip route ospf
```
