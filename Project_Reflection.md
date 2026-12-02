# Project Reflection and Contributions (Draft v0.1)

**IS355 Networking and Cyber Security — Colin Muller, Collin Morris, Kairi Thomas, Mohammad Abukhdeir**

> **Status: ROUGH DRAFT.** Sections 1–4 are drafted for group review. Section 5 (individual contributions) needs each member to fill in or confirm their own entry. Items in `[brackets]` still need to be completed.

GitHub repository: https://github.com/Ctmuller/IS355_GroupProject/tree/main

---

## 1. Project Overview

Our group designed a network for a small manufacturing company with an attached factory and office building. The project had three main parts:

1. **[Network Design](Project_Draft.md):** a collapsed-core network with seven VLANs (management, office, factory OT, cameras, servers, staff Wi-Fi, and guest Wi-Fi), a `54.x.x.x` addressing scheme based on a group member's student ID, inter-VLAN traffic rules, and a recommended equipment list.
2. **[Cloud Services](Cloud_Services.md):** pricing a Linux web server and an encrypted backup server on AWS and Azure, recommending Azure ($1,785.20/year vs. $2,015.04/year for AWS), and comparing local, encrypted cloud, and unencrypted cloud backups.
3. **[Security Risk Assessment](Risk_Assessment.md):** identifying nine key assets, scoring ten risks by likelihood and impact, and selecting eight controls mapped to the NIST CSF 2.0, CIS Controls v8, and the Essential Eight.

---

## 2. What Went Well

**The design sections connect to each other.** The risk assessment did not stay a separate document. Several controls changed the network design itself: we added a log server / SIEM (`54.10.50.40`), a factory jump host (`54.10.10.50`), deny-by-default ACLs on the core switch, immutable cloud backup storage, and a web application firewall. These changes appear in the addressing table, traffic rules, equipment list, and diagram, so the final design reflects the security work rather than coming before it.

**Protecting the factory network was a clear priority.** Separating factory equipment (VLAN 30) from office devices, and requiring all engineering and contractor access to go through one monitored jump host, addressed what we saw as the most serious operational risk: malware or misuse stopping production.

**Using real pricing tools made the cloud comparison concrete.** Exporting the AWS and Azure calculator estimates gave us evidence for every number in the comparison. It also showed us that cost differences come from storage and data transfer pricing, not compute, which we would not have guessed beforehand.

**GitHub and Markdown worked well for a technical report.** Keeping each section in its own file made the report easier to organize, and features like Mermaid diagrams let the network diagram render directly in the repository alongside the editable diagrams.net source.

---

## 3. Challenges

**Working within the addressing requirement.** The project required the first octet to match a student ID (`54`), which is a public range rather than an RFC 1918 private range. We kept the requirement but noted in the design that a real deployment would use private addressing.

**Making assumptions without full requirements.** The specification did not give exact device counts, camera numbers, or building layouts, so we had to document assumptions (A1–A10) and base equipment choices on them. Some decisions, such as access point placement and NVR storage, would need a site survey in practice.

**Getting equivalent specifications across providers.** AWS and Azure name and package their services differently (for example, AWS st1 volumes vs. Azure Standard HDD), so matching specifications for a fair comparison took more research than expected.

**Group coordination.** [Draft — edit as the group agrees.] Keeping contributions balanced and on schedule was harder than our [Project Plan](Project_Plan.md) anticipated. Several tasks were completed later than the planned week, and some sections (such as the backup approaches in Cloud Services Section 3) waited on input from individual members.

---

## 4. Lessons Learned

- **Security should shape the design from the start.** Several controls required architecture changes. Running the risk assessment earlier would have reduced rework in the network design.
- **Segmentation only works with enforced rules.** VLANs separate traffic, but the ACLs and default-deny policy are what actually stop a compromised device from reaching other systems.
- **Small pricing details add up.** Free outbound bandwidth and cheaper HDD storage made Azure about 11% cheaper even though compute cost was identical.
- **Backups need to be both off-site and protected.** Encryption protects confidentiality, immutability protects against ransomware, and the 3-2-1 rule protects against site-wide disasters.
- **Regular, small commits are easier to manage than large uploads.** [Edit based on the group's actual experience.]

### What We Would Do Differently

- Assign a clear owner to each section in Week 4 and check progress at each weekly meeting.
- Start the risk assessment alongside the network design instead of after it.
- Set internal deadlines a few days before each project milestone to leave time for group review.

---

## 5. Individual Contributions

> Each member should write or confirm their own entry. Contributions should match the GitHub commit history.

### Colin Muller

[List sections and tasks completed — for example: repository setup, network design draft, IP addressing and VLAN plan, network diagram, AWS/Azure pricing and recommendation, risk assessment, report formatting and linking.]

### Collin Morris

[List sections and tasks completed — for example: university work backup approach (Cloud Services Section 3), review of report sections.]

### Kairi Thomas

[List sections and tasks completed — for example: university work backup approach (Cloud Services Section 3), review of report sections.]

### Mohammad Abukhdeir

[List sections and tasks completed.]

### Contribution Summary

| Member | Main Contributions | Approximate Share |
|---|---|---|
| Colin Muller | [ ] | [ ]% |
| Collin Morris | [ ] | [ ]% |
| Kairi Thomas | [ ] | [ ]% |
| Mohammad Abukhdeir | [ ] | [ ]% |

*All group members have reviewed and agree with this contribution statement.* [Confirm before final submission.]
