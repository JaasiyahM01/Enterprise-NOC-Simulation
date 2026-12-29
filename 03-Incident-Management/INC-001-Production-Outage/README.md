# Incident 01 — Production Network Outage

## Overview

This incident was simulated to evaluate the detection, investigation, and resolution of a network outage affecting multiple devices within the production subnet.

The production-facing interface on RTR1 was administratively disabled to simulate a configuration-related network outage resulting in the loss of connectivity between the management and production networks.

Zabbix was used to detect changes in device availability and network performance, while ICMP connectivity testing and Cisco IOS verification commands were used to isolate the source of the outage.

### Technologies Used

- Zabbix 7.0 LTS
- Cisco IOS
- SNMPv2c
- ICMP
- GNS3
- Rocky Linux
- VMware Workstation Pro

### Incident Details

| Parameter | Description |
|---|---|
| Incident ID | INC-001 |
| Incident Type | Network Connectivity Outage |
| Incident Classification | Simulated |
| Highest Detected Severity | High |
| Affected Network | Production — 192.168.2.0/24 |
| Affected Devices | SW-PROD, PC1, PC2 |
| Detection Method | SNMP and ICMP Monitoring |
| Root Cause | Administratively disabled router interface |
| Incident Status | Resolved |

<br><br>
## Incident Simulation

### Production Uplink Failure

RTR1 provides Layer 3 connectivity between the management and production networks through its FastEthernet0/0 and FastEthernet0/1 interfaces.

Prior to the incident, both interfaces displayed an `up/up` status, providing a routing path between the Zabbix server and the production network.

To simulate a production network outage, FastEthernet0/1 was administratively disabled using the following Cisco IOS commands:

- `configure terminal`
- `interface FastEthernet0/1`
- `shutdown`

![Production Uplink Failure](INC001-captures/01-initial-rtr-config.png)

*Figure 1 — Administrative shutdown of the production-facing interface on RTR1.*

**Analysis of Results:**

- FastEthernet0/0 remains operational, maintaining connectivity within the management subnet.
- FastEthernet0/1 transitions from an operational state to an administratively disabled state.
- Cisco IOS generates interface and line protocol state-change messages.
- The production network loses its Layer 3 connection to the management network.

This scenario represents a configuration-related outage that could occur as a result of an incorrect interface modification or an improperly executed maintenance procedure within an enterprise environment.
<br><br>
## Incident Detection

### Zabbix Monitoring Alerts

Following the interface shutdown, Zabbix detected changes in network availability through SNMP and ICMP monitoring.

The NOC dashboard was used to assess the affected devices, active problems, and changes in network performance.

![Network Outage Detection](INC001-captures/02-dashboard-failed.png)

*Figure 2 — NOC dashboard displaying production network unavailability and increased packet loss.*

**Analysis of Results:**

- The Infrastructure Availability widget displays one unavailable SNMP-monitored device.
- The Network Summary Alert widget displays three active High-severity problems.
- PC1 and PC2 report a Down status through their ICMP monitoring items.
- The packet loss graph displays an increase from 0% to 100% for affected devices.
- Production uplink traffic measurements stop appearing following the interface shutdown.
- The Zabbix monitoring agent remains available.

The simultaneous loss of connectivity to multiple production devices indicates a potential issue with shared network infrastructure rather than isolated endpoint failures.

### Incident Impact Assessment

| Device | Observed Status | Impact |
|---|---|---|
| RTR1 | Management interface reachable | Production-facing interface unavailable |
| SW-PROD | Unavailable from Zabbix | Remote monitoring interrupted |
| PC1 | Unreachable from Zabbix | Inter-subnet connectivity interrupted |
| PC2 | Unreachable from Zabbix | Inter-subnet connectivity interrupted |
| Zabbix Server | Available | Monitoring platform remains operational |

The outage affects communication between the management and production networks. Local Layer 2 communication between production endpoints may remain functional because the failure occurs at the production network's Layer 3 gateway.
<br><br>
## Incident Investigation and Troubleshooting

### Network Connectivity Verification

ICMP connectivity testing was performed from the Zabbix server to determine the extent of the outage and identify where network communication was being interrupted.

