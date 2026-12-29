# 02 - Monitoring and Baseline

## Overview

Following the implementation and verification of the network infrastructure, Zabbix was deployed as a centralized monitoring solution to provide visibility into network availability, device health, interface performance, and endpoint connectivity.

SNMP and ICMP were implemented to collect performance data from network devices and production endpoints. The collected data was then used to develop a centralized NOC dashboard and establish initial reference measurements for network performance and incident identification.

### Monitoring Objectives

- Implement centralized network monitoring using Zabbix.
- Configure SNMP-based monitoring for Cisco network devices.
- Implement agentless ICMP monitoring for production endpoints.
- Monitor network availability, latency, packet loss, and interface performance.
- Collect CPU and memory utilization metrics.
- Utilize automated triggers to identify abnormal network conditions.
- Develop a centralized NOC dashboard for operational visibility.
- Establish initial performance reference measurements for incident analysis.

---

## 1. SNMP Implementation and Verification

SNMPv2c was configured on RTR1 and SW-PROD to allow the Zabbix server to retrieve device health, interface statistics, and resource utilization data.

A read-only SNMP community was implemented to allow monitoring without granting permission to modify device configurations. Standard access control list 10 was applied to the community to restrict SNMP access to the Zabbix server at 192.168.50.10.

Device contact and location information were also configured to simulate infrastructure identification within an enterprise environment.

### SNMP Configuration Parameters

| Parameter | Configuration |
| --- | --- |
| SNMP Version | SNMPv2c |
| Access Permission | Read-only (RO) |
| Authorized Monitoring Server | 192.168.50.10 |
| Access Control List | ACL 10 |
| Transport Protocol | UDP |
| Polling Port | 161 |
| Device Location | Enterprise-HQ |
| Device Contact | NOC-Team |

### Configuration Verification

The following commands were executed on RTR1 to verify the SNMP configuration, access restrictions, and packet statistics:

- `show running-config | include snmp`
- `show access-lists 10`
- `show snmp`

![SNMP Configuration and Verification](02-captures/rtr-snmp.png)

*Figure 1 - SNMP configuration, access control, and packet statistics on RTR1.*

The SNMP configuration confirms that read-only access is restricted to the Zabbix server through ACL 10. The ACL recorded 1,480 matches, indicating traffic matching the permitted source address.

The SNMP statistics show 740 incoming packets and 740 outgoing packets, including 139 Get-request PDUs and 740 Response PDUs. No SNMP protocol errors or input queue packet drops were recorded in the displayed counters.

These results verify that RTR1 is receiving and responding to SNMP requests. The same monitoring configuration approach was implemented on SW-PROD.

SNMPv2c was selected for compatibility with the emulated Cisco IOS devices in this isolated lab. SNMPv3 would be preferred in a production environment due to its authentication and encryption capabilities.

---

## 2. Host Registration and Template Assignment

The network devices and production endpoints were registered as monitored hosts within Zabbix. Monitoring templates were assigned according to device functionality and the type of performance data required.

The Cisco IOS by SNMP template was applied to RTR1 and SW-PROD to collect device-specific metrics, while the ICMP Ping template was applied to PC1 and PC2 to monitor endpoint reachability and network performance without requiring a locally installed monitoring agent.

The Zabbix server was also monitored to provide visibility into the health of the monitoring platform itself.

### Monitored Hosts

| Host | Monitoring Address | Monitoring Method | Assigned Template |
| --- | --- | --- | --- |
| RTR1 | 192.168.50.1 | SNMP and ICMP | Cisco IOS by SNMP |
| SW-PROD | 192.168.2.2 | SNMP and ICMP | Cisco IOS by SNMP |
| PC1 | 192.168.2.50 | ICMP | ICMP Ping |
| PC2 | 192.168.2.60 | ICMP | ICMP Ping |
| Zabbix Server | 127.0.0.1 | Zabbix Agent | Linux by Zabbix agent, Zabbix server health |

### Host Configuration Verification

