# Privileged Access Management Security Evidence

## Overview

This folder contains the planned security assessment evidence, privileged access inventories, administrative audit records, security validation results, risk assessments, and remediation reports for Project 05 of my IAM Cybersecurity Portfolio.

The evidence will demonstrate the implementation, assessment, monitoring, and validation of Privileged Access Management controls within a simulated enterprise Active Directory environment.

All evidence will be collected during authorized hands-on implementation.

## Security Evidence Objectives

- Document privileged account inventories.
- Identify direct and nested administrative privileges.
- Assess local administrator permissions.
- Validate Active Directory administrative delegation.
- Demonstrate administrative account separation.
- Document temporary privileged access assignments.
- Validate temporary access expiration and revocation.
- Assess Just Enough Administration configurations.
- Validate authorized and unauthorized administrative commands.
- Assess Windows LAPS security configurations.
- Validate managed password protection.
- Assess managed service account configurations.
- Validate authorized managed service account hosts.
- Document emergency access governance.
- Analyze privileged security events.
- Identify excessive administrative privileges.
- Document privileged access certification.
- Assess security risks.
- Track approved security remediation.
- Produce professional security audit reports.

## Planned Security Evidence Reports

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | PrivilegedAccountInventory.csv | Privileged identity inventory | Pending |
| 02 | PrivilegedGroupAudit.csv | Direct and nested privileged memberships | Pending |
| 03 | LocalAdministratorAudit.csv | Local administrative permissions | Pending |
| 04 | AdministrativeDelegationAudit.csv | Active Directory delegated permissions | Pending |
| 05 | JITAccessAssignments.csv | Approved temporary access assignments | Pending |
| 06 | JITRevocationResults.csv | Temporary access revocation results | Pending |
| 07 | JEARoleCapabilityAudit.csv | Restricted PowerShell role assessment | Pending |
| 08 | JEAValidationResults.csv | Authorized and unauthorized command testing | Pending |
| 09 | WindowsLAPSConfigurationAudit.csv | Windows LAPS configuration assessment | Pending |
| 10 | WindowsLAPSPermissionAudit.csv | Password retrieval and expiration permissions | Pending |
| 11 | WindowsLAPSValidationResults.csv | Password management validation | Pending |
| 12 | ManagedServiceAccountAudit.csv | Managed service account inventory | Pending |
| 13 | ManagedServiceAccountValidation.csv | Host authorization and service validation | Pending |
| 14 | EmergencyAccessReview.csv | Emergency access governance assessment | Pending |
| 15 | PrivilegedSecurityEvents.csv | Sanitized administrative security events | Pending |
| 16 | ExcessivePrivileges.csv | Potential excessive administrative permissions | Pending |
| 17 | PrivilegedAccessCertification.csv | Privileged access review decisions | Pending |
| 18 | SecurityFindingsRegister.csv | Verified findings and security risk ratings | Pending |
| 19 | PAMRemediationTracking.csv | Approved corrective actions and validation | Pending |
| 20 | FinalPAMAuditReport.md | Consolidated PAM security audit report | Pending |

These reports represent planned deliverables rather than completed security assessments.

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

SRV01 and CL02 remain proposed additions.

## Evidence Collection Workflow

```mermaid
flowchart TD
    A[Establish Assessment Scope]
    A --> B[Collect Approved Security Baselines]
    B --> C[Inventory Privileged Identities]
    C --> D[Collect Administrative Security Evidence]
    D --> E[Compare Against Approved Baselines]
    E --> F[Identify Potential Security Findings]
    F --> G[Verify Security Findings]
    G --> H[Assess Security Risks]
    H --> I[Obtain Remediation Approval]
    I --> J[Implement Approved Corrective Actions]
    J --> K[Perform Post-Remediation Validation]
    K --> L[Collect Final Security Evidence]
    L --> M[Protect and Sanitize Evidence]
    M --> N[Generate Final PAM Audit Report]
    N --> O[Publish Approved Portfolio Evidence]
```

## Proposed Privileged Identity Inventory

