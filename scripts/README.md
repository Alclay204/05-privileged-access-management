# Privileged Access Management PowerShell Automation

## Overview

This folder contains the planned PowerShell automation scripts for Project 05 of my IAM Cybersecurity Portfolio.

The scripts will demonstrate automated privileged identity management, administrative account separation, least privilege enforcement, temporary privileged access, Just Enough Administration, Windows LAPS, managed service accounts, privileged activity monitoring, and security remediation.

All scripts will be developed, tested, and validated within an authorized and isolated virtual lab environment.

## Automation Objectives

- Automate administrative account creation.
- Establish privileged security groups.
- Configure approved administrative delegation.
- Inventory privileged identities.
- Audit direct and nested privileged memberships.
- Audit local administrator permissions.
- Automate approved temporary privileged access.
- Revoke expired administrative permissions.
- Configure Just Enough Administration.
- Validate restricted administrative commands.
- Configure Windows LAPS.
- Audit Windows LAPS security settings.
- Configure Group Managed Service Accounts.
- Validate managed service account functionality.
- Collect privileged security events.
- Identify excessive administrative privileges.
- Automate privileged access certification.
- Perform approved security remediation.
- Generate professional PAM security audit reports.
- Maintain administrative accountability.

## Planned PowerShell Automation Scripts

| ID | Script Name | Purpose | Status |
|---|---|---|---|
| 01 | 01-New-PrivilegedAccounts.ps1 | Create approved administrative identities | Pending |
| 02 | 02-New-PAMSecurityGroups.ps1 | Create privileged access security groups | Pending |
| 03 | 03-Set-AdministrativeDelegation.ps1 | Configure approved delegated permissions | Pending |
| 04 | 04-Get-PrivilegedAccountInventory.ps1 | Inventory privileged accounts | Pending |
| 05 | 05-Get-PrivilegedGroupAudit.ps1 | Review direct and nested privileged memberships | Pending |
| 06 | 06-Get-LocalAdministratorAudit.ps1 | Audit local administrator memberships | Pending |
| 07 | 07-Grant-TemporaryPrivilegedAccess.ps1 | Assign approved temporary access | Pending |
| 08 | 08-Revoke-ExpiredPrivilegedAccess.ps1 | Revoke verified expired access | Pending |
| 09 | 09-New-JEARoleCapability.ps1 | Create restricted administrative role capabilities | Pending |
| 10 | 10-Register-JEAEndpoint.ps1 | Configure approved JEA session endpoints | Pending |
| 11 | 11-Test-JEAAccess.ps1 | Validate restricted administrative tasks | Pending |
| 12 | 12-Initialize-WindowsLAPS.ps1 | Prepare approved Windows LAPS configuration | Pending |
| 13 | 13-Get-LAPSSecurityAudit.ps1 | Review LAPS configuration without exposing passwords | Pending |
| 14 | 14-New-ManagedServiceAccount.ps1 | Create approved managed service accounts | Pending |
| 15 | 15-Test-ManagedServiceAccount.ps1 | Validate managed service account functionality | Pending |
| 16 | 16-Get-PrivilegedSecurityEvents.ps1 | Collect relevant privileged activity events | Pending |
| 17 | 17-Find-ExcessivePrivileges.ps1 | Identify potential excessive privileges | Pending |
| 18 | 18-Export-PrivilegedAccessReview.ps1 | Generate privileged access certification records | Pending |
| 19 | 19-Invoke-PAMRemediation.ps1 | Perform approved security remediation | Pending |
| 20 | 20-Generate-PAMAuditReport.ps1 | Generate consolidated PAM security audit report | Pending |

Individual PowerShell scripts have not yet been developed or tested.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Network Address | 192.168.75.0/24 |
| Subnet Mask | 255.255.255.0 |
| Domain | corp.example.test |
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

SRV01 and CL02 remain proposed additions to the lab environment.

## PowerShell Modules

