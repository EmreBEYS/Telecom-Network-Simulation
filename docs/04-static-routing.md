# Lab 04 — Static Routing

## 1. Overview

This laboratory demonstrates static routing between three geographically separated local area networks connected through a simulated telecommunications backbone.

The primary objective is to establish inter-network communication using manually configured routing tables and evaluate network behavior during link failures and service restoration.

## 2. Objectives

- Design a multi-router network topology.
- Configure IPv4 addressing and subnetting.
- Establish point-to-point WAN connections.
- Configure static routing.
- Verify routing tables.
- Perform end-to-end connectivity tests.
- Analyze packet paths using traceroute.
- Simulate a WAN link failure.
- Restore network connectivity.
- Recover configuration after an unexpected application crash.

## 3. Laboratory Environment

| Component | Specification |
|---|---|
| Simulator | Cisco Packet Tracer |
| Operating System | Windows |
| Routers | 3 × Cisco 2911 |
| Switches | 3 × Cisco 2960-24TT |
| End Devices | 6 × PC-PT |
| Routing Method | Static Routing |
| Network Protocol | IPv4 |
| Testing Protocol | ICMP |

## 4. Network Topology

```text
             TELECOMMUNICATION BACKBONE

       R1 ---------- R2 ---------- R3
       |             |             |
      SW1           SW2           SW3
     /   \         /   \         /   \
   PC0   PC1     PC2   PC3     PC4   PC5

    Region A      Region B      Region C
```

![Static Routing Topology](../screenshots/04-static-routing.png)

## 5. Network Addressing

| Network | Network Address | Prefix |
|---|---|---|
| Region A | 192.168.10.0 | /24 |
| Region B | 192.168.20.0 | /24 |
| Region C | 192.168.30.0 | /24 |
| R1–R2 WAN | 10.0.12.0 | /30 |
| R2–R3 WAN | 10.0.23.0 | /30 |

### 5.1 Router Interfaces

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1 | G0/1 | 10.0.12.1 | 255.255.255.252 |
| R2 | G0/0 | 192.168.20.1 | 255.255.255.0 |
| R2 | G0/1 | 10.0.12.2 | 255.255.255.252 |
| R2 | G0/2 | 10.0.23.1 | 255.255.255.252 |
| R3 | G0/0 | 192.168.30.1 | 255.255.255.0 |
| R3 | G0/1 | 10.0.23.2 | 255.255.255.252 |

### 5.2 End Device Configuration

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC4 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC5 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |

## 6. Router Configuration

### 6.1 R1 Configuration

```cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.12.1 255.255.255.252
no shutdown
exit

ip route 192.168.20.0 255.255.255.0 10.0.12.2
ip route 192.168.30.0 255.255.255.0 10.0.12.2

end
write memory
```

### 6.2 R2 Configuration

```cisco
enable
configure terminal
hostname R2

interface gigabitEthernet 0/0
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.12.2 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/2
ip address 10.0.23.1 255.255.255.252
no shutdown
exit

ip route 192.168.10.0 255.255.255.0 10.0.12.1
ip route 192.168.30.0 255.255.255.0 10.0.23.2

end
write memory
```

### 6.3 R3 Configuration

```cisco
enable
configure terminal
hostname R3

interface gigabitEthernet 0/0
ip address 192.168.30.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.23.2 255.255.255.252
no shutdown
exit

ip route 192.168.10.0 255.255.255.0 10.0.23.1
ip route 192.168.20.0 255.255.255.0 10.0.23.1

end
write memory
```

## 7. Routing Table Verification

The following commands were used to verify interface status and routing tables.

```cisco
show ip interface brief
show ip route
show running-config
```

All six static routes were successfully verified.

| Router | Destination Network | Next Hop | Result |
|---|---|---|---|
| R1 | 192.168.20.0/24 | 10.0.12.2 | PASS |
| R1 | 192.168.30.0/24 | 10.0.12.2 | PASS |
| R2 | 192.168.10.0/24 | 10.0.12.1 | PASS |
| R2 | 192.168.30.0/24 | 10.0.23.2 | PASS |
| R3 | 192.168.10.0/24 | 10.0.23.1 | PASS |
| R3 | 192.168.20.0/24 | 10.0.23.1 | PASS |

## 8. Connectivity Tests

