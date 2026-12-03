# Project Reflection and Contributions

**IS355 Networking and Cyber Security — Colin Muller, Collin Morris, Kairi Thomas, Mohammad Abukhdeir**

**Report sections:** [Home](readme.md) · [1. Project Plan](Project_Plan.md) · [2. Network Design](Project_Draft.md) · [3. Cloud Services](Cloud_Services.md) · [4. Risk Assessment and Controls](Risk_Assessment.md) · **5. Reflection and Contributions**

---

## 1. How We Worked as a Group

At the start of the project we formed our group, created a shared GitHub repository, and wrote a [Project Plan](Project_Plan.md). The plan set out a communication method (a group text chat for quick updates), meetings during our scheduled class/tutorial time, a week-by-week timeline from Week 4 to the final submission, and the expectation that every member would make regular, identifiable commits.

In practice, the project did not run the way the plan described. The plan said work would be split evenly and assigned at weekly meetings, but specific tasks were never formally assigned to named members. As a result, most of the work was done by one member (Colin Muller), who set up the repository and wrote the majority of each report section. Other members contributed individual parts: Collin Morris created the diagrams.net network diagram and the Azure pricing estimate, and every member wrote their own entry in the university work backup section of [Cloud Services](Cloud_Services.md).

The work was completed in roughly the order of the project tasks:

1. **Project plan (Week 4):** communication plan, timeline, and GitHub contribution expectations.
2. **Network design (Weeks 5–8):** assumptions and requirements, VLAN and IP addressing scheme, traffic rules, equipment list, and the network diagram, submitted as the Project Draft.
3. **Cloud services (Weeks 9–10):** building matching AWS and Azure estimates in each provider's pricing calculator, exporting the results, recommending a provider, and comparing backup strategies.
4. **Risk assessment (Weeks 11–12):** assets, threats and vulnerabilities, risk register, security controls, and changes to the network design.
5. **Review and reflection (Week 13 onward):** fixing inconsistencies between sections, broken links, and missing files.

We used an AI assistant (Claude) to help structure sections, check our work against the project specification, and find inconsistencies between files. This is acknowledged in the references of each section where it was used.

## 2. Actual Split of Tasks

| Task / Section | Colin Muller | Collin Morris | Kairi Thomas | Mohammad Abukhdeir |
|---|:---:|:---:|:---:|:---:|
| GitHub repository setup and README | ✓ |✓ | | |
| Project plan, communication plan, and timeline | ✓ |✓ | | |
| Network design: assumptions and requirements | ✓ | ✓ | | |
| IP addressing, VLANs, and traffic rules | ✓ | ✓ | | |
| Network diagram (diagrams.net) | | ✓ | | |
| Network diagram (Mermaid) | ✓ | | | |
| Recommended equipment | ✓ | ✓ | | |
| Cloud pricing: AWS estimate and export | ✓ | | | |
| Cloud pricing: Azure estimate and export | | ✓ | | |
| Provider recommendation and backup strategy comparison | ✓ | ✓ | | |
| Own university work backup approach | ✓ | ✓ | ✓ | ✓ |
| Risk assessment: assets, threats, vulnerabilities, and risk register | ✓ | ✓ | | |
| Security controls and network design changes | ✓ | ✓ | | |
| Report formatting, linking, and final review | ✓ | ✓ | | ✓ |
| Project reflection | ✓ | ✓ | | ✓ |

The planned split was very different. The project plan said work would be distributed as evenly as possible and that every member would review and contribute to each major task. That did not happen. Because tasks were never assigned to named people, work that nobody had claimed was picked up by whoever was available, and it was usually the same person.

## 3. What Worked Well

- **A shared repository as the single source of truth.** Every section, diagram, and pricing export lived in one GitHub repository. Anyone could see the latest version, and the commit history recorded who changed what.
- **Separate Markdown files for each section.** Splitting the report into files (network design, cloud services, risk assessment, plan, reflection) made the work easier to organize and let members add their parts, such as backup approaches, without touching other sections.
- **A written timeline.** Even though we fell behind, the timeline made it clear which tasks were overdue. For example, the cloud pricing was about a week behind schedule, so it could be prioritized.
- **Building each section on the previous one.** Because the network design was finished first, the cloud and risk assessment sections could refer to specific VLANs, addresses, and devices. The security controls then fed back into the design: a SIEM, a factory jump host, deny-by-default ACLs, immutable backups, and a web application firewall were added to the network.
- **Checking work against the specification.** Regularly comparing the repository to the specification caught problems such as broken image links, an Azure instance size that did not match the exported estimate, and IP addresses that did not match our addressing scheme.

