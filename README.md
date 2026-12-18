#Threat Hunting Lab — Vulnerable Environment Investigation

## Overview

This project is a hands-on Threat Hunting laboratory designed to investigate suspicious activities in a controlled vulnerable environment.

The lab focuses on endpoint monitoring, security event analysis, threat detection, and incident investigation using Blue Team tools.

## Objectives

- Build an isolated vulnerable testing environment.
- Generate controlled suspicious activities.
- Collect and analyze security logs.
- Investigate potential Indicators of Compromise (IOCs).
- Develop threat hunting hypotheses.
- Map findings to MITRE ATT&CK.
- Create and improve security detection rules.

## Lab Architecture

| Component | Technology |
|---|---|
| Virtualization | VirtualBox |
| Testing Machine | Kali Linux |
| Target Machine | Ubuntu Server |
| Vulnerable Application | OWASP Juice Shop |
| SIEM | Wazuh |
| Network Analysis | Wireshark |
| Framework | MITRE ATT&CK |

## Threat Hunting Scenarios

- Network reconnaissance detection.
- Authentication failure analysis.
- Suspicious web activity investigation.
- Endpoint activity monitoring.
- Security event correlation.

## Investigation Methodology

1. Define a hunting hypothesis.
2. Collect relevant telemetry.
3. Search for suspicious indicators.
4. Analyze and correlate events.
5. Map findings to MITRE ATT&CK.
6. Document conclusions and detection improvements.

## Repository Structure

- `docs/` — Lab architecture and setup documentation.
- `threat-hunting/` — Hunting investigations.
- `detections/` — Detection rules and logic.
- `mitre-attack/` — Technique mapping.
- `evidence/` — Sanitized screenshots and reports.

## Project Status

🚧 In development.

## Disclaimer

This laboratory is intended exclusively for educational purposes and authorized security testing in an isolated environment.
