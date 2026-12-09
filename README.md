# Project 05 - Privileged Access Management (PAM)

## Project Overview

This project demonstrates the design, implementation, administration, and security assessment of a Privileged Access Management (PAM) environment using Microsoft Active Directory, Windows Server 2022, Windows 11 Pro, VMware Workstation Pro, and PowerShell.

The project focuses on protecting privileged identities, enforcing least privilege, reducing standing administrative access, securing service accounts, managing local administrator passwords, monitoring privileged activities, and validating administrative security controls.

This project is the fifth and final component of my IAM Cybersecurity Portfolio.

## Project Status

**Status: Planned - Repository Setup in Progress**

All configurations, automation scripts, security assessments, and validation results will be documented during hands-on implementation.

## Project Objectives

- Establish separate standard and administrative accounts.
- Implement privileged account security controls.
- Enforce the principle of least privilege.
- Reduce unnecessary standing administrative access.
- Implement Active Directory administrative delegation.
- Simulate Just-in-Time privileged access.
- Implement Just Enough Administration.
- Configure Windows Local Administrator Password Solution.
- Configure Group Managed Service Accounts.
- Establish emergency access procedures.
- Implement privileged access approval workflows.
- Review direct and nested privileged group memberships.
- Monitor administrative account activities.
- Configure applicable Windows security auditing policies.
- Automate privileged access assessments using PowerShell.
- Identify unauthorized administrative permissions.
- Perform approved security remediation.
- Validate privileged access security controls.
- Document privileged access governance procedures.
- Generate professional PAM security audit reports.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtual lab infrastructure |
| Windows Server 2022 | Enterprise server administration |
| Windows 11 Pro | Domain-joined client workstation |
| Active Directory Domain Services | Identity and privileged account management |
| Group Policy | Administrative security policy enforcement |
| PowerShell 5.1 | Security administration and automation |
| Windows LAPS | Local administrator password management |
| Just Enough Administration | Restricted PowerShell administrative tasks |
| Group Managed Service Accounts | Managed service account authentication |
| Active Directory Delegation | Restricted administrative responsibilities |
| Windows Event Viewer | Privileged activity monitoring |
| Task Scheduler | Simulated time-limited access management |
| GitHub | Technical documentation and portfolio management |
| Mermaid | Security architecture diagrams |
| Markdown | Professional technical documentation |
| CSV | Structured security audit reporting |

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
| DNS Server | 192.168.75.10 |
| Default Gateway | None |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Automation Platform | Windows PowerShell 5.1 |

This project builds upon the infrastructure established in Project 01.

Where required, additional domain-joined member servers may be introduced to safely demonstrate delegated administration, JEA, and managed service accounts.

The proposed configuration is intended for an isolated educational lab rather than a production enterprise deployment.

## Proposed PAM Architecture

```mermaid id="8p2mvr"
flowchart TD
    A[Standard Employee Identity]
    B[Separate Administrative Identity]
    A --> C[Standard Business Resources]
    B --> D[Privileged Access Request]
    D --> E[Authorization and Approval]
    E --> F[Least Privilege Assessment]
    F --> G[Time-Limited Access]
    F --> H[Just Enough Administration]
    F --> I[Delegated Administration]
    G --> J[Authorized Administrative Tasks]
    H --> J
    I --> J
    K[Windows LAPS] --> L[Protected Workstations]
    M[Group Managed Service Accounts] --> N[Authorized Services]
    J --> O[Privileged Activity Monitoring]
    L --> O
    N --> O
    O --> P[Access Review and Certification]
    P --> Q[Access Revocation]
    Q --> R[Security Validation]
    R --> S[Final PAM Security Audit Report]
```

## Active Directory Organizational Unit Structure

