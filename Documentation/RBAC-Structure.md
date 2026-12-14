# Role-Based Access Control (RBAC) Structure

Post–Day 4 view of the fictional Northstar Medical Group lab. The access column describes intended access. The lab configured directory group memberships. Resource permissions and administrative privileges were outside its scope. One group per department kept group assignments straightforward to review in this small lab.

| Department | Organizational Unit (OU) | Security Group | Assigned Users | Intended Access |
| --- | --- | --- | --- | --- |
| Finance | OU=Finance,DC=NMG,DC=com | Finance-Users | dchen, kmills, rhayes, lpark | Finance files, payroll and department shares |
| HR | OU=HR,DC=NMG,DC=com | HR-Users | storres, jwhitfield, mgrant, jcooper | Employee records, benefits and onboarding resources |
| IT | OU=IT,DC=NMG,DC=com | IT-Users | mjohnson, ppatel, tbrooks, acoleman | IT service desk and infrastructure administration resources |
| Operations | OU=Operations,DC=NMG,DC=com | Operations-Users | bfoster, crivera, nross | Operations scheduling and logistics resources |

**Membership evidence**

- [Finance-Users](../Screenshots/Day3-Finance-Group-Membership.png)
- [HR-Users, Day 3](../Screenshots/Day3-06-hr-group-membership.png) and [Jane’s corrected HR membership, Day 4](../Screenshots/Day4-HR-Users-Membership-Annotated.png)
- [IT-Users](../Screenshots/Day3-07-IT-group-membership.png)
- [Operations-Users, Day 3](../Screenshots/Day3-08-operations-group-membership.png), before Jane was moved to `HR-Users` in [NMG-0047](../Incident-Reports/NMG-0047-Resolution.md).
