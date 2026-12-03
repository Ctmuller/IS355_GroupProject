# Security Risk Assessment and Controls

**IS355 Networking and Cyber Security — Colin Muller, Collin Morris, Kairi Thomas, Mohammad Abukhdeir**

**Report sections:** [Home](readme.md) · [1. Project Plan](Project_Plan.md) · [2. Network Design](Project_Draft.md) · [3. Cloud Services](Cloud_Services.md) · **4. Risk Assessment and Controls** · [5. Reflection and Contributions](Project_Reflection.md)

---

## 1. Scope and Method

This assessment covers the manufacturing company's proposed network: the on-site office and factory, the seven VLANs in our network design, and the cloud-hosted web and backup servers.

We followed the threat–vulnerability–asset (TVA) worksheet process. The full worksheet is in [Risk_Assessment.xlsx](diagrams/Risk_Assessment.xlsx), and every score in it is calculated by formula.

1. **Assets:** identify and classify the important assets, score each one from 1 to 5 against four weighted criteria (production impact 30%, confidentiality/IP impact 30%, financial and recovery cost 20%, reputation 20%), and rank them by asset value (weighted score × 20, giving 0–100).
2. **Threats:** identify the threats, score each one by likelihood (1–5) × severity (1–5), and rank them.
3. **Vulnerabilities:** for each threat–asset pair, list the specific vulnerabilities in our network and estimate their likelihood (0.1–1.0), the percentage already mitigated by our network design, and the percentage of uncertainty in the estimate.
4. **TVA matrix:** place the ranked threats against the ranked assets and record the vulnerabilities in each cell.
5. **Risk ranking:** score each vulnerability and rank them. The highest risks drive the controls in Section 5, which are mapped to the NIST Cybersecurity Framework (CSF) 2.0, the CIS Critical Security Controls v8, and the ACSC Essential Eight.

### Risk Formula

**Risk = (Asset Value × Likelihood) − (Asset Value × Likelihood × % Mitigated) + (Asset Value × Likelihood × % Uncertainty)**

| Risk Score | Risk Level |
|---|---|
| 58 or more | Critical |
| 40–57.9 | High |
| 20–39.9 | Medium |
| Below 20 | Low |

### TVA Matrix

![TVA Matrix](diagrams/TVAMatrix.png)

*Screenshot of the TVAMatrix sheet in [Risk_Assessment.xlsx](diagrams/Risk_Assessment.xlsx). The top grid lists the vulnerability IDs for each threat–asset pair; the bottom grid shows the highest risk score in each cell. The full description of each vulnerability (V01–V24) is on the Vulnerabilities sheet.*

---

## 2. Asset Identification and Classification

| ID | Asset | Location | Classification | Value | CIA Priority |
|---|---|---|---|---|---|
| A1 | Engineering designs and prototype files | File server, VLAN 50 | Restricted | High | Confidentiality, Integrity |
| A2 | Financial and HR records | File server / accounting system, VLAN 50 | Restricted | High | Confidentiality, Integrity |
| A3 | Factory PLCs, HMIs, and PLC programs | VLAN 30 | Confidential | High | Integrity, Availability |
| A4 | Active Directory (user accounts and authentication) | Domain controller, VLAN 50 | Restricted | High | Confidentiality, Integrity, Availability |
| A5 | Firewall and core switch (network infrastructure) | VLAN 10 | Restricted | High | Integrity, Availability |
| A6 | Encrypted cloud backups | Cloud backup server | Restricted | High | Confidentiality, Integrity, Availability |
| A7 | Security cameras and NVR footage | VLAN 40 / VLAN 50 | Confidential | Medium | Integrity, Availability |
| A8 | Public company website | Cloud web server | Public | Medium | Integrity, Availability |
| A9 | Office computers and laptops | VLAN 20 / VLAN 60 | Internal | Medium | Confidentiality, Integrity |

**Classification levels:** Public (anyone), Internal (all employees), Confidential (specific roles), Restricted (small named group; exposure causes serious harm).

Asset values and ranks are calculated on the Assets sheet of the workbook. The three most valuable assets are A1 engineering designs (84), A3 factory PLCs and HMIs (80), and A4 Active Directory (76).

---

## 3. Threats and Vulnerabilities