```text id="6c8h1p"
corp.example.test
|
+-- Corporate
    |
    +-- Users
    |   +-- IT
    |   +-- HR
    |   +-- Finance
    |   +-- Operations
    |   +-- Sales
    |   +-- Management
    |   +-- Help Desk
    |
    +-- Computers
    |   +-- Workstations
    |   +-- Member Servers
    |
    +-- Security Groups
    |   +-- Departmental Groups
    |   +-- Resource Access Groups
    |   +-- Privileged Access Groups
    |
    +-- Privileged Accounts
    |   +-- Administrative Accounts
    |   +-- Emergency Access Accounts
    |
    +-- Service Accounts
    |
    +-- Disabled Users
```

The default Domain Controllers organizational unit will remain separate.

This proposed structure extends the organizational units established in previous portfolio projects.

## Standard Employee Identity Inventory

| Employee ID | Employee Name | Username | Department | Job Role |
|---|---|---|---|---|
| EMP001 | James Carter | jcarter | IT | Systems Administrator |
| EMP002 | Sarah Mitchell | smitchell | HR | HR Specialist |
| EMP003 | Michael Brooks | mbrooks | Finance | Financial Analyst |
| EMP004 | Jessica Morgan | jmorgan | Operations | Operations Specialist |
| EMP005 | David Wilson | dwilson | Sales | Sales Representative |
| EMP006 | Ashley Parker | aparker | Management | Department Manager |
| EMP007 | Robert Davis | rdavis | Help Desk | IT Support Specialist |

All employee identities are fictional.

Standard employee accounts will not receive administrative privileges solely because of their departmental assignments.

## Proposed Privileged Account Inventory

| Account | Account Type | Intended Responsibility |
|---|---|---|
| adm.jcarter | Administrative | Authorized systems administration |
| adm.rdavis | Administrative | Delegated help desk administration |
| adm.security01 | Administrative | Security configuration and auditing |
| adm.domain01 | Administrative | Authorized domain administration |
| adm.emergency01 | Emergency Access | Controlled emergency recovery |
| svc.legacy01 | Service Account | Legacy service account assessment |
| gmsa.pam01 | Managed Service Account | Authorized service execution |

These accounts are proposed lab identities and have not yet been created.

Administrative permissions will be assigned according to approved responsibilities rather than account naming conventions.

The emergency access account will require documented authorization, protected credentials, monitoring, and periodic validation.

## Administrative Account Separation

| Account Type | Permitted Activities |
|---|---|
| Standard Employee | Email, business applications, departmental resources |
| Help Desk Administrator | Approved password resets and account support |
| Systems Administrator | Approved server and workstation administration |
| Security Administrator | Authorized security configuration and monitoring |
| Domain Administrator | Restricted domain-level administration |
| Emergency Administrator | Authorized emergency recovery |
| Service Account | Approved application or service execution |
| Managed Service Account | Authorized managed service execution |

Privileged accounts will not be used for routine email, web browsing, or unrelated business activities.

Domain administrative identities will not be used for routine workstation administration.

## Proposed Privileged Security Groups

| Group Name | Purpose |
|---|---|
| SG-PAM-HelpDesk-Admins | Delegated help desk administration |
| SG-PAM-Server-Admins | Authorized member server administration |
| SG-PAM-Workstation-Admins | Authorized workstation administration |
| SG-PAM-Security-Auditors | Approved security audit access |
| SG-PAM-JEA-Operators | Authorized restricted PowerShell tasks |
| SG-PAM-JIT-Eligible | Eligibility for temporary privileged access |
| SG-PAM-JIT-Active | Approved temporary administrative access |
| SG-PAM-LAPS-Readers | Authorized LAPS password retrieval |
| SG-PAM-LAPS-Resetters | Authorized LAPS password expiration management |
| SG-PAM-gMSA-Hosts | Authorized managed service account hosts |

Custom group creation alone does not grant administrative permissions.

Applicable delegation, local group membership, endpoint configuration, and access control assignments must be implemented and validated separately.

## Privileged Group Assessment Scope

The following built-in privileged groups will be reviewed where applicable:

- Domain Admins
- Enterprise Admins
- Schema Admins
- Administrators
- Account Operators
- Server Operators
- Backup Operators
- Group Policy Creator Owners
- DNSAdmins

