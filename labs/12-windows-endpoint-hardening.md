# Lab 12: Windows Endpoint Hardening & Administration

**Tools:** Windows, Group Policy, BitLocker · **Platforms:** Per Scholas labs, TryHackMe · **Focus:** Endpoint security and IT administration

## Scenario
Lock down Windows endpoints and manage users the way an IT or security team would in a business environment.

## What I did
**Hardening**
- Turned on **BitLocker with TPM** to encrypt the drive, so data stays protected if a laptop is lost or stolen.
- Applied security settings through **Group Policy** so they enforce across machines instead of one at a time.
- Configured **Windows Firewall** rules.
- Completed TryHackMe's Microsoft Windows Hardening room.

**Administration**
- Created user accounts.
- Managed file and folder permissions to enforce least privilege.

## Security takeaways
- Hardening reduces the attack surface before an alert ever fires. Encryption, firewall rules and Group Policy baselines are the controls analysts check first during an investigation.
- Group Policy is how hardening scales. A setting applied by hand on one machine is a setting missing on the next.
- Least privilege on files and folders limits how far an attacker (or a mistake) can spread.
