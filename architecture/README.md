# Privileged Access Management Architecture

## Overview

This folder contains the proposed enterprise Privileged Access Management (PAM) architecture, administrative security models, privileged access workflows, and infrastructure design for Project 05 of my IAM Cybersecurity Portfolio.

The architecture focuses on protecting privileged identities, reducing standing administrative permissions, enforcing least privilege, securing administrative credentials, and maintaining accountability through security monitoring and access governance.

## Architecture Objectives

- Separate standard and administrative identities.
- Establish secure administrative boundaries.
- Enforce least privilege.
- Reduce unnecessary standing privileges.
- Implement Active Directory administrative delegation.
- Establish temporary privileged access workflows.
- Implement Just Enough Administration.
- Implement Windows LAPS.
- Implement Group Managed Service Accounts.
- Establish emergency access procedures.
- Monitor privileged account activities.
- Establish privileged access certification procedures.
- Support approved security remediation.
- Validate administrative security controls.
- Maintain security evidence and accountability.

## Planned Architecture Diagrams

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-PAM-Enterprise-Architecture.png | Overall PAM infrastructure and security architecture | Pending |
| 02 | 02-Administrative-Account-Separation.png | Standard and privileged identity separation | Pending |
| 03 | 03-JIT-Privileged-Access-Workflow.png | Temporary administrative access lifecycle | Pending |
| 04 | 04-JEA-Security-Architecture.png | Restricted PowerShell administration | Pending |
| 05 | 05-Windows-LAPS-Architecture.png | Local administrator password management | Pending |
| 06 | 06-gMSA-Security-Architecture.png | Managed service account security architecture | Pending |

The individual diagram files will be created during project implementation.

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

## Proposed Virtual Machine Inventory

| Hostname | Operating System | IP Address | Purpose |
|---|---|---|---|
| DC01 | Windows Server 2022 | 192.168.75.10 | Active Directory and DNS |
| CL01 | Windows 11 Pro | 192.168.75.20 | Domain client and Windows LAPS testing |
| SRV01 | Windows Server 2022 | 192.168.75.30 | Proposed member server for JEA and gMSA testing |
| CL02 | Windows 11 Pro | 192.168.75.40 | Optional additional client for security validation |

SRV01 and CL02 are proposed additions and have not yet been deployed.

Additional virtual machines will depend on available hardware resources and implementation requirements.

## Proposed Network Architecture

```mermaid
flowchart TD
    A[VMware Workstation Pro]
    A --> B[VMnet2 Host-Only Network]
    B --> C[192.168.75.0/24]
    C --> D[DC01 - 192.168.75.10]
    C --> E[CL01 - 192.168.75.20]
    C --> F[Proposed SRV01 - 192.168.75.30]
    C --> G[Optional CL02 - 192.168.75.40]
    D --> H[Active Directory and DNS]
    E --> I[Windows LAPS]
    F --> J[JEA and gMSA]
    G --> K[Additional Security Validation]
```

The domain controller will remain separate from routine workstation and member server administration.

JEA and managed service account testing will preferably occur on a dedicated member server rather than the domain controller.

## Active Directory Organizational Unit Architecture

```text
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

Existing organizational units from previous portfolio projects will be reviewed before implementing changes.

## Architecture 01 - Enterprise PAM Security Model

```mermaid
flowchart TD
    A[Identity Governance]
    A --> B[Standard Employee Accounts]
    A --> C[Privileged Administrative Accounts]
    A --> D[Service Accounts]
    B --> E[Standard Business Resources]
    C --> F[Privileged Access Approval]
    F --> G[Delegated Administration]
    F --> H[Temporary Privileged Access]
    F --> I[Just Enough Administration]
    G --> J[Authorized Administrative Tasks]
    H --> J
    I --> J
    D --> K[Managed Service Account Controls]
    L[Windows LAPS] --> M[Protected Workstations]
    J --> N[Privileged Activity Monitoring]
    K --> N
    M --> N
    N --> O[Access Certification]
    O --> P[Security Risk Assessment]
    P --> Q[Approved Remediation]
    Q --> R[Security Validation]
    R --> S[Final PAM Security Audit Report]
