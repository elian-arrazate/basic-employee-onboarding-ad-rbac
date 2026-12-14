# Role-Based Access Control (RBAC) Structure

Post–Day 4 view of the fictional Northstar Medical Group lab. The access column describes intended access. The lab configured directory group memberships. Resource permissions and administrative privileges were outside its scope.

| Department | Organizational Unit (OU) | Security Group | Assigned Users | Intended Access |
| --- | --- | --- | --- | --- |
| Finance | OU=Finance,DC=NMG,DC=com | Finance-Users | dchen, kmills, rhayes, lpark | Finance files, payroll and department shares |
| HR | OU=HR,DC=NMG,DC=com | HR-Users | storres, jwhitfield, mgrant, jcooper | Employee records, benefits and onboarding resources |
| IT | OU=IT,DC=NMG,DC=com | IT-Users | mjohnson, ppatel, tbrooks, acoleman | IT service desk and infrastructure administration resources |
| Operations | OU=Operations,DC=NMG,DC=com | Operations-Users | bfoster, crivera, nross | Operations scheduling and logistics resources |

Finance assignments are recorded in the Day 3 lab notes. The [Finance-Users membership screenshot](../Screenshots/Day3-Finance-Group-Membership.png) shows all four Finance lab accounts in the group’s Members tab. Jane Cooper’s updated HR membership was verified during ticket NMG-0047.
