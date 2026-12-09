# Privileged Access Management Implementation Screenshots

## Overview

This folder contains the planned visual implementation evidence for Project 05 of my IAM Cybersecurity Portfolio.

Screenshots will demonstrate the configuration, administration, monitoring, assessment, and validation of Privileged Access Management controls within an authorized virtual enterprise environment.

All screenshots will be captured during hands-on implementation and reviewed for sensitive information before publication.

## Screenshot Objectives

- Demonstrate the virtual lab environment.
- Document administrative account separation.
- Demonstrate privileged security group configuration.
- Validate Active Directory administrative delegation.
- Demonstrate least privilege enforcement.
- Document temporary privileged access.
- Validate temporary access expiration and revocation.
- Demonstrate Just Enough Administration.
- Validate authorized and unauthorized PowerShell commands.
- Document Windows LAPS configuration.
- Validate Windows LAPS password management.
- Demonstrate Group Managed Service Account configuration.
- Validate authorized managed service account hosts.
- Document emergency access procedures.
- Demonstrate privileged activity monitoring.
- Document privileged access certification.
- Capture security risk assessment results.
- Demonstrate approved security remediation.
- Capture before-and-after security evidence.
- Validate administrative security controls.

## Planned Implementation Screenshots

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-VMware-PAM-Lab-Environment.png | Virtual machines and isolated lab infrastructure | Pending |
| 02 | 02-Active-Directory-OU-Structure.png | Administrative and standard account OUs | Pending |
| 03 | 03-Standard-Employee-Accounts.png | Standard employee identity inventory | Pending |
| 04 | 04-Privileged-Administrative-Accounts.png | Separate administrative identities | Pending |
| 05 | 05-PAM-Security-Groups.png | Privileged access security groups | Pending |
| 06 | 06-Administrative-Account-Separation.png | Standard and administrative account separation | Pending |
| 07 | 07-Privileged-Group-Membership.png | Direct privileged group membership | Pending |
| 08 | 08-Nested-Privileged-Membership.png | Nested administrative group membership | Pending |
| 09 | 09-Local-Administrator-Audit.png | Local administrator membership assessment | Pending |
| 10 | 10-Active-Directory-Delegation.png | Approved delegated administrative permissions | Pending |
| 11 | 11-Authorized-Delegated-Task.png | Successful authorized administrative task | Pending |
| 12 | 12-Unauthorized-Delegated-Task.png | Restricted unauthorized administrative task | Pending |
| 13 | 13-Privileged-Access-Request.png | Simulated privileged access request and approval | Pending |
| 14 | 14-JIT-Temporary-Access-Assignment.png | Approved temporary administrative membership | Pending |
| 15 | 15-JIT-Revocation-Scheduled-Task.png | Scheduled temporary access revocation | Pending |
| 16 | 16-JIT-Access-Expiration.png | Expired temporary membership removal | Pending |
| 17 | 17-JIT-Post-Expiration-Validation.png | Effective access removal validation | Pending |
| 18 | 18-JEA-Role-Capability.png | Restricted PowerShell role capability configuration | Pending |
| 19 | 19-JEA-Endpoint-Configuration.png | Restricted PowerShell endpoint registration | Pending |
| 20 | 20-JEA-Authorized-Command.png | Successful approved PowerShell command | Pending |
| 21 | 21-JEA-Unauthorized-Command.png | Restricted unauthorized PowerShell command | Pending |
| 22 | 22-Windows-LAPS-Prerequisites.png | Windows LAPS prerequisite validation | Pending |
| 23 | 23-Windows-LAPS-Group-Policy.png | Approved Windows LAPS policy configuration | Pending |
| 24 | 24-Windows-LAPS-Password-Backup.png | Password backup verification without exposing passwords | Pending |
| 25 | 25-Windows-LAPS-Authorized-Retrieval.png | Authorized password retrieval validation with secrets excluded | Pending |
| 26 | 26-Windows-LAPS-Unauthorized-Retrieval.png | Unauthorized password retrieval restriction | Pending |
| 27 | 27-Windows-LAPS-Password-Rotation.png | Managed password rotation verification | Pending |
| 28 | 28-gMSA-Configuration.png | Managed service account configuration | Pending |
| 29 | 29-gMSA-Authorized-Host-Validation.png | Approved managed service account host validation | Pending |
| 30 | 30-gMSA-Unauthorized-Host-Validation.png | Unauthorized host restriction | Pending |
| 31 | 31-Emergency-Access-Validation.png | Controlled emergency administrative access validation | Pending |
| 32 | 32-Privileged-Security-Event-Logs.png | Administrative security event monitoring | Pending |
| 33 | 33-Before-Security-Remediation.png | Verified privileged access security deficiency | Pending |
| 34 | 34-After-Security-Remediation.png | Approved corrective action and validation | Pending |
| 35 | 35-Final-PAM-Security-Audit-Report.png | Consolidated privileged access assessment results | Pending |

