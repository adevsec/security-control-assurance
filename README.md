# IT Audit & Security Control Assurance

**Case study 03 | Enterprise Cybersecurity, Governance & AI Assurance Program**  
Alexander Amarante · Independent simulated enterprise lab · December 2026

## Executive summary

This workstream moves from infrastructure and identity design into evidence-based assessment of preventive and detective controls. Using the same Windows enterprise lab established in case studies 01 and 02, I assessed file-server trust, departmental resource permissions, separation of financial responsibilities and security-event collection.

**Business problem:** Finance personnel require access to payment requests without unrestricted approval authority, while sensitive departmental information must be protected from unauthorized access. Management must be able to verify that controls are configured, operating and generating usable evidence.

**Outcome:** Verified five departmental resource directories, six domain-local resource groups and their documented NTFS permissions. Investigated a failed machine-trust check and demonstrated a successful same-day retest. Identified an audit-policy deployment gap and verified that three object-access audit subcategories subsequently showed Success and Failure. The available screenshots establish these point-in-time results; they do not establish that every user-level access test passed or that the matching file-access events were captured.

## Assurance scope

| System | Role |
|---|---|
| DC01 | Active Directory, security group administration and Group Policy |
| FILE01 | Departmental file shares, NTFS ACLs, audit policy and Security event log |
| CLIENT01 | Domain workstation used for employee access testing |
| corp.test | Synthetic enterprise identity domain |

```mermaid
flowchart LR
    U["Employee account"] --> G["Global business-role group"]
    G --> L["Domain-local resource group"]
    L --> P["SMB share and NTFS permissions"]
    P --> R["Departmental resource"]
    R --> A["Object-access audit policy + folder SACL"]
    A --> E["Security event log"]
    E --> V["Evidence review and exception tracking"]
```

This diagram illustrates the intended AGDLP-style authorization and assurance flow. The final effective nesting and full user-level test results require the follow-up evidence identified below.

## 1. Infrastructure trust: identify, investigate and retest

FILE01 initially returned False for Test-ComputerSecureChannel. A later capture on December 22 shows domain membership True, successful DC01 discovery and secure-channel status True.

| Initial failure | Successful retest |
|---|---|
| [Trust check False](evidence/C01-trust-failure.png) | [Trust check True](evidence/C02-trust-retest.png) |

The retest demonstrates recovery at that point in time; the screenshots do not conclusively identify the root cause or establish continuous reliability.

## 2. Preventive controls: departmental resources and segregation of duties

Created the CorpData directory structure and inspected the five departmental resource directories. The resource-group inventory identifies six domain-local groups for assigning permissions to business resources.

![NTFS permission inventory](evidence/C06-ntfs-permission-inventory.png)

| Resource | Observed NTFS authorization |
|---|---|
| FinanceRequests | DL_Requests_Mod: Modify; DL_Requests_Read: Read & Execute |
| FinanceApprovals | DL_Approvals_Mod: Modify |
| HR | DL_HR_Mod: Modify |
| IT | DL_IT_Mod: Modify |
| GRC | DL_GRC_Mod: Modify |

Administrators and SYSTEM retain full control as shown in the ACL inventory. The permissions establish resource-level control design; effective remote access also depends on group membership and SMB permissions.

Supporting evidence: [folder provisioning](evidence/C03-resource-provisioning.png), [domain-local group inventory](evidence/C04-resource-group-inventory.png), [share provisioning](evidence/C09-smb-share-provisioning.png).

## 3. Access control testing: investigate an unexpected failure

The requester account CORP\jreed was expected to access the FinanceRequests resource. The first observed attempt instead triggered a Windows network error. A follow-up diagnostic confirmed that CLIENT01 could reach FILE01 on TCP 445 and that the requester role appeared in the user's session token.

![Connectivity and identity diagnostics](evidence/C08-smb-reachability-and-identity.png)

The TCP result demonstrates SMB port reachability, not successful authorization. The later network browse shows five visible shares, but visibility does not prove permission to open or modify files.

- [Initial failed access attempt](evidence/C07-authorized-share-access-failure.png).
- [Network share enumeration](evidence/C12-network-share-enumeration.png).
- [Fictional payment-request test command](evidence/C11-payment-request-test-command.png).

The operator reported that the lab access checks later behaved as intended. The screenshot set does not include definitive successful file readback or actual restricted-folder denial output, so those tests remain **reported but not independently evidenced** in this repository.

## 4. Detective controls: audit design and evidence collection

Configured a folder-level auditing entry on FinanceRequests for Domain Users, type All (success and failure), with Modify access and folder/subfolder/file scope. This is a SACL, not an additional authorization grant.

![Folder-level audit entry](evidence/C10-finance-request-sacl.png)

Queried the Security event log and retrieved existing logon, logoff and privilege-assignment events. However, the early Group Policy result did not list the intended server-audit policy.

![Initial GPO application gap](evidence/C14-audit-gpo-application-gap.png)

The audit-policy configuration was reviewed, then effective audit settings were checked. File System, File Share and Detailed File Share each showed Success and Failure.

![Effective audit subcategories](evidence/C17-effective-object-access-auditing.png)

| Evidence | Result |
|---|---|
| [Security log retrieval](evidence/C13-security-log-retrieval.png) | IDs 4672, 4624 and 4634 observed |
| [Logon audit configuration](evidence/C15-logon-audit-configuration.png) | Success and Failure configured in editor |
| [Object-access audit GPO settings](evidence/C16-object-access-audit-gpo.png) | Three relevant subcategories configured |
| Final audit policy output | Three object-access subcategories effective at capture |

Target file-access events 5145, 4663 and 4656 were part of the test plan. The screenshots provided do not include returned records for these IDs correlated to the payment request or denied access attempts. Their generation and correlation remain to be verified.

## 5. Findings and business impact

| Finding | Business impact | Evidence status |
|---|---|---|
| Machine trust initially failed | Authentication and policy reliability | Successful point-in-time retest |
| Authorized requester access initially failed | Financial workflow interruption | Connectivity and token verified; final file access not pictured |
| Potential incorrect group nesting entered during configuration | Inappropriate cross-department entitlement | Final membership verification needed |
| Intended audit GPO missing from early result | Inconsistent auditability | Effective object-access settings subsequently verified; GPO provenance not confirmed |
| Targeted file-access events not captured in supplied stills | Limited proof of attributable access activity | Evidence collection gap; not proof of logging failure |

The test matrix separates a passed technical observation, an observed exception, and an unverified outcome. No aggregate pass rate is asserted because the sample does not cover the entire test plan.

## Deliverables

- [Control testing matrix](CONTROL-TESTING.md): criteria, observed results and retest requirements.
- [Findings register](FINDINGS.md): business impact and suggested corrective actions.
- [Evidence register](EVIDENCE.md): source-frame timecodes and screenshot qualifications.
- [AI-assisted methodology](AI-METHODOLOGY.md): transparent description of human and AI responsibilities.

## Competencies

IT general controls · identity and access assurance · RBAC and AGDLP · NTFS/SMB · segregation of duties · audit policy · Windows Event Logs · evidence traceability · exception management · control effectiveness testing

## Scope and limitations

This was a personal simulated enterprise lab using synthetic identities and fictional business data. It was not a formal independent audit, production deployment or compliance certification. Findings are reconstruction of observed screenshots and prior operator-reported outcomes. No financial transactions occurred. Evidence represents point-in-time testing rather than sustained operating effectiveness.

**Implementation video:** Part 2 — Security Control Testing & Audit Assurance. Add the real video URL after publication.