| Module | Purpose |
|---|---|
| ActiveDirectory | Active Directory identity and group administration |
| GroupPolicy | Group Policy configuration and reporting |
| LAPS | Windows LAPS configuration and assessment |
| Microsoft.PowerShell.LocalAccounts | Local account and group administration |
| Microsoft.PowerShell.Security | Security configuration and permissions |
| Microsoft.PowerShell.Management | System and service administration |
| Microsoft.PowerShell.Utility | Data processing and reporting |
| Microsoft.PowerShell.Diagnostics | Security event collection |
| Microsoft.PowerShell.Core | PowerShell session and remoting functionality |
| ScheduledTasks | Temporary access revocation scheduling |
| Kds | Key Distribution Service administration |

Module availability will be verified on the applicable host before script execution.

The LocalAccounts module will be used on supported member servers and workstations rather than for local account administration on domain controllers.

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

All accounts are fictional lab identities.

## Proposed Privileged Security Groups

| Group Name | Purpose |
|---|---|
| SG-PAM-HelpDesk-Admins | Delegated help desk administration |
| SG-PAM-Server-Admins | Authorized member server administration |
| SG-PAM-Workstation-Admins | Authorized workstation administration |
| SG-PAM-Security-Auditors | Approved security audit access |
| SG-PAM-JEA-Operators | Restricted PowerShell administration |
| SG-PAM-JIT-Eligible | Temporary privileged access eligibility |
| SG-PAM-JIT-Active | Approved temporary administrative access |
| SG-PAM-LAPS-Readers | Authorized LAPS password retrieval |
| SG-PAM-LAPS-Resetters | Authorized password expiration management |
| SG-PAM-gMSA-Hosts | Authorized managed service account hosts |

Group creation does not automatically grant administrative privileges.

## Automation Workflow

```mermaid
flowchart TD
    A[Verify Authorized Lab Environment]
    A --> B[Validate PowerShell Prerequisites]
    B --> C[Import Approved Configuration Data]
    C --> D[Inventory Existing Security Configuration]
    D --> E[Compare Against Approved Baseline]
    E --> F{Configuration Change Required}
    F -->|No| G[Generate Assessment Report]
    F -->|Yes| H[Verify Change Authorization]
    H --> I[Preview Proposed Changes]
    I --> J[Preserve Existing Configuration]
    J --> K[Execute Approved Changes]
    K --> L[Validate Security Controls]
    L --> M[Review Execution Results]
    M --> N[Generate Security Evidence]
    G --> N
    N --> O[Sanitize Public Evidence]
    O --> P[Publish Approved Portfolio Artifacts]
```

## Script Classification

| Classification | Description |
|---|---|
| Read-Only Assessment | Collect existing security configuration |
| Configuration Management | Create or modify approved security settings |
| Access Lifecycle Management | Assign or revoke approved privileges |
| Security Validation | Verify expected security control behavior |
| Security Remediation | Correct verified security deficiencies |
| Reporting | Generate structured audit and governance reports |

Configuration-changing scripts will remain separate from read-only assessment scripts.

## Script Development Specifications

### Script 01 - New Privileged Accounts

Filename: 01-New-PrivilegedAccounts.ps1

Purpose:

- Import approved administrative account definitions.
- Validate account naming conventions.
- Verify account ownership.
- Create approved administrative identities.
- Place accounts in approved organizational units.
- Prevent duplicate account creation.
- Record account creation results.
- Avoid unnecessary privileged group assignments.

Passwords will be supplied through approved secure mechanisms and will not be embedded in scripts.

### Script 02 - New PAM Security Groups

Filename: 02-New-PAMSecurityGroups.ps1

Purpose:

- Create approved privileged security groups.
- Validate group names and organizational units.
- Verify group scope and category.
- Prevent duplicate group creation.
- Document group ownership.
- Export security group inventory.

Administrative permissions will be configured separately.

### Script 03 - Set Administrative Delegation

Filename: 03-Set-AdministrativeDelegation.ps1

Purpose:

- Validate approved delegation requirements.
- Review existing Active Directory permissions.
- Configure restricted administrative delegation.
- Exclude protected administrative identities.
- Restrict help desk permissions to approved OUs.
- Preserve previous access control configuration.
- Validate authorized and unauthorized tasks.