Individual screenshot files will be captured during hands-on implementation.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Network Address | 192.168.75.0/24 |
| Subnet Mask | 255.255.255.0 |
| Active Directory Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.75.10 |
| Client Workstation | CL01 |
| Client IP Address | 192.168.75.20 |
| Proposed Member Server | SRV01 |
| Proposed Member Server IP | 192.168.75.30 |
| Optional Additional Client | CL02 |
| Optional Client IP | 192.168.75.40 |
| DNS Server | 192.168.75.10 |
| Default Gateway | None |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Automation Platform | Windows PowerShell 5.1 |

SRV01 and CL02 remain proposed virtual machines.

## Screenshot Collection Workflow

```mermaid
flowchart TD
    A[Perform Authorized Lab Configuration]
    A --> B[Verify Configuration]
    B --> C[Execute Security Validation]
    C --> D[Capture Screenshot]
    D --> E[Review Sensitive Information]
    E --> F{Sensitive Information Present}
    F -->|Yes| G[Sanitize Screenshot]
    F -->|No| H[Assign Approved Filename]
    G --> H
    H --> I[Document Actual Results]
    I --> J[Reference Validation Test]
    J --> K[Review Evidence Quality]
    K --> L[Upload Sanitized Evidence to GitHub]
```

## Administrative Account Evidence

| Account | Account Type | Intended Responsibility |
|---|---|---|
| jcarter | Standard | Routine IT business activities |
| rdavis | Standard | Routine help desk activities |
| adm.jcarter | Administrative | Approved systems administration |
| adm.rdavis | Administrative | Delegated help desk administration |
| adm.security01 | Administrative | Security configuration and auditing |
| adm.domain01 | Administrative | Authorized domain administration |
| adm.emergency01 | Emergency Access | Controlled emergency recovery |
| svc.legacy01 | Service Account | Legacy service account assessment |
| gmsa.pam01 | Managed Service Account | Authorized service execution |

All accounts are fictional lab identities.

## Privileged Security Group Evidence

| Group Name | Evidence Objective |
|---|---|
| SG-PAM-HelpDesk-Admins | Verify delegated administrative membership |
| SG-PAM-Server-Admins | Verify approved member server administration |
| SG-PAM-Workstation-Admins | Verify approved workstation administration |
| SG-PAM-Security-Auditors | Verify approved audit access |
| SG-PAM-JEA-Operators | Verify restricted endpoint authorization |
| SG-PAM-JIT-Eligible | Verify temporary access eligibility |
| SG-PAM-JIT-Active | Verify temporary administrative membership |
| SG-PAM-LAPS-Readers | Verify authorized LAPS retrieval permissions |
| SG-PAM-LAPS-Resetters | Verify authorized password expiration permissions |
| SG-PAM-gMSA-Hosts | Verify approved managed service account hosts |

Group membership screenshots will be supplemented with effective permission validation.

## Planned Administrative Access Validation