| Account | Account Type | Intended Responsibility |
|---|---|---|
| adm.jcarter | Administrative | Authorized systems administration |
| adm.rdavis | Administrative | Delegated help desk administration |
| adm.security01 | Administrative | Security configuration and auditing |
| adm.domain01 | Administrative | Authorized domain administration |
| adm.emergency01 | Emergency Access | Controlled emergency recovery |
| svc.legacy01 | Service Account | Legacy service account assessment |
| gmsa.pam01 | Managed Service Account | Authorized service execution |

All identities are fictional and intended for educational lab implementation.

## Security Evidence Report Specifications

### Report 01 - Privileged Account Inventory

Filename: PrivilegedAccountInventory.csv

Planned data fields:

- AccountID
- AccountName
- AccountType
- AccountOwner
- Department
- Enabled
- AdministrativeRole
- LastLogonDate
- PrivilegedMemberships
- BusinessJustification
- ApprovalStatus
- ReviewDate
- ReviewStatus

Account naming conventions alone will not establish whether an account is privileged.

### Report 02 - Privileged Group Audit

Filename: PrivilegedGroupAudit.csv

Planned data fields:

- GroupName
- GroupScope
- GroupCategory
- MemberName
- MemberType
- MembershipType
- MembershipPath
- ApprovedMembership
- BusinessJustification
- FindingID
- AssessmentStatus

The assessment will include direct and nested memberships.

### Report 03 - Local Administrator Audit

Filename: LocalAdministratorAudit.csv

Planned data fields:

- ComputerName
- OperatingSystem
- LocalGroup
- MemberName
- PrincipalSource
- ApprovedMembership
- BusinessJustification
- AssessmentDate
- FindingID
- AssessmentStatus

### Report 04 - Administrative Delegation Audit

Filename: AdministrativeDelegationAudit.csv

Planned data fields:

- OrganizationalUnit
- DelegatedIdentity
- AdministrativeTask
- AssignedPermission
- InheritanceScope
- ApprovedPermission
- ProtectedAccountExclusion
- ValidationResult
- FindingID
- AssessmentStatus

### Report 05 - JIT Access Assignments

Filename: JITAccessAssignments.csv

Planned data fields:

- RequestID
- AccountName
- RequestedPrivilege
- TargetResource
- BusinessJustification
- RequestedBy
- ApprovedBy
- ApprovalDate
- StartTimeUTC
- ExpirationTimeUTC
- AssignmentStatus

Temporary access will use approved, time-bound group membership with scheduled revocation.

This implementation represents a simulated JIT access workflow rather than a complete commercial PAM platform.

### Report 06 - JIT Revocation Results

Filename: JITRevocationResults.csv

Planned data fields:

- RequestID
- AccountName
- SecurityGroup
- ExpirationTimeUTC
- RevocationTimeUTC
- MembershipRemoved
- OverlappingAssignmentCheck
- SessionRefreshRequired
- EffectiveAccessValidation
- RevocationStatus
- ErrorDetails

Existing authentication sessions may require refresh or termination before effective privilege removal can be confirmed.

### Report 07 - JEA Role Capability Audit

Filename: JEARoleCapabilityAudit.csv

Planned data fields:

- ComputerName
- EndpointName
- RoleCapability
- AuthorizedGroup
- VisibleCommand
- AllowedParameters
- ExecutionIdentity
- TranscriptConfiguration
- ApprovedCapability
- AssessmentStatus

Proposed JEA configuration:

| Component | Configuration |
|---|---|
| Target Host | SRV01 |
| Endpoint Name | PAM-HelpDesk |
| Role Capability | PAMHelpDesk |
| Authorized Group | SG-PAM-JEA-Operators |
| Role Capability File | PAMHelpDesk.psrc |
| Session Configuration | PAM-HelpDesk.pssc |

### Report 08 - JEA Validation Results

Filename: JEAValidationResults.csv

Planned data fields:

- TestID
- AccountName
- EndpointName
- CommandTested
- ParameterScope
- ExpectedResult
- ActualResult
- TestStatus
- EvidenceReference
- ValidationDate

Both authorized and unauthorized administrative tasks will be tested.

