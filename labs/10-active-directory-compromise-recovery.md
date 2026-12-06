# Lab 10: Active Directory Compromise Recovery

**Platform:** TryHackMe ("Recovering Active Directory") · **Focus:** Incident response and identity security

## Scenario
An attacker has taken over an Active Directory domain. Respond, figure out how it happened, take the domain back, and keep it from happening again.

## What I did
- **First response:** worked through the immediate containment steps for a compromised domain before doing anything else.
- **Attack pattern:** identified how the attacker moved through the environment.
- **Infection vector:** traced where the compromise started.
- **Domain takeover:** worked out how the attacker gained control of the domain and the steps to get it back.
- **Root cause:** identified the common Active Directory misconfigurations that made the compromise possible.
- **Post-recovery:** laid out the hardening steps to close those gaps after recovery.

## Security takeaways
- In an AD compromise, contain first and investigate second. Every minute the attacker keeps domain-level access makes recovery harder.
- Most domain takeovers start from misconfigurations (excess privileges, weak account hygiene), not exotic exploits, so hardening is part of the response.
- Recovery isn't finished until the root cause is fixed and documented.