| Test | Identity | Administrative Activity | Expected Result |
|---|---|---|---|
| 01 | jcarter | Standard business activities | Allowed |
| 02 | jcarter | Unapproved administrative task | Restricted |
| 03 | rdavis | Unapproved employee password reset | Restricted |
| 04 | adm.rdavis | Approved standard employee password reset | Allowed |
| 05 | adm.rdavis | Privileged account password reset | Restricted |
| 06 | adm.jcarter | Approved member server administration | Allowed |
| 07 | adm.jcarter | Unapproved domain administration | Restricted |
| 08 | adm.security01 | Approved security log review | Allowed |
| 09 | adm.security01 | Unapproved domain configuration change | Restricted |
| 10 | adm.domain01 | Approved domain administration | Allowed |
| 11 | Approved JIT identity | Temporary administrative task during approved period | Allowed |
| 12 | Expired JIT identity | Temporary administrative task after revocation and session refresh | Restricted |
| 13 | Approved JEA operator | Approved restricted command | Allowed |
| 14 | Approved JEA operator | Unapproved administrative command | Restricted |
| 15 | Unauthorized JEA identity | Restricted endpoint connection | Restricted |
| 16 | Approved LAPS reader | Authorized password retrieval | Allowed |
| 17 | Unauthorized LAPS identity | Managed password retrieval | Restricted |
| 18 | SRV01 | Authorized gMSA usage | Allowed |
| 19 | Unauthorized test host | Unapproved gMSA usage | Restricted |
| 20 | adm.emergency01 | Approved emergency recovery activity | Allowed |

These are planned test scenarios rather than confirmed results.

Effective permissions will be tested using the appropriate account and authentication session.

## PowerShell Evidence Collection

The following commands are illustrative read-only inspection examples.

They will be executed only after the applicable lab components and prerequisites have been established.

### Administrative Account Inventory

```powershell
Get-ADUser -Filter 'SamAccountName -like "adm.*"' `
    -Properties Enabled, LastLogonDate |
    Select-Object Name, SamAccountName, Enabled, LastLogonDate
```

### Direct Privileged Group Membership

```powershell
Get-ADGroupMember -Identity "Domain Admins" |
    Select-Object Name, SamAccountName, ObjectClass
```

### Nested Privileged Group Membership

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Recursive |
    Select-Object Name, SamAccountName, ObjectClass
```

Direct and recursive results will be compared to identify indirect privileged memberships.

Additional group traversal may be required to document the complete membership path.

### Local Administrator Membership

Run on the applicable member server or workstation.

```powershell
Get-LocalGroupMember -SID "S-1-5-32-544" |
    Select-Object Name, ObjectClass, PrincipalSource
```

### Temporary Privileged Access Membership

```powershell
Get-ADGroupMember -Identity "SG-PAM-JIT-Active" |
    Select-Object Name, SamAccountName, ObjectClass
```

Membership results will be compared with approved access records and expiration timestamps.

### Scheduled Revocation Task

```powershell
Get-ScheduledTask -TaskName "PAM-RevokeExpiredAccess" |
    Select-Object TaskName, State
```

```powershell
Get-ScheduledTaskInfo -TaskName "PAM-RevokeExpiredAccess"
```

The scheduled task name is proposed and will be established during implementation.

### JEA Endpoint Configuration

Run on the configured JEA member server.

```powershell
Get-PSSessionConfiguration -Name "PAM-HelpDesk"
```

### Windows LAPS Module Availability

```powershell
Get-Module -ListAvailable -Name LAPS
```

### Windows LAPS Password Expiration Metadata

```powershell
Get-ADComputer -Identity "CL01" `
    -Properties msLAPS-PasswordExpirationTime |
    Select-Object Name, msLAPS-PasswordExpirationTime
```

This command requires the applicable Windows LAPS schema preparation.

It does not retrieve the managed password.

### Windows LAPS Operational Events

```powershell
Get-WinEvent -LogName "Microsoft-Windows-LAPS/Operational" `
    -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName
```

### Managed Service Account Inventory

```powershell
Get-ADServiceAccount -Filter * `
    -Properties Enabled, PrincipalsAllowedToRetrieveManagedPassword |
    Select-Object Name, Enabled, PrincipalsAllowedToRetrieveManagedPassword
```

### Managed Service Account Validation

Run on the applicable test host after the required configuration.

```powershell
Test-ADServiceAccount -Identity "gmsa.pam01"
```

### Privileged Security Event Collection

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4624, 4625, 4672, 4728, 4729, 4732, 4733
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 50 |
    Select-Object TimeCreated, Id, ProviderName
```