Delegation changes will require explicit authorization and rollback planning.

### Script 04 - Get Privileged Account Inventory

Filename: 04-Get-PrivilegedAccountInventory.ps1

Purpose:

- Identify administrative accounts.
- Review privileged group memberships.
- Identify service accounts.
- Review account status.
- Document account ownership.
- Compare administrative responsibilities against approved records.
- Export privileged account inventory.

Account naming conventions alone will not determine whether an account is privileged.

Illustrative inspection command:

```powershell
Get-ADUser -Filter 'SamAccountName -like "adm.*"' `
    -Properties Enabled, LastLogonDate |
    Select-Object Name, SamAccountName, Enabled, LastLogonDate
```

### Script 05 - Get Privileged Group Audit

Filename: 05-Get-PrivilegedGroupAudit.ps1

Purpose:

- Inventory built-in privileged groups.
- Inventory custom PAM security groups.
- Identify direct group memberships.
- Identify nested privileged memberships.
- Document membership paths.
- Compare memberships against approved assignments.
- Identify potential unauthorized privileged access.

Illustrative inspection commands:

```powershell
Get-ADGroupMember -Identity "Domain Admins"
```

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Recursive
```

Complete nested membership paths will require additional group traversal logic.

### Script 06 - Get Local Administrator Audit

Filename: 06-Get-LocalAdministratorAudit.ps1

Purpose:

- Inventory local administrator memberships.
- Identify local and domain administrative identities.
- Compare memberships against approved baselines.
- Identify excessive local administrator permissions.
- Export host-specific assessment results.

Illustrative inspection command:

```powershell
Get-LocalGroupMember -SID "S-1-5-32-544" |
    Select-Object Name, ObjectClass, PrincipalSource
```

This command will be executed on supported member servers and workstations.

### Script 07 - Grant Temporary Privileged Access

Filename: 07-Grant-TemporaryPrivilegedAccess.ps1

Purpose:

- Import approved privileged access requests.
- Verify administrative account eligibility.
- Validate independent simulated approval.
- Validate the requested administrative scope.
- Record access start and expiration timestamps.
- Assign approved temporary group membership.
- Prevent unauthorized or duplicate assignments.
- Record access assignment results.

The proposed temporary access group is SG-PAM-JIT-Active.

The default maximum approved duration will be four hours unless an exception is authorized.

Temporary group membership will not automatically grant Domain Admin privileges.

### Script 08 - Revoke Expired Privileged Access

Filename: 08-Revoke-ExpiredPrivilegedAccess.ps1

Purpose:

- Review approved temporary access records.
- Identify expired assignments.
- Validate account and group identifiers.
- Revoke verified expired group memberships.
- Detect failed revocation attempts.
- Record overdue assignments.
- Preserve required administrative access.
- Generate revocation results.
- Validate effective access after applicable session refresh.

The proposed scheduled task name is PAM-RevokeExpiredAccess.

Removing group membership may not immediately invalidate existing authentication tokens or active sessions.

The revocation process will account for overlapping approved access assignments and existing memberships.

### Script 09 - New JEA Role Capability

Filename: 09-New-JEARoleCapability.ps1

Purpose:

- Define approved administrative tasks.
- Establish restricted PowerShell role capabilities.
- Configure approved visible commands.
- Restrict command parameters.
- Prevent unnecessary administrative capabilities.
- Validate role capability configuration.

The proposed role capability name is PAMHelpDesk.

The planned role capability file is PAMHelpDesk.psrc.

Commands permitting arbitrary code execution will not be exposed.

### Script 10 - Register JEA Endpoint

Filename: 10-Register-JEAEndpoint.ps1

Purpose:

- Verify PowerShell remoting prerequisites.
- Validate the approved member server.
- Configure restricted session settings.
- Map approved security groups to role capabilities.
- Configure an appropriately scoped execution identity.
- Establish protected session transcript storage.
- Register the approved JEA endpoint.
- Validate endpoint availability.

Proposed configuration:

