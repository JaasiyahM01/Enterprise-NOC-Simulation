# Monitoring and Baseline

## Overview

Following the implementation and verification of the network infrastructure, Zabbix was deployed to provide centralized visibility into network availability, device health, interface performance, and production endpoint connectivity.

SNMP and ICMP monitoring were implemented to collect performance data across the management and production networks. The collected metrics were used to develop a centralized NOC dashboard and establish initial performance reference values for incident identification and analysis.

### Technologies Used

- Zabbix 7.0 LTS
- Cisco IOS
- SNMPv2c
- ICMP
- Rocky Linux
- GNS3
- VMware Workstation Pro
<br><br>
## SNMP Implementation and Verification

### SNMP Configuration

SNMPv2c was configured on RTR1 and SW-PROD to allow the Zabbix server to retrieve device health, resource utilization, and interface statistics.

A read-only SNMP community was configured to allow the monitoring server to retrieve device information without granting permission to modify device configurations.

Standard access control list 10 was applied to the SNMP community to restrict access to the Zabbix server at 192.168.50.10.

Device contact and location information were also configured to simulate infrastructure identification within an enterprise environment.

**Configuration Details:**

| Parameter | Configuration |
|---|---|
| SNMP Version | SNMPv2c |
| Access Permission | Read-only (RO) |
| Authorized Source | 192.168.50.10 |
| Access Control List | ACL 10 |
| Transport Protocol | UDP |
| Destination Port | 161 |
| Device Location | Enterprise-HQ |
| Device Contact | NOC-Team |

### SNMP Verification

The following Cisco IOS commands were executed on RTR1 to verify the SNMP configuration, access restrictions, and packet statistics:

- `show running-config | include snmp`
- `show access-lists 10`
- `show snmp`

![SNMP Configuration and Verification](02-captures/rtr-snmp.png)

*Figure 1 — Verification of SNMP configuration, access control, and packet statistics on RTR1.*

**Analysis of Results:**

- The SNMP community is configured with read-only permissions, restricting monitoring access to information retrieval.
- ACL 10 permits SNMP access from the Zabbix server at 192.168.50.10.
- The access control list displays 1,480 matches, indicating traffic matching the permitted source address.
- A total of 740 incoming and 740 outgoing SNMP packets were recorded.
- The router recorded 139 Get-request PDUs and 740 Response PDUs.
- No SNMP version, community, encoding, or general errors were recorded in the displayed counters.
- No Set-request PDUs or altered variables were recorded.

The SNMP configuration and packet statistics confirm that RTR1 is receiving and responding to monitoring requests from the Zabbix server. The same configuration approach was implemented on SW-PROD.

SNMPv2c was used within the isolated lab environment. SNMPv3 would be preferred in a production environment due to its support for authentication and encryption.
<br><br>
## Host Registration and Template Assignment

### Monitored Hosts

The enterprise router, production switch, and production endpoints were registered as monitored hosts within Zabbix.

Monitoring templates were assigned according to device functionality and the type of performance data required. The Cisco IOS by SNMP template was applied to RTR1 and SW-PROD, while the ICMP Ping template was applied to PC1 and PC2.

The Zabbix server was also monitored to provide visibility into the health of the monitoring platform itself.

| Host | Monitoring Address | Monitoring Method | Assigned Template |
|---|---|---|---|
| RTR1 | 192.168.50.1 | SNMP and ICMP | Cisco IOS by SNMP |
| SW-PROD | 192.168.2.2 | SNMP and ICMP | Cisco IOS by SNMP |
| PC1 | 192.168.2.50 | ICMP | ICMP Ping |
| PC2 | 192.168.2.60 | ICMP | ICMP Ping |
| Zabbix Server | 127.0.0.1 | Zabbix Agent | Linux by Zabbix agent, Zabbix server health |

![Monitored Hosts](02-captures/monitored-hosts.png)

*Figure 2 — Registered hosts, monitoring interfaces, assigned templates, and availability status within Zabbix.*

**Analysis of Results:**

- All five monitored hosts display an enabled status.
- RTR1 and SW-PROD are configured with SNMP interfaces using UDP port 161.
- Both network devices display green SNMP availability indicators, confirming successful SNMP communication.
- The Zabbix server displays a green agent availability indicator, confirming communication with its local monitoring agent.
- PC1 and PC2 display gray Zabbix agent availability indicators because their monitoring is performed through ICMP simple checks rather than agent-based data collection.