Event availability depends on applicable audit policies and administrative permissions.

All command output will be reviewed before screenshot capture or publication.

## Windows Security Event Evidence

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |
| 4648 | Logon attempted using explicit credentials |
| 4672 | Special privileges assigned to new logon |
| 4688 | New process created |
| 4697 | Service installed in the system |
| 4698 | Scheduled task created |
| 4702 | Scheduled task updated |
| 4719 | System audit policy changed |
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Attempt to reset account password |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4728 | Member added to global security group |
| 4729 | Member removed from global security group |
| 4732 | Member added to local security group |
| 4733 | Member removed from local security group |
| 4738 | User account changed |
| 4756 | Member added to universal security group |
| 4757 | Member removed from universal security group |
| 4767 | User account unlocked |
| 5136 | Directory service object modified |
| 1102 | Security audit log cleared |

Additional evidence sources will include:

- PowerShell Operational logs.
- JEA session transcripts.
- Windows LAPS Operational logs.
- Task Scheduler Operational logs.
- Group Policy configuration records.
- Privileged access request records.
- Access certification records.
- Security remediation records.

Security events will be correlated with approved administrative activities.

An individual security event does not automatically establish that an activity was authorized or unauthorized.

Security logs will not be cleared solely to generate portfolio evidence.

## Before-and-After Remediation Evidence

| Security Finding | Before Remediation | Expected After Remediation |
|---|---|---|
| Unauthorized Domain Admin membership | Unapproved membership identified | Unapproved membership removed |
| Excessive nested privileges | Unauthorized indirect access identified | Unauthorized membership path corrected |
| Excessive local administrator access | Unapproved local membership identified | Unapproved membership removed |
| Excessive delegated permissions | Administrative scope exceeds approval | Delegation restricted |
| Expired temporary access | Expired membership remains active | Membership revoked and effective access validated |
| Excessive JEA capabilities | Unapproved command available | Role capability restricted |
| Unauthorized LAPS retrieval | Unapproved retrieval permissions identified | Retrieval permissions corrected |
| Excessive service account privileges | Unnecessary administrative access identified | Unnecessary privileges removed |
| Unauthorized gMSA host | Unapproved host authorization identified | Host authorization corrected |
| Missing administrative auditing | Required audit configuration absent | Approved auditing configuration established |

All remediation activities will require verified findings, authorization, recovery planning, and post-remediation validation.

## Post-Remediation Validation

| Test ID | Validation Activity | Expected Result | Status |
|---|---|---|---|
| VAL-001 | Standard employee authentication | Authorized authentication succeeds | Pending |
| VAL-002 | Standard employee administrative access | Unauthorized elevation restricted | Pending |
| VAL-003 | Approved administrative access | Required administrative access preserved | Pending |
| VAL-004 | Delegated help desk administration | Approved tasks remain functional | Pending |
| VAL-005 | Unauthorized delegated administration | Unapproved tasks restricted | Pending |
| VAL-006 | Expired temporary access | Effective elevated access removed | Pending |
| VAL-007 | Authorized JEA command | Approved command succeeds | Pending |
| VAL-008 | Unauthorized JEA command | Unapproved command restricted | Pending |
| VAL-009 | Authorized Windows LAPS retrieval | Approved retrieval succeeds | Pending |
| VAL-010 | Unauthorized Windows LAPS retrieval | Retrieval restricted | Pending |
| VAL-011 | Windows LAPS password rotation | Managed password rotation verified | Pending |
| VAL-012 | Authorized gMSA host | Approved account usage succeeds | Pending |
| VAL-013 | Unauthorized gMSA host | Unapproved account usage restricted | Pending |
| VAL-014 | Managed service functionality | Approved service remains operational | Pending |
| VAL-015 | Emergency administrative recovery | Required recovery access preserved | Pending |

Fresh authentication sessions will be used where necessary to validate changes in effective permissions.

## Screenshot Caption Template

Each published screenshot will include an accompanying description using the following format.

### Screenshot Identification

- Screenshot ID:
- Filename:
- Date Captured:
- System:
- Account or Role:
- Security Control:
- Validation Test ID:
- Implementation Activity:
- Expected Result:
- Actual Result:
- Test Status:
- Security Finding ID:
- Supporting Documentation:
- Sanitization Review:
- Additional Notes:

