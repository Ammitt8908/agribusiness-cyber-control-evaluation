# Evaluation and Reporting of Agribusiness Cyber Security Measures

Technical evaluation of security controls protecting an agribusiness environment across corporate ERP systems, cold-storage Operational Technology (OT), and remote field telemetry gateways, benchmarked against **NIST CSF 2.0**, **CIS Controls v8**, and **ISA/IEC 62443**.

## Key Assessment Highlights
- **Control Effectiveness Review:** Evaluated perimeter/internal firewalls, Suricata IDS & Wazuh SIEM + Sysmon telemetry, cryptographic protections (TLS 1.3 / AES-256 vs. cleartext Modbus/TCP & MQTT), and Active Directory / VPN access controls.
- **Technical Verification Artifacts:** Includes Nmap VLAN segmentation checks, Wazuh SIEM agent coverage & alert noise distribution queries, and Active Directory PowerShell stale/privileged account audits.
- **Vulnerability & Gap Analysis:** Identified and prioritized 10 security gaps (`GAP-01` through `GAP-10`) across IT/OT segmentation, MFA enforcement, backup immutability, and OT protocol security.
- **30/60/90-Day Remediation Roadmap:** Actionable hardening phases with concrete verification metrics to protect cold-chain perishables and harvest dispatch operations.

## Deliverable
- [Evaluation and Reporting of Agribusiness Cyber Security Measures (.docx)](./Evaluation_and_Reporting_of_Agribusiness_Cyber_Security_Measures.docx)
