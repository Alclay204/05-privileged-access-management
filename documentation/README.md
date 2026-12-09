# Privileged Access Management Technical Documentation

## Overview

This folder contains the planned technical documentation, administrative procedures, security policies, implementation guides, configuration records, and security assessment reports for Project 05 of my IAM Cybersecurity Portfolio.

The documentation will demonstrate the implementation and administration of Privileged Access Management controls within a simulated enterprise Active Directory environment.

All procedures will be tested, validated, and documented during hands-on implementation.

## Documentation Objectives

- Document the PAM lab infrastructure.
- Establish privileged access security policies.
- Document administrative account separation.
- Establish privileged account inventories.
- Configure privileged security groups.
- Document Active Directory administrative delegation.
- Enforce least privilege.
- Establish privileged access approval procedures.
- Implement temporary privileged access.
- Configure Just Enough Administration.
- Configure Windows LAPS.
- Implement Group Managed Service Accounts.
- Establish emergency access procedures.
- Document privileged activity monitoring.
- Assess administrative security risks.
- Document privileged access certification.
- Perform approved security remediation.
- Validate administrative security controls.
- Maintain security evidence accountability.
- Produce professional PAM security audit reports.

## Planned Technical Documentation

| ID | Filename | Description | Status |
|---|---|---|---|
| 01 | 01-PAM-Project-Overview.md | Project objectives and assessment scope | Pending |
| 02 | 02-Lab-Environment-Configuration.md | Virtual infrastructure configuration | Pending |
| 03 | 03-Privileged-Access-Security-Policy.md | Administrative security requirements | Pending |
| 04 | 04-Administrative-Account-Separation.md | Standard and privileged identity separation | Pending |
| 05 | 05-Privileged-Account-Inventory.md | Administrative and service identity inventory | Pending |
| 06 | 06-Privileged-Security-Group-Configuration.md | Privileged security group configuration | Pending |
| 07 | 07-Active-Directory-Delegation.md | Restricted administrative delegation | Pending |
| 08 | 08-Least-Privilege-Assessment.md | Administrative permission assessment | Pending |
| 09 | 09-Privileged-Access-Request-Procedures.md | Privileged access approval workflow | Pending |
| 10 | 10-JIT-Access-Implementation.md | Temporary privileged access implementation | Pending |
| 11 | 11-JIT-Expiration-and-Revocation.md | Temporary access removal and validation | Pending |
| 12 | 12-JEA-Role-Capability-Configuration.md | Restricted PowerShell role capabilities | Pending |
| 13 | 13-JEA-Endpoint-Implementation.md | Restricted PowerShell endpoint configuration | Pending |
| 14 | 14-JEA-Security-Validation.md | Authorized and unauthorized command testing | Pending |
| 15 | 15-Windows-LAPS-Prerequisites.md | Windows LAPS infrastructure requirements | Pending |
| 16 | 16-Windows-LAPS-Implementation.md | Password management policy configuration | Pending |
| 17 | 17-Windows-LAPS-Security-Assessment.md | Password retrieval and rotation validation | Pending |
| 18 | 18-gMSA-Prerequisites-and-Configuration.md | Managed service account implementation | Pending |
| 19 | 19-gMSA-Security-Validation.md | Managed service account functionality testing | Pending |
| 20 | 20-Emergency-Access-Procedures.md | Controlled emergency administrative access | Pending |
| 21 | 21-Privileged-Activity-Monitoring.md | Administrative activity and security event analysis | Pending |
| 22 | 22-Privileged-Access-Certification.md | Periodic administrative access reviews | Pending |
| 23 | 23-PAM-Security-Risk-Assessment.md | Privileged access security risk assessment | Pending |
| 24 | 24-Security-Remediation-and-Validation.md | Approved corrective actions and retesting | Pending |
| 25 | 25-Final-PAM-Security-Audit-Report.md | Consolidated security assessment report | Pending |

These files represent planned deliverables rather than completed technical implementations.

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

