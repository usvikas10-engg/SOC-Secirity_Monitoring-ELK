# SOC Security Monitoring Using ELK Stack

**Project documentation | Vikas U S | December 2026**

## 1. Overview and objectives

This academic cybersecurity lab centralizes Windows and Linux event logs using the Elastic Stack. It demonstrates log ingestion, search, security detection, event correlation and dashboard-based monitoring. It is a local Security Operations Center (SOC) proof of concept, not a production SOC or a publicly hosted service.

The objectives are to collect endpoint and system logs, detect suspicious authentication and file activity, correlate events, and present the results in a single monitoring dashboard.

## 2. Architecture

```mermaid
flowchart LR
 W[Windows] --> WB[Winlogbeat]
 L[Ubuntu Server] --> FB[Filebeat]
 L --> AB[Auditbeat]
 WB --> LS[Logstash]
 FB --> LS
 AB --> LS
 LS --> ES[Elasticsearch]
 ES --> K[Kibana]
 K --> R[Elastic Security detection rules]
 K --> D[SOC dashboard]
```

The ELK server runs in an Ubuntu virtual machine under Oracle VirtualBox. Logstash receives Beats events through a TLS-enabled input on port 5044 and forwards them to Elasticsearch through HTTPS. Kibana provides Discover, detection rules and the monitoring dashboard. In the demonstrated setup, access to Kibana from Windows uses an SSH local port-forwarding tunnel; the service listens on the server's loopback interface.

| Component | Role |
| --- | --- |
| Winlogbeat | Windows event collection |
| Filebeat | Linux system and authentication logs |
| Auditbeat | Monitored Linux file activity |
| Logstash | Centralized ingestion and routing |
| Elasticsearch | Indexing, storage and search |
| Kibana | Investigation, detection and visualization |

## 3. Implementation and verification

1. Configure the server, compatible Elastic components and Windows log collector.
2. Set up TLS certificates, secure authentication and the Beats input. The submission configuration copies use placeholders or secret references; they require environment-specific values to run.
3. Start the required services and verify incoming documents in Elasticsearch and Kibana Discover. For the demonstrated Linux server, a service-state check is:

   ```bash
   systemctl is-active elasticsearch logstash kibana filebeat auditbeat
   ```

4. Create appropriate data views for the ingested indices, inspect event fields and use KQL to filter events. The Windows indices in the lab use the `winlogbeat-*` pattern.
5. Create the custom detection rules, enable them and validate their execution with authorized lab tests.
6. Build the dashboard and export its configuration and detection rules for submission.

## 4. Detection rules and test cases

| Rule | Detection logic | Authorized lab test and expected result |
| --- | --- | --- |
| Windows Failed Login Detection | Windows event ID 4625 | A failed login on a controlled test account produces a matching event and alert. |
| Windows Brute Force Detection | Threshold of three Windows failed-logon events in the configured rule window | Repeated failed logons in the test environment produce a threshold alert. The exported rule shows no grouping field, so the threshold is not necessarily per account. |
| Linux File Integrity Detection | File changes or deletions under the monitored `/opt/soc-test/` path | Modify or delete a disposable test file; verify collected activity and matching detection. |
| Linux SSH Failed Login Detection | Authentication log message containing `Failed password`, excluding messages containing `sudo` | A failed SSH authentication in the owned lab produces an alert. |
| Successful Login After Multiple Failures | EQL sequence of three failed Windows logons followed by one successful logon for the same host and target username within five minutes | Validate the sequence on a controlled test account and inspect the correlation alert. |

The screenshots provide evidence of log collection, rule executions and alerts. In the displayed results dated 12 December 2026, the Linux SSH rule showed two medium-severity alerts with risk score 47, and the Windows correlation rule showed one high-severity alert with risk score 73. Alert counts can change with the selected time range. Alerts are indicators for investigation, not proof of a real intrusion. No formal accuracy, false-positive or performance benchmark was conducted.

## 5. Dashboard

The SOC Security Monitoring Dashboard includes nine visualizations: Windows and Linux total events, Windows failed and successful login counts, file integrity events, security events over time, alert severity distribution, Windows error/warning monitoring, and top source IP addresses. Consult the dashboard export for the exact final Windows error/warning metric definition and label. Loopback addresses are local activity and should not be classified as external attack sources.

Dashboard screenshots are stored in [`../screenshots/07_SOC_Dashboard/`](../screenshots/07_SOC_Dashboard/). The six final PNG files were listed on the student's computer; their individual contents have not been independently inspected for this document.

## 6. Submission and reproduction

- [`../configs/`](../configs/) — six configuration examples; replace placeholders securely and adapt paths, addresses and permissions.
- [`../dashboard/SOC_Dashboard.ndjson`](../dashboard/SOC_Dashboard.ndjson) — Kibana saved-object export. Import through Saved Objects management and verify data views and dependencies. The JSON export is an additional reference.
- [`../rules/Detection_Rules.ndjson`](../rules/Detection_Rules.ndjson) — detection rule export. Import through Elastic Security detection rule management, review permissions, data sources, schedules and settings before enabling.
- [`../screenshots/SCREENSHOT_INDEX.md`](../screenshots/SCREENSHOT_INDEX.md) — index of the original organized evidence.
- [`../README.md`](../README.md) — project overview and setup summary.

Exports do not include historical Elasticsearch event data. A compatible running Elastic environment and ingested logs are needed to reproduce live charts and alerts. No import test on a separate clean environment is claimed.

## 7. Security, limitations and future improvements

Before publishing, inspect all configuration files, exports, screenshots and documentation for secrets and personal information. Do not commit actual tokens, API keys, passwords, encryption keys, private keys, keystores, raw logs or unsanitized backups. Previously exposed live credentials require separate secure rotation; redacting a submission copy does not revoke a live credential. Keep access restricted and preserve necessary backups when rotating encryption keys to avoid losing access to encrypted saved objects.

This implementation is a resource-constrained, single-server lab. Future improvements include normalized event schemas, account-level threshold grouping, alert triage workflows, notification integrations, access controls, retention policies and documented repeatable deployment tests.

## 8. Conclusion

The lab demonstrates centralized Windows and Linux monitoring, five custom detection rules, event correlation and a Kibana dashboard. It provides practical evidence of a local SIEM workflow and a foundation for further SOC development.
