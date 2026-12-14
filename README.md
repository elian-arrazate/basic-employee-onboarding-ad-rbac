# Basic Employee Onboarding (AD) (RBAC)

## Project overview

I built a Windows Server Active Directory lab in UTM on macOS to simulate employee onboarding and access management for Northstar Medical Group, a fictional healthcare organization. The scenario focused on rebuilding the directory, organizing employee accounts, and using security groups to model role-based access control (RBAC).

## Lab implementation

| Day | Work completed |
| --- | --- |
| 1 | Successfully set up the Active Directory domain in UTM on macOS, preparing it for organizational units and user accounts. |
| 2 | Built the organizational unit (OU) structure and created departmental security groups. |
| 3 | Provisioned 15 user accounts, assigned group memberships, and verified all 15 accounts with PowerShell. |
| 4 | Investigated support ticket NMG-0047, corrected both directory issues, and verified the changes. |

## Role-based access control

I used departmental security groups and user assignments to model intended access. Shared-drive permissions and departmental Group Policies are outside the scope of this implementation.

## Incident resolution — NMG-0047

I investigated Jane’s reported access issue and found two directory problems. Her account was missing membership in Operations-Users, and it was placed in the wrong OU. I used PowerShell to investigate the OU placement, corrected the membership and placement, and verified both changes in Active Directory.

## Repository layout

| Path | Contents |
| --- | --- |
| README.md | Project overview and implementation summary |
| Documentation/ | Domain setup notes, OU structure, user list, and RBAC documentation |
| Screenshots/ | Reviewed evidence of the domain, OUs, users, group memberships, and ticket resolution |
| Incident-Reports/NMG-0047-Resolution.txt | Incident investigation, corrective actions, and verification |