The assessment will also review:

- Direct privileged memberships.
- Nested privileged memberships.
- Delegated Active Directory permissions.
- Local administrator memberships.
- Privileged service accounts.
- Temporary administrative assignments.
- Emergency access accounts.

## Privileged Access Permission Matrix

| Administrative Role | Reset Standard User Password | Manage Workstations | Manage Member Servers | Review Security Logs | Modify Domain Configuration |
|---|---|---|---|---|---|
| Standard Employee | No | No | No | No | No |
| Help Desk Administrator | Delegated | No | No | No | No |
| Workstation Administrator | No | Authorized | No | Limited | No |
| Server Administrator | No | No | Authorized | Limited | No |
| Security Auditor | No | No | No | Authorized | No |
| Domain Administrator | Authorized | Avoid Routine Use | Avoid Routine Use | Authorized | Authorized |
| Emergency Administrator | Emergency Only | Emergency Only | Emergency Only | Emergency Only | Emergency Only |

This matrix represents proposed operational responsibilities.

Actual effective permissions will be validated during implementation.

## Privileged Access Management Controls

### 1. Administrative Account Separation

Separate standard employee accounts from administrative accounts to reduce unnecessary exposure of privileged credentials.

### 2. Least Privilege

Assign only the administrative permissions required to perform approved responsibilities.

### 3. Active Directory Delegation

Delegate specific administrative tasks to authorized security groups without granting unnecessary domain-level privileges.

### 4. Just-in-Time Access

Simulate temporary privileged access using documented approval, time-limited group membership, scheduled revocation, and post-revocation validation.

This educational simulation does not represent a complete commercial PAM or Microsoft Entra PIM deployment.

Native Active Directory time-to-live group membership requires additional forest configuration and will only be considered after reviewing its prerequisites and implications.

### 5. Just Enough Administration

Configure restricted PowerShell endpoints that expose only approved administrative commands and parameters.

JEA role capabilities and session configurations will be reviewed to prevent unintended privilege escalation.

### 6. Windows LAPS

Configure Windows LAPS to manage and rotate local administrator passwords on supported domain-joined systems.

Implementation will include:

- Operating system prerequisite validation.
- Active Directory schema preparation.
- Authorized computer self-permissions.
- Group Policy configuration.
- Password rotation.
- Restricted password retrieval.
- Unauthorized retrieval testing.
- Password expiration management.

Actual passwords will never be published in the repository.

### 7. Group Managed Service Accounts

Configure a managed service account for an authorized lab service.

Implementation will include:

- Active Directory prerequisite validation.
- Key Distribution Service root key preparation.
- Authorized host configuration.
- Managed service account creation.
- Service account installation and validation.
- Authorized password retrieval assessment.
- Service functionality testing.

### 8. Emergency Access Management

Establish a controlled emergency access account with documented recovery procedures, protected credentials, activity monitoring, and periodic validation.

### 9. Privileged Activity Monitoring

Review applicable Windows security events, PowerShell logging, privileged group changes, and administrative account activities.

### 10. Privileged Access Certification

Perform periodic reviews of administrative permissions, business justification, account ownership, and approved exceptions.

## Proposed Privileged Access Request Workflow

```mermaid id="8xq0dz"
flowchart TD
    A[Submit Privileged Access Request]
    A --> B[Verify Account Identity]
    B --> C[Review Business Justification]
    C --> D[Evaluate Least Privilege]
    D --> E{Access Approved}
    E -->|No| F[Reject and Document Request]
    E -->|Yes| G[Assign Approved Privileges]
    G --> H[Record Access Start and Expiration]
    H --> I[Perform Authorized Task]
    I --> J[Monitor Administrative Activity]
    J --> K[Revoke Temporary Access]
    K --> L[Validate Access Removal]
    L --> M[Review Security Evidence]
    M --> N[Close Access Request]
```

## Proposed Privileged Access Policies