| Component | Configuration |
|---|---|
| Target Host | SRV01 |
| Endpoint Name | PAM-HelpDesk |
| Authorized Group | SG-PAM-JEA-Operators |
| Role Capability | PAMHelpDesk |
| Session Configuration | PAM-HelpDesk.pssc |
| Role Capability File | PAMHelpDesk.psrc |
| Session Type | RestrictedRemoteServer |

JEA implementation will preferably occur on a dedicated member server.

### Script 11 - Test JEA Access

Filename: 11-Test-JEAAccess.ps1

Purpose:

- Validate authorized endpoint connectivity.
- Validate unauthorized endpoint restrictions.
- Test approved administrative commands.
- Test restricted administrative commands.
- Validate approved command parameters.
- Validate restricted command parameters.
- Review execution identity permissions.
- Review protected session transcripts.
- Export security validation results.

Illustrative endpoint inspection:

```powershell
Get-PSSessionConfiguration -Name "PAM-HelpDesk"
```

Actual authorization testing will use the applicable non-administrative or delegated test identity.

### Script 12 - Initialize Windows LAPS

Filename: 12-Initialize-WindowsLAPS.ps1

Purpose:

- Verify operating system support.
- Verify Windows LAPS module availability.
- Review Active Directory schema requirements.
- Verify domain functional level.
- Review existing extended rights.
- Prepare approved schema changes where required.
- Configure approved computer self-permissions.
- Configure authorized password retrieval permissions.
- Configure authorized password expiration permissions.
- Document Group Policy requirements.
- Validate approved policy configuration.

Illustrative prerequisite checks:

```powershell
Get-Module -ListAvailable -Name LAPS
```

```powershell
Get-ADDomain |
    Select-Object DNSRoot, DomainMode
```

Schema modifications require separate authorization and appropriate recovery planning.

Schema changes will not be treated as routine reversible operations.

### Script 13 - Get LAPS Security Audit

Filename: 13-Get-LAPSSecurityAudit.ps1

Purpose:

- Inventory Windows LAPS-managed computers.
- Review password expiration metadata.
- Review authorized retrieval permissions.
- Review authorized password expiration permissions.
- Assess password encryption configuration.
- Review Windows LAPS Operational events.
- Identify potential excessive retrieval permissions.
- Export sanitized assessment results.

Illustrative metadata inspection:

```powershell
Get-ADComputer -Identity "CL01" `
    -Properties msLAPS-PasswordExpirationTime |
    Select-Object Name, msLAPS-PasswordExpirationTime
```

This command requires the applicable Windows LAPS schema.

Illustrative operational event collection:

```powershell
Get-WinEvent `
    -LogName "Microsoft-Windows-LAPS/Operational" `
    -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName
```

Actual managed passwords will not be included in audit reports or public evidence.

### Script 14 - New Managed Service Account

Filename: 14-New-ManagedServiceAccount.ps1

Purpose:

- Verify Active Directory prerequisites.
- Review existing KDS root keys.
- Validate required root key availability.
- Verify authorized managed service account hosts.
- Create the approved managed service account.
- Configure authorized host permissions.
- Document service ownership.
- Preserve required service functionality.

Proposed configuration:

| Component | Configuration |
|---|---|
| Account Name | gmsa.pam01 |
| Authorized Host | SRV01 |
| Authorized Host Group | SG-PAM-gMSA-Hosts |
| Password Management | Active Directory managed |
| Service Assignment | Approved compatible lab service |
| Domain Administrative Membership | Not authorized |

Illustrative prerequisite inspection:

```powershell
Get-KdsRootKey
```

The required KDS root key availability and replication timing will be verified.

Additional root keys will not be created unnecessarily.

### Script 15 - Test Managed Service Account

Filename: 15-Test-ManagedServiceAccount.ps1

Purpose:

- Verify managed service account configuration.
- Review approved host permissions.
- Validate authorized account usage.
- Validate unauthorized host restrictions.
- Verify approved service execution.
- Assess unnecessary administrative privileges.
- Export managed service account validation results.

Illustrative inventory command:

```powershell
Get-ADServiceAccount -Filter * `
    -Properties Enabled, PrincipalsAllowedToRetrieveManagedPassword |
    Select-Object Name, Enabled, PrincipalsAllowedToRetrieveManagedPassword
```

