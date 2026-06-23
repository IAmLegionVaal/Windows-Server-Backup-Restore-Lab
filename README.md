# Windows Server Backup and Restore Lab

![Status](https://img.shields.io/badge/Project-Completed-success)
![Windows Server](https://img.shields.io/badge/Platform-Windows%20Server-0078D4)
![Recovery](https://img.shields.io/badge/Focus-Backup%20and%20Restore-2F6FED)

A completed Windows Server lab in which I configured scheduled backups, performed file recovery tests and documented recovery findings.

> **Status:** Completed and validated. This repository documents work already performed in a private lab. Real server names, paths, schedules, media identifiers and data have been generalized.

## Objectives completed

- Installed Windows Server Backup
- Selected backup scope and destination
- Created a scheduled backup job
- Performed an on-demand backup
- Verified backup completion and event logs
- Deleted or changed controlled test data
- Restored files to an alternate location
- Confirmed restored file integrity
- Reviewed system-state recovery concepts
- Documented findings

## Implementation summary

1. Installed the Windows Server Backup feature.
2. Prepared a separate backup destination.
3. Defined the volumes and data included in the backup.
4. Created a scheduled backup policy.
5. Ran an initial manual backup for validation.
6. Confirmed successful completion in the backup console and event logs.
7. Modified controlled test data to create a recovery scenario.
8. Restored selected files to an alternate location.
9. Compared the recovered files with the expected content.
10. Documented recovery limitations and operational considerations.

## Repairs and remediation performed

The first validation run did not use the intended backup destination and scope. I corrected the destination and selected data, reviewed the backup events, ran the job again and then completed an alternate-location restore. The recovered files were compared with the expected test data before the lab was marked complete.

## Validation commands

```powershell
Get-WindowsFeature Windows-Server-Backup
Get-WinEvent -LogName "Microsoft-Windows-Backup" -MaxEvents 20
```

```cmd
wbadmin get versions
wbadmin get items -version:<backup-version>
wbadmin get status
```

## Outcome

The server completed the configured backup successfully, and selected files were recovered from a known backup version. The restore test proved that the backup data was accessible and usable rather than relying only on a successful job status.

## Findings

- A completed backup job was not sufficient evidence of recoverability; an actual restore test was required.
- Keeping the backup destination separate from the protected volume reduced the risk of one disk failure affecting both source and backup.
- Alternate-location restores were safer for validation because they avoided overwriting current data.
- Backup scope had to match recovery requirements; file-level backup planning differed from system-state or bare-metal recovery planning.
- Event logs and `wbadmin` version information provided useful evidence when the graphical console showed limited detail.
- Recovery time depended on backup size, destination performance and the amount of data being restored.

## Skills demonstrated

- Windows Server Backup administration
- Scheduled backup configuration
- Recovery-point validation
- File restore testing
- Event-log review
- Recovery planning
- Data-integrity verification
- Technical documentation

## Security notes

- No real backup data or sensitive file content is included.
- Backup locations and server identifiers are generalized.
- The lab was completed in a controlled non-production environment.

**This was tested by me to be working. User experience may vary.**

## Author

**Dewald Pretorius** — L2 IT Support Engineer
