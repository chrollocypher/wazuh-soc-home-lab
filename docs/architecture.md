# SOC Home Lab Architecture



## 1\. Overview



A three-VM Security Operations Center (SOC) home lab built using

Wazuh SIEM, Windows, and Ubuntu Linux.



The lab centralizes endpoint telemetry for security monitoring,

event analysis, and detection validation.



## 2\. Lab Infrastructure



| Component | Operating System | Role |

|---|---|---|

| Wazuh-SIEM | Ubuntu Server 24.10 | SIEM Manager, Indexer, Dashboard |

| Windows Victim | Windows | Endpoint monitoring with Sysmon and Wazuh Agent |

| Ubuntu-Linux-Victim | Ubuntu Server 24.04 | Linux monitoring with auditd and Wazuh Agent |



## 3\. Network Configuration



VirtualBox networking uses NAT and Host-only adapters.



| VM | Address | Purpose |

|---|---|---|

| Wazuh-SIEM | 192.168.56.103 | Wazuh server host-only address |

| Ubuntu-Linux-Victim | 192.168.56.104 | Linux endpoint host-only address |

| Windows Victim | 10.0.2.15 | Observed NAT address |



SSH access from the physical Windows host:



* Wazuh-SIEM: 127.0.0.1:2223 -> Guest port 22
* Ubuntu-Linux-Victim: 127.0.0.1:2222 -> Guest port 22



## 4\. Monitoring Components



### Wazuh SIEM



* Wazuh Manager
* Wazuh Indexer
* Wazuh Dashboard
* Filebeat
* Alert and archive event storage



### Windows Endpoint



* Wazuh Agent
* Sysmon telemetry
* PowerShell Script Block Logging
* Windows event collection



### Linux Endpoint



* Wazuh Agent
* auditd
* Authentication event monitoring
* Journald event collection
* Auditd-based file and identity-change monitoring



## 5\. Event Collection Pipeline



1. Windows and Linux endpoints generate security events.
2. Wazuh Agents collect endpoint telemetry.
3. Events are forwarded to the Wazuh Manager.
4. Wazuh decoders and rules process incoming events.
5. Filebeat forwards alerts and archived events to the Indexer.
6. Events are searchable through the Wazuh Dashboard.



## 6\. Validated Monitoring



The following have been tested:



* Windows PowerShell event collection.
* Sysmon event ingestion.
* Linux auditd file-permission monitoring.
* Linux SSH authentication success and failure monitoring.
* Wazuh alert generation for failed SSH authentication.
* Raw event ingestion into Wazuh archives.



## 7\. Project Status



This architecture documents the currently deployed lab.

Additional detection rules, attack simulations, and incident

investigations will be documented as they are implemented.