## 4. Issues We Encountered

- **Uneven contributions.** Most of the design, pricing, risk assessment, and report work was completed by one member. This contradicts the specification's expectation that contributions be "about the same." It also meant the project depended on one person's availability.
- **No named task owners.** The project plan said tasks would be "discussed and updated during weekly group meetings," but this never turned into a written list of who was responsible for what. Without clear ownership, nobody was accountable for unclaimed work.
- **Irregular commits from some members.** The specification requires frequent commits from all members. Commits were concentrated with one member, and some members did not commit until late in the project.
- **Tasks slipping past their planned week.** Several tasks, including the cloud pricing, finished later than the timeline planned, leaving less time for review.
- **Waiting on individual input.** Some parts could only be written by a specific member, such as each person's university backup approach. These stayed incomplete until that member contributed, which held up finishing the section.
- **Lack of follow-up when work wasn't done.** The plan said members would speak up if they could not complete a task, but there was no agreed process for what to do when someone simply did not respond.
- **Technical details that took longer than expected.** Matching specifications across AWS and Azure took several attempts because the calculators use different names and default settings (for example, Windows instead of Linux, the wrong VM size, or a Savings Plan instead of On-Demand pricing). Keeping the network design, risk assessment, and diagram consistent as each one changed also took several rounds of corrections.
- **Not communicating enough as a group.** More regular communication would have helped us organize who should do what, instead of members picking up whatever was available or urgent.

## 5. Recommended Techniques for Future Group Projects

| Technique | Problem It Solves / How It Helps |
|---|---|
| **Assign a named owner and due date to every task in Week 1**, using GitHub Issues or a shared task board | Our biggest problem was that tasks belonged to "the group," so in practice they belonged to whoever picked them up. A named owner makes each person accountable and makes it obvious who is behind. |
| **Write a short team charter** that says what happens if someone misses a deadline (e.g., a reminder, then reassignment, then contacting the instructor by a set point) | We had no agreed response when members did not contribute, so the gap was quietly covered instead of raised. A charter makes escalation fair and expected rather than personal. |
| **Set internal deadlines several days before the real deadline** | Leaves time for review and for reassigning work if someone falls behind, instead of discovering missing parts close to submission. |
| **Weekly written check-ins** (what I did, what I'm doing next, what I'm blocked on), posted in the repository or chat | Makes progress and problems visible early. A written record is harder to lose than a group-chat message and gives an honest record of who is contributing. |
| **Commit small and often, at least weekly, from each member's own account** | Keeps the repository current, avoids conflicts, and creates an accurate contribution record. This matters for grading, because contributions are measured partly by commits. |
| **Require peer review of each section before it is marked complete** (e.g., using pull requests) | Gets every member reading and understanding the whole project, catches inconsistencies between sections earlier, and gives less active members a concrete, low-barrier way to contribute. |
| **Track requirements in a checklist taken from the specification** | Several gaps, such as missing files and broken links, were only found late. A checklist reviewed weekly would catch them while they are still easy to fix. |
| **Use AI tools for checking and structure, and acknowledge them** | An AI assistant was useful for comparing our work against the specification and finding inconsistencies. Its output still had to be verified against real sources (such as the pricing calculators), and it must be referenced as the specification requires. |

## 6. Statement of Contributions

| Member | Contributions | Approximate Share |
|---|---|---|
| Colin Muller | Set up the GitHub repository and README; wrote the project plan; wrote the network design (assumptions, requirements, addressing, traffic rules, equipment, design justifications); built the AWS pricing estimate and wrote the Cloud Services section; wrote the risk assessment and security controls; formatted and reviewed the full report; wrote the reflection; wrote his own backup approach | 25% |
| Collin Morris | Created the diagrams.net network diagram; proposed an alternative addressing model; built the Azure pricing estimate and export; wrote his own university work backup approach (Cloud Services, Section 3); contributed to the reflection | 25% |
| Kairi Thomas | Wrote their own university work backup approach (Cloud Services, Section 3) | 25% |
| Mohammad Abukhdeir | Contributed to the reflection (Section 4); reviewed the report before submission; wrote his own university work backup approach (Cloud Services, Section 3) | 25% |

*Contributions can be verified in the repository's GitHub commit history.*

---

[← Previous: 4. Risk Assessment and Controls](Risk_Assessment.md) | [Home](readme.md)