### Report 09 - Windows LAPS Configuration Audit

Filename: WindowsLAPSConfigurationAudit.csv

Planned data fields:

- ComputerName
- OperatingSystem
- LAPSSupportStatus
- PolicyApplied
- PasswordBackupDirectory
- PasswordAgeDays
- PasswordLength
- EncryptionConfiguration
- PasswordExpirationMetadata
- AssessmentStatus

Managed password values will not be collected in this report.

### Report 10 - Windows LAPS Permission Audit

Filename: WindowsLAPSPermissionAudit.csv

Planned data fields:

- OrganizationalUnit
- AuthorizedIdentity
- PermissionType
- RetrievalPermission
- ExpirationPermission
- ExtendedRightsAssessment
- ApprovedPermission
- FindingID
- AssessmentStatus

Password retrieval and password expiration permissions will be assessed separately.

### Report 11 - Windows LAPS Validation Results

Filename: WindowsLAPSValidationResults.csv

Planned data fields:

- TestID
- ComputerName
- TestingIdentity
- ValidationActivity
- ExpectedResult
- ActualResult
- TestStatus
- EvidenceReference
- ValidationDate

Validation activities will include:

- Password backup verification.
- Authorized password retrieval.
- Unauthorized password retrieval.
- Password expiration management.
- Password rotation verification.
- Operational event review.

Actual passwords will never be included in evidence reports.

### Report 12 - Managed Service Account Audit

Filename: ManagedServiceAccountAudit.csv

Planned data fields:

- ServiceAccountName
- AccountType
- AccountOwner
- BusinessPurpose
- AuthorizedHost
- AuthorizedHostGroup
- Enabled
- PrivilegedMemberships
- KDSPrerequisiteStatus
- ReviewStatus
- FindingID

### Report 13 - Managed Service Account Validation

Filename: ManagedServiceAccountValidation.csv

Planned data fields:

- TestID
- ServiceAccountName
- ComputerName
- HostAuthorization
- AccountValidationResult
- ServiceName
- ServiceExecutionResult
- ExpectedResult
- ActualResult
- TestStatus
- EvidenceReference

Managed service account functionality will be validated separately from service functionality.

### Report 14 - Emergency Access Review

Filename: EmergencyAccessReview.csv

Planned data fields:

- AccountName
- AccountOwner
- ApprovedPurpose
- CredentialProtectionStatus
- RecoveryAccessStatus
- LastReviewDate
- LastAuthorizedUse
- ApprovalReference
- PostUseReviewStatus
- CredentialRotationStatus
- AssessmentStatus

Emergency access credentials and credential storage details will not be published.

### Report 15 - Privileged Security Events

Filename: PrivilegedSecurityEvents.csv

Planned data fields:

- EventRecordID
- EventID
- EventTimeUTC
- ComputerName
- EventSource
- SubjectAccount
- TargetAccount
- ActivityDescription
- ApprovalReference
- CorrelationStatus
- FindingID

Event records will be sanitized before publication.

### Report 16 - Excessive Privileges

Filename: ExcessivePrivileges.csv

Planned data fields:

- FindingID
- AccountName
- AccountType
- ResourceName
- CurrentPrivilege
- ApprovedPrivilege
- MembershipPath
- BusinessJustification
- PotentialRisk
- VerificationStatus
- RecommendedAction

Potential findings will require manual verification before remediation.

### Report 17 - Privileged Access Certification

Filename: PrivilegedAccessCertification.csv

Planned data fields:

- CertificationID
- AccountName
- AccountOwner
- AdministrativeRole
- AssignedPrivilege
- ResourceScope
- BusinessJustification
- Reviewer
- ReviewDate
- CertificationDecision
- ExceptionExpiration
- RemediationRequired
- ReviewStatus

Certification decisions:

- Certify
- Modify
- Revoke
- Investigate
- Exception
- Pending

### Report 18 - Security Findings Register

Filename: SecurityFindingsRegister.csv

Planned data fields:

- FindingID
- FindingTitle
- FindingDescription
- AffectedIdentity
- AffectedResource
- SecurityControl
- EvidenceReference
- Likelihood
- Impact
- RiskScore
- Severity
- RecommendedRemediation
- RiskOwner
- FindingStatus

### Report 19 - PAM Remediation Tracking

Filename: PAMRemediationTracking.csv

Planned data fields:

- RemediationID
- FindingID
- OriginalConfiguration
- ApprovedCorrectiveAction
- ApprovedBy
- AssignedTo
- TargetCompletionDate
- ImplementationDate
- RollbackReference
- ValidationResult
- ResidualRisk
- RemediationStatus
- ClosureDate

### Report 20 - Final PAM Audit Report

Filename: FinalPAMAuditReport.md

Planned report sections:

1. Executive Summary
2. Assessment Objectives
3. Assessment Scope
4. Lab Environment
5. Assessment Methodology
6. Privileged Account Inventory
7. Administrative Account Separation
8. Privileged Group Assessment
9. Local Administrator Assessment
10. Administrative Delegation Assessment
11. Temporary Privileged Access Assessment
12. Just Enough Administration Assessment
13. Windows LAPS Security Assessment
14. Managed Service Account Assessment
15. Emergency Access Assessment
16. Privileged Activity Monitoring
17. Excessive Privilege Assessment
18. Privileged Access Certification
19. Confirmed Security Findings
20. Security Risk Assessment
21. Approved Security Remediation
22. Post-Remediation Validation
23. Security Metrics
24. Outstanding Risks and Exceptions
25. Recommendations
26. Lessons Learned
27. Supporting Evidence
28. References

The final report will distinguish verified results from planned activities, illustrative examples, and unexecuted tests.

## Proposed Privileged Access Baseline

| Security Group | Approved Administrative Purpose |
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

Actual group permissions will be documented and validated separately.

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

These scenarios represent planned educational simulations, not confirmed security incidents.

## Security Validation Matrix

| Test ID | Validation Activity | Expected Result | Status |
|---|---|---|---|
| PAM-001 | Lab network isolation | Authorized environment verified | Pending |
| PAM-002 | Active Directory connectivity | Directory services accessible | Pending |
| PAM-003 | Administrative account creation | Approved accounts created | Pending |
| PAM-004 | Administrative account separation | Separate identities verified | Pending |
| PAM-005 | Privileged security groups | Approved groups established | Pending |
| PAM-006 | Privileged account inventory | Administrative identities documented | Pending |
| PAM-007 | Direct privileged membership | Direct memberships identified | Pending |
| PAM-008 | Nested privileged membership | Indirect memberships identified | Pending |
| PAM-009 | Local administrator inventory | Administrative access documented | Pending |
| PAM-010 | Active Directory delegation | Approved tasks functional | Pending |
| PAM-011 | Unauthorized delegated task | Unauthorized task restricted | Pending |
| PAM-012 | Privileged access request approval | Approval requirements enforced | Pending |
| PAM-013 | Temporary access assignment | Approved access granted | Pending |
| PAM-014 | Temporary access expiration | Expired membership removed | Pending |
| PAM-015 | Post-expiration access | Effective access removed after session refresh | Pending |
| PAM-016 | Unauthorized access request | Request rejected | Pending |
| PAM-017 | JEA role capability | Approved capabilities established | Pending |
| PAM-018 | JEA endpoint configuration | Restricted endpoint available | Pending |
| PAM-019 | Authorized JEA command | Approved command succeeds | Pending |
| PAM-020 | Unauthorized JEA command | Unapproved command restricted | Pending |
| PAM-021 | Windows LAPS prerequisites | Required prerequisites verified | Pending |
| PAM-022 | Windows LAPS policy | Approved policy applied | Pending |
| PAM-023 | Windows LAPS password backup | Password securely backed up | Pending |
| PAM-024 | Authorized LAPS retrieval | Approved retrieval succeeds | Pending |
| PAM-025 | Unauthorized LAPS retrieval | Retrieval restricted | Pending |
| PAM-026 | Windows LAPS password rotation | Password rotation verified | Pending |
| PAM-027 | Managed service account creation | Approved account established | Pending |
| PAM-028 | Authorized gMSA host | Approved account usage succeeds | Pending |
| PAM-029 | Unauthorized gMSA host | Unapproved account usage restricted | Pending |
| PAM-030 | Managed service functionality | Approved service operates | Pending |
| PAM-031 | Emergency access validation | Approved recovery access verified | Pending |
| PAM-032 | Privileged security events | Applicable events collected | Pending |
| PAM-033 | Excessive privilege detection | Potential findings identified | Pending |
| PAM-034 | Privileged access certification | Review decisions documented | Pending |
| PAM-035 | Security risk assessment | Verified findings classified | Pending |
| PAM-036 | Approved remediation | Authorized corrective actions completed | Pending |
| PAM-037 | Post-remediation authorized access | Required access preserved | Pending |
| PAM-038 | Post-remediation unauthorized access | Unauthorized privileges restricted | Pending |
| PAM-039 | Evidence sanitization | Sensitive information excluded | Pending |
| PAM-040 | Final PAM audit report | Verified results consolidated | Pending |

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

