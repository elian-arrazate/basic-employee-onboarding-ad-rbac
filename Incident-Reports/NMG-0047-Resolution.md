# Northstar Medical Group – Support Ticket Resolution

Simulated lab ticket

[View the simulated Jira ticket as received](../Screenshots/Day4-NMG-0047-Original-Jira-Ticket.png)

Ticket number: NMG-0047

Affected user: Jane Cooper (jcooper@NMG.com)

Priority: High

**Issue reported.** Jane was unable to access HR shared resources. Her desktop policies, mapped drives and restrictions also differed from those of her HR teammates.

**Investigation.** I located Jane's account in Active Directory and reviewed her OU placement, security group memberships and identity attributes. I found that she was located in the Operations OU, belonged to Operations-Users and had the incorrect department and job title.

**Before:** [Jane’s account in the Operations OU](../Screenshots/Day4-Before-Jane-in-Operations-Annotated.png)

**Root cause.** Jane's account was incorrectly set up for Operations instead of HR. Her Operations group membership and OU placement conflicted with her intended HR access and placement in the simulated scenario.

**Fix applied.** I moved Jane's account to the HR OU, removed her from Operations-Users and added her to HR-Users. I also updated her department to HR and her job title to HR Payroll Specialist.

**Verification.** I used PowerShell to confirm Jane's new OU placement and reviewed her group memberships and identity attributes in Active Directory. I captured before-and-after screenshots to document the changes.

**PowerShell follow-up.** Run this read-only command to reproduce the OU and account-attribute checks. The expected values below come from the verified lab state.

```powershell
Get-ADUser -Identity 'jcooper' -Properties Department, Title |
    Select-Object DistinguishedName, Department, Title |
    Format-List
```

Expected output:

```text
DistinguishedName : CN=Jane Cooper,OU=HR,DC=NMG,DC=com
Department        : HR
Title             : HR Payroll Specialist
```

I verified `HR-Users` membership separately in Active Directory.

**After:** [Jane’s account in the HR OU](../Screenshots/Day4-After-Jane-in-HR-Annotated.png) · [HR-Users membership](../Screenshots/Day4-HR-Users-Membership-Annotated.png) · [Corrected department and job title](../Screenshots/Day4-Corrected-HR-Attributes-Annotated.png)

**Resolution status.** Jane's Active Directory configuration was corrected and verified. 

Date resolved: December 12, 2026

Resolved by: Elian Arrazate (Lab author)
