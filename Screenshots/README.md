# Lab Screenshots

## Key Evidence

### Day 1 — Domain setup

- [Server Manager](Day1-03-domain-controller-success.png) — Shows the Windows Server configured for the lab domain.
- [Active Directory verification](Day1-06-active-directory-verification.png) — Shows `NMG-DC01` under Domain Controllers in Active Directory Users and Computers.

### Day 2 — Department structure

- [Department structure](Day2-3-complete-ou-and-security-group-structure.png) — Shows how Finance, HR, IT, and Operations were organized in Active Directory, with a security group for each department.

### Day 3 — Account verification

- [PowerShell verification](10-powershell-user-attribute-verification.png) — Shows the usernames, sign-in names, departments, and job titles I checked for all 15 lab accounts.
- [Finance group membership](Day3-Finance-Group-Membership.png) — Shows all four Finance accounts listed as members of `Finance-Users`.

### Day 4 — Incident resolution

- [Simulated Jira ticket as received](Day4-NMG-0047-Original-Jira-Ticket.png) — Shows Jane’s reported HR access problem and what support had already tried.
- [Before the fix](Day4-Before-Jane-in-Operations-Annotated.png) — Shows Jane’s account in the Operations organizational unit.
- [After the fix](Day4-After-Jane-in-HR-Annotated.png) — Shows Jane’s account in the correct HR organizational unit.
- [Corrected group membership](Day4-HR-Users-Membership-Annotated.png) — Shows Jane’s account listed as a member of `HR-Users`.
- [Corrected account details](Day4-Corrected-HR-Attributes-Annotated.png) — Shows her updated department and job title, HR Payroll Specialist.

### Diagnostic follow-up

- [Domain controller diagnostic results](2026-12-13-NMG-DC01-DCDiag-Follow-Up.jpg) — Shows the follow-up test results, including failures for `DFSREvent` and `SystemLog`.
- [DFS Replication recovery](2026-12-13-NMG-DC01-DFSR-Event-1206-Recovery.jpg) — Shows Event 1206 confirming that DFS Replication regained access to its configuration about five minutes after the earlier error.
