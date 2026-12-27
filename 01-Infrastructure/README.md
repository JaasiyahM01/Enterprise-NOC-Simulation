# Network Infrastructure

## Overview

This network was implemented to simulate a small enterprise environment supported by a centralized Network Operations Center (NOC) monitoring solution. The environment consists of two separate IPv4 subnets, Cisco routing and switching infrastructure, virtual production endpoints, and a dedicated Zabbix monitoring server.


### Technologies Used

- GNS3
- VMware Workstation Pro
- Cisco IOS
- Rocky Linux
- Zabbix
- Wireshark
- Windows
<br><br>
## Network Architecture

### Network Topology

The network is divided into a management network and a production network. RTR1 provides Layer 3 connectivity between the two subnets, while SW-PROD provides Layer 2 connectivity for production endpoints assigned to VLAN 10.

The GNS3 Cloud node integrates the emulated network with the VMware virtual environment, allowing the Zabbix server to communicate with monitored devices.

![Network Topology](01-captures/topology.png)

*Figure 1 — Enterprise network topology implemented in GNS3.*

### Device Roles

| Device | Function |
|---|---|
| RTR1 | Inter-subnet routing and default gateway |
| SW-MGMT | Management network switching |
| SW-PROD | Production network switching and VLAN segmentation |
| CLOUD-MGMT | Integration between GNS3 and VMware |
| Zabbix Server | Centralized network monitoring and data collection |
| PC1 | Production endpoint |
| PC2 | Production endpoint |
| Windows Host | Virtualization, network emulation, and monitoring administration |


### IP Addressing Scheme

| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| RTR1 | Fa0/0 | 192.168.50.1/24 | N/A |
| RTR1 | Fa0/1 | 192.168.2.1/24 | N/A |
| SW-PROD | VLAN 10 | 192.168.2.2/24 | 192.168.2.1 |
| Zabbix Server | eth0 | 192.168.50.10/24 | Static route via 192.168.50.1 |
| Windows Host | VMnet6 | 192.168.50.15 | N/A |
| PC1 | Ethernet0 | 192.168.2.50/24 | 192.168.2.1 |
| PC2 | Ethernet0 | 192.168.2.60/24 | 192.168.2.1 |


| Network | Subnet | Purpose |
|---|---|---|
| Management | 192.168.50.0/24 | Monitoring and infrastructure management |
| Production | 192.168.2.0/24 | Production device and endpoint connectivity |

<br><br>
## Virtual Network Implementation

### VMware Virtual Network

A dedicated host-only virtual network, VMnet6, was configured in VMware Workstation to establish communication between the Zabbix virtual machine and the GNS3 infrastructure.

DHCP was disabled to maintain consistent, manually assigned IPv4 addresses throughout the monitoring environment.

**Configuration:**

- Virtual network: VMnet6
- Network type: Host-only
- Subnet: 192.168.50.0/24
- Address assignment: Static

![VMware Virtual Network Configuration](01-captures/virtual-network.png)

*Figure 2 — VMware virtual network configuration for the management subnet.*

### Windows Virtual Network Adapter

The VMware VMnet6 virtual network adapter was assigned a static IPv4 address within the management subnet to provide the Windows host with a local interface to the host-only virtual network.

This configuration supports the integration of the VMware virtualization environment with the GNS3 network infrastructure through the Cloud node.

The `ipconfig` command was executed to verify the virtual adapter's IPv4 address and subnet mask.

![Windows Virtual Network Adapter](01-captures/windows-adapter.png)

*Figure 3 — Windows host virtual network adapter configuration.*

**Configuration Details:**

- Network adapter: VMware Network Adapter VMnet6
- IPv4 address: 192.168.50.15
- Subnet mask: 255.255.255.0
- Address assignment: Static
- Network type: Host-only

A default gateway was not assigned to the VMnet6 adapter to avoid interfering with the Windows host's existing internet connectivity.
<br><br>
## Network Device Implementation and Verification

### RTR1 — Router

RTR1 functions as the Layer 3 gateway between the management and production networks, enabling the Zabbix monitoring server to communicate with devices outside its local subnet.