Illustrative host validation command:

```powershell
Test-ADServiceAccount -Identity "gmsa.pam01"
```

A successful account test alone does not prove that the intended service is functioning.

Service functionality will be validated separately.

### Script 16 - Get Privileged Security Events

Filename: 16-Get-PrivilegedSecurityEvents.ps1

Purpose:

- Collect applicable Windows security events.
- Review administrative logon activity.
- Review privileged group membership changes.
- Review administrative process creation.
- Review scheduled task activity.
- Review service installation events.
- Review PowerShell Operational events.
- Review Windows LAPS Operational events.
- Correlate activity with approved access records.
- Export sanitized security event evidence.

Illustrative event collection:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4624, 4625, 4672, 4728, 4729, 4732, 4733
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 100 |
    Select-Object TimeCreated, Id, ProviderName
```

Event availability depends on audit policies, system configurations, and access permissions.

### Script 17 - Find Excessive Privileges

Filename: 17-Find-ExcessivePrivileges.ps1

Purpose:

- Compare existing administrative access against approved baselines.
- Identify unauthorized privileged memberships.
- Identify excessive nested privileges.
- Identify excessive local administrator permissions.
- Identify excessive delegated permissions.
- Identify expired temporary administrative access.
- Identify unnecessary service account privileges.
- Identify potential unauthorized LAPS retrieval permissions.
- Generate potential security findings.

Potential findings will require manual verification before remediation.

### Script 18 - Export Privileged Access Review

Filename: 18-Export-PrivilegedAccessReview.ps1

Purpose:

- Import privileged account inventories.
- Import approved administrative assignments.
- Review account ownership.
- Review business justification.
- Review temporary administrative access.
- Review approved exceptions.
- Generate privileged access certification records.
- Track review decisions.
- Export remediation requirements.

Proposed certification decisions:

- Certify
- Modify
- Revoke
- Investigate
- Exception
- Pending

### Script 19 - Invoke PAM Remediation

Filename: 19-Invoke-PAMRemediation.ps1

Purpose:

- Import verified security findings.
- Validate approved corrective actions.
- Confirm the authorized lab environment.
- Preserve previous security configurations.
- Preview proposed changes.
- Perform explicitly approved remediation.
- Record execution results.
- Validate required administrative access.
- Validate unauthorized access removal.
- Preserve required service functionality.
- Document residual risk.

Illustrative change preview:

```powershell
Remove-ADGroupMember `
    -Identity "SG-PAM-JIT-Active" `
    -Members "adm.jcarter" `
    -WhatIf
```

This example demonstrates change preview only.

Actual remediation requires verified expiration, authorization, and confirmation that no other approved assignment requires the membership.

### Script 20 - Generate PAM Audit Report

Filename: 20-Generate-PAMAuditReport.ps1

Purpose:

- Import privileged account inventories.
- Import privileged group assessment results.
- Import local administrator assessment results.
- Import JIT access validation results.
- Import JEA security assessment results.
- Import Windows LAPS assessment results.
- Import managed service account assessment results.
- Import security event evidence.
- Import access certification decisions.
- Import confirmed security findings.
- Calculate security risk classifications.
- Summarize remediation activities.
- Summarize security validation results.
- Generate a consolidated PAM security audit report.

Expected report:

FinalPAMAuditReport.md

The report will distinguish actual findings, illustrative examples, unexecuted tests, and implementation limitations.

## Planned Automation Input Files

| Filename | Purpose |
|---|---|
| PrivilegedAccountInventory.csv | Approved privileged identity baseline |
| ApprovedPrivilegedGroupMemberships.csv | Approved administrative group assignments |
| AdministrativeDelegationMatrix.csv | Approved delegated administrative permissions |
| LocalAdministratorBaseline.csv | Approved local administrator memberships |
| PrivilegedAccessRequestRegister.csv | Approved temporary access requests |
| JEACommandAuthorizationMatrix.csv | Approved JEA commands and parameters |
| LAPSPermissionBaseline.csv | Approved Windows LAPS permissions |
| ManagedServiceAccountInventory.csv | Approved service accounts and host assignments |
| AccessExceptionRegister.csv | Documented administrative access exceptions |
| ApprovedRemediationActions.csv | Verified and approved corrective actions |