| Policy | Proposed Requirement |
|---|---|
| Administrative Account Separation | Separate standard and administrative identities |
| Least Privilege | Minimum approved administrative permissions |
| Temporary Privileged Access | Maximum four hours unless an exception is approved |
| Privileged Access Review | Monthly |
| Service Account Review | Quarterly |
| Emergency Access Review | Monthly and after each use |
| Windows LAPS Password Age | 30 days |
| Windows LAPS Password Length | 20 characters, subject to supported policy settings |
| Administrative Activity Review | Weekly |
| Privileged Group Changes | Document and approve each change |
| Security Remediation | Verified finding and approved corrective action |
| Security Exceptions | Documented owner, justification, and expiration |

These are proposed educational lab policies rather than universal production requirements.

Temporary access expiration will include verification of group membership removal and consideration of existing sessions and authentication tokens.

## Planned Security Assessment Scenarios

| Scenario ID | Simulated Security Condition |
|---|---|
| PAM-AUD-001 | Standard employee account has unauthorized administrative access |
| PAM-AUD-002 | Administrative account used for routine activities |
| PAM-AUD-003 | Unauthorized Domain Admin membership |
| PAM-AUD-004 | Excessive nested privileged membership |
| PAM-AUD-005 | Excessive Active Directory delegated permissions |
| PAM-AUD-006 | Temporary administrative access remains after expiration |
| PAM-AUD-007 | Unauthorized privileged access request |
| PAM-AUD-008 | Unauthorized command attempted through a JEA endpoint |
| PAM-AUD-009 | Unauthorized Windows LAPS password retrieval |
| PAM-AUD-010 | Windows LAPS password rotation failure |
| PAM-AUD-011 | Service account without documented ownership |
| PAM-AUD-012 | Service account with unnecessary administrative privileges |
| PAM-AUD-013 | Unauthorized host attempts to use a managed service account |
| PAM-AUD-014 | Emergency access account used without documented authorization |
| PAM-AUD-015 | Missing privileged activity auditing configuration |
| PAM-AUD-016 | Privileged access certification not completed |
| PAM-AUD-017 | Former administrator retains privileged group membership |
| PAM-AUD-018 | Excessive local administrator permissions |

All scenarios will be simulated using fictional identities and authorized lab resources.

## Planned PowerShell Automation Scripts

| ID | Script Name | Purpose |
|---|---|---|
| 01 | 01-New-PrivilegedAccounts.ps1 | Create approved administrative identities |
| 02 | 02-New-PAMSecurityGroups.ps1 | Create privileged access security groups |
| 03 | 03-Set-AdministrativeDelegation.ps1 | Configure approved delegated permissions |
| 04 | 04-Get-PrivilegedAccountInventory.ps1 | Inventory privileged accounts |
| 05 | 05-Get-PrivilegedGroupAudit.ps1 | Review direct and nested privileged memberships |
| 06 | 06-Get-LocalAdministratorAudit.ps1 | Audit local administrator memberships |
| 07 | 07-Grant-TemporaryPrivilegedAccess.ps1 | Assign approved temporary access |
| 08 | 08-Revoke-ExpiredPrivilegedAccess.ps1 | Revoke verified expired access |
| 09 | 09-New-JEARoleCapability.ps1 | Create restricted administrative role capabilities |
| 10 | 10-Register-JEAEndpoint.ps1 | Configure approved JEA session endpoints |
| 11 | 11-Test-JEAAccess.ps1 | Validate restricted administrative tasks |
| 12 | 12-Initialize-WindowsLAPS.ps1 | Prepare approved Windows LAPS configuration |
| 13 | 13-Get-LAPSSecurityAudit.ps1 | Review LAPS configuration without exposing passwords |
| 14 | 14-New-ManagedServiceAccount.ps1 | Create approved managed service accounts |
| 15 | 15-Test-ManagedServiceAccount.ps1 | Validate managed service account functionality |
| 16 | 16-Get-PrivilegedSecurityEvents.ps1 | Collect relevant privileged activity events |
| 17 | 17-Find-ExcessivePrivileges.ps1 | Identify potential excessive privileges |
| 18 | 18-Export-PrivilegedAccessReview.ps1 | Generate privileged access certification records |
| 19 | 19-Invoke-PAMRemediation.ps1 | Perform approved security remediation |
| 20 | 20-Generate-PAMAuditReport.ps1 | Generate consolidated PAM security audit report |