The following Cisco IOS commands were executed to verify the router's interface configuration and routing table:

- `show ip interface brief`
- `show ip route`

![Router Configuration Verification](01-captures/device-verification-router.png)

*Figure 4 — Verification of router interface addressing, operational status, and directly connected routes.*

**Analysis of Results:**

- FastEthernet0/0 is assigned 192.168.50.1/24 and serves as the management network gateway.
- FastEthernet0/1 is assigned 192.168.2.1/24 and serves as the production network gateway.
- Both interfaces display an `up/up` status, confirming that the physical and data link layers are operational.
- Both subnets appear in the routing table as directly connected routes, identified by the route code `C`.
- No additional static or dynamic routes are required on RTR1 to route traffic between these two directly connected networks.

The interface status and routing table confirm that RTR1 is properly configured to route traffic between the Zabbix server and the production network.


### SW-PROD — Production Switch

SW-PROD provides Layer 2 connectivity between the production endpoints and RTR1. VLAN 10 (PRODUCTION) was configured to establish a dedicated broadcast domain for the production network.

The interfaces connecting the router and production endpoints were configured as static access ports assigned to VLAN 10. A switch virtual interface (SVI) was also configured to support remote management and SNMP monitoring.

The following Cisco IOS commands were executed to verify the switch configuration:

- `show ip interface brief`
- `show interfaces switchport`

![Switch Configuration Verification](01-captures/device-verification-switch.png)

*Figure 5 — Verification of switch interface status, switchport operating modes, and VLAN assignments.*

**Analysis of Results:**

- FastEthernet1/0, FastEthernet1/1, and FastEthernet1/2 display an `up/up` status, indicating operational physical and data link connectivity.
- FastEthernet0/0 and FastEthernet0/1 are administratively disabled because these routed interfaces are not required for the production switching infrastructure.
- The administrative and operational switchport modes display `static access`, confirming that the interfaces operate as access ports rather than trunks.
- Access VLAN 10 (PRODUCTION) identifies the broadcast domain associated with the configured access ports.
- Access port operation allows connected devices to exchange untagged Ethernet frames within the production VLAN.
- The management SVI (192.168.2.2/24) provides a Layer 3 address for remote management and SNMP polling by the Zabbix server.

This configuration enables Layer 2 communication between production endpoints within VLAN 10 and provides connectivity to their default gateway.

### Zabbix Monitoring Server

The Zabbix appliance was deployed in VMware Workstation and configured with a static IPv4 address within the management subnet.

A persistent static route was implemented to allow the monitoring server to reach production devices through RTR1.

**Network configuration:**

The Zabbix appliance was deployed in VMware Workstation and assigned a static IPv4 address within the management subnet.

A persistent static route was configured to allow the Zabbix server to reach devices on the production subnet through RTR1 without requiring a default gateway.

The following Linux commands were executed to verify the server's network configuration:

- `ip addr`
- `ip route`

![Zabbix Network Configuration](01-captures/device-verification-zabbix.png)

*Figure 6 — Zabbix server interface and routing table verification.*

**Analysis of Results:**

- Interface eth0 is operational and assigned an IPv4 address of 192.168.50.10/24.
- The management subnet (192.168.50.0/24) appears as a directly connected network.
- A static route to the production subnet (192.168.2.0/24) is present with 192.168.50.1 as the next-hop address.
- Traffic destined for the production subnet is directed through RTR1 using eth0.

This configuration allows the Zabbix server to communicate with devices across both subnets for centralized SNMP and ICMP monitoring.
<br><br>
## Network Connectivity Verification

ICMP connectivity testing was performed to establish a functional network baseline and validate communication between the monitoring server, network infrastructure, and production endpoints.

**Testing objectives:**

- Default gateway reachability
- Production endpoint connectivity
- Inter-subnet communication
- Monitoring server reachability to network devices

![Network Connectivity Verification](01-captures/connectivity-verification.png)

*Figure 7 — ICMP connectivity testing within the enterprise network.*

Successful connectivity tests confirmed that routed communication was possible between the management and production networks.
<br><br>
## Network Traffic Analysis — Wireshark