![Zabbix Monitored Hosts](02-captures/monitored-hosts.png)

*Figure 2 - Registered hosts, monitoring interfaces, assigned templates, and availability status.*

All five hosts are enabled within Zabbix. RTR1 and SW-PROD display green SNMP availability indicators, confirming successful SNMP communication with the monitoring server.

The Zabbix server displays a green agent availability indicator, confirming communication with its local monitoring agent.

PC1 and PC2 display gray Zabbix agent availability indicators because they are monitored through ICMP simple checks rather than agent-based monitoring. Their reachability is determined through the collected ICMP item values.

---

## 3. ICMP Monitoring Implementation

ICMP monitoring was implemented to evaluate production endpoint reachability, packet loss, and response time from the Zabbix server.

The ICMP Ping template provides three monitoring items that allow network connectivity and performance to be evaluated without requiring SNMP or a Zabbix agent on the monitored endpoints.

### ICMP Monitoring Items

| Monitoring Item | Item Key | Purpose |
| --- | --- | --- |
| ICMP Ping | `icmpping` | Determines whether the monitored host is reachable |
| ICMP Loss | `icmppingloss` | Measures the percentage of unanswered ICMP requests |
| ICMP Response Time | `icmppingsec` | Measures ICMP round-trip response time |

### Data Collection Parameters

| Parameter | Configuration |
| --- | --- |
| Item Type | Simple check |
| Update Interval | 1 minute |
| History Retention | 31 days |
| Trend Retention | 365 days |
| Item Status | Enabled |

![ICMP Monitoring Items](02-captures/icmp-items.png)

*Figure 3 - ICMP monitoring items and data collection parameters configured for PC1.*

Each ICMP monitoring item is configured with a one-minute update interval, allowing Zabbix to periodically evaluate endpoint connectivity and performance.

Historical data and trends are retained to support performance analysis and the identification of recurring network conditions over time.

Each item is also associated with a trigger inherited from the ICMP Ping template, allowing abnormal conditions to be identified based on the collected values.

The same template was applied to PC2 to maintain consistent monitoring across both production endpoints.

---

## 4. Network Performance Data Collection

Following host registration and template assignment, the Latest data section of Zabbix was used to verify that performance metrics were being successfully collected from the monitored network devices.

SNMP provides visibility into device resources and interface statistics, while ICMP provides additional visibility into network reachability and response times.

### Monitored Performance Metrics

| Metric | Monitoring Method | Operational Purpose |
| --- | --- | --- |
| CPU Utilization | SNMP | Identifies excessive processor utilization |
| Memory Utilization | SNMP | Monitors device memory consumption |
| Interface Throughput | SNMP | Measures inbound and outbound traffic rates |
| Interface Operational Status | SNMP | Identifies changes in link availability |
| Interface Duplex Status | SNMP | Identifies half-duplex operation and potential configuration issues |
| Interface Errors and Discards | SNMP | Identifies interface-level transmission and packet handling issues |
| Device Reachability | ICMP | Determines whether a device is reachable |
| Packet Loss | ICMP | Identifies unsuccessful ICMP delivery |
| Response Time | ICMP | Measures network latency |

### Data Collection Verification

![Zabbix Latest Data](02-captures/latest-data.png)

*Figure 4 - Collected SNMP and ICMP performance metrics for RTR1 and SW-PROD.*

The collected data confirms that Zabbix is retrieving CPU utilization, memory statistics, interface throughput, duplex status, operational status, and ICMP performance metrics from the monitored network devices.

At the time of collection, RTR1 reported 19% CPU utilization and SW-PROD reported 15%. Both devices were reachable and reported 0% ICMP packet loss in their latest measurements.

RTR1 reported an ICMP response time of 7.67 ms, while SW-PROD reported a response time of 41.67 ms.

The management interface on RTR1 also reported an operational status of Up and a duplex status of full-duplex, providing additional visibility into the condition of the monitored interface.

