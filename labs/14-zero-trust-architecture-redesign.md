# Lab 14: Zero Trust Architecture Redesign (AI-Assisted)

**Tools:** Generative AI (as an architecture assistant) · **Platform:** Per Scholas, Security Architecture module · **Focus:** Network segmentation, Zero Trust, identity and access, resilience

## Scenario
I was a security architect at a fictional company that was moving its sensitive **Employee Payroll Database** from an on-site server room to a **hybrid cloud** setup. The database sat behind a single edge firewall ("castle and moat"), so anyone who got past that firewall could reach it. The CIO asked for a redesign built on the assumption that **breaches will happen**.

## What I did
**1. Drew the traditional perimeter design first, without AI**
```
Internet → Edge Firewall → DMZ (Web Server, Remote Access VPN)
        → Internal Firewall → Internal LAN (HR workstations, admin systems)
        → Payroll Database Server
```
The weakness: once a user or device authenticated onto the corporate network, it was largely trusted.

**2. Used AI to design a Zero Trust architecture (iterative prompting)**
- **First prompt:** gave the AI the role of a senior Zero Trust architect, described the asset (payroll database) and the users (remote HR staff and on-site admins), and asked for a design that assumes the network is already compromised, with a focus on identity, least privilege, micro-segmentation, MFA, NGFW and WAF.
- **Refinement prompt:** the first answer was too general, so I pushed for specifics: where each appliance sits (cloud or on-site), how users authenticate, which control stops web attacks, and how micro-segmentation stops lateral movement from a compromised workstation.

**3. Recommended architecture**
1. A central identity provider (for example Microsoft Entra ID)
2. MFA for all HR staff and administrators
3. Conditional Access that checks identity, device health and location before granting access
4. A web application firewall (WAF) in front of the payroll application
5. A next-generation firewall (NGFW) between network segments
6. Micro-segmentation that keeps HR workstations, admin systems and the database in separate zones
7. Role-based access control (RBAC) tied to job duties
8. Encryption in transit and at rest
9. Continuous logging and monitoring in a SIEM
10. Redundant cloud resources across availability zones

**4. Checked the AI's design**
- **Trust model:** the perimeter design trusts location ("you're inside, so you're trusted"). Zero Trust trusts nobody by default; every user, device and app has to prove identity and authorization on every request.
- **Control plane vs. data plane:** the identity provider and policy engine form the control plane and decide access from identity, MFA status, device compliance and policy. The data plane is the actual traffic to the payroll app, and it flows only after the control plane approves it.
- **Hallucination and overreach check:** most of the recommendations fit the scenario. Requiring manual approval for every database transaction, though, would hurt the business without adding much security. Controls have to match the risk.

**5. Final design choices**
| Need | Choice | Why |
|---|---|---|
| Application-layer protection | **Web application firewall** | Inspects Layer 7 traffic and blocks SQL injection, XSS and other web attacks against the payroll app |
| Remote access | **SASE instead of full-tunnel VPN** | Gives each user identity-based, least-privilege access to specific apps with continuous verification, not the whole network |
| Resilience | **Geographic redundancy and load balancing** | Spreads the app across availability zones and regions; failover redirects users if a region goes down |

## Security takeaways
- **Zero Trust is "never trust, always verify":** identity and context decide access, not network location.
- **Micro-segmentation limits the blast radius.** A compromised HR laptop can't jump straight to the database.
- **AI is a strong drafting partner for architecture,** but vague prompts get vague answers. Iterating and reviewing the output critically is the analyst's job.
- Availability counts as security too. Redundancy keeps a critical system up through an outage or an attack.