The following commands were executed:

- `ping -c 4 192.168.50.1`
- `ping -c 4 192.168.2.1`
- `ping -c 4 192.168.2.50`
- `ping -c 4 192.168.2.60`

![Failed Network Connectivity](INC001-captures/03-failed-connectivity.png)

*Figure 3 — ICMP connectivity testing from the Zabbix server during the production network outage.*

**Analysis of Results:**

| Destination | IP Address | Packets Sent | Packets Received | Packet Loss |
|---|---|---|---|---|
| RTR1 — Management Interface | 192.168.50.1 | 4 | 4 | 0% |
| RTR1 — Production Interface | 192.168.2.1 | 4 | 0 | 100% |
| PC1 | 192.168.2.50 | 4 | 0 | 100% |
| PC2 | 192.168.2.60 | 4 | 0 | 100% |

- The management-facing interface on RTR1 remains reachable from the Zabbix server.
- Connectivity to the production-facing interface and both production endpoints fails.
- ICMP Destination Host Unreachable messages are returned by RTR1 at 192.168.50.1.
- All tested production destinations report 100% packet loss.

Successful communication with the management-facing interface confirms that connectivity between the Zabbix server and RTR1 remains functional.

The ICMP error messages returned by RTR1 indicate that the router is unable to deliver traffic to the production network, narrowing the investigation to its production-facing interface and routing table.

### Router Interface and Routing Verification

Following the connectivity tests, RTR1 was investigated to determine whether the outage was related to interface availability or routing.

The following Cisco IOS commands were executed:

- `show ip interface brief`
- `show interfaces FastEthernet0/1`
- `show ip route`

![Router Troubleshooting](INC001-captures/04-troubleshooting-router.png)

*Figure 4 — Verification of router interface status, interface statistics, and routing table during the outage.*

**Analysis of Results:**

- FastEthernet0/0 displays an `up/up` status.
- FastEthernet0/1 displays an `administratively down/down` status.
- The detailed interface output confirms that FastEthernet0/1 is administratively disabled.
- The interface retains its configured IP address of 192.168.2.1/24.
- No input errors, CRC errors, or total output drops are recorded in the displayed interface counters.
- The routing table contains the directly connected management network, 192.168.50.0/24.
- The directly connected route to the production network, 192.168.2.0/24, is no longer present.

Although the production-facing interface retains its IP configuration, its administratively disabled state prevents the associated connected route from remaining installed in the routing table.

Without an available route to the production subnet, RTR1 is unable to forward traffic from the management network to production devices.
<br><br>
## Root Cause Analysis

The outage was isolated to the administrative shutdown of FastEthernet0/1 on RTR1.

Disabling the interface caused the associated directly connected route to be removed from the routing table, interrupting Layer 3 communication between the management and production networks.

| Component | Identified Condition |
|---|---|
| Affected Device | RTR1 |
| Affected Interface | FastEthernet0/1 |
| Interface Status | Administratively down |
| Line Protocol Status | Down |
| Associated Network | 192.168.2.0/24 |
| Routing Impact | Removal of directly connected production route |
| Monitoring Impact | Loss of SNMP and ICMP connectivity to downstream devices |
| Root Cause Classification | Interface configuration issue |

The interface status, routing table, and ICMP connectivity results confirm that the outage originated at RTR1 rather than at the individual production endpoints.
<br><br>
## Incident Resolution

### Corrective Action

FastEthernet0/1 was re-enabled to restore the Layer 3 connection between the management and production networks.

The following Cisco IOS commands were used to restore interface operation:

- `configure terminal`
- `interface FastEthernet0/1`
- `no shutdown`
- `end`

Re-enabling the interface allows the associated directly connected route to be reinstalled in the routing table once the interface and line protocol become operational.

No changes to endpoint IP addressing, VLAN configuration, or the Zabbix monitoring configuration were required to address the identified root cause.

### Post-Resolution Connectivity Verification

Following the corrective action, ICMP connectivity testing was repeated from the Zabbix server to verify that communication with the production network had been restored.

The following commands were executed:

- `ping 192.168.2.1`
- `ping -c 4 192.168.2.50`
- `ping 192.168.2.60`

