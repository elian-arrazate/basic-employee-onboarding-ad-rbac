# Basic Employee Onboarding (AD)(RBAC)

I built an Active Directory onboarding lab for a fictional healthcare organization, organized four departments with role-based security groups, and verified 15 user accounts with PowerShell. I also investigated a simulated access ticket, corrected the user’s placement, group membership, and account details, and documented how I verified each change.

- [Read the NMG-0047 incident investigation](Incident-Reports/NMG-0047-Resolution.md)
- [See how I verified 15 accounts with PowerShell](Screenshots/10-powershell-user-attribute-verification.png)

## Problem Statement

Northstar Medical Group is a fictional healthcare organization that relied on a third-party managed service provider (MSP) to manage employee accounts and access. As the organization grew, accounts were provisioned manually and access was assigned ad hoc, with no consistent role-based policy or reliable audit trail. That made it difficult to verify who had access to sensitive resources and created HIPAA compliance risks in the scenario.

## Solution Overview

I built the `NMG.com` Active Directory domain on Windows Server using UTM on macOS. I created organizational units (OUs) and security groups for Finance, HR, IT, and Operations. I used a flat role-based access control (RBAC) model with one security group per department to represent intended access. I provisioned 15 user accounts, assigned department group memberships, and verified all 15 accounts with PowerShell. For simulated ticket `NMG-0047`, I investigated Jane’s account with PowerShell and Active Directory, moved her from the Operations OU to the HR OU, replaced her `Operations-Users` membership with `HR-Users`, and corrected her department and job title. I verified the updated directory configuration. The lab covered directory structure and group membership. Shared-drive permissions and departmental Group Policies were outside its scope.

## Video Walkthrough

Video walkthrough link to be added after recording on Day 6.

## Tools Used

- Windows Server
- Active Directory Domain Services (AD DS)
- UTM on macOS
- PowerShell
- GitHub

## Project Timeline

| Day | Work completed |
| --- | --- |
| 1 | Created the `NMG.com` domain and promoted the server to a domain controller. The domain was ready for organizational units and user accounts. |
| 2 | Built the departmental OU structure and security groups. |
| 3 | Provisioned 15 employee accounts, assigned group memberships, and verified the accounts with PowerShell. |
| 4 | Diagnosed and corrected the wrong OU placement, departmental group membership, and account details in ticket `NMG-0047`. |
| 5 | Created the GitHub repository and began packaging the lab as a case study. |

## Key Accomplishments

- Built the `NMG.com` Active Directory domain from scratch.
- Organized four departments into OUs and mapped each department to a security group for intended access.
- Provisioned and verified 15 employee accounts.
- Traced a simulated access issue to two directory configuration problems and verified the corrected OU, group membership, and identity attributes.

## Repository Structure

| Path | What it contains |
| --- | --- |
| `README.md` | Project overview, timeline, accomplishments, and walkthrough placeholder |
| [`Documentation/`](Documentation/) | Domain configuration, security group documentation, the 15-account inventory, and the [RBAC structure](Documentation/RBAC-Structure.md). |
| [`Screenshots/`](Screenshots/) | Lab evidence organized by day, including PowerShell verification and diagnostic follow-up. |
| [`Incident-Reports/`](Incident-Reports/) | The [NMG-0047 investigation, corrections, and verification](Incident-Reports/NMG-0047-Resolution.md). |