These input files will be developed as reusable governance templates.

## Planned Security Evidence Reports

| ID | Filename | Purpose |
|---|---|---|
| 01 | PrivilegedAccountInventory.csv | Privileged identity inventory |
| 02 | PrivilegedGroupAudit.csv | Direct and nested privileged memberships |
| 03 | LocalAdministratorAudit.csv | Local administrative permissions |
| 04 | AdministrativeDelegationAudit.csv | Delegated administrative permissions |
| 05 | JITAccessAssignments.csv | Approved temporary access assignments |
| 06 | JITRevocationResults.csv | Expired access revocation results |
| 07 | JEARoleCapabilityAudit.csv | Restricted PowerShell role assessment |
| 08 | JEAValidationResults.csv | Authorized and unauthorized command testing |
| 09 | WindowsLAPSConfigurationAudit.csv | Windows LAPS configuration assessment |
| 10 | WindowsLAPSPermissionAudit.csv | Password retrieval and expiration permissions |
| 11 | WindowsLAPSValidationResults.csv | Password management validation |
| 12 | ManagedServiceAccountAudit.csv | Managed service account inventory |
| 13 | ManagedServiceAccountValidation.csv | Host authorization and service validation |
| 14 | EmergencyAccessReview.csv | Emergency access governance assessment |
| 15 | PrivilegedSecurityEvents.csv | Sanitized administrative security events |
| 16 | ExcessivePrivileges.csv | Potential excessive administrative access |
| 17 | PrivilegedAccessCertification.csv | Privileged access review decisions |
| 18 | SecurityFindingsRegister.csv | Verified security findings and risk ratings |
| 19 | PAMRemediationTracking.csv | Approved corrective actions and validation |
| 20 | FinalPAMAuditReport.md | Consolidated PAM security audit report |

Additional execution logs and validation records may support these primary evidence reports.

Approved baseline files and observed evidence reports will be maintained in separate directories to prevent accidental overwriting.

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

Additional monitoring sources:

- PowerShell Operational logs.
- PowerShell script block logging where configured.
- JEA session transcripts.
- Windows LAPS Operational logs.
- Task Scheduler Operational logs.

Security logs will not be cleared solely to generate portfolio evidence.

## PowerShell Script Development Standards

Each script will include applicable documentation and security controls:

- Script name.
- Author.
- Version.
- Creation date.
- Script purpose.
- Supported operating systems.
- Required PowerShell modules.
- Required administrative permissions.
- Input parameters.
- Input validation.
- Environment validation.
- Error handling.
- Execution logging.
- Output documentation.
- Security considerations.
- Example usage.
- Confirmation requirements.
- Rollback considerations.
- Validation procedures.

Configuration-changing scripts will support ShouldProcess, WhatIf, and Confirm where technically applicable.

Scripts will not contain hardcoded credentials.

## Proposed Script Header Template

```powershell
<#
.SYNOPSIS
    Brief description of the script.

.DESCRIPTION
    Detailed explanation of the automation purpose.

.PARAMETER InputPath
    Path to the approved configuration input file.

.PARAMETER OutputPath
    Path to the sanitized output report.

.EXAMPLE
    Documented example of approved script usage.

.NOTES
    Author: Almetric Clay
    Project: Privileged Access Management
    Version: 1.0
    Environment: Authorized Virtual Lab
#>
```

## Script Validation Tests