SRV01 and CL02 are proposed additions.

Additional virtual machines will depend on available hardware resources and technical requirements.

## Documentation Implementation Workflow

```mermaid
flowchart TD
    A[Project Planning]
    A --> B[Infrastructure Validation]
    B --> C[Administrative Account Separation]
    C --> D[Privileged Group Configuration]
    D --> E[Administrative Delegation]
    E --> F[Temporary Privileged Access]
    E --> G[Just Enough Administration]
    E --> H[Windows LAPS]
    E --> I[Managed Service Accounts]
    F --> J[Privileged Activity Monitoring]
    G --> J
    H --> J
    I --> J
    J --> K[Access Certification]
    K --> L[Security Risk Assessment]
    L --> M[Approved Remediation]
    M --> N[Security Validation]
    N --> O[Final PAM Security Audit Report]
```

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

All identities are fictional and intended for educational lab implementation.

## Proposed Privileged Security Groups

| Group Name | Administrative Purpose |
|---|---|
| SG-PAM-HelpDesk-Admins | Delegated help desk administration |
| SG-PAM-Server-Admins | Authorized member server administration |
| SG-PAM-Workstation-Admins | Authorized workstation administration |
| SG-PAM-Security-Auditors | Approved security audit access |
| SG-PAM-JEA-Operators | Restricted PowerShell administration |
| SG-PAM-JIT-Eligible | Temporary privileged access eligibility |
| SG-PAM-JIT-Active | Approved temporary administrative access |
| SG-PAM-LAPS-Readers | Authorized LAPS password retrieval |
| SG-PAM-LAPS-Resetters | Authorized LAPS password expiration management |
| SG-PAM-gMSA-Hosts | Authorized managed service account hosts |

Group creation does not automatically grant administrative privileges.

Actual permissions will be assigned, documented, and validated separately.

## Technical Documentation Requirements

### Document 01 - PAM Project Overview

- Project purpose.
- Business and security objectives.
- Assessment scope.
- Technical requirements.
- Expected deliverables.
- Implementation milestones.
- Project limitations.

### Document 02 - Lab Environment Configuration

- VMware Workstation configuration.
- Virtual network configuration.
- Windows Server configuration.
- Windows client configuration.
- Active Directory connectivity.
- DNS configuration.
- Domain membership.
- Operating system prerequisites.
- Lab backup and recovery procedures.

### Document 03 - Privileged Access Security Policy

- Administrative account requirements.
- Least privilege requirements.
- Privileged access approval requirements.
- Temporary access expiration requirements.
- Service account governance.
- Emergency access requirements.
- Administrative activity monitoring.
- Security exception management.
- Periodic privileged access reviews.

### Document 04 - Administrative Account Separation

- Standard account inventory.
- Administrative account inventory.
- Account naming conventions.
- Administrative account organizational units.
- Administrative account restrictions.
- Approved administrative responsibilities.
- Standard and privileged account validation.

### Document 05 - Privileged Account Inventory

- Account ownership.
- Account type.
- Administrative responsibilities.
- Direct privileged memberships.
- Nested privileged memberships.
- Business justification.
- Approval records.
- Account review status.

### Document 06 - Privileged Security Group Configuration

- Security group naming conventions.
- Group scope and category.
- Group ownership.
- Approved group memberships.
- Administrative permission assignments.
- Group nesting requirements.
- Membership validation.
- Unauthorized membership assessment.

### Document 07 - Active Directory Delegation

- Delegated administrative responsibilities.
- Authorized organizational units.
- Help desk password reset permissions.
- Approved account support procedures.
- Delegated permission boundaries.
- Protected account exclusions.
- Authorized task validation.
- Unauthorized task validation.

Help desk delegation will exclude privileged, emergency, and service accounts.

### Document 08 - Least Privilege Assessment

- Existing administrative permissions.
- Approved administrative responsibilities.
- Direct and nested privileged access.
- Local administrator memberships.
- Excessive delegated permissions.
- Unnecessary standing privileges.
- Security findings.
- Recommended corrective actions.