```

## Architecture 02 - Administrative Account Separation

### Standard Employee Identity Inventory

| Employee ID | Employee Name | Username | Department | Job Role |
|---|---|---|---|---|
| EMP001 | James Carter | jcarter | IT | Systems Administrator |
| EMP002 | Sarah Mitchell | smitchell | HR | HR Specialist |
| EMP003 | Michael Brooks | mbrooks | Finance | Financial Analyst |
| EMP004 | Jessica Morgan | jmorgan | Operations | Operations Specialist |
| EMP005 | David Wilson | dwilson | Sales | Sales Representative |
| EMP006 | Ashley Parker | aparker | Management | Department Manager |
| EMP007 | Robert Davis | rdavis | Help Desk | IT Support Specialist |

### Proposed Privileged Identity Inventory

| Account | Account Type | Intended Responsibility |
|---|---|---|
| adm.jcarter | Administrative | Authorized systems administration |
| adm.rdavis | Administrative | Delegated help desk administration |
| adm.security01 | Administrative | Security configuration and auditing |
| adm.domain01 | Administrative | Authorized domain administration |
| adm.emergency01 | Emergency Access | Controlled emergency recovery |
| svc.legacy01 | Service Account | Legacy service account assessment |
| gmsa.pam01 | Managed Service Account | Authorized service execution |

All identities are fictional and represent proposed lab accounts.

The managed service account may appear with a trailing dollar sign in Windows account references.

### Administrative Separation Model

```mermaid
flowchart TD
    A[James Carter]
    A --> B[jcarter]
    A --> C[adm.jcarter]
    B --> D[Standard Business Activities]
    C --> E[Approved Systems Administration]
    F[Robert Davis]
    F --> G[rdavis]
    F --> H[adm.rdavis]
    G --> I[Standard Help Desk Activities]
    H --> J[Delegated Administrative Tasks]
    E --> K[Privileged Activity Monitoring]
    J --> K
```

### Administrative Security Boundaries

| Administrative Scope | Protected Resources | Security Requirement |
|---|---|---|
| Domain Control Plane | Domain controllers and directory configuration | Restricted domain administration |
| Member Server Administration | Domain-joined member servers | Approved server administrative permissions |
| Workstation Administration | Domain-joined client computers | Approved local administrative permissions |
| Help Desk Administration | Approved standard employee accounts | Restricted delegated permissions |
| Security Auditing | Approved security logs and audit records | Minimum required audit access |
| Service Execution | Approved application services | Dedicated service identities |

Administrative credentials will not be used for routine business activities.

Domain administrative accounts will not be used for routine workstation administration.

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

Creating security groups does not automatically grant administrative permissions.

Each group must receive explicitly approved permissions through delegation, local group membership, endpoint configuration, or applicable access control assignments.

## Administrative Delegation Architecture

| Delegated Role | Authorized Scope | Proposed Permissions |
|---|---|---|
| Help Desk Administrator | Approved standard employee OUs | Password reset and approved account support |
| Workstation Administrator | Approved workstations | Local workstation administration |
| Server Administrator | Approved member servers | Local member server administration |
| Security Auditor | Approved systems and audit records | Required security log review |
| JEA Operator | Approved PowerShell endpoint | Restricted administrative commands |
| Domain Administrator | Domain infrastructure | Authorized domain-level administration |

Help desk delegation will exclude privileged accounts, emergency accounts, service accounts, and protected administrative identities.

Delegation will be validated using both authorized and unauthorized test cases.

## Architecture 03 - Just-in-Time Privileged Access

### Proposed JIT Security Model

The lab will simulate Just-in-Time access using approved temporary security group memberships and scheduled access revocation.

This implementation will demonstrate time-limited privileged access concepts without requiring a commercial PAM platform.

```mermaid
flowchart TD
    A[Submit Temporary Access Request]
    A --> B[Verify Administrative Identity]
    B --> C[Validate Eligibility]
    C --> D[Review Business Justification]
    D --> E{Access Approved}
    E -->|No| F[Reject and Record Request]
    E -->|Yes| G[Record Approval and Expiration]
    G --> H[Assign Approved Temporary Group]
    H --> I[Perform Authorized Task]
    I --> J[Monitor Administrative Activity]
    J --> K[Access Expiration]
    K --> L[Remove Temporary Group Membership]
    L --> M[Refresh or Terminate Applicable Sessions]
    M --> N[Validate Access Removal]
    N --> O[Close Access Request]