| Test ID | Validation Activity | Expected Result | Status |
|---|---|---|---|
| PS-001 | PowerShell syntax validation | No syntax errors | Pending |
| PS-002 | Required module validation | Required modules available | Pending |
| PS-003 | Authorized domain validation | Correct lab domain verified | Pending |
| PS-004 | Input file validation | Approved input structure verified | Pending |
| PS-005 | Invalid input handling | Invalid data rejected safely | Pending |
| PS-006 | Missing baseline handling | Assessment stops or reports limitation | Pending |
| PS-007 | Privileged account creation | Approved identities created | Pending |
| PS-008 | Duplicate account handling | Duplicate creation prevented | Pending |
| PS-009 | Privileged security group creation | Approved groups created | Pending |
| PS-010 | Administrative delegation | Approved permissions configured | Pending |
| PS-011 | Privileged account inventory | Administrative identities documented | Pending |
| PS-012 | Direct group membership audit | Direct memberships identified | Pending |
| PS-013 | Nested group membership audit | Indirect memberships identified | Pending |
| PS-014 | Local administrator audit | Local administrative access documented | Pending |
| PS-015 | Temporary access eligibility | Unauthorized requests rejected | Pending |
| PS-016 | Temporary access assignment | Approved membership established | Pending |
| PS-017 | Temporary access expiration | Expired assignments identified | Pending |
| PS-018 | Temporary access revocation | Approved expired membership removed | Pending |
| PS-019 | Revocation failure handling | Failure recorded and flagged | Pending |
| PS-020 | Overlapping temporary assignments | Required approved access preserved | Pending |
| PS-021 | JEA role capability creation | Approved capabilities established | Pending |
| PS-022 | JEA endpoint registration | Approved endpoint available | Pending |
| PS-023 | Authorized JEA command | Approved command succeeds | Pending |
| PS-024 | Unauthorized JEA command | Unapproved command restricted | Pending |
| PS-025 | Windows LAPS prerequisite validation | Required prerequisites verified | Pending |
| PS-026 | Windows LAPS configuration | Approved settings established | Pending |
| PS-027 | Windows LAPS permission audit | Retrieval permissions documented | Pending |
| PS-028 | Windows LAPS secret protection | Managed passwords excluded from output | Pending |
| PS-029 | Managed service account creation | Approved account established | Pending |
| PS-030 | Authorized gMSA host validation | Approved account usage succeeds | Pending |
| PS-031 | Unauthorized gMSA host validation | Unapproved usage restricted | Pending |
| PS-032 | Managed service functionality | Approved service remains operational | Pending |
| PS-033 | Privileged event collection | Applicable events collected | Pending |
| PS-034 | Excessive privilege detection | Potential findings identified | Pending |
| PS-035 | Privileged access certification | Review records generated | Pending |
| PS-036 | WhatIf validation | Proposed changes previewed safely | Pending |
| PS-037 | Approved remediation | Authorized changes completed | Pending |
| PS-038 | Protected account safeguards | Required administrative access preserved | Pending |
| PS-039 | Rollback procedure validation | Recoverable changes restored safely | Pending |
| PS-040 | Evidence sanitization and reporting | Accurate sanitized reports generated | Pending |

## Security Risk Assessment

Risk Score = Likelihood x Impact

Likelihood and impact will each be rated on a scale from 1 to 5.

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

Illustrative reporting logic:

```powershell
$Findings = Import-Csv ".\SecurityFindingsRegister.csv"

$Findings | ForEach-Object {

    $Likelihood = [int]$_.Likelihood
    $Impact = [int]$_.Impact

    if ($Likelihood -notin (1..5) -or
        $Impact -notin (1..5)) {
        throw "Invalid risk assessment value."
    }

    $Score = $Likelihood * $Impact

    $Severity = switch ($Score) {
        { $_ -ge 17 } { "Critical"; break }
        { $_ -ge 10 } { "High"; break }
        { $_ -ge 5 }  { "Medium"; break }
        default       { "Low" }
    }

    [PSCustomObject]@{
        FindingID = $_.FindingID
        RiskScore = $Score
        Severity  = $Severity
    }
}
```

This example illustrates risk classification logic and is not a complete audit reporting script.

## Proposed Automation Security Metrics