### Document 09 - Privileged Access Request Procedures

- Request submission.
- Identity verification.
- Eligibility assessment.
- Business justification.
- Independent simulated approval.
- Access duration.
- Administrative scope.
- Request tracking.
- Access closure.

### Document 10 - JIT Access Implementation

- Temporary access eligibility.
- Approved access requests.
- Temporary security group configuration.
- Access start time.
- Access expiration time.
- Approved PowerShell automation.
- Task Scheduler configuration.
- Privileged activity monitoring.

The implementation will simulate Just-in-Time access using approved temporary group membership.

It will not represent a complete commercial PAM or Microsoft Entra PIM deployment.

### Document 11 - JIT Expiration and Revocation

- Expired access detection.
- Approved membership removal.
- Scheduled revocation procedures.
- Revocation failure handling.
- Overdue access identification.
- Existing session and token considerations.
- Post-expiration access validation.
- Access request closure.

Removing group membership does not necessarily terminate existing privileged sessions immediately.

### Document 12 - JEA Role Capability Configuration

- Approved administrative tasks.
- Role capability file configuration.
- Visible commands.
- Approved command parameters.
- Restricted commands.
- Execution identity requirements.
- Privilege escalation prevention.
- Role capability validation.

### Document 13 - JEA Endpoint Implementation

- PowerShell remoting prerequisites.
- Approved member server configuration.
- Session configuration file.
- Authorized security groups.
- Restricted session registration.
- Appropriately scoped execution identity.
- Protected session transcripts.
- Endpoint connectivity testing.

The proposed endpoint name is PAM-HelpDesk.

The proposed role capability name is PAMHelpDesk.

### Document 14 - JEA Security Validation

- Authorized endpoint connectivity.
- Unauthorized endpoint connectivity.
- Approved command execution.
- Restricted command execution.
- Approved parameter validation.
- Unauthorized parameter validation.
- Session transcript review.
- Execution identity assessment.
- Privilege escalation resistance.

### Document 15 - Windows LAPS Prerequisites

- Supported operating systems.
- Required operating system updates.
- Active Directory connectivity.
- Windows LAPS PowerShell module.
- Active Directory schema requirements.
- Domain functional level verification.
- Password encryption prerequisites.
- Administrative authorization.
- Existing extended rights assessment.
- Recovery and backup procedures.

### Document 16 - Windows LAPS Implementation

- Approved schema preparation.
- Computer self-permissions.
- Authorized password retrieval permissions.
- Authorized password expiration permissions.
- Group Policy configuration.
- Managed local administrator account.
- Password length and age configuration.
- Password backup configuration.
- Password encryption where supported.
- Group Policy application validation.

### Document 17 - Windows LAPS Security Assessment

- Password backup verification.
- Authorized password retrieval.
- Unauthorized password retrieval.
- Password expiration management.
- Password rotation validation.
- Existing extended rights assessment.
- Windows LAPS Operational log review.
- Security findings and corrective actions.

Actual managed passwords will never appear in public documentation or screenshots.

### Document 18 - gMSA Prerequisites and Configuration

- Active Directory prerequisite validation.
- Supported operating system verification.
- KDS root key verification.
- Required root key availability.
- Approved managed service account host group.
- Managed service account creation.
- Authorized host configuration.
- Service account installation.
- Compatible service configuration.
- Required service logon permissions.

### Document 19 - gMSA Security Validation

- Managed service account inventory.
- Authorized host verification.
- Unauthorized host assessment.
- Managed service account functionality.
- Approved service execution.
- Unnecessary administrative privilege assessment.
- Service account ownership.
- Security event review.

Managed service account password material will never be extracted or published.

### Document 20 - Emergency Access Procedures

- Emergency account ownership.
- Emergency access authorization.
- Protected credential storage.
- Approved emergency usage.
- Administrative recovery procedures.
- Emergency activity monitoring.
- Credential rotation after use where appropriate.
- Post-emergency security review.
- Periodic recovery validation.