All scripts are planned and have not yet been developed or tested.

Configuration-changing scripts will require authorization, input validation, appropriate confirmation, and rollback planning.

Read-only audit scripts will remain separate from scripts that modify security configurations.

## Windows Security Event Monitoring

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

Additional monitoring sources will include:

- PowerShell Operational logs.
- PowerShell script block logging where configured.
- JEA session transcripts.
- Windows LAPS Operational logs.
- Task Scheduler Operational logs.
- Group Policy configuration records.

Event availability depends on applicable audit policies, system configurations, and required access permissions.

Security events will be correlated with approved administrative activities.

Passwords, authentication secrets, and sensitive transcript content will not be published.

## Security Risk Assessment

Risk Score = Likelihood x Impact

Likelihood and impact will each be rated on a scale from 1 to 5.

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

### Illustrative Privileged Access Risks

| Simulated Finding | Likelihood | Impact | Risk Score | Severity |
|---|---|---|---|---|
| Unauthorized Domain Admin membership | 4 | 5 | 20 | Critical |
| Unauthorized LAPS password retrieval | 4 | 5 | 20 | Critical |
| Excessive service account privileges | 4 | 4 | 16 | High |
| Expired temporary access remains active | 4 | 4 | 16 | High |
| Excessive local administrator access | 3 | 4 | 12 | High |
| Unauthorized JEA administrative command | 3 | 4 | 12 | High |
| Missing privileged account ownership | 3 | 3 | 9 | Medium |
| Minor administrative documentation deficiency | 2 | 2 | 4 | Low |

These are illustrative risk ratings rather than confirmed security findings.

## Planned Security Validation Tests

| Test ID | Validation Test | Expected Result | Status |
|---|---|---|---|
| PAM-001 | Lab network isolation | Authorized lab environment verified | Pending |
| PAM-002 | Active Directory connectivity | Directory services accessible | Pending |
| PAM-003 | Administrative account creation | Approved accounts created | Pending |
| PAM-004 | Standard and administrative account separation | Separate identities verified | Pending |
| PAM-005 | Privileged security group creation | Approved groups established | Pending |
| PAM-006 | Privileged account inventory | Administrative identities documented | Pending |
| PAM-007 | Direct privileged group membership | Direct memberships identified | Pending |
| PAM-008 | Nested privileged group membership | Indirect memberships identified | Pending |
| PAM-009 | Local administrator inventory | Local administrative access documented | Pending |
| PAM-010 | Active Directory delegation | Approved delegated tasks functional | Pending |
| PAM-011 | Unauthorized delegated task | Unauthorized task restricted | Pending |
| PAM-012 | Privileged access request approval | Approval requirements enforced | Pending |
| PAM-013 | Temporary privileged access assignment | Approved temporary access granted | Pending |
| PAM-014 | Temporary privileged access expiration | Expired membership removed | Pending |
| PAM-015 | Post-expiration access validation | Elevated access unavailable after required session refresh | Pending |
| PAM-016 | Unauthorized privileged access request | Request rejected | Pending |
| PAM-017 | JEA role capability configuration | Approved capabilities established | Pending |
| PAM-018 | JEA endpoint configuration | Restricted endpoint available | Pending |
| PAM-019 | Authorized JEA command | Approved command executes | Pending |
| PAM-020 | Unauthorized JEA command | Unapproved command restricted | Pending |
| PAM-021 | Windows LAPS prerequisites | Required prerequisites verified | Pending |
| PAM-022 | Windows LAPS policy configuration | Approved policy applied | Pending |
| PAM-023 | Windows LAPS password backup | Password securely backed up | Pending |
| PAM-024 | Authorized LAPS password retrieval | Approved retrieval succeeds | Pending |
| PAM-025 | Unauthorized LAPS password retrieval | Retrieval restricted | Pending |
| PAM-026 | Windows LAPS password rotation | Password successfully rotated | Pending |
| PAM-027 | Managed service account creation | Approved account established | Pending |
| PAM-028 | Authorized gMSA host validation | Approved host can use account | Pending |
| PAM-029 | Unauthorized gMSA host validation | Unapproved host cannot use account | Pending |
| PAM-030 | Managed service account functionality | Authorized service operates successfully | Pending |
| PAM-031 | Emergency access account validation | Approved recovery access verified | Pending |
| PAM-032 | Privileged security event collection | Applicable events collected | Pending |
| PAM-033 | Excessive privilege detection | Potential excessive access identified | Pending |
| PAM-034 | Privileged access certification | Review decisions documented | Pending |
| PAM-035 | Security risk assessment | Verified findings classified | Pending |
| PAM-036 | Approved security remediation | Authorized corrective actions completed | Pending |
| PAM-037 | Post-remediation authorized access | Required administrative access preserved | Pending |
| PAM-038 | Post-remediation unauthorized access | Unauthorized privileges restricted | Pending |
| PAM-039 | Evidence sanitization | Sensitive information excluded | Pending |
| PAM-040 | Final PAM security audit report | Verified results consolidated | Pending |

