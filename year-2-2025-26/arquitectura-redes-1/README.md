<img src="https://capsule-render.vercel.app/api?type=waving&color=1BA0D7&height=160&section=header&text=arquitectura-redes-1&fontSize=28&fontColor=FFFFFF&fontAlignY=40&desc=Arquitectura%20de%20Redes%20I%20%7C%20UAH%202025-26&descAlignY=60&descColor=9FE1CB" width="100%"/>

<div align="center">

![Cisco](https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-378add?style=for-the-badge)
![UAH](https://img.shields.io/badge/UAH-GII-085041?style=for-the-badge)
![Status](https://img.shields.io/badge/Completed-888780?style=for-the-badge)

</div>

---

## About

**Asignatura:** Arquitectura de Redes I · UAH GII · Curso 2025-26

Fundamentals of computer networks: layered architecture, TCP/IP protocol suite, addressing, routing and LAN design. Practical work with Cisco IOS on Packet Tracer and physical equipment.

---

## Topics covered

| Topic | Content |
|-------|---------|
| OSI and TCP/IP models | Layers, encapsulation, PDUs |
| IP addressing | IPv4, subnetting, VLSM, CIDR |
| Routing | Static routing, default routes, routing tables |
| Switching | VLANs, trunking, STP basics |
| Transport layer | TCP vs UDP, ports, connection establishment |
| Application layer | DNS, DHCP, HTTP, FTP basics |
| Cisco IOS | Router and switch configuration commands |

---

## Practices

| # | Name | Description |
|---|------|-------------|
| P1 | Network fundamentals | OSI model analysis and protocol identification |
| P2 | IP addressing and subnetting | VLSM design for enterprise network |
| P3 | Static routing | Multi-router topology configuration |
| P4 | VLANs and trunking | Inter-VLAN routing with Cisco IOS |

---

## Useful Cisco IOS commands

```bash
# Basic configuration
Router> enable
Router# configure terminal
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown

# Static routing
Router(config)# ip route 10.0.0.0 255.255.255.0 192.168.1.2

# Show commands
Router# show ip route
Router# show interfaces
Router# show running-config
```

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=1BA0D7&height=100&section=footer" width="100%"/>

*Arquitectura de Redes I · UAH GII · 2025-26*
</div>