Template assignment allows monitoring items, triggers, and discovery rules to be inherited according to the monitoring requirements of each device.
<br><br>
## ICMP Monitoring Implementation

### Production Endpoint Monitoring

ICMP monitoring was implemented to evaluate production endpoint reachability, packet loss, and response time from the Zabbix server.

The ICMP Ping template allows these metrics to be collected without requiring a monitoring agent or SNMP configuration on the production endpoints.

**Monitoring Items:**

| Item | Item Key | Function |
|---|---|---|
| ICMP Ping | `icmpping` | Determines host reachability |
| ICMP Loss | `icmppingloss` | Measures the percentage of unanswered ICMP requests |
| ICMP Response Time | `icmppingsec` | Measures ICMP round-trip response time |

![ICMP Monitoring Items](02-captures/icmp-items.png)

*Figure 3 — ICMP monitoring items and data collection parameters configured for PC1.*

**Configuration Details:**

- Item type: Simple check
- Update interval: 1 minute
- History retention: 31 days
- Trend retention: 365 days
- Item status: Enabled

**Analysis of Results:**

- All three ICMP monitoring items are enabled and inherited from the ICMP Ping template.
- The one-minute update interval allows Zabbix to periodically evaluate endpoint connectivity and performance.
- History retention supports the analysis of individual collected values.
- Trend retention supports longer-term performance analysis through aggregated historical data.
- Each monitoring item is associated with a trigger used to identify abnormal network conditions.

The same template was applied to PC2 to maintain consistent availability and performance monitoring across both production endpoints.
<br><br>
## Network Performance Data Collection

### SNMP and ICMP Performance Metrics

Following host registration and template assignment, the Latest data section of Zabbix was used to verify the collection of performance metrics from RTR1 and SW-PROD.

SNMP provides visibility into device resources and interface statistics, while ICMP provides visibility into network reachability, packet loss, and response times.

| Metric | Monitoring Method | Purpose |
|---|---|---|
| CPU Utilization | SNMP | Monitors processor utilization |
| Memory Utilization | SNMP | Monitors device memory consumption |
| Interface Throughput | SNMP | Measures inbound and outbound traffic rates |
| Interface Operational Status | SNMP | Identifies changes in interface availability |
| Interface Duplex Status | SNMP | Identifies interface duplex operation |
| Interface Errors and Discards | SNMP | Identifies interface-level transmission and packet handling issues |
| Device Reachability | ICMP | Determines whether a device is reachable |
| Packet Loss | ICMP | Identifies unsuccessful ICMP delivery |
| Response Time | ICMP | Measures network latency |

### Data Collection Verification

![Network Performance Data](02-captures/latest-data.png)

*Figure 4 — Collected SNMP and ICMP performance metrics for RTR1 and SW-PROD.*

**Analysis of Results:**

- RTR1 and SW-PROD report CPU utilization values of 19% and 15%, respectively.
- I/O memory statistics are available for both network devices, including free memory, used memory, and memory utilization.
- Both devices report an ICMP reachability status of `Up (1)` and 0% packet loss in their latest measurements.
- RTR1 reports an ICMP response time of 7.67 ms, while SW-PROD reports a response time of 41.67 ms.
- Inbound and outbound traffic rates are being collected from the management-facing interface on RTR1.
- FastEthernet0/0 reports a duplex status of `fullDuplex (3)` and an operational status of `up (1)`.

The populated item values and recent polling timestamps confirm that Zabbix is actively collecting SNMP and ICMP performance data from both network devices.
<br><br>
## Centralized NOC Dashboard

### Dashboard Implementation

A custom NOC dashboard was developed to consolidate infrastructure availability, network performance, resource utilization, and incident information into a single monitoring interface.

The dashboard was organized to prioritize device availability and active problems, followed by historical performance graphs used to evaluate network behavior.

![Enterprise NOC Dashboard](02-captures/zabbix-dashboard.png)

*Figure 5 — Centralized NOC dashboard displaying infrastructure availability, network performance, resource utilization, and incident status.*

