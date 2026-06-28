# CCNA-Day-14-Single-Area-OSPF-Area-0


## Overview

Today I learned my first dynamic routing protocol: **OSPF (Open Shortest Path First)**.

Unlike Static Routing, where every route must be configured manually, OSPF allows routers to exchange routing information automatically. This makes enterprise networks easier to manage and more scalable.

This lab focused on configuring **Single Area OSPF (Area 0)** between two routers and verifying that routes were learned dynamically.

---

# Lab Objectives

After completing this lab, I was able to:

- Understand Dynamic Routing
- Configure Single Area OSPF
- Configure OSPF Area 0
- Advertise Networks
- Verify OSPF Neighbor Relationships
- Verify OSPF Routes
- Troubleshoot Basic OSPF Problems

---

# Network Topology

```text
PC1 ---- SW1 ---- R1 ========= R2 ---- SW2 ---- PC2
```

---

# Physical Connections

| Device | Interface | Connected To |
|---------|-----------|--------------|
| PC1 | Fa0 | SW1 Fa0/1 |
| SW1 | Fa0/24 | R1 G0/0 |
| R1 | G0/1 | R2 G0/1 |
| R2 | G0/0 | SW2 Fa0/24 |
| SW2 | Fa0/1 | PC2 Fa0 |

---

# IP Addressing

## LAN 1

| Device | Interface | IP Address |
|---------|-----------|------------|
| PC1 | Fa0 | 192.168.1.10/24 |
| R1 | G0/0 | 192.168.1.1/24 |

Default Gateway

```
192.168.1.1
```

---

## Router Link

| Device | Interface | IP Address |
|---------|-----------|------------|
| R1 | G0/1 | 10.10.10.1/30 |
| R2 | G0/1 | 10.10.10.2/30 |

---

## LAN 2

| Device | Interface | IP Address |
|---------|-----------|------------|
| PC2 | Fa0 | 192.168.2.10/24 |
| R2 | G0/0 | 192.168.2.1/24 |

Default Gateway

```
192.168.2.1
```

---

# R1 Configuration

```bash
enable
configure terminal

interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown

interface g0/1
 ip address 10.10.10.1 255.255.255.252
 no shutdown

router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.10.10.0 0.0.0.3 area 0
```

---

# R2 Configuration

```bash
enable
configure terminal

interface g0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown

interface g0/1
 ip address 10.10.10.2 255.255.255.252
 no shutdown

router ospf 1
 network 192.168.2.0 0.0.0.255 area 0
 network 10.10.10.0 0.0.0.3 area 0
```

---

# Verification Commands

View OSPF Neighbor

```bash
show ip ospf neighbor
```

View Routing Table

```bash
show ip route
```

View OSPF Interfaces

```bash
show ip ospf interface brief
```

View OSPF Configuration

```bash
show ip protocols
```

Test Connectivity

```bash
ping 192.168.2.10
```

---

# Key Concepts Learned

## Dynamic Routing

Routers automatically exchange routing information instead of configuring every route manually.

---

## OSPF Process ID

```bash
router ospf 1
```

The Process ID is locally significant and does not need to match between routers.

---

## Area 0

Area 0 is the backbone area of OSPF.

For CCNA, most OSPF labs use Area 0.

---

## Wildcard Mask

OSPF uses wildcard masks instead of subnet masks.

Examples:

| Subnet Mask | Wildcard Mask |
|-------------|---------------|
| 255.255.255.0 | 0.0.0.255 |
| 255.255.255.252 | 0.0.0.3 |

A wildcard mask is calculated by subtracting each subnet mask octet from 255.

---

## OSPF Route

Routes learned through OSPF appear with the letter:

```
O
```

Example:

```
O 192.168.2.0/24
```

---

# Troubleshooting Practice

- Configure the wrong wildcard mask.
- Configure different OSPF areas on each router.
- Shutdown the router-to-router interface.
- Forget to configure OSPF on one router.
- Verify neighbor status after fixing the problems.

---

# Skills Learned

- Dynamic Routing
- OSPF Configuration
- Area 0
- OSPF Network Statements
- Wildcard Masks
- OSPF Neighbor Verification
- OSPF Route Verification
- Basic OSPF Troubleshooting

---

# Conclusion

This lab marked my transition from Static Routing to Dynamic Routing.

I learned how OSPF automatically exchanges routing information between routers, reducing manual configuration and making enterprise networks more efficient. I also gained a clear understanding of wildcard masks and how OSPF uses them to identify participating interfaces.

---

# Author

**Muhammad Kausar**

CCNA Enterprise Networking Lab Series