Emergency access controls must preserve a reliable administrative recovery path.

### Document 21 - Privileged Activity Monitoring

- Windows security audit policies.
- Administrative logon events.
- Privileged group membership changes.
- Administrative process creation.
- PowerShell Operational logs.
- JEA session transcripts.
- Windows LAPS Operational logs.
- Task Scheduler Operational logs.
- Security event correlation.
- Evidence protection and sanitization.

### Document 22 - Privileged Access Certification

- Administrative account ownership.
- Existing privileged permissions.
- Approved administrative responsibilities.
- Business justification.
- Direct and nested memberships.
- Temporary access assignments.
- Service account ownership.
- Approved exceptions.
- Certification decisions.
- Remediation requirements.

### Document 23 - PAM Security Risk Assessment

- Verified security findings.
- Affected identities and resources.
- Security control deficiencies.
- Threat and impact assessment.
- Likelihood rating.
- Impact rating.
- Risk classification.
- Risk treatment recommendations.
- Remediation priorities.
- Residual risk assessment.

### Document 24 - Security Remediation and Validation

- Verified security finding.
- Approved corrective action.
- Previous configuration.
- Change authorization.
- Implementation procedure.
- Rollback procedure.
- Before-and-after evidence.
- Authorized access validation.
- Unauthorized access validation.
- Service functionality verification.
- Residual risk assessment.
- Finding closure.

### Document 25 - Final PAM Security Audit Report

- Executive summary.
- Assessment objectives.
- Assessment scope.
- Lab environment.
- Assessment methodology.
- Privileged account inventory.
- Administrative access assessment.
- JIT implementation results.
- JEA security assessment.
- Windows LAPS assessment.
- Managed service account assessment.
- Emergency access assessment.
- Privileged activity monitoring results.
- Access certification results.
- Confirmed security findings.
- Security risk assessment.
- Approved remediation activities.
- Post-remediation validation.
- Outstanding risks and exceptions.
- Security audit metrics.
- Recommendations.
- Lessons learned.
- Supporting evidence references.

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
| Windows LAPS Password Length | 20 characters, subject to supported settings |
| Administrative Activity Review | Weekly |
| Privileged Group Changes | Documented and approved |
| Security Remediation | Verified findings and approved corrective actions |
| Security Exceptions | Documented justification, owner, and expiration |

These are proposed educational lab policies.

## Privileged Access Certification Decisions

| Decision | Description |
|---|---|
| Certify | Existing administrative access remains appropriate |
| Modify | Administrative permissions require adjustment |
| Revoke | Administrative access is no longer required |
| Investigate | Additional information is required |
| Exception | Documented and approved access exception |
| Pending | Access review has not been completed |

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

These scenarios will be simulated using fictional identities and authorized lab resources.

## Security Validation Matrix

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

## Windows Security Event Documentation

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

Event availability depends on applicable audit policies, system configurations, and access permissions.

Directory service change events may require appropriate object auditing configurations.

Security events will be correlated with approved administrative activities.

Security logs will not be cleared solely to generate portfolio evidence.

## Security Risk Assessment Methodology

Risk Score = Likelihood x Impact

Likelihood and impact will each be rated on a scale from 1 to 5.

| Risk Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

### Illustrative Security Risk Register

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

These examples represent illustrative risk ratings rather than confirmed security findings.

## Proposed PAM Security Metrics

| Metric | Calculation |
|---|---|
| Privileged Account Review Rate | Reviewed privileged accounts / In-scope privileged accounts x 100 |
| Privileged Access Certification Rate | Certified access records / Reviewed access records x 100 |
| Administrative Account Separation Rate | Administrators with separate accounts / In-scope administrators x 100 |
| Excessive Privilege Rate | Accounts with excessive privileges / Reviewed accounts x 100 |
| JIT Revocation Success Rate | Successfully revoked expired assignments / Assignments due for revocation x 100 |
| JEA Validation Pass Rate | Passed JEA tests / Executed JEA tests x 100 |
| Windows LAPS Coverage Rate | Verified LAPS-managed computers / In-scope computers x 100 |
| gMSA Validation Pass Rate | Passed gMSA tests / Executed gMSA tests x 100 |
| Remediation Completion Rate | Closed findings / Confirmed findings x 100 |
| Overall Security Validation Pass Rate | Passed tests / Executed tests x 100 |