| Test ID | Source | Destination | Result |
|---|---|---|---|
| T01 | PC0 | PC1 | PASS |
| T02 | PC0 | PC2 | PASS |
| T03 | PC0 | PC3 | PASS |
| T04 | PC0 | PC4 | PASS |
| T05 | PC0 | PC5 | PASS |
| T06 | PC1 | PC2 | PASS |
| T07 | PC1 | PC3 | PASS |
| T08 | PC1 | PC4 | PASS |
| T09 | PC1 | PC5 | PASS |
| T10 | PC2 | PC3 | PASS |
| T11 | PC2 | PC4 | PASS |
| T12 | PC2 | PC5 | PASS |
| T13 | PC3 | PC4 | PASS |
| T14 | PC3 | PC5 | PASS |
| T15 | PC4 | PC5 | PASS |

**Connectivity success rate: 15/15 — 100%**

## 9. Traceroute Analysis

The following command was executed from PC0:

```cmd
tracert 192.168.30.10
```

Expected logical forwarding path:

```text
PC0 → R1 → R2 → R3 → PC4
```

Expected Layer 3 hops:

```text
192.168.10.1
10.0.12.2
10.0.23.2
192.168.30.10
```

Result: PASS

## 10. WAN Failure Simulation

A controlled backbone failure was simulated by disabling the interface connecting R2 to R3.

```cisco
enable
configure terminal
interface gigabitEthernet 0/2
shutdown
end
```

### 10.1 Failure Test Results

| Source | Destination | Result |
|---|---|---|
| PC0 | PC1 | Reachable |
| PC0 | PC2 | Reachable |
| PC0 | PC3 | Reachable |
| PC0 | PC4 | Unreachable |
| PC0 | PC5 | Unreachable |

Region C became isolated from the remaining networks because no redundant routing path was available.

Communication between Regions A and B remained operational.

## 11. Network Restoration

The disabled interface was reactivated.

```cisco
enable
configure terminal
interface gigabitEthernet 0/2
no shutdown
end
write memory
```

Connectivity was verified again using ICMP and traceroute.

```cmd
ping 192.168.30.10
ping 192.168.30.11
tracert 192.168.30.10
```

Result: PASS

Network connectivity was successfully restored.

## 12. Technical Incident Report

### Incident 01 — Invalid Routing Command

**Problem:** Static routing commands returned an invalid input error.

**Root Cause:** The commands were executed on a Cisco 2960 Layer 2 switch instead of a Cisco 2911 router.

**Resolution:** The commands were executed on the appropriate router CLI.

**Status:** Resolved.

### Incident 02 — Unexpected Simulator Crash

**Problem:** Cisco Packet Tracer experienced an unexpected application crash during laboratory execution.

**Impact:**

- Previously configured router interfaces were retained.
- Static routing entries were missing from the recovered R1 configuration.
- End-to-end connectivity tests failed.
- End-device addressing required verification.

**Troubleshooting Commands:**

```cisco
show ip interface brief
show ip route
show startup-config
```

```cmd
ipconfig
ping
tracert
```

**Root Cause:** The simulation file had not been saved after recent configuration changes.

**Resolution:**

- Existing interface configurations were verified.
- Missing static routes were restored.
- End-device IP configurations were checked.
- Connectivity tests were repeated.
- The simulation was saved.

**Status:** Resolved.

### Preventive Measures

- Save router configurations using `write memory`.
- Save the Packet Tracer simulation using `Ctrl + S`.
- Save the simulation before executing failure scenarios.
- Maintain version-controlled simulation files using Git.

## 13. Technical Observations

- Static routing provides predictable forwarding behavior.
- Static routes require manual configuration and maintenance.
- The default administrative distance of static routes is 1.
- Network failures may invalidate routes that depend on an unavailable next hop.
- Remote routers may continue forwarding traffic toward an intermediate router that no longer has a valid route to the destination.
- A single-path backbone does not provide fault tolerance.
- Configuration persistence and simulation-file persistence are separate operations.

## 14. Final Results

| Validation | Result |
|---|---|
| Physical topology | PASS |
| Router interfaces | PASS |
| IP addressing | PASS |
| Static routes | 6/6 PASS |
| End-to-end connectivity | 15/15 PASS |
| Traceroute verification | PASS |
| WAN failure simulation | PASS |
| Network restoration | PASS |
| Configuration recovery | PASS |

## 15. Laboratory Files

- Simulation: [04-static-routing.pkt](../simulations/04-static-routing.pkt)
- Topology: [04-static-routing.png](../screenshots/04-static-routing.png)

## 16. Conclusion

This laboratory successfully demonstrated static routing across a multi-router telecommunications network.

All configured static routes and end-to-end connectivity tests were successfully validated. Controlled failure testing demonstrated the limitations of a single-path backbone, while restoration testing confirmed successful service recovery.

The unexpected simulator crash also provided practical experience in configuration verification, incident troubleshooting, and configuration recovery.

**Laboratory Status: COMPLETED**

**Completion Date: December 14, 2026**
