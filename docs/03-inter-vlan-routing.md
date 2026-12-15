gi# Lab 03 — Inter-VLAN Routing

**Date:** 2026-12-11 | **Platform:** Cisco Packet Tracer | **Validation:** 16/16 scenarios passed (operator-reported)

## Objective
Extend Lab 02 VLAN segmentation with Layer 3 communication using Router-on-a-Stick and IEEE 802.1Q. Preserve separate broadcast domains while enabling IP routing between them.

## Topology
One Cisco 2911 router, two switches and six PCs. The active router uplink is G0/0 to Switch2 G0/1. The inter-switch trunk uses Fa0/5. VLANs 10, 20 and 30 are carried on the trunks. The second, inactive router link is not required for this design.

## Addressing
| VLAN | Role | Subnet | Gateway |
|---|---|---|---|
| 10 | Subscribers (ABONELER) | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Personnel (PERSONEL) | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Management (YONETIM) | 192.168.30.0/24 | 192.168.30.1 |

The tested hosts include 192.168.10.10, 192.168.20.10 and 192.168.30.10. Each host uses a /24 mask and its corresponding gateway.

## Configuration
Router:
```cisco
configure terminal
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
end
```
Both switches use Fa0/2, Fa0/3 and Fa0/4 as access ports for VLANs 10, 20 and 30 respectively. On the inter-switch trunk (Fa0/5) and active router-facing trunk (Switch2 G0/1), configure `switchport mode trunk` and `switchport trunk allowed vlan 10,20,30`. Apply commands only to the matching physical ports.

## Verification
```cisco
show ip interface brief
show ip route
show ip arp
```
On switches:
```cisco
show vlan brief
show interfaces trunk
show interfaces status
show mac address-table
```

| Test group | Passed | Total |
|---|---:|---:|
| Gateway reachability | 3 | 3 |
| Inter-VLAN, same switch | 3 | 3 |
| Cross-switch connectivity | 9 | 9 |
| Traceroute validation | 1 | 1 |
| Total | 16 | 16 |

The router reported successful 5/5 pings to the three tested .10 hosts after correcting VLAN assignments. Same-VLAN traffic is switched at Layer 2; cross-VLAN traffic is routed via the relevant subinterfaces. No default route is necessary for this isolated lab.

## Troubleshooting
See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for the initial failures, diagnostic commands and corrective actions.

## Persistence
Save each device configuration with `copy running-config startup-config` and save the Packet Tracer project. The intended lab filename is `03-inter-vlan-routing.pkt`.

## Limitations
This is a simulated network, not a production deployment. Inter-VLAN access is unrestricted; ACLs, redundancy and performance testing are outside this lab's scope. Test outcomes were reported during the lab session; the binary project was not independently inspected for this documentation.