Additional evidence sources:

- PowerShell Operational logs.
- JEA session transcripts.
- Windows LAPS Operational logs.
- Task Scheduler Operational logs.
- Group Policy configuration reports.
- Active Directory access control records.
- Privileged access approval records.
- Access certification records.
- Security remediation records.

Event availability depends on applicable audit policies, object auditing configurations, and access permissions.

Security events will be correlated with authorized administrative activities.

An event alone does not establish whether an administrative activity was authorized.

Security logs will not be cleared solely to generate portfolio evidence.

## Security Risk Assessment Methodology

Risk Score = Likelihood x Impact

### Likelihood Ratings

| Rating | Description |
|---|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost Certain |

### Impact Ratings

| Rating | Description |
|---|---|
| 1 | Negligible |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

### Risk Classification

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

### Security Risk Matrix

| Likelihood / Impact | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 | 5 | 10 | 15 | 20 | 25 |
| 4 | 4 | 8 | 12 | 16 | 20 |
| 3 | 3 | 6 | 9 | 12 | 15 |
| 2 | 2 | 4 | 6 | 8 | 10 |
| 1 | 1 | 2 | 3 | 4 | 5 |

## Illustrative Security Findings Register

| Finding ID | Simulated Finding | Likelihood | Impact | Score | Severity |
|---|---|---|---|---|---|
| PAM-F001 | Unauthorized Domain Admin membership | 4 | 5 | 20 | Critical |
| PAM-F002 | Unauthorized LAPS password retrieval | 4 | 5 | 20 | Critical |
| PAM-F003 | Expired temporary privileged access | 4 | 4 | 16 | High |
| PAM-F004 | Excessive service account privileges | 4 | 4 | 16 | High |
| PAM-F005 | Excessive local administrator permissions | 3 | 4 | 12 | High |
| PAM-F006 | Unauthorized JEA command capability | 3 | 4 | 12 | High |
| PAM-F007 | Excessive administrative delegation | 3 | 4 | 12 | High |
| PAM-F008 | Service account without documented owner | 3 | 3 | 9 | Medium |
| PAM-F009 | Incomplete privileged access certification | 3 | 3 | 9 | Medium |
| PAM-F010 | Missing privileged activity auditing | 3 | 3 | 9 | Medium |
| PAM-F011 | Incomplete emergency access review | 3 | 3 | 9 | Medium |
| PAM-F012 | Minor administrative documentation deficiency | 2 | 2 | 4 | Low |

These findings and risk ratings are illustrative examples.

Actual findings will require supporting evidence and documented verification.

## Security Risk Treatment

| Treatment | Description |
|---|---|
| Mitigate | Implement approved controls to reduce risk |
| Avoid | Discontinue the activity creating the risk |
| Transfer | Transfer applicable risk through an approved arrangement |
| Accept | Document authorized acceptance of residual risk |

Risk acceptance will require documented justification, ownership, approval, and review requirements.

## Before-and-After Remediation Evidence