| Threat | Motivation | Vulnerabilities Exploited | Assets Affected |
|---|---|---|---|
| Ransomware groups | Financial gain | Phishing emails, unpatched software, backups reachable from the network | A1, A2, A4, A6, A9 |
| Phishing attackers | Credential theft, fraud | Staff not trained to spot phishing, single-factor logins | A2, A4, A9 |
| Competitors / industrial espionage | Steal intellectual property | Broad file-share permissions, no monitoring of large file transfers | A1 |
| Disgruntled employees (insiders) | Revenge or personal gain | Excess permissions, accounts not removed when staff leave | A1, A2, A3 |
| External hackers | Access or disruption | Unpatched firewall/switch firmware, exposed management interfaces | A5, A8 |
| Compromised contractors or vendors | Use of existing remote access | Shared or permanent vendor accounts, direct access to factory systems | A3, A7 |
| Attackers targeting IoT devices | Foothold into the network | Default camera passwords, outdated camera firmware | A7 |
| Web attackers | Defacement, data theft | Outdated CMS and plugins, weak admin login | A8 |
| Non-malicious events | — | Power loss, hardware failure, single core switch and firewall | A3, A5 |

---

## 4. Risk Register

Each risk below groups related vulnerabilities from the workbook. Its score is the highest TVA risk score among those vulnerabilities.

| Risk ID | Risk Description | Assets | Vulnerabilities | TVA Risk Score | Level |
|---|---|---|---|---|---|
| R1 | Ransomware delivered by phishing encrypts the file server and on-network backups | A1, A2, A4, A6, A9 | V01–V05 | 60.5 | **Critical** |
| R2 | Employee credentials stolen by phishing and used to access email, VPN, or file shares | A2, A4, A9 | V06, V07, V08, V11 | 60.8 | **Critical** |
| R3 | Malware spreads from an office device to factory PLCs/HMIs, stopping production | A3 | V16 | 28.8 | Medium |
| R4 | Unpatched vulnerability in the firewall or switches is exploited remotely | A5 | V13, V14 | 36.5 | Medium |
| R5 | Engineering designs stolen by an insider or competitor | A1 | V09, V10 | 55.4 | **High** |
| R6 | Firewall or core switch fails, or power is lost, causing a site-wide outage | A3, A5 | V23, V24 | 43.2 | **High** |
| R7 | Contractor or insider misuse changes PLC programs | A3 | V12, V17 | 32.0 | Medium |
| R8 | IP camera compromised and used as a foothold, or footage tampered with | A7 | V18, V19, V20 | 19.2 | Low |
| R9 | Public website defaced or compromised through an outdated CMS | A8 | V21, V22 | 21.6 | Medium |
| R10 | Guest Wi-Fi user bypasses isolation and reaches internal VLANs | A9 | V15 | 10.1 | Low |

**Highest risks:** R2 (stolen credentials) and R1 (ransomware) are Critical. R5 (theft of engineering designs) and R6 (site-wide outage) are High. R3 and R4 score lower than they otherwise would because our network design already mitigates them (VLAN segmentation for R3, a separate management VLAN for R4), but they remain important because they affect the two highest-value operational assets.

---

## 5. Security Controls

Controls were chosen to reduce the Critical and High risks first. The Controls sheet of the workbook lists every vulnerability each control treats. Each one maps to the NIST CSF 2.0, the CIS Critical Security Controls v8, and, where applicable, the ACSC Essential Eight.

| ID | Control | Risks Addressed | NIST CSF 2.0 | CIS Controls v8 | Essential Eight |
|---|---|---|---|---|---|
| C1 | Multi-factor authentication (MFA) for VPN, email, cloud, and all admin accounts | R1, R2, R7 | PR.AA-03 | 6.3, 6.4, 6.5 | Multi-factor authentication |
| C2 | Immutable, encrypted off-site backups with monthly restore testing | R1, R5 | PR.DS-11 | 11.2, 11.3, 11.4, 11.5 | Regular backups |
| C3 | Deny-by-default segmentation with a factory jump host for all access to VLAN 30 | R3, R7, R10 | PR.IR-01 | 12.2, 13.4 | — |
| C4 | Patch and vulnerability management for servers, PCs, network devices, cameras, and the website | R4, R8, R9 | PR.PS-02, ID.RA-01 | 7.1–7.4 | Patch applications; patch operating systems |
| C5 | Centralized logging (SIEM) with firewall IPS alerts | R2, R3, R5, R8 | DE.CM-01, DE.AE-03 | 8.2, 8.9, 13.1, 13.3 | — |
| C6 | Security awareness training with regular phishing simulations | R1, R2 | PR.AT-01 | 14.1, 14.2 | — |
| C7 | Least-privilege file permissions and prompt account removal for leavers | R5, R2 | PR.AA-05 | 5.3, 6.1, 6.2, 6.8 | Restrict administrative privileges |
| C8 | Endpoint detection and response (EDR) on all PCs and servers | R1, R3 | DE.CM-09 | 10.1, 10.7 | — |

### Control Justifications

**C1 — Multi-factor authentication.** Phishing is the most likely way an attacker gets in. MFA means a stolen password alone is not enough to log in to the VPN, email, or cloud services. Admin accounts are the highest-value target, so they need MFA most.

