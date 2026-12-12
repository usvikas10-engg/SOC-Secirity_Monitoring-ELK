# SOC Security Monitoring Using ELK Stack

A Security Operations Center (SOC) lab for centralized Windows and Linux log collection, security event analysis, threat detection and visualization using the Elastic Stack.

## Project objectives

- Centralize logs from Windows and Linux systems.
- Monitor authentication activity and file integrity changes.
- Detect suspicious events using custom SIEM detection rules.
- Correlate multiple failed Windows logons followed by a successful logon.
- Present security monitoring metrics and alerts through a Kibana dashboard.

## Technology stack

| Component | Purpose |
| --- | --- |
| Elasticsearch | Indexing, storage and search of security events |
| Logstash | Central log ingestion and routing |
| Kibana | Log exploration, SIEM rules, alerts and dashboards |
| Winlogbeat | Windows event log collection |
| Filebeat | Linux system and authentication log collection |
| Auditbeat | Linux file integrity monitoring |
| Ubuntu Server and Oracle VirtualBox | Local ELK lab environment |
| Windows | Windows event source and dashboard access |
| KQL, ES\|QL and EQL | Filtering, aggregation and event correlation |

## System architecture

```mermaid
flowchart LR
    W[Windows endpoint] --> WB[Winlogbeat]
    L[Linux system] --> FB[Filebeat]
    L --> AB[Auditbeat]
    WB --> LS[Logstash]
    FB --> LS
    AB --> LS
    LS --> ES[Elasticsearch]
    ES --> K[Kibana]
    K --> D[SOC Dashboard]
    K --> R[SIEM Detection Rules and Alerts]
```

The lab uses a Beats input on port 5044 with TLS configured in Logstash. Logstash forwards events to Elasticsearch over HTTPS using an API key reference. Kibana is accessed locally through an SSH tunnel in the lab.

## Detection rules

| Rule | Purpose |
| --- | --- |
| Windows Failed Login Detection | Detect Windows failed authentication events (event ID 4625). |
| Windows Brute Force Detection | Identify repeated failed Windows logons. |
| Linux File Integrity Detection | Identify monitored file changes. |
| Linux SSH Failed Login Detection | Identify failed SSH authentication recorded in Linux logs. |
| Successful Login After Multiple Failures | Correlate three failed Windows logons followed by a successful logon within five minutes for the same host and target user. |

These rules identify potentially suspicious activity; an alert alone is not proof of a compromise.

## SOC dashboard

The dashboard presents nine monitoring panels covering:

1. Total Windows events
2. Total Linux events
3. Windows failed logins
4. Windows successful logins
5. File integrity events
6. Security events over time
7. SIEM alerts by severity
8. Windows error or warning event monitoring (see the exported dashboard for the exact final label and query)
9. Top source IP addresses

Dashboard values depend on the selected time range and available ingested data. Loopback addresses such as `127.0.0.1` and `::1` represent local activity, not evidence of a remote attacker.

## Validation and results

The lab demonstrated Windows and Linux event ingestion, authentication monitoring, file integrity events, security alert visualization and custom detection rules. During testing on 12 December 2026, the Linux SSH failed login rule displayed two medium-severity alerts, and the Windows successful-login-after-multiple-failures rule displayed one high-severity alert with a risk score of 73. These are observed lab results, not production detection performance metrics.

See the [screenshots](screenshots/) for implementation and testing evidence, including the [final dashboard screenshots](screenshots/07_SOC_Dashboard/).

## Repository structure

```text
SOC-Project/
├── README.md
├── configs/
│   ├── elasticsearch.yml
│   ├── kibana.yml
│   ├── soc.conf
│   ├── filebeat.yml
│   ├── auditbeat.yml
│   └── winlogbeat.yml
├── dashboard/
│   ├── SOC_Dashboard.json
│   └── SOC_Dashboard.ndjson
├── rules/
│   └── Detection_Rules.ndjson
├── screenshots/
│   ├── 01_Log_Collection/
│   ├── 02_Windows_Failed_Login/
│   ├── 03_Linux_File_Integrity/
│   ├── 04_Windows_Brute_Force/
│   ├── 05_Linux_SSH_Failed_Login/
│   ├── 06_Windows_Event_Correlation/
│   └── 07_SOC_Dashboard/
└── documentation/
```

## Reproducing the lab

1. Install compatible versions of Elasticsearch, Logstash, Kibana and Beats on the appropriate lab systems.
2. Review the configuration examples in `configs/` and adapt the network addresses, certificate paths, permissions and credentials to your own environment. Generate your own TLS certificates and store secrets securely; do not use the submission placeholders as live credentials.
3. Configure log collection and start the relevant services. Verify that events reach Elasticsearch and appear in Kibana Discover.
4. Import `dashboard/SOC_Dashboard.ndjson` through Kibana Saved Objects management, including any needed data views and dependencies. The JSON dashboard export is also provided as a reference.
5. Import `rules/Detection_Rules.ndjson` through Elastic Security detection rule management. Review index patterns, permissions and rule schedules before enabling rules.
6. Validate the rules with controlled tests on systems you own or are authorized to test. Review the resulting alerts and dashboard panels.

The exported dashboard and rules contain definitions, not the original Elasticsearch log data. A separate working ELK instance with compatible data is required to reproduce the live dashboard. This repository is a project submission and reproducibility reference, not a publicly hosted live SOC service.

## Security and limitations

- Keep the lab isolated; do not expose Elasticsearch or Kibana directly to the public internet.
- Never commit actual passwords, API keys, service account tokens, encryption keys, private key files or keystores.
- The configuration examples require environment-specific settings and credentials before use.
- Test results are limited to the lab environment. Detection accuracy, false positives and production scalability have not been formally evaluated.
- Raw security logs may contain sensitive personal or system information and are not required for this repository.

## References

- [Elastic documentation](https://www.elastic.co/docs)
- [Microsoft Windows security auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/security-auditing-overview)

## Author

Vikas U S