```

### Proposed Temporary Access Policy

| Requirement | Proposed Configuration |
|---|---|
| Eligible Accounts | Approved administrative identities |
| Approval | Simulated independent authorization |
| Maximum Duration | Four hours unless an exception is approved |
| Temporary Group | SG-PAM-JIT-Active |
| Revocation Method | Approved PowerShell automation |
| Scheduled Review | Task Scheduler |
| Activity Monitoring | Windows security events and execution logs |
| Expiration Validation | Membership and effective access testing |

The temporary access group will receive only specifically approved administrative permissions.

It will not be nested into Domain Admins by default.

Scheduled revocation will be designed to handle execution failures and overdue access assignments.

Removing group membership may not immediately invalidate existing authentication tokens or active sessions.

Post-expiration validation will account for these limitations.

Native Active Directory time-to-live membership requires additional forest configuration and is outside the initial simulation scope.

## Architecture 04 - Just Enough Administration

### Proposed JEA Security Model

Just Enough Administration restricts PowerShell administrative capabilities by exposing approved commands and parameters through a controlled session endpoint.

```mermaid
flowchart TD
    A[Authorized Administrative Identity]
    A --> B[SG-PAM-JEA-Operators]
    B --> C[JEA PowerShell Endpoint]
    C --> D[Session Configuration]
    D --> E[Role Capability Configuration]
    E --> F[Approved Commands and Parameters]
    E --> G[Restricted Administrative Commands]
    F --> H[Authorized Task Execution]
    G --> I[Access Restricted]
    H --> J[JEA Session Transcripts]
    I --> J
    J --> K[Security Review]
```

### Proposed JEA Configuration

| Component | Proposed Configuration |
|---|---|
| Target Host | SRV01 |
| Endpoint Name | PAM-HelpDesk |
| Authorized Group | SG-PAM-JEA-Operators |
| Role Capability | PAMHelpDesk |
| Session Configuration | PAM-HelpDesk.pssc |
| Role Capability File | PAMHelpDesk.psrc |
| Session Type | RestrictedRemoteServer |
| Execution Identity | Appropriately scoped virtual account |
| Monitoring | Protected session transcripts and PowerShell logs |

### Proposed Administrative Task Restrictions

| Administrative Task | Expected Authorization |
|---|---|
| Review approved service status | Allowed |
| Review approved system information | Allowed |
| Restart specifically approved test service | Allowed after configuration |
| Modify arbitrary service configuration | Restricted |
| Execute arbitrary scripts | Restricted |
| Modify privileged group membership | Restricted |
| Access unrelated sensitive files | Restricted |
| Modify domain configuration | Restricted |

JEA role capabilities will expose only required commands and explicitly approved parameters.

Commands that permit arbitrary code execution or privilege escalation will not be exposed.

The execution identity will receive only the privileges necessary for approved tasks.

The proposed endpoint will be tested on a member server rather than a domain controller.

## Architecture 05 - Windows LAPS

### Proposed Windows LAPS Security Model

Windows Local Administrator Password Solution will manage and rotate local administrator passwords on supported domain-joined computers.

```mermaid
flowchart TD
    A[Active Directory]
    A --> B[Windows LAPS Schema and Permissions]
    B --> C[Windows LAPS Group Policy]
    C --> D[Domain-Joined Workstation]
    D --> E[Managed Local Administrator Account]
    E --> F[Automatic Password Rotation]
    F --> G[Protected Password Backup to AD]
    H[Authorized LAPS Reader] --> I[Approved Password Retrieval]
    G --> I
    J[Unauthorized User] --> K[Retrieval Restricted]
    I --> L[Authorized Administrative Task]
    L --> M[Password Expiration or Rotation]
    M --> N[Security Monitoring and Validation]
    K --> N