## Planned Project Deliverables

| Category | Planned Deliverables |
|---|---|
| Architecture Diagrams | 6 |
| Technical Documents | 25 |
| Implementation Screenshots | 35 |
| PowerShell Automation Scripts | 20 |
| Security Evidence Reports | 20 |
| Reusable Governance Templates | 20 |
| Security Validation Tests | 40 |
| Simulated Security Assessment Scenarios | 18 |

Security validation tests and assessment scenarios will be documented within the project artifacts rather than counted as separate files.

## Repository Structure

```text id="7u8m0q"
05-privileged-access-management/
|
+-- architecture/
|   +-- README.md
|
+-- documentation/
|   +-- README.md
|
+-- evidence/
|   +-- README.md
|
+-- screenshots/
|   +-- README.md
|
+-- scripts/
|   +-- README.md
|
+-- templates/
|   +-- README.md
|
+-- README.md
```

## Repository Navigation

| Folder | Description |
|---|---|
| [Architecture](architecture/) | PAM architecture and security workflows |
| [Documentation](documentation/) | Technical implementation procedures |
| [Evidence](evidence/) | Privileged access audit reports |
| [Screenshots](screenshots/) | Hands-on implementation evidence |
| [Scripts](scripts/) | PowerShell security automation |
| [Templates](templates/) | Privileged access governance documentation |

Folder links will become available as the repository structure is established.

## Implementation Roadmap

| Phase | Implementation Activity | Status |
|---|---|---|
| 01 | Repository setup and documentation planning | In Progress |
| 02 | Lab environment and prerequisite validation | Pending |
| 03 | Administrative account separation | Pending |
| 04 | Privileged security group configuration | Pending |
| 05 | Active Directory administrative delegation | Pending |
| 06 | Privileged account inventory and baseline assessment | Pending |
| 07 | Temporary privileged access simulation | Pending |
| 08 | Just Enough Administration configuration | Pending |
| 09 | Windows LAPS configuration | Pending |
| 10 | Group Managed Service Account configuration | Pending |
| 11 | Emergency access management | Pending |
| 12 | Privileged activity monitoring | Pending |
| 13 | PowerShell security automation | Pending |
| 14 | Privileged access certification | Pending |
| 15 | Security risk assessment | Pending |
| 16 | Approved security remediation | Pending |
| 17 | Post-remediation validation | Pending |
| 18 | Final security audit reporting | Pending |
| 19 | Evidence sanitization and portfolio publication | Pending |

## Security Framework Alignment

This educational project explores security practices associated with the following frameworks.