**C2 — Immutable off-site backups.** Modern ransomware looks for backups and destroys them before encrypting files. Immutable backups cannot be changed or deleted for a set period, even by an administrator account, so the company can always restore. Monthly restore tests confirm the backups actually work.

**C3 — Segmentation and factory jump host.** Our design already separates the network into seven VLANs, with inter-VLAN routing on the Layer 3 core switch. This control enforces **deny-by-default** ACLs on the core switch and requires all administrative and engineering access to factory systems, including contractor access, to go through a single monitored jump host. This follows the zones-and-conduits approach in IEC 62443 for industrial systems.

**C4 — Patch and vulnerability management.** In Tutorial 8, our research on recent Cisco and Chrome CVEs showed how quickly network devices and browsers become vulnerable. A monthly patch cycle, with critical fixes applied faster, reduces the window for attackers. Cameras and the website CMS are included because they are often forgotten.

**C5 — Centralized logging and monitoring.** The firewall sees all internet and VPN traffic, and the core switch ACLs log blocked traffic between VLANs, but alerts are only useful if someone reviews them. A SIEM collects logs from the firewall, core switch, Active Directory, servers, and EDR, and correlates them to detect patterns like a login from an unusual location followed by a large file download.

**C6 — Security awareness training.** Technical controls cannot stop every phishing email. Yearly training with regular phishing simulations helps employees recognize and report suspicious messages.

**C7 — Least privilege and account management.** Only engineers should access engineering designs, and only finance staff should access financial records. Accounts must be disabled the day an employee leaves, which reduces insider risk.

**C8 — Endpoint detection and response.** EDR can detect and stop ransomware behavior, such as mass file encryption, on individual computers before it spreads.

### Residual Risk

Residual risk is estimated by recalculating the TVA score for the highest-scoring vulnerability in each risk, with the percentage mitigated raised to reflect the recommended controls.

| Risk ID | Original TVA Score | Controls Applied | % Mitigated (before → after) | Residual Score | Residual Level |
|---|---|---|---|---|---|
| R1 | 60.5 | C1, C2, C6, C8 | 20% → 70% | 26.9 | Medium |
| R2 | 60.8 | C1, C5, C6, C7 | 10% → 70% | 24.3 | Medium |
| R5 | 55.4 | C2, C5, C7 | 10% → 60% | 30.2 | Medium |
| R6 | 43.2 | UPS (already in design) | 20% → 40% | 33.6 | Medium |
| R4 | 36.5 | C4, C5 | 30% → 70% | 18.2 | Low |
| R3 | 28.8 | C3, C5, C8 | 50% → 80% | 14.4 | Low |

R6 is mainly an availability risk. The UPS in our design covers short power outages. A second internet connection and redundant firewall would reduce it further but add cost, which is listed as a future recommendation.

---

## 6. Changes to the Network Design

Several controls change the network architecture. These changes are included in the [Network Design](Project_Draft.md) addressing, traffic rules, equipment list, and diagram.

| Change | Control | Location | Details |
|---|---|---|---|
| Add a log server / SIEM | C5 | VLAN 50 — `54.10.50.40` | Receives logs from the firewall, AD, servers, and EDR |
| Add a factory jump host | C3, C7 | VLAN 10 — `54.10.10.50` | The only device allowed administrative or engineering access to PLCs and HMIs; contractors reach it through the VPN with MFA |
| Change inter-VLAN ACLs to deny-by-default | C3 | Core Layer 3 switch | Only traffic listed in the traffic rules table is allowed between VLANs |
| Add immutable backup storage | C2 | Cloud (Azure Blob Storage with an immutability policy, alongside the backup server) | Backup copies cannot be changed or deleted for 30 days. A disk attached to a VM cannot be made immutable, so this adds a small storage cost not included in the Section 1 estimate of [Cloud Services](Cloud_Services.md) |
| Add a web application firewall (WAF) | C4 | In front of the cloud web server | Blocks common web attacks while the CMS is being patched; adds a monthly cost not included in the cloud estimate |
| Require MFA on the remote-access VPN | C1 | Firewall | Applies to staff, administrators, and contractors. The site-to-site VPN to the cloud connects two devices, so it uses certificate authentication instead |

---

## References

- National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0*. https://www.nist.gov/cyberframework
- National Institute of Standards and Technology. (2012). *SP 800-30 Rev. 1: Guide for Conducting Risk Assessments*. https://csrc.nist.gov/pubs/sp/800/30/r1/final
- Center for Internet Security. *CIS Critical Security Controls v8*. https://www.cisecurity.org/controls
- International Society of Automation. *ISA/IEC 62443 Series of Standards*. https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
- Anthropic. *Claude* (AI assistant), used to help draft and structure this section.

---

[← Previous: 3. Cloud Services](Cloud_Services.md) | [Home](readme.md) | [Next: 5. Reflection and Contributions →](Project_Reflection.md)