```

### Proposed Windows LAPS Configuration

| Component | Proposed Configuration |
|---|---|
| Target Computer | CL01 |
| Optional Additional Target | CL02 |
| Target OU | Corporate/Computers/Workstations |
| Backup Directory | Windows Server Active Directory |
| Password Age | 30 days |
| Password Length | 20 characters |
| Password Complexity | Approved supported complexity policy |
| Authorized Readers | SG-PAM-LAPS-Readers |
| Authorized Resetters | SG-PAM-LAPS-Resetters |
| Password Encryption | Enabled if prerequisites are satisfied |
| Monitoring | Windows LAPS Operational logs |

### Windows LAPS Prerequisites

- Supported Windows operating systems.
- Required operating system updates.
- Active Directory connectivity.
- Windows LAPS PowerShell module availability.
- Required Active Directory schema extensions.
- Approved computer self-permissions.
- Approved password retrieval permissions.
- Supported domain functional level for password encryption.
- Appropriate Group Policy configuration.
- Review of existing extended rights on managed computer OUs.

Windows LAPS schema preparation requires appropriate administrative authorization.

Schema changes will be reviewed before execution.

Password encryption in Active Directory requires a domain functional level of Windows Server 2016 or later.

The domain functional level will be verified rather than assumed.

### Windows LAPS Security Validation

| Test | Expected Result |
|---|---|
| Group Policy application | Approved LAPS policy applied |
| Password backup | Password securely backed up |
| Authorized password retrieval | Retrieval succeeds |
| Unauthorized password retrieval | Retrieval restricted |
| Password expiration | Approved expiration operation succeeds |
| Password rotation | Managed password changes successfully |
| Operational logging | Applicable events recorded |

Actual LAPS passwords will never appear in public screenshots, scripts, reports, or transcripts.

## Architecture 06 - Group Managed Service Accounts

### Proposed gMSA Security Model

Group Managed Service Accounts provide automatically managed credentials for supported Windows services and applications.

```mermaid
flowchart TD
    A[Active Directory Domain Services]
    A --> B[Key Distribution Service Root Key]
    B --> C[Group Managed Service Account]
    D[SG-PAM-gMSA-Hosts] --> E[Authorized Member Server]
    C --> E
    E --> F[Approved Windows Service]
    F --> G[Managed Service Authentication]
    H[Unauthorized Host] --> I[Managed Password Retrieval Restricted]
    G --> J[Service Functionality Validation]
    I --> J
    J --> K[Security Monitoring and Reporting]
```

### Proposed Managed Service Account Configuration

| Component | Proposed Configuration |
|---|---|
| Account Name | gmsa.pam01 |
| Account Type | Group Managed Service Account |
| Authorized Host | SRV01 |
| Authorized Host Group | SG-PAM-gMSA-Hosts |
| Password Management | Active Directory managed |
| Service Assignment | Approved compatible lab service |
| Domain Administrative Membership | Not authorized |
| Account Ownership | Documented simulated service owner |
| Review Frequency | Quarterly |

### Managed Service Account Prerequisites

- Supported Active Directory infrastructure.
- Supported Windows Server operating system.
- Active Directory PowerShell module.
- Key Distribution Service root key.
- Required root key availability and replication timing.
- Approved managed service account host permissions.
- Supported service or application.
- Required service logon permissions.
- Approved service account configuration.

The KDS root key will be reviewed before creating additional keys.

Normal KDS root key availability requirements will be observed.

Any single-domain-controller lab-only timing adjustment must be explicitly documented and must not be treated as a production procedure.

### Managed Service Account Validation

| Test | Expected Result |
|---|---|
| KDS root key verification | Required root key available |
| Managed service account creation | Account created successfully |
| Authorized host configuration | Approved host documented |
| Account installation | Account installed on authorized host |
| Managed service account test | Account validation succeeds |
| Unauthorized host assessment | Managed password retrieval restricted |
| Service functionality | Approved service operates successfully |
| Privilege assessment | Unnecessary administrative privileges absent |

Managed service account password material will never be extracted or published.

## Emergency Access Architecture

```mermaid
flowchart TD
    A[Emergency Access Requirement]
    A --> B[Verify Emergency Condition]
    B --> C[Document Authorization]
    C --> D[Retrieve Protected Emergency Credentials]
    D --> E[Perform Approved Recovery Activity]
    E --> F[Monitor Administrative Activity]
    F --> G[Restore Normal Administrative Operations]
    G --> H[Rotate Emergency Credentials]
    H --> I[Review Security Events]
    I --> J[Document and Close Emergency Access Record]