### Dashboard Components

| Widget | Function |
|---|---|
| Infrastructure Availability | Displays SNMP and agent interface availability |
| Network Summary Alert | Categorizes detected problems by severity |
| Network Incidents | Displays detected problems for investigation |
| PC1 | Displays ICMP reachability status for PC1 |
| PC2 | Displays ICMP reachability status for PC2 |
| Network Packet Loss | Displays packet loss trends across monitored network devices and endpoints |
| Network Latency | Displays ICMP response time trends |
| Production Uplink Traffic | Displays inbound and outbound traffic on RTR1 FastEthernet0/1 |
| Device CPU Utilization | Displays processor utilization across RTR1 and SW-PROD |
| Device Memory Utilization | Displays processor memory utilization across RTR1 and SW-PROD |

**Analysis of Results:**

- Both SNMP-monitored devices and the Zabbix monitoring agent display an available status.
- PC1 and PC2 report successful ICMP reachability at the time of capture.
- No active problems are displayed within the alert summary or network incidents widgets.
- The packet loss and latency graphs provide visibility into network performance across the monitored devices.
- The production uplink traffic graph displays changes in inbound and outbound network activity.
- CPU and processor memory utilization graphs provide visibility into device resource consumption.

The dashboard allows network availability, performance, and resource utilization to be evaluated collectively, supporting initial incident assessment before investigating individual devices.

<br><br>
## Initial Network Performance Baseline

Performance measurements were collected to establish initial reference values for evaluating device health and network behavior within the simulated enterprise environment.

The measurements below were obtained from the Latest data section and the NOC dashboard.

### Device Performance

| Metric | RTR1 | SW-PROD |
|---|---|---|
| SNMP Availability | Available | Available |
| ICMP Reachability | Up | Up |
| ICMP Packet Loss | 0% | 0% |
| ICMP Response Time | 7.67 ms | 41.67 ms |
| CPU Utilization | 19% | 15% |
| I/O Memory Utilization | 32.72% | 42.96% |
| Processor Memory Utilization | Approx. 6.92% | Approx. 7.14% |

### Management Interface Performance

| Metric | RTR1 — FastEthernet0/0 |
|---|---|
| Operational Status | Up |
| Duplex Status | Full-duplex |
| Inbound Traffic | 2.03 Kbps |
| Outbound Traffic | 4.53 Kbps |

**Analysis of Results:**

- Both network devices reported successful ICMP reachability and SNMP availability during the observed measurements.
- CPU and processor memory utilization were relatively low within the simulated environment.
- SW-PROD reported a higher ICMP response time than RTR1.
- The management-facing interface on RTR1 reported full-duplex operation and measurable inbound and outbound traffic.
- Historical performance graphs provide additional reference data for identifying changes in network activity and device resource utilization.

These measurements establish an initial performance reference under the observed lab and connectivity testing conditions. Subsequent monitoring data can be compared against these values to identify deviations in network behavior.
<br><br>
## Next Phase

Zabbix was implemented to provide centralized visibility into network availability, device health, interface performance, and production endpoint connectivity. SNMP and ICMP monitoring were verified through device-level statistics and collected performance data, which were consolidated into a custom NOC dashboard.

The next phase focuses on incident detection, troubleshooting, root cause analysis, corrective action, and recovery verification.


CPU and processor memory utilization remained relatively low in the displayed measurements, while the management interface reported full-duplex operation and an operational status of Up.

Differences in response times between RTR1 and SW-PROD reflect the observed performance of the monitored paths within the virtual environment.

The dashboard also provides historical visibility into production uplink traffic, allowing changes in network activity to be evaluated alongside latency and packet loss.

These measurements represent an initial performance snapshot collected during lab operation and active connectivity testing rather than a long-term production performance baseline.

---

## Monitoring Summary

Zabbix was implemented to provide centralized monitoring of the enterprise router, production switch, production endpoints, and monitoring server.

SNMP and ICMP monitoring were used to collect device health, interface statistics, network availability, and performance data. The collected metrics were consolidated into a custom NOC dashboard to support network visibility, performance analysis, and initial incident assessment.

The next phase focuses on incident detection, troubleshooting, root cause analysis, corrective action, and recovery verification.