| Security Finding | Before Remediation | Expected After Remediation |
|---|---|---|
| Unauthorized Domain Admin membership | Unapproved administrative membership | Unauthorized membership removed |
| Excessive nested privileges | Unauthorized indirect membership | Unauthorized membership path corrected |
| Excessive local administrator access | Unapproved local administrative access | Approved membership baseline restored |
| Excessive delegation | Permissions exceed approved scope | Delegation restricted |
| Expired temporary access | Expired membership remains active | Membership revoked and effective access validated |
| Excessive JEA capabilities | Unapproved command available | Role capability restricted |
| Unauthorized LAPS retrieval | Unapproved retrieval permissions | Retrieval permissions corrected |
| Excessive service account privileges | Unnecessary administrative membership | Unnecessary privileges removed |
| Unauthorized gMSA host | Unapproved host authorization | Host authorization corrected |
| Missing privileged activity auditing | Required auditing configuration absent | Approved auditing established |

Actual remediation results will be documented after implementation and validation.

## Remediation Lifecycle

```mermaid
flowchart TD
    A[Identify Potential Finding]
    A --> B[Verify Supporting Evidence]
    B --> C[Assign Risk Rating]
    C --> D[Determine Corrective Action]
    D --> E[Obtain Approval]
    E --> F[Preserve Existing Configuration]
    F --> G[Preview Approved Changes]
    G --> H[Implement Corrective Action]
    H --> I[Validate Security Controls]
    I --> J{Validation Successful}
    J -->|No| K[Investigate or Execute Approved Recovery]
    K --> I
    J -->|Yes| L[Assess Residual Risk]
    L --> M[Document Supporting Evidence]
    M --> N[Close or Track Remaining Finding]
```

## Post-Remediation Validation

| Test ID | Validation Activity | Expected Result | Status |
|---|---|---|---|
| VAL-001 | Standard employee authentication | Authorized authentication succeeds | Pending |
| VAL-002 | Standard employee administrative access | Unauthorized elevation restricted | Pending |
| VAL-003 | Approved administrative access | Required access preserved | Pending |
| VAL-004 | Delegated help desk administration | Approved tasks remain functional | Pending |
| VAL-005 | Unauthorized delegated administration | Unapproved tasks restricted | Pending |
| VAL-006 | Expired temporary access | Effective elevated access removed | Pending |
| VAL-007 | Authorized JEA command | Approved command succeeds | Pending |
| VAL-008 | Unauthorized JEA command | Unapproved command restricted | Pending |
| VAL-009 | Authorized LAPS retrieval | Approved retrieval succeeds | Pending |
| VAL-010 | Unauthorized LAPS retrieval | Retrieval restricted | Pending |
| VAL-011 | Windows LAPS password rotation | Managed password rotation verified | Pending |
| VAL-012 | Authorized gMSA host | Approved account usage succeeds | Pending |
| VAL-013 | Unauthorized gMSA host | Unapproved account usage restricted | Pending |
| VAL-014 | Managed service functionality | Approved service remains operational | Pending |
| VAL-015 | Emergency administrative recovery | Required recovery access preserved | Pending |

Validation will use the appropriate test identities and fresh authentication sessions where necessary.

## Evidence Integrity and Accountability

Each evidence artifact will contain applicable identification information:

- Evidence ID.
- Evidence filename.
- Collection date and time.
- Source system.
- Collection method.
- Administrative role.
- Related security control.
- Related validation test.
- Related security finding.
- Collection status.
- Integrity verification.
- Sanitization status.
- Review status.

Original evidence will be securely retained outside the public repository.

### SHA-256 Evidence Integrity Verification

Illustrative PowerShell command:

```powershell
Get-FileHash `
    -Path ".\PrivilegedAccountInventory.csv" `
    -Algorithm SHA256
```

SHA-256 hashes may be used to verify that collected evidence has not changed since its recorded hash was generated.

A file hash does not independently establish evidence authenticity.

Original and sanitized evidence files will have separate integrity records where applicable.

## Proposed PAM Security Metrics