The recent polling timestamps and populated item values confirm that Zabbix is actively collecting performance data from both network devices.

---

## 5. Centralized NOC Dashboard

A custom NOC dashboard was developed to consolidate infrastructure availability, network performance, resource utilization, and incident information into a single monitoring interface.

The dashboard was organized to prioritize device availability and active problems, followed by historical performance graphs used to evaluate network behavior and resource consumption.

### Dashboard Components

| Widget | Operational Purpose |
| --- | --- |
| Infrastructure Availability | Displays SNMP and agent interface availability across monitored hosts |
| Network Summary Alert | Categorizes detected problems by severity |
| Network Incidents | Displays network problems requiring investigation |
| PC1 | Displays the current ICMP reachability status of PC1 |
| PC2 | Displays the current ICMP reachability status of PC2 |
| Network Packet Loss | Displays packet loss trends across network devices and production endpoints |
| Network Latency | Displays ICMP response time trends |
| Production Uplink Traffic | Displays inbound and outbound traffic on the production-facing router interface |
| Device CPU Utilization | Displays processor utilization across RTR1 and SW-PROD |
| Device Memory Utilization | Displays processor memory utilization across RTR1 and SW-PROD |

### NOC Dashboard Implementation

![Enterprise NOC Dashboard](02-captures/zabbix-dashboard.png)

*Figure 5 - Centralized NOC dashboard displaying infrastructure availability, network performance, and incident status.*

The dashboard provides a centralized view of the monitored environment, allowing device availability and active problems to be evaluated alongside network and resource utilization metrics.

During the displayed monitoring interval, both SNMP-monitored devices and the Zabbix agent were available. PC1 and PC2 also reported successful ICMP reachability, with no active problems displayed at the time of capture.

The performance graphs provide additional visibility into changes in packet loss, latency, interface traffic, CPU utilization, and memory utilization.

This dashboard layout supports initial incident assessment by allowing related performance metrics to be evaluated before investigating individual devices.

---

## 6. Initial Network Performance Baseline

Initial performance measurements were collected to establish reference values for evaluating network behavior within the simulated enterprise environment.

These measurements provide a starting point for identifying changes in device availability, network latency, interface performance, and resource utilization during subsequent monitoring and incident investigation.

### Observed Performance Measurements

| Metric | RTR1 | SW-PROD |
| --- | --- | --- |
| SNMP Availability | Available | Available |
| ICMP Reachability | Up | Up |
| ICMP Packet Loss | 0% | 0% |
| ICMP Response Time | 7.67 ms | 41.67 ms |
| CPU Utilization | 19% | 15% |
| I/O Memory Utilization | 32.72% | 42.96% |
| Processor Memory Utilization | Approx. 6.92% | Approx. 7.14% |

### Management Interface Performance

| Metric | RTR1 - Fa0/0 |
| --- | --- |
| Operational Status | Up |
| Duplex Status | Full-duplex |
| Inbound Traffic | 2.03 Kbps |
| Outbound Traffic | 4.53 Kbps |

### Baseline Analysis

The collected measurements provide initial reference values for device health and network performance.

CPU and processor memory utilization remained relatively low in the displayed measurements, while the management interface reported full-duplex operation and an operational status of Up.

Differences in response times between RTR1 and SW-PROD reflect the observed performance of the monitored paths within the virtual environment.

The dashboard also provides historical visibility into production uplink traffic, allowing changes in network activity to be evaluated alongside latency and packet loss.

These measurements represent an initial performance snapshot collected during lab operation and active connectivity testing rather than a long-term production performance baseline.

---

## Monitoring Summary

Zabbix was implemented to provide centralized monitoring of the enterprise router, production switch, production endpoints, and monitoring server.

SNMP and ICMP monitoring were used to collect device health, interface statistics, network availability, and performance data. The collected metrics were consolidated into a custom NOC dashboard to support network visibility, performance analysis, and initial incident assessment.

The next phase focuses on incident detection, troubleshooting, root cause analysis, corrective action, and recovery verification.