| Metric | Calculation |
|---|---|
| Script Execution Success Rate | Successful executions / Total executions x 100 |
| Script Validation Pass Rate | Passed tests / Executed tests x 100 |
| Privileged Account Review Rate | Reviewed accounts / In-scope accounts x 100 |
| JIT Revocation Success Rate | Successful revocations / Assignments due for revocation x 100 |
| JEA Validation Pass Rate | Passed JEA tests / Executed JEA tests x 100 |
| Windows LAPS Coverage Rate | Verified managed computers / In-scope computers x 100 |
| gMSA Validation Pass Rate | Passed gMSA tests / Executed gMSA tests x 100 |
| Excessive Privilege Rate | Accounts with excessive privileges / Reviewed accounts x 100 |
| Remediation Completion Rate | Closed findings / Confirmed findings x 100 |
| Evidence Sanitization Rate | Reviewed and sanitized artifacts / Artifacts intended for publication x 100 |

Metrics will be calculated using actual implementation results.

A zero denominator will be reported as not applicable.

## Automation Safeguards

- Verify the authorized lab environment.
- Validate all input files.
- Reject invalid account and group identifiers.
- Confirm approved administrative scope.
- Use least privilege execution identities.
- Separate read-only and configuration-changing scripts.
- Preview proposed changes where supported.
- Preserve existing security configurations.
- Require approval before security remediation.
- Protect emergency administrative recovery access.
- Prevent accidental removal of required privileges.
- Account for overlapping temporary access assignments.
- Monitor scheduled revocation failures.
- Restrict JEA execution capabilities.
- Protect Windows LAPS passwords.
- Protect managed service account credentials.
- Preserve required service functionality.
- Record administrative execution results.
- Validate security controls after changes.
- Sanitize evidence before publication.

## Security and Privacy

All automation scripts will be developed and executed within an authorized and isolated virtual lab environment.

The following information will never be embedded in scripts or published in the repository:

- Administrative passwords.
- Windows LAPS passwords.
- Service account credentials.
- Managed service account password material.
- Emergency access credentials.
- Authentication tokens.
- Private cryptographic keys.
- Product activation keys.
- Sensitive personal information.
- Confidential organizational records.
- Unsanitized administrative transcripts.

Original execution logs and sensitive evidence will remain securely stored outside the public repository.

## Script Development Progress

| Script Category | Planned | Completed |
|---|---|---|
| Administrative accounts, groups, and delegation | 3 | 0 |
| Privileged access inventory and auditing | 3 | 0 |
| Temporary privileged access | 2 | 0 |
| Just Enough Administration | 3 | 0 |
| Windows LAPS | 2 | 0 |
| Managed service accounts | 2 | 0 |
| Security monitoring and excessive privilege assessment | 2 | 0 |
| Access certification | 1 | 0 |
| Security remediation | 1 | 0 |
| Final audit reporting | 1 | 0 |
| Total | 20 | 0 |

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

This project does not represent formal compliance certification.

## Skills Being Developed

- PowerShell scripting
- Security automation
- Identity and Access Management
- Privileged Access Management
- Identity Governance and Administration
- Active Directory administration
- Windows Server administration
- Administrative account separation
- Privileged security group management
- Active Directory delegation
- Least privilege enforcement
- Just-in-Time access management
- Just Enough Administration
- Windows LAPS
- Group Managed Service Accounts
- Scheduled task administration
- Privileged activity monitoring
- Security event analysis
- Privileged access certification
- Security risk assessment
- Security remediation
- Change management
- Security control validation
- CSV data processing
- Technical security reporting

## References

- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Active Directory PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/)
- [Microsoft Active Directory Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft Just Enough Administration](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/jea/overview)
- [Microsoft Windows LAPS Documentation](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- [Microsoft Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)
- [Microsoft Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - PowerShell automation requirements have been established.

Individual scripts, configuration files, execution logs, security assessments, and validation results will be developed during hands-on implementation.

## Navigation

- [Return to Project 5](../README.md)
- [PAM Security Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Implementation Screenshots](../screenshots/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Project 04: IAM Access Review and Security Audit](https://github.com/Alclay204/04-iam-access-review-security-audit)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Automate the administration. Protect the privilege. Validate the security.**
