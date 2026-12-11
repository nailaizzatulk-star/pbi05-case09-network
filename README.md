# University Executive Dashboard and Business Intelligence Network (Case 09)

**Computer Networks Final Project, Group PBI05**

A Cisco Packet Tracer 9 design and implementation of the network that carries operational data to a university executive dashboard, while keeping the Data Warehouse and the IT management network out of reach of ordinary users.

## Overview

University leaders need timely, consistent figures, but consolidating academic, finance, and HR data into one BI environment concentrates the university's most sensitive data in a single target. This project builds one controlled path from operational data to executive decisions:

```
Source Systems -> Data Warehouse -> BI / Dashboard Server -> Executive Dashboard
```

The design answers two business goals:

- **Availability:** executives reach the dashboard reliably, with an automatic backup path between the two core switches.
- **Protection:** no user VLAN can reach the Data Warehouse or the Management VLAN. Only the BI server and the DBA can reach the warehouse.

## Repository contents

| File | Description |
|---|---|
| `FINAL-PBI05_Case09_Executive_BI_Network.pkt` | Packet Tracer 9 project with the final device configurations saved |
| `README.md` | This file |

## Network at a glance

### VLANs and addressing

| VLAN | Name | Network | Gateway | Notes |
|---|---|---|---|---|
| 10 | Executive | 10.9.10.0/24 | 10.9.10.1 (CORE-1) | DHCP |
| 20 | Analyst | 10.9.20.0/24 | 10.9.20.1 (CORE-1) | DHCP |
| 30 | Operational Staff | 10.9.30.0/24 | 10.9.30.1 (CORE-1) | DHCP |
| 40 | Application | 10.9.40.0/27 | 10.9.40.1 (CORE-2) | Dashboard and BI server, 10.9.40.10 |
| 50 | Data Warehouse | 10.9.50.0/27 | 10.9.50.1 (CORE-2) | Warehouse server, 10.9.50.10 |
| 60 | Source Systems | 10.9.60.0/27 | 10.9.60.1 (CORE-2) | Source server, 10.9.60.10 |
| 70 | Shared Services | 10.9.70.0/27 | 10.9.70.1 (CORE-2) | DNS and DHCP server, 10.9.70.10 |
| 99 | Management | 10.9.99.0/27 | 10.9.99.1 (CORE-2) | Admin PC, DBA PC, Syslog server (MGMT-SRV, 10.9.99.10), switch management |

The VLAN ID is the third octet of the network address (10.9.`<VLAN>`.0).

### Devices

| Device | Role |
|---|---|
| CORE-1 (3560-24PS) | Layer 3 gateway for user VLANs 10, 20, 30; user ACLs applied inbound |
| CORE-2 (3560-24PS) | Layer 3 gateway for server and management VLANs 40, 50, 60, 70, 99; protection ACLs applied outbound |
| SW-USER (2960-24TT) | Access switch for the three user PCs |
| SW-SRV (2960-24TT) | Access switch for the servers and the management hosts |
| APP-BI-SRV, WH-SRV, SRC-SRV, DNS-DHCP-SRV, MGMT-SRV | Dashboard and BI, Data Warehouse, source systems, DNS and DHCP, Syslog |
| EXEC-PC, ANALYST-PC, OPS-PC | User clients (DHCP) |
| ADMIN-PC (10.9.99.11), DBA-PC (10.9.99.12) | Administrator clients in the Management VLAN |

### Routing

- OSPF process 1, single area 0, with passive interfaces except the two core links.
- **Link P** (10.9.250.0/30, OSPF cost 10) is the primary path, **Link B** (10.9.250.4/30, cost 100) is the backup.
- Loopbacks: CORE-1 10.9.255.1, CORE-2 10.9.255.2.

### Security

- Allow-list ACLs at two enforcement points:
  - Inbound on the user VLAN interfaces of CORE-1: `ACL-EXEC-IN`, `ACL-ANALYST-IN`, `ACL-OPS-IN`.
  - Outbound on the server and management VLAN interfaces of CORE-2: `ACL-WH-OUT`, `ACL-SRC-OUT`, `ACL-MGMT-OUT`.
- SSH only on the network devices, restricted to the Management subnet 10.9.99.0/27 (`VTY-MGMT`). The administrator account is `netadmin`. The password is given in the lab module and is intentionally not stored in this repository.

### Services

- DHCP with relay (`ip helper-address 10.9.70.10`) for the three user VLANs.
- DNS names `dashboard.univ.local` and `bi.univ.local`, both resolving to 10.9.40.10.
- Syslog (UDP 514) from CORE-1, CORE-2, SW-USER, and SW-SRV to MGMT-SRV.

## How to open the project

1. Install **Cisco Packet Tracer 9**.
2. Open `PBI05_Case09_Network.pkt` with **File > Open**.
3. Wait until the link lights turn green and OSPF converges.
4. If a user PC shows an address starting with 169.254, open **Desktop > IP Configuration** and select DHCP again.

## Quick verification

| Check | Where | Expected result |
|---|---|---|
| Executive reaches the dashboard | EXEC-PC > Web Browser > `http://dashboard.univ.local` | Dashboard page loads |
| Analyst reaches the BI portal | ANALYST-PC > Web Browser > `http://bi.univ.local` | BI page loads |
| Users cannot reach the warehouse | EXEC-PC > Command Prompt > `ping 10.9.50.10` | "Destination host unreachable" from 10.9.10.1 |
| DBA can reach the warehouse | DBA-PC > Command Prompt > `ping 10.9.50.10` | Replies |
| Backup path exists | CORE-1 > `show ip ospf neighbor` | Neighbor 10.9.255.2 FULL on Gi0/1 and Gi0/2 |
| ACL counters | CORE-1 > `show access-lists` | Deny lines show match counts after blocked attempts |
| Syslog | MGMT-SRV > Services > SYSLOG | Messages from the four network devices after `configure terminal` then `end` |
| Failover | EXEC-PC `ping -t 10.9.40.10`; CORE-1 `interface gigabitEthernet 0/1`, `shutdown`; then `show ip route 10.9.40.0` | Route moves to next hop 10.9.250.6 (metric 101); restore with `no shutdown` |

## Results

| Priority | Total | Passed | Comment |
|---|---|---|---|
| MUST | 11 | 11 | All mandatory requirements passed |
| SHOULD | 3 | 3 | Backup path, server traffic kept off user paths, room to grow |
| MAY | 2 | 1 | Syslog implemented; AAA not implemented |

- **Failure scenario:** with Link P shut down during a continuous ping to the dashboard server, 1 of 46 packets was lost. OSPF moved the route to 10.9.40.0/27 from Link P (next hop 10.9.250.2, metric 11) to Link B (next hop 10.9.250.6, metric 101). After the link was restored, both OSPF neighbors returned to FULL and the route went back to Link P.
- **Decision:** accepted for the lab scope.

## Limitations

- HTTP and ICMP stand in for database, BI, and ETL traffic, so the tests prove reachability and access control, not database or ETL behavior.
- Real load and real database protocols were not tested, and only one failure scenario was tested.
- Each core switch, the BI server, the DNS and DHCP server, and the Syslog server is a single point of failure. There is no gateway redundancy.
- AAA is not implemented. The administrator account is local.
- Syslog timestamps come from unsynchronized device clocks (no NTP).
- ACLs are stateless.

## Team

| Name | Student ID |
|---|---|
| Naila Izzatul Kamilah | 2510512101 |
| Edwardus Jonathan Immanuel | 2510512113 |
| Hafiz Muhammad Shahzaib | 2510512901 |
| Zaidan Rasyid Prihantoro | 2510512088 |
