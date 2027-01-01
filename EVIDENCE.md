# Evidence register

Seventeen selected frame exports from Part 2. Original source labels use HH:MM:SS:FF; these are not verified published YouTube timestamps. Screenshots have been cropped to the relevant technical interface without recreating command outputs. The original recording remains the implementation archive.

| ID | Screenshot | Source timecode | Observed result / limitation |
|---|---|---|---|
| C01 | [Trust failure](evidence/C01-trust-failure.png) | 00:03:09:15 | Test-ComputerSecureChannel False; 12/22/2026 9:30 AM displayed. |
| C02 | [Trust retest](evidence/C02-trust-retest.png) | 00:08:44:23 | PartOfDomain True, DC discovery succeeds, secure channel True; 12/22/2026 10:04 AM displayed. |
| C03 | [Resource provisioning](evidence/C03-resource-provisioning.png) | 00:16:38:15 | Root permission changes processed and five subdirectories listed. |
| C04 | [Domain-local group inventory](evidence/C04-resource-group-inventory.png) | 00:24:54:02 | Six DL_* groups, all DomainLocal. |
| C05 | [Group nesting in progress](evidence/C05-group-nesting-in-progress.png) | 00:26:28:25 | Requester/approver group commands; last typed HR mapping appears inconsistent and has no execution output. |
| C06 | [NTFS permissions](evidence/C06-ntfs-permission-inventory.png) | 00:46:38:20 | Five resource ACLs printed; no processing failures; not proof of access behavior. |
| C07 | [Unexpected access failure](evidence/C07-authorized-share-access-failure.png) | 00:51:37:15 | Windows cannot access FinanceRequests; generic dialog does not establish root cause. |
| C08 | [SMB and identity diagnostics](evidence/C08-smb-reachability-and-identity.png) | 00:55:08:25 | TCP 445 True, corp\jreed and GG_Finance_Requester observed; net use success not explicitly shown. |
| C09 | [SMB share provisioning](evidence/C09-smb-share-provisioning.png) | 00:56:43:18 | FinanceApprovals listed; HR, IT, GRC created with EncryptData True requested; not a session encryption test. |
| C10 | [FinanceRequests SACL](evidence/C10-finance-request-sacl.png) | 01:04:15:14 | Domain Users, All, Modify, this folder/subfolders/files. |
| C11 | [Fictional payment-request command](evidence/C11-payment-request-test-command.png) | 01:08:52:12 | Set-Content typed, no completed command or readback shown. Double quotes allow $500 interpolation. |
| C12 | [Network shares](evidence/C12-network-share-enumeration.png) | 01:09:58:00 | Five share names visible; no proof of access to their contents. |
| C13 | [Security log retrieval](evidence/C13-security-log-retrieval.png) | 01:12:09:06 | 4672, 4624, 4634 records returned; not the targeted file-access events. |
| C14 | [Initial applied GPO gap](evidence/C14-audit-gpo-application-gap.png) | 01:12:52:28 | Default Domain Policy listed; intended server audit GPO absent. |
| C15 | [Logon audit settings](evidence/C15-logon-audit-configuration.png) | 01:18:42:23 | Success and Failure checked in editor; effective logon policy not shown. |
| C16 | [Object-access GPO configuration](evidence/C16-object-access-audit-gpo.png) | 01:19:26:15 | Detailed File Share, File Share and File System set to Success and Failure. |
| C17 | [Effective audit policy](evidence/C17-effective-object-access-auditing.png) | 01:19:55:19 | All three relevant object-access subcategories show Success and Failure. |

Evidence captions identify what was observed versus expected or reported. Duplicate captures, login screens, incomplete dialogs and unrelated browser content were excluded.
