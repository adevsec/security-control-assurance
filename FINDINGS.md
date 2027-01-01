# Findings and follow-up register

This reconstructed register documents observed exceptions and evidence gaps. Suggested owners and actions are illustrative roles in the lab, not actual assigned enterprise staff or approved remediation commitments.

| ID | Finding | Suggested owner | Corrective action / closure criterion | Status |
|---|---|---|---|---|
| F-01 | Machine secure channel returned False | Infrastructure operations | Confirm domain membership and successful secure-channel retest; investigate recurrence if any | Point-in-time retest passed (C02); ongoing stability not proven |
| F-02 | Requester could not initially access its intended share | IAM / file services | Validate share permissions, NTFS permissions and nested groups; repeat file create/read and negative access tests | Reported corrected; outcome screenshots absent |
| F-03 | In-progress group assignment shows GG_Finance_Approver being entered for DL_HR_Mod | IAM | Confirm whether command executed; enumerate actual nested memberships; remove inappropriate assignment if present and re-test | Potential exception, execution not shown |
| F-04 | CORP-Server-Audit absent from early applied GPO output | Windows platform operations | Verify GPO link, scope and application on FILE01; capture final gpresult and auditpol output | Effective object-access settings verified; policy provenance open |
| F-05 | Targeted file-access events not directly evidenced | Security assurance / logging | Generate known authorized and denied activity; correlate the relevant events by user, resource and time; archive exported log data | Evidence gap, not a confirmed control failure |
| F-06 | Fictional payment amount entered in expandable double-quoted string | Test operator | Use a literal string, read the file back, and capture exact contents | Test artifact integrity not verified |

The case study deliberately retains unexpected results. It should not be marketed as a completed independent audit or as proof of universal control effectiveness.