Metrics will be calculated using actual implementation and assessment results.

A metric with a zero denominator will be reported as not applicable.

## Technical Documentation Standards

Each technical document will contain the following applicable sections:

- Document title.
- Document version.
- Author.
- Creation date.
- Last revision date.
- Document purpose.
- Implementation scope.
- Technical prerequisites.
- Required authorization.
- Configuration procedures.
- PowerShell commands.
- Expected results.
- Actual results.
- Supporting screenshots.
- Security considerations.
- Troubleshooting procedures.
- Rollback procedures.
- Validation results.
- Lessons learned.
- References.

Expected results will be clearly distinguished from actual implementation results.

## Documentation Quality Checklist

- [ ] Document purpose established.
- [ ] Implementation scope documented.
- [ ] Technical prerequisites verified.
- [ ] Administrative authorization documented.
- [ ] Configuration procedures recorded.
- [ ] PowerShell commands validated.
- [ ] Expected results documented.
- [ ] Actual results recorded.
- [ ] Supporting screenshots collected.
- [ ] Security risks documented.
- [ ] Troubleshooting procedures documented.
- [ ] Rollback procedures documented.
- [ ] Security validation completed.
- [ ] Sensitive information removed.
- [ ] References included.
- [ ] Document version recorded.
- [ ] Final technical review completed.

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
- Continuously evaluate administrative access.
- Monitor privileged activities.

This project does not represent formal compliance certification.

## Skills Being Developed

- Privileged Access Management
- Identity and Access Management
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
- Emergency access management
- Group Policy administration
- PowerShell scripting
- Security automation
- Administrative security auditing
- Windows security event analysis
- Privileged access certification
- Security risk assessment
- Security remediation
- Change management
- Security control validation
- Governance, Risk, and Compliance
- Technical documentation
- Executive security reporting

## Security and Privacy

All technical implementations and security assessments will be performed within an authorized and isolated virtual lab environment.

All employee identities, administrative identities, organizational resources, and security scenarios are fictional.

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

Original evidence will be retained securely outside the public repository.

All technical documentation will be reviewed and sanitized before publication.

## Documentation Development Progress

| Documentation Category | Planned | Completed |
|---|---|---|
| Project planning and infrastructure | 2 | 0 |
| Administrative security and least privilege | 6 | 0 |
| Privileged access requests and JIT | 3 | 0 |
| Just Enough Administration | 3 | 0 |
| Windows LAPS | 3 | 0 |
| Managed service accounts | 2 | 0 |
| Emergency access management | 1 | 0 |
| Monitoring and access certification | 2 | 0 |
| Risk assessment, remediation, and reporting | 3 | 0 |
| Total | 25 | 0 |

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

Planned - Technical documentation requirements have been established.

Individual technical documents, implementation procedures, configuration records, security assessment results, and validation reports will be developed during hands-on implementation.

## Navigation

- [Return to Project 5](../README.md)
- [PAM Security Architecture](../architecture/README.md)
- [Project 01: Active Directory Home Lab](https://github.com/Alclay204/01-active-directory-lab)
- [Project 02: User Onboarding and Offboarding](https://github.com/Alclay204/02-user-onboarding-offboarding)
- [Project 03: Role-Based Access Control](https://github.com/Alclay204/03-role-based-access-control)
- [Project 04: IAM Access Review and Security Audit](https://github.com/Alclay204/04-iam-access-review-security-audit)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Document the configuration. Protect the privilege. Validate the security.**