| Metric | Calculation |
|---|---|
| Privileged Account Review Rate | Reviewed privileged accounts / In-scope privileged accounts x 100 |
| Privileged Access Certification Rate | Certified access records / Reviewed access records x 100 |
| Administrative Account Separation Rate | Administrators with separate accounts / In-scope administrators x 100 |
| Excessive Privilege Rate | Accounts with excessive privileges / Reviewed accounts x 100 |
| JIT Revocation Success Rate | Successfully revoked assignments / Assignments due for revocation x 100 |
| JEA Validation Pass Rate | Passed JEA tests / Executed JEA tests x 100 |
| Windows LAPS Coverage Rate | Verified LAPS-managed computers / In-scope computers x 100 |
| gMSA Validation Pass Rate | Passed gMSA tests / Executed gMSA tests x 100 |
| Remediation Completion Rate | Closed findings / Confirmed findings x 100 |
| Overall Security Validation Pass Rate | Passed tests / Executed tests x 100 |

Metrics will be calculated using actual implementation results.

A zero denominator will be reported as not applicable.

## Evidence Quality Checklist

- [ ] Evidence collected from the authorized lab.
- [ ] Assessment scope documented.
- [ ] Evidence source identified.
- [ ] Collection date recorded.
- [ ] Correct filename assigned.
- [ ] Related validation test identified.
- [ ] Expected results documented.
- [ ] Actual results documented.
- [ ] Security findings verified.
- [ ] Risk ratings justified.
- [ ] Administrative approval documented.
- [ ] Remediation activities recorded.
- [ ] Before-and-after evidence correlated.
- [ ] Post-remediation validation completed.
- [ ] Evidence integrity verified where applicable.
- [ ] Sensitive information removed.
- [ ] Final evidence review completed.
- [ ] Publication approved.

## Security and Privacy

All evidence will be collected within an authorized and isolated virtual lab environment.

The following information will never be published:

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

Evidence containing sensitive information will be securely retained outside the public GitHub repository.

Public evidence will accurately represent actual implementation results without exposing protected information.

## Evidence Collection Progress

| Evidence Category | Planned | Completed |
|---|---|---|
| Privileged identity and administrative permissions | 4 | 0 |
| Temporary privileged access | 2 | 0 |
| Just Enough Administration | 2 | 0 |
| Windows LAPS | 3 | 0 |
| Managed service accounts | 2 | 0 |
| Emergency access management | 1 | 0 |
| Privileged activity monitoring | 1 | 0 |
| Excessive privilege assessment | 1 | 0 |
| Privileged access certification | 1 | 0 |
| Security findings and remediation | 2 | 0 |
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

### Zero Trust Principles

- Verify explicitly.
- Enforce least privilege.
- Assume breach.
- Reduce standing administrative privileges.
- Continuously evaluate privileged access.
- Monitor administrative activities.

This project explores security framework practices and does not represent formal compliance certification.

## Skills Being Developed

- Privileged Access Management
- Identity and Access Management
- Identity Governance and Administration
- Active Directory security auditing
- Privileged account management
- Administrative account separation
- Least privilege assessment
- Administrative delegation
- Just-in-Time access management
- Just Enough Administration
- Windows LAPS
- Group Managed Service Accounts
- Emergency access governance
- Privileged activity monitoring
- Windows security event analysis
- PowerShell automation
- Access certification
- Security evidence collection
- Security risk assessment
- Security remediation
- Evidence integrity verification
- Security control validation
- Change management
- Governance, Risk, and Compliance
- Executive security reporting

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
- [NIST SP 800-30 Risk Assessment](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)

## Project Status

Planned - Security evidence collection and reporting requirements have been established.

Individual security evidence reports, verified findings, risk assessments, remediation records, and validation results will be developed during hands-on implementation.

## Navigation

- [Return to Project 5](../README.md)
- [PAM Security Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Implementation Screenshots](../screenshots/README.md)
- [PowerShell Automation Scripts](../scripts/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Project 04: IAM Access Review and Security Audit](https://github.com/Alclay204/04-iam-access-review-security-audit)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Collect the evidence. Assess the risk. Remediate the finding. Validate the security.**
