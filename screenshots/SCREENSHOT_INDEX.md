# SOC project screenshot index

31 screenshots grouped by technical topic. The original source file numbers are listed for traceability. All PNG files are unchanged except screenshot 281, where a visible dummy password was obscured. No exact duplicates were found.

These are lab evidence screenshots; alerts indicate rule matches, not necessarily real compromises. Some screenshots show local usernames, host names and private IP addresses. Review before publishing.

## Image list

| Organized file | Original | Evidence |
|---|---|---|
| `01_Log_Collection/01_Winlogbeat_Index_Event_Count.png` | Screenshot (278).png | Elasticsearch count response for Winlogbeat indices. |
| `01_Log_Collection/02_Windows_Security_Logs_Discover.png` | Screenshot (279).png | Windows Security channel logs in Discover. |
| `01_Log_Collection/03_Windows_Successful_Logins_4624.png` | Screenshot (282).png | Successful Windows logon event ID 4624. |
| `01_Log_Collection/04_Windows_Special_Privileges_4672.png` | Screenshot (283).png | Windows event ID 4672: special privileges assigned to a new logon; not proof of escalation. |
| `01_Log_Collection/05_Filebeat_Configuration_and_TLS_Test.png` | Screenshot (287).png | Filebeat configuration correction followed by successful config and TLS output tests. |
| `01_Log_Collection/06_Linux_Authentication_Logs.png` | Screenshot (288).png | Linux authentication logs in Discover. |
| `01_Log_Collection/07_Linux_System_Logs.png` | Screenshot (289).png | Linux syslog records in Discover. |
| `02_Windows_Failed_Login/01_Windows_Failed_Login_4625_Discover.png` | Screenshot (280).png | Failed Windows logon event ID 4625 in Discover. |
| `02_Windows_Failed_Login/02_Windows_Failed_Login_Local_Event_Verification.png` | Screenshot (281).png | PowerShell local event verification. Dummy password value redacted. |
| `02_Windows_Failed_Login/03_Failed_Login_Rule_Configuration.png` | Screenshot (284).png | Windows Failed Login Detection rule overview. |
| `02_Windows_Failed_Login/04_Failed_Login_Rule_Execution.png` | Screenshot (285).png | Successful scheduled execution with an alert created. |
| `02_Windows_Failed_Login/05_Failed_Login_SIEM_Alert.png` | Screenshot (286).png | Generated low-severity failed-login alert in the alerts table. |
| `03_Linux_File_Integrity/01_Auditbeat_TLS_Test_and_File_Change_Simulation.png` | Screenshot (290).png | Auditbeat configuration and TLS output tests, service start and test-file operations. |
| `03_Linux_File_Integrity/02_Auditbeat_Index_Event_Count.png` | Screenshot (291).png | Elasticsearch count response for Auditbeat indices. |
| `03_Linux_File_Integrity/03_File_Creation_Modification_Deletion_Events.png` | Screenshot (292).png | ES\|QL results for test-file creation, change and deletion. |
| `03_Linux_File_Integrity/04_File_Integrity_Rule_Execution.png` | Screenshot (293).png | Scheduled rule execution including two alerts created. |
| `03_Linux_File_Integrity/05_File_Integrity_SIEM_Alerts.png` | Screenshot (294).png | Two medium-severity file-integrity alerts. |
| `04_Windows_Brute_Force/01_Repeated_Failed_Logins_Local_Verification.png` | Screenshot (297).png | PowerShell lists three Windows event ID 4625 records. |
| `04_Windows_Brute_Force/02_Brute_Force_Rule_Execution.png` | Screenshot (295).png | Successful scheduled execution with an alert created. |
| `04_Windows_Brute_Force/03_Brute_Force_SIEM_Alert.png` | Screenshot (296).png | Generated high-severity brute-force alert. |
| `05_Linux_SSH_Failed_Login/01_SSH_Failed_Login_Discover.png` | Screenshot (298).png | Failed SSH authentication event in Linux logs. |
| `05_Linux_SSH_Failed_Login/02_SSH_Failed_Login_Rule_Execution.png` | Screenshot (300).png | Scheduled execution records for Linux SSH detection. |
| `05_Linux_SSH_Failed_Login/03_SSH_Failed_Login_SIEM_Alerts.png` | Screenshot (299).png | Two medium-severity SSH failed-login alerts in the table. |
| `06_Windows_Event_Correlation/01_Successful_Login_After_Failures_Rule_Execution.png` | Screenshot (302).png | Successful scheduled event-correlation rule execution with an alert created. |
| `06_Windows_Event_Correlation/02_Successful_Login_After_Failures_SIEM_Alert.png` | Screenshot (301).png | High-severity alert for successful login after multiple failures. |

## SOC Dashboard Screenshots

Six SOC dashboard screenshots are available
in the 07_SOC_Dashboard folder, showing
Windows and Linux event monitoring and
security visualizations.

## Additional Evidence

A dedicated screenshot showing all required
ELK services running together may be added
if required for submission.