### NIST Cybersecurity Framework 2.0

- Govern
- Identify
- Protect
- Detect
- Respond
- Recover

### NIST SP 800-53 Revision 5

| Control | Description |
|---|---|
| AC-2 | Account Management |
| AC-3 | Access Enforcement |
| AC-5 | Separation of Duties |
| AC-6 | Least Privilege |
| AC-17 | Remote Access |
| IA-2 | Identification and Authentication |
| IA-4 | Identifier Management |
| IA-5 | Authenticator Management |
| AU-2 | Event Logging |
| AU-6 | Audit Record Review, Analysis, and Reporting |
| AU-9 | Protection of Audit Information |
| AU-12 | Audit Record Generation |
| CA-2 | Control Assessments |
| CA-5 | Plan of Action and Milestones |
| CA-7 | Continuous Monitoring |
| CM-3 | Configuration Change Control |
| CM-5 | Access Restrictions for Change |
| RA-3 | Risk Assessment |

### CIS Critical Security Controls

- Control 4: Secure Configuration of Enterprise Assets and Software
- Control 5: Account Management
- Control 6: Access Control Management
- Control 8: Audit Log Management

### Zero Trust Principles

- Verify explicitly.
- Enforce least privilege.
- Assume breach.
- Continuously evaluate privileged access.
- Reduce unnecessary standing privileges.
- Monitor administrative activities.

This project does not represent formal compliance certification.

## Skills Being Developed

- Identity and Access Management
- Privileged Access Management
- Identity Governance and Administration
- Governance, Risk, and Compliance
- Active Directory administration
- Windows Server administration
- Windows client administration
- Administrative account separation
- Privileged identity governance
- Least privilege enforcement
- Active Directory delegation
- Just-in-Time access management
- Just Enough Administration
- Windows LAPS
- Group Managed Service Accounts
- Emergency access management
- Group Policy administration
- PowerShell scripting
- Security automation
- Privileged group auditing
- Local administrator auditing
- Security event monitoring
- Access certification
- Security risk assessment
- Security remediation
- Change management
- Security control validation
- Technical documentation
- Executive security reporting

## Security and Privacy

All configurations, administrative activities, security assessments, and remediation procedures will be performed within an authorized and isolated virtual lab environment.

All employee identities, organizational resources, business records, and security scenarios are fictional.

The following information will not be published:

- Passwords
- Windows LAPS passwords
- Administrative credentials
- Service account credentials
- Managed service account password material
- Emergency access credentials
- Authentication tokens
- Private cryptographic keys
- Product activation keys
- Sensitive personal information
- Confidential organizational records
- Unsanitized administrative transcripts

Original security evidence will be securely retained outside the public repository.

All public documentation, screenshots, scripts, and reports will be reviewed and sanitized before publication.

## References

- [Microsoft Active Directory Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft Windows LAPS Documentation](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- [Microsoft Just Enough Administration](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/jea/overview)
- [Microsoft Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Active Directory PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Microsoft Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-30 Risk Assessment](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## About the Author

**Almetric Clay**

- Retired United States Army Sergeant First Class (SFC)
- Bachelor of Science in Information and Cybersecurity Operations Student
- ECPI University
- GPA: 4.00
- Expected Graduation: August 2027
- Cybersecurity and Information Technology Professional in Training

My professional interests include Identity and Access Management, Privileged Access Management, Identity Governance and Administration, cybersecurity operations, systems administration, security automation, and enterprise information security.

This portfolio demonstrates the practical application of academic knowledge, technical skills, operational leadership, risk awareness, and structured problem-solving.

## IAM Cybersecurity Portfolio

| Project | Description |
|---|---|
| 01 | [Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab) |
| 02 | [User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding) |
| 03 | [Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control) |
| 04 | [IAM Access Review and Security Audit](https://github.com/Alclay204/04-iam-access-review-security-audit) |
| 05 | Privileged Access Management |

[Return to Main IAM Cybersecurity Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Protect privileged identities. Enforce least privilege. Maintain accountability.**