```

### Emergency Access Requirements

- Maintain a documented emergency account owner.
- Protect emergency credentials outside the public repository.
- Restrict emergency account usage.
- Maintain appropriate recovery access.
- Document emergency account activation or usage.
- Monitor emergency administrative activities.
- Rotate credentials after use where appropriate.
- Review emergency access monthly and after each use.
- Validate recovery procedures periodically.

Emergency access controls must not create an unrecoverable administrative lockout.

## Privileged Activity Monitoring Architecture

| Monitoring Source | Purpose |
|---|---|
| Windows Security Logs | Authentication and privileged account activity |
| Active Directory Audit Events | Account and group membership changes |
| PowerShell Operational Logs | Administrative PowerShell activity |
| JEA Session Transcripts | Restricted administrative session records |
| Windows LAPS Operational Logs | Password management activity |
| Task Scheduler Operational Logs | Temporary access revocation execution |
| Group Policy Records | Administrative security policy configuration |
| Access Request Records | Privileged access authorization |
| Remediation Records | Approved corrective actions |

### Planned Windows Security Event Types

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

Event availability depends on applicable audit policies, access permissions, and system configurations.

Directory service change events may require appropriate object auditing configurations.

Security events will be correlated with approved administrative activities.

## Privileged Access Governance Roles

| Governance Role | Responsibility |
|---|---|
| IAM Administrator | Privileged identity lifecycle management |
| Systems Administrator | Approved infrastructure administration |
| Help Desk Administrator | Restricted account support |
| Security Administrator | Security configuration and monitoring |
| Security Auditor | Independent security assessment |
| Resource Owner | Privileged access authorization |
| Risk Owner | Security risk treatment and acceptance |
| Emergency Access Custodian | Emergency access protection and review |

All independent governance and approval responsibilities are simulated within this educational lab.

## Privileged Access Review Schedule

| Review Category | Proposed Frequency |
|---|---|
| Privileged account inventory | Monthly |
| Privileged group memberships | Monthly |
| Local administrator memberships | Monthly |
| Temporary privileged access | At expiration |
| JEA endpoint permissions | Monthly and after configuration changes |
| Windows LAPS permissions | Monthly |
| Managed service account ownership | Quarterly |
| Emergency access accounts | Monthly and after each use |
| Administrative activity logs | Weekly |
| Security risk and remediation | Monthly |

## Security Risk Assessment Architecture

Risk Score = Likelihood x Impact

Likelihood and impact will each be rated on a scale from 1 to 5.

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

### Illustrative Privileged Access Risks

| Simulated Finding | Likelihood | Impact | Score | Severity |
|---|---|---|---|---|
| Unauthorized Domain Admin membership | 4 | 5 | 20 | Critical |
| Unauthorized LAPS password retrieval | 4 | 5 | 20 | Critical |
| Excessive service account privileges | 4 | 4 | 16 | High |
| Expired temporary access remains active | 4 | 4 | 16 | High |
| Excessive local administrator access | 3 | 4 | 12 | High |
| Unauthorized JEA administrative command | 3 | 4 | 12 | High |
| Missing privileged account ownership | 3 | 3 | 9 | Medium |
| Minor administrative documentation deficiency | 2 | 2 | 4 | Low |

These risk ratings are illustrative and do not represent confirmed security findings.

## Architecture Validation Tests

| Test ID | Validation Test | Expected Result | Status |
|---|---|---|---|
| ARCH-001 | Virtual network isolation | Authorized lab network verified | Pending |
| ARCH-002 | Domain controller connectivity | Active Directory accessible | Pending |
| ARCH-003 | DNS configuration | Domain name resolution functional | Pending |
| ARCH-004 | Domain membership | Approved computers joined | Pending |
| ARCH-005 | Organizational unit structure | Approved OUs established | Pending |
| ARCH-006 | Administrative account separation | Standard and privileged identities separated | Pending |
| ARCH-007 | Privileged security group structure | Approved groups established | Pending |
| ARCH-008 | Administrative delegation | Approved tasks functional | Pending |
| ARCH-009 | Unauthorized delegated access | Unapproved tasks restricted | Pending |
| ARCH-010 | Temporary access architecture | Approved access lifecycle functional | Pending |
| ARCH-011 | Temporary access expiration | Expired access removed and validated | Pending |
| ARCH-012 | JEA role capability configuration | Restricted commands established | Pending |
| ARCH-013 | JEA endpoint security | Unauthorized commands restricted | Pending |
| ARCH-014 | Windows LAPS prerequisites | Required prerequisites verified | Pending |
| ARCH-015 | Windows LAPS permissions | Authorized retrieval only | Pending |
| ARCH-016 | Windows LAPS rotation | Managed password rotation verified | Pending |
| ARCH-017 | gMSA prerequisites | Required infrastructure verified | Pending |
| ARCH-018 | gMSA host authorization | Approved hosts validated | Pending |
| ARCH-019 | Emergency access architecture | Approved recovery procedures verified | Pending |
| ARCH-020 | Security monitoring and evidence protection | Applicable logs collected and protected | Pending |

## Architecture Implementation Safeguards

- Verify the authorized lab domain before implementation.
- Review existing Active Directory configurations.
- Preserve required administrative access.
- Validate operating system prerequisites.
- Document schema changes before execution.
- Establish appropriate recovery procedures.
- Create suitable lab backups before major changes.
- Validate delegated administrative permissions.
- Restrict temporary access to approved resources.
- Monitor temporary access expiration.
- Restrict JEA commands and execution identities.
- Protect Windows LAPS credentials.
- Restrict managed service account host permissions.
- Preserve required service functionality.
- Record approved configuration changes.
- Establish rollback procedures.
- Validate security controls after implementation.
- Sanitize public documentation and evidence.

## Security Framework Alignment

This educational project explores security practices associated with:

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
- AC-17: Remote Access
- IA-2: Identification and Authentication
- IA-4: Identifier Management
- IA-5: Authenticator Management
- AU-2: Event Logging
- AU-6: Audit Record Review, Analysis, and Reporting
- AU-9: Protection of Audit Information
- AU-12: Audit Record Generation
- CA-2: Control Assessments
- CA-5: Plan of Action and Milestones
- CA-7: Continuous Monitoring
- CM-3: Configuration Change Control
- CM-5: Access Restrictions for Change
- RA-3: Risk Assessment

### CIS Critical Security Controls

- Control 4: Secure Configuration of Enterprise Assets and Software
- Control 5: Account Management
- Control 6: Access Control Management
- Control 8: Audit Log Management

### Zero Trust Principles

- Verify explicitly.
- Enforce least privilege.
- Assume breach.
- Reduce unnecessary standing privileges.
- Continuously evaluate privileged access.
- Monitor administrative activities.

This project does not represent formal compliance certification.

## Skills Being Developed

- Privileged Access Management
- Identity and Access Management
- Identity Governance and Administration
- Enterprise security architecture
- Active Directory administration
- Administrative account separation
- Active Directory delegation
- Least privilege enforcement
- Just-in-Time access management
- Just Enough Administration
- Windows LAPS
- Group Managed Service Accounts
- Emergency access management
- Group Policy administration
- PowerShell security automation
- Administrative security monitoring
- Security risk assessment
- Security control validation
- Governance, Risk, and Compliance
- Technical architecture documentation

## Security and Privacy

All configurations and security assessments will be performed within an authorized and isolated virtual lab environment.

All employee identities, administrative identities, business resources, and security scenarios are fictional.

The following information will not be published:

- Administrative passwords
- Windows LAPS passwords
- Service account credentials
- Managed service account password material
- Emergency access credentials
- Authentication tokens
- Private cryptographic keys
- Product activation keys
- Sensitive personal information
- Confidential organizational records
- Unsanitized administrative transcripts

Original security evidence will be retained securely outside the public repository.

## Architecture Development Progress

| Architecture Component | Planned | Completed |
|---|---|---|
| Enterprise PAM architecture | 1 | 0 |
| Administrative account separation | 1 | 0 |
| Just-in-Time access architecture | 1 | 0 |
| Just Enough Administration architecture | 1 | 0 |
| Windows LAPS architecture | 1 | 0 |
| Managed service account architecture | 1 | 0 |
| Total | 6 | 0 |

## References

- [Microsoft Active Directory Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft Windows LAPS Documentation](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- [Microsoft Just Enough Administration](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/jea/overview)
- [Microsoft Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - Privileged Access Management architecture requirements have been established.

Individual architecture diagrams, administrative security configurations, automation scripts, and validation results will be developed during hands-on implementation.

## Navigation

- [Return to Project 5](../README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Project 04: IAM Access Review and Security Audit](https://github.com/Alclay204/04-iam-access-review-security-audit)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Secure the privileged identity. Restrict the administrative task. Validate the access.**