![Restored Network Connectivity](INC001-captures/05-resolved-connectivity.png)

*Figure 5 — Successful ICMP connectivity testing following restoration of the production-facing interface.*

**Analysis of Results:**

| Destination | IP Address | Packets Sent | Packets Received | Packet Loss |
|---|---|---|---|---|
| RTR1 — Production Interface | 192.168.2.1 | 7 | 7 | 0% |
| PC1 | 192.168.2.50 | 4 | 4 | 0% |
| PC2 | 192.168.2.60 | 7 | 7 | 0% |

- The production-facing interface on RTR1 is reachable from the Zabbix server.
- Both production endpoints respond successfully to ICMP requests.
- All tested destinations report 0% packet loss during recovery testing.
- PC2 initially reports elevated response times before returning to lower latency values.

The successful connectivity tests confirm that Layer 3 communication between the management and production networks has been restored during the verification period.
<br><br>
## Monitoring Recovery Verification

### Zabbix Problem Resolution

Following the restoration of network connectivity, the Problems section of Zabbix was reviewed to verify that the monitoring platform detected the recovery of affected devices and the production-facing interface.

![Resolved Network Problems](INC001-captures/06-problems-resolved.png)

*Figure 6 — Zabbix problem records displaying resolved interface and device availability alerts.*

**Recorded Problem Events:**

| Host | Detected Problem | Severity | Duration | Status |
|---|---|---|---|---|
| RTR1 | FastEthernet0/1 link down | Average | 13m | Resolved |
| SW-PROD | Unavailable by ICMP ping | High | 10m | Resolved |
| PC1 | Unavailable by ICMP ping | High | 10m | Resolved |
| PC2 | Unavailable by ICMP ping | High | 10m 59s | Resolved |

**Analysis of Results:**

- Zabbix recorded the production-facing interface failure on RTR1.
- Additional availability alerts were generated for SW-PROD, PC1, and PC2.
- The interface failure was recorded before the downstream device availability alerts.
- All four displayed problem events contain recovery timestamps and a Resolved status.
- Differences in recorded problem durations reflect the timing of monitoring checks and trigger evaluation.

The recorded events demonstrate how a single infrastructure failure can generate multiple related monitoring alerts.

Reviewing the sequence of detected problems alongside the network topology allows the underlying infrastructure issue to be distinguished from its downstream symptoms.

### NOC Dashboard Recovery

The centralized NOC dashboard was reviewed to evaluate device availability, active problems, and network performance following the corrective action.

![Recovered NOC Dashboard](INC001-captures/07-dashboard-resolved.png)

*Figure 7 — NOC dashboard displaying restored device availability and recovery of ICMP connectivity.*

**Analysis of Results:**

- Both SNMP-monitored network devices display an available status.
- The Zabbix monitoring agent remains available.
- PC1 and PC2 report an Up status.
- The Network Summary Alert widget displays zero active problems across all severity levels.
- The packet loss graph displays a transition from 100% to 0% for affected devices.
- ICMP response time measurements resume following restoration of connectivity.

The dashboard confirms recovery of monitored device availability and ICMP connectivity during the displayed monitoring interval.
<br><br>
## Incident Summary

The simulated production network outage was successfully detected through SNMP and ICMP monitoring within Zabbix.

Connectivity testing and Cisco IOS verification commands were used to isolate the outage to an administratively disabled interface on RTR1. Investigation of the routing table established the relationship between interface availability and the removal of the directly connected production route.

Network connectivity was restored by re-enabling the affected interface. Recovery was verified through successful ICMP testing, resolved Zabbix problem events, and restored device availability within the NOC dashboard.

### Preventive Measures

- Verify interface status and routing tables before and after configuration changes.
- Document interface modifications through established change management procedures.
- Maintain monitoring of critical uplinks and downstream device availability.
- Correlate related monitoring alerts to identify shared points of failure.
- Perform post-change connectivity and monitoring verification before closing an incident.

This incident demonstrates the use of centralized monitoring, structured troubleshooting, root cause analysis, and recovery verification to investigate and resolve a configuration-related network outage.