Packet captures were collected on the production uplink between RTR1 (FastEthernet0/1) and SW-PROD (FastEthernet1/0).

Wireshark was used to examine Layer 2 address resolution and Layer 3 communication, providing packet-level evidence of network functionality.

### ARP Resolution

**Display filter:** `arp`

ARP traffic was examined to verify the resolution of IPv4 addresses to MAC addresses within the production subnet.

The capture demonstrates broadcast ARP requests and corresponding unicast replies involving RTR1, SW-PROD, PC1, and PC2.

![ARP Resolution](01-captures/wireshark-arp.png)

*Figure 8 — ARP request and reply exchanges within the production network.*

**Observed results:**

| Device | IP Address | MAC Address |
|---|---|---|
| RTR1 | 192.168.2.1 | c0:01:4d:34:00:01 |
| SW-PROD | 192.168.2.2 | c0:02:42:a8:00:00 |
| PC1 | 192.168.2.50 | 00:50:79:66:68:00 |
| PC2 | 192.168.2.60 | 00:50:79:66:68:01 |

The observed replies confirm successful address resolution during the captured interval.

### ARP Header Analysis

An individual ARP request (Frame 179) was examined to identify the Ethernet and ARP header fields associated with address resolution.

The selected frame shows RTR1 broadcasting an ARP request to determine the MAC address associated with PC1.

![ARP Header Analysis](01-captures/wireshark-packet-analysis.png)

*Figure 9 — Detailed Ethernet II and ARP header analysis of Frame 179.*

**Packet analysis:**

| Field | Observed Value | Interpretation |
|---|---|---|
| Destination MAC | ff:ff:ff:ff:ff:ff | Ethernet broadcast |
| EtherType | 0x0806 | ARP |
| Hardware Type | Ethernet (1) | Ethernet addressing |
| Protocol Type | IPv4 (0x0800) | IPv4 address resolution |
| Opcode | Request (1) | ARP request |
| Sender IP | 192.168.2.1 | Production gateway |
| Sender MAC | c0:01:4d:34:00:01 | Router interface MAC |
| Target IP | 192.168.2.50 | PC1 |
| Target MAC | 00:00:00:00:00:00 | MAC address being resolved |

This analysis illustrates the relationship between Layer 2 Ethernet addressing and Layer 3 IPv4 addressing during local frame delivery.

### ICMP Traffic Analysis

**Display filter:**

`icmp && (ip.addr == 192.168.2.50 || ip.addr == 192.168.2.60)`

ICMP traffic was examined to validate communication between the Zabbix monitoring server and both production endpoints.

The capture demonstrates ICMP echo requests originating from the management subnet and corresponding echo replies originating from the production subnet.

![ICMP Traffic Analysis](01-captures/wireshark-icmp.png)

*Figure 10 — ICMP echo request and reply exchanges between Zabbix and production endpoints.*

**Observed results:**

- ICMP echo requests originating from 192.168.50.10.
- ICMP echo replies originating from PC1 and PC2.
- Matching ICMP request and reply identifiers.
- Successful routed communication between separate IPv4 subnets.

These exchanges provide packet-level evidence of the communication used to support ICMP-based availability, latency, and packet loss monitoring.
<br><br>
## Infrastructure Validation Summary

| Component | Validation Method |
|---|---|
| Virtual networking | VMware and Windows adapter configuration |
| IPv4 addressing | Device interface verification |
| VLAN configuration | Switch configuration verification |
| Inter-subnet routing | Routing table and connectivity testing |
| Layer 2 address resolution | Wireshark ARP analysis |
| Layer 3 communication | ICMP testing and packet analysis |
| Monitoring server connectivity | Network interface and route verification |

The implemented infrastructure provides the foundation for centralized network monitoring, performance analysis, and incident management using Zabbix.

---

### Lab Limitations

Intermittent ICMP packet loss was observed on simulated production endpoints. Successful connectivity was demonstrated during verification, although the underlying cause of intermittent packet loss remains under investigation.


## Next Phase

The next phase focuses on Zabbix monitoring implementation, including SNMP data collection, ICMP monitoring, performance metrics, alerting, and dashboard development.

