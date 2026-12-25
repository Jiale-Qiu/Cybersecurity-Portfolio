# Investigator's Working Timeline

> The `Event Order` column describes the most likely order each event happened based on typical attacker behavior. The System UTC timestamp is the system's reported timestamp during the event, but due to drastic changes in timestamps, it is unreliable.
>
> **Original spreadsheet row highlights:** 🟡 Events 1–2 (light yellow) · 🔴 Events 3–19 & `???` (light red)
>
> Raw export: [`working-timeline.csv`](working-timeline.csv)

| Event Order | System UTC Timestamp | Description | Source | Extra information |
| --- | --- | --- | --- | --- |
| 1 🟡 | `2026-06-05 5:28:42` | Security Log Cleared by Administrator | Security Logs Event ID 1102 | |
| 2 🟡 | `2026-06-05 5:56:24` | System Time Modified from 2026-06-05 05:37:50.5115648 to 2026-06-05 05:56:24.2753312 by LogonID 0x3E5 LOCAL SERVICE | Security Logs Event ID 4616 | |
| 3 🔴 | `2026-06-05 5:56:46` | Sign-in into account Administrator from internal IP address 192.168.215.227 via network (LogonType 3) - Logon ID to track: 0x3BAD5 | Security Logs Logon ID 0x3BAD5 | |
| 4 🔴 | `2026-06-05 5:57:32` | `C:\USERS\DANIEL.AVERY\DOWNLOADS\VPNSETUP_V2.1.EXE` was created | Master File Table (MFT) | |
| 5 🔴 | `2026-06-05 5:57:59` | Log off from account Administrator from internal IP address 192.168.215.227 via network (LogonType 3) - Logon ID to track: 0x3BAD5 | Security Logs Logon ID 0x3BAD5 | |
| 6 🔴 | `2026-06-05 5:58:15` | Anomalous sign-in into account daniel.avery from internal IP address 192.168.215.227 via RDP (LogonType 10) - Logon ID to track: 0x885A6 | Security Logs Event ID 4624 | |
| 7 🔴 | `2026-06-05 5:58:41` | `C:\USERS\DANIEL.AVERY\DOWNLOADS\VPNSETUP_V2.1.EXE` was executed | Prefetch Files | |
| 8 🔴 | `2026-06-05 5:36:12` | `C:\USERS\DANIEL.AVERY\APPDATA\LOCAL\TEMP\SVCHOSTS.EXE` was created | Master File Table (MFT) | |
| 9 🔴 | `2026-06-05 6:01:16` | Malicious scheduled task named MicrosoftEdgeUpdateCore was created by `VFG-CTR-W019\daniel.avery`. The scheduled tasks executes `C:\Users\daniel.avery\AppData\Local\Temp\svchosts.exe` on logon. | Task Scheduler Operational Event ID 106 | |
| 10 🔴 | `2026-06-05 6:01:48` | `C:\USERS\DANIEL.AVERY\APPDATA\LOCAL\TEMP\SVCHOSTS.EXE` was executed | Prefetch Files | |
| 11 🔴 | `2026-06-05 6:02:05` | daniel.avery executes Powershell discovery command `whoami /all` | Powershell ConsoleHost_history.txt and Prefetch Files | Timestamp retrieved via correlating command with Prefetch files |
| 12 🔴 | `2026-06-05 6:02:11` | daniel.avery executes Powershell discovery command `net user /domain` | Powershell ConsoleHost_history.txt and Prefetch Files | Timestamp retrieved via correlating command with Prefetch files |
| 13 🔴 | `2026-06-05 6:02:18` | A security-enabled local group membership was enumerated (`Builtin\Administrators` (S-1-5-32-544)) by daniel.avery via the execution of Powershell command `net localgroup administrators` | Powershell ConsoleHost_history.txt and Security Logs Event ID 4799 | Timestamp retrieved via correlating command with event in Security Logs |
| 14 🔴 | `2026-06-05 6:02:25` | daniel.avery executes Powershell discovery command `ipconfig /all` | Powershell ConsoleHost_history.txt and Prefetch Files | Timestamp retrieved via correlating command with Prefetch files |
| 15 🔴 | `2026-06-05 6:02:32` | daniel.avery executes Powershell discovery command `nltest /domain_trusts` | Powershell ConsoleHost_history.txt and Prefetch Files | Timestamp retrieved via correlating command with Prefetch files |
| 16 🔴 | `2026-06-05 6:02:59` | LogonID 0x885A6 creates new account named `helpdesk$`, enables it, sets a password, and adds it to the Users group | Security Logs Logon ID 0x885A6 | |
| 17 🔴 | `2026-06-05 6:03:00` | LogonID 0x885A6 adds the account `helpdesk$` to the Administrators group | Security Logs Logon ID 0x885A6 | |
| 18 🔴 | `2026-06-05 6:04:29` | `C:\Windows\Temp\data_backup.zip` created for data exfiltration | Master File Table (MFT) | |
| 19 🔴 | `2026-06-05 6:05:16` | `C:\Users\daniel.avery\Documents\VFG-Projects\FinanceReports\Q1_2026_Revenue_Summary.txt` opened | AutomaticDestinations | |
| ??? 🔴 | timestamp unknown | daniel.avery attempts lateral movement — but likely fails — via SMB using explicit credentials by executing Powershell command `net use Z: \\VFG-FS01\Finance /user:VFG\svc.backup P@ssw0rd2024!` | Powershell ConsoleHost_history.txt | No evidence outside Powershell command history points to lateral movement. The command may have failed. Position on timeline not absolute; may be incorrect |
| 19 🔴 | `2026-06-05 6:19:40` | Logoff from account daniel.avery via RDP (LogonType 10) - Logon ID to track: 0x885A6 | Security Logs Logon ID 0x885A6 | |