Expected results will remain separate from actual observed results.

## Screenshot Naming Convention

All screenshot filenames will follow this format:

```text
XX-Descriptive-Screenshot-Name.png
```

Examples:

```text
04-Privileged-Administrative-Accounts.png
16-JIT-Access-Expiration.png
21-JEA-Unauthorized-Command.png
27-Windows-LAPS-Password-Rotation.png
29-gMSA-Authorized-Host-Validation.png
34-After-Security-Remediation.png
```

Screenshot filenames will remain consistent with the project documentation and evidence reports.

## Screenshot Quality Requirements

- [ ] Screenshot captured from the authorized lab.
- [ ] Correct system identified.
- [ ] Applicable account or administrative role identified.
- [ ] Relevant configuration visible.
- [ ] Relevant command or administrative interface visible.
- [ ] Actual results clearly visible.
- [ ] Text readable at normal viewing size.
- [ ] Screenshot appropriately cropped.
- [ ] Correct filename assigned.
- [ ] Validation test referenced.
- [ ] Supporting documentation referenced.
- [ ] Before-and-after evidence correlated where applicable.
- [ ] Sensitive information excluded.
- [ ] Screenshot reviewed before publication.
- [ ] Evidence accurately represents the observed result.

## Security and Privacy

All screenshots will be collected within an authorized and isolated virtual lab environment.

The following information will never be published:

- Administrative passwords.
- Windows LAPS passwords.
- Service account passwords.
- Managed service account password material.
- Emergency access credentials.
- Authentication tokens.
- Private cryptographic keys.
- Product activation keys.
- Personal email addresses.
- Sensitive personal information.
- Confidential organizational records.
- Unsanitized administrative transcripts.

Windows LAPS retrieval evidence will demonstrate the authorization outcome without displaying the managed password.

Original screenshots containing sensitive information will remain securely stored outside the public repository.

Public screenshots will be sanitized using permanent redaction where required.

Screenshots will not be altered in ways that misrepresent actual security results.

## Screenshot Collection Progress

| Evidence Category | Planned | Completed |
|---|---|---|
| Lab infrastructure and administrative identities | 6 | 0 |
| Privileged memberships and administrative delegation | 6 | 0 |
| Temporary privileged access | 5 | 0 |
| Just Enough Administration | 4 | 0 |
| Windows LAPS | 6 | 0 |
| Managed service accounts | 3 | 0 |
| Emergency access and security monitoring | 2 | 0 |
| Remediation and final reporting | 3 | 0 |
| Total | 35 | 0 |

## Security Framework Alignment

### NIST Cybersecurity Framework 2.0

- Govern
- Identify
- Protect
- Detect
- Respond
- Recover

### NIST SP 800-53 Revision 5

- AC-2: Account Management
- AC-3: Access Enforcement
- AC-5: Separation of Duties
- AC-6: Least Privilege
- IA-5: Authenticator Management
- AU-2: Event Logging
- AU-6: Audit Record Review, Analysis, and Reporting
- AU-9: Protection of Audit Information
- AU-12: Audit Record Generation
- CA-2: Control Assessments
- CA-7: Continuous Monitoring
- CM-3: Configuration Change Control
- RA-3: Risk Assessment

### CIS Critical Security Controls

- Control 4: Secure Configuration of Enterprise Assets and Software
- Control 5: Account Management
- Control 6: Access Control Management
- Control 8: Audit Log Management

This project does not represent formal compliance certification.

## References

- [Microsoft Active Directory Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft Active Directory PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Just Enough Administration](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/jea/overview)
- [Microsoft Windows LAPS Documentation](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- [Microsoft Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)
- [Microsoft Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - Screenshot collection requirements have been established.

Individual implementation screenshots, administrative security configurations, security assessment results, and remediation evidence will be collected during hands-on implementation.

## Navigation

- [Return to Project 5](../README.md)
- [PAM Security Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Project 04: IAM Access Review and Security Audit](https://github.com/Alclay204/04-iam-access-review-security-audit)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Capture the implementation. Demonstrate the security control. Prove the result.**
