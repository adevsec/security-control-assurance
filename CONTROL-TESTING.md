# Control testing matrix

Scope: FILE01, DC01 and CLIENT01 in the simulated corp.test enterprise. Results describe the evidence supplied for this case study, not a formal audit opinion.

| Test | Expected result | Observed evidence | Status |
|---|---|---|---|
| CT01: machine trust | Domain member; secure channel True | False, followed by True with successful DC discovery ([C01](evidence/C01-trust-failure.png), [C02](evidence/C02-trust-retest.png)) | Retest passed |
| CT02: resource groups | Six domain-local groups of intended names | Six listed ([C04](evidence/C04-resource-group-inventory.png)) | Inventory verified |
| CT03: NTFS ACL | Role-specific read/modify permissions, admin/SYSTEM full control | Five directory ACLs listed ([C06](evidence/C06-ntfs-permission-inventory.png)) | Configuration verified |
| CT04: nesting | Requester → request modify; approver → request read and approval modify; HR → HR modify; IT/GRC → own resources | In-progress commands, including a potentially incorrect finance-to-HR mapping that has no execution result ([C05](evidence/C05-group-nesting-in-progress.png)) | Final membership query required |
| CT05: requester access | Requester can open, create and read REQ-001.txt | Initial error; subsequent command typed and share names enumerated ([C07](evidence/C07-authorized-share-access-failure.png), [C11](evidence/C11-payment-request-test-command.png), [C12](evidence/C12-network-share-enumeration.png)) | Operator-reported resolution; direct retest evidence absent |
| CT06: requester approval/HR access | Requester denied FinanceApprovals and HR access | Denials reported by operator in earlier lab work; no matching denied output supplied | Reported, not evidenced |
| CT07: approver segregation | Approver reads requests, cannot modify requests, can create approval records | Intended scenario; no final approver test capture | Not verified |
| CT08: SMB connectivity | CLIENT01 reaches FILE01 on TCP 445 | TcpTestSucceeded True; jreed and requester group observed ([C08](evidence/C08-smb-reachability-and-identity.png)) | Passed for connectivity only |
| CT09: SMB encryption | Intended shares configured with encryption | New-SmbShare commands with EncryptData True for HR, IT and GRC ([C09](evidence/C09-smb-share-provisioning.png)) | Provisioning evidence; verify effective Share EncryptData and session encryption |
| CT10: FinanceRequests folder audit | Domain Users, success/failure, Modify, inheritance scope | Audit entry shown ([C10](evidence/C10-finance-request-sacl.png)) | Configuration verified |
| CT11: server audit GPO | CORP-Server-Audit applied to FILE01 | Early applied GPO report lists Default Domain Policy only ([C14](evidence/C14-audit-gpo-application-gap.png)) | Initial exception; final gpresult required |
| CT12: object access policy | File System, File Share, Detailed File Share: Success and Failure | All three effective ([C17](evidence/C17-effective-object-access-auditing.png)) | Passed for observed settings |
| CT13: Security log retrieval | Security log can be queried | Existing IDs 4672, 4624, 4634 returned ([C13](evidence/C13-security-log-retrieval.png)) | Passed for retrieval |
| CT14: transaction audit trail | Relevant event records correlate account, file/share, time and access outcome | Targeted IDs 5145, 4663, 4656 planned; no corresponding returned records in supplied screenshots | Not verified |

A test marked configuration verified does not automatically establish operating effectiveness. A test with missing evidence does not establish that the control failed.

## Recommended repeatable validation

1. Enumerate nested domain-local group membership and compare to the intended role matrix.
2. Query actual SMB share permissions and encryption settings; check NTFS permissions separately.
3. Sign in as each synthetic requester and approver, validate positive and negative access results, and capture command output and file content readback.
4. Use single-quoted literal text for a fictional payment amount to prevent PowerShell variable interpolation.
5. Re-run gpresult for FILE01 and capture effective Logon and object-access policy settings.
6. Generate controlled file operations and capture matching Security events, subject account, object/share path, event outcome and timestamp. Export evidence securely.
