# Wazuh 5.0.0 – Endpoint Vulnerability Triage & Remediation

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh%205.0.0-blue)
![Platform](https://img.shields.io/badge/Endpoint-Windows%2011-blue)
![Focus](https://img.shields.io/badge/Focus-Vulnerability%20Management-orange)
![Status](https://img.shields.io/badge/Status-Remediation%20Completed-success)

## Project Overview

A hands-on Security Operations Center (SOC) lab focused on endpoint vulnerability assessment, security triage, remediation, and validation using **Wazuh 5.0.0**.

The project involved deploying a local Wazuh SIEM environment, enrolling a Windows 11 endpoint, investigating detected vulnerabilities, identifying root causes, and performing targeted remediation to reduce the endpoint's vulnerability exposure.

The primary objective was to demonstrate practical SOC analyst workflows, including vulnerability management, endpoint monitoring, SIEM troubleshooting, and remediation validation.

## Lab Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh 5.0.0 OVA |
| SIEM IP | 192.168.1.44 |
| Endpoint OS | Windows 11 Home Single Language |
| Agent Name | windows-soc |
| Agent ID | 003 |
| Host Machine | HP OMEN Transcend 14 |
| Network | Bridged Wi-Fi |

## Vulnerability Remediation Results

The initial vulnerability assessment identified **633 findings** across the monitored Windows endpoint.

After targeted remediation, the final vulnerability count decreased to **34 findings**.

### Before vs. After

| Severity | Before | After | Reduction |
|---|---:|---:|---:|
| Critical | 77 | 0 | 100% |
| High | 335 | 29 | 91.3% |
| Medium | 175 | 5 | 97.1% |
| Low | 46 | 0 | 100% |
| **Total** | **633** | **34** | **94.6%** |

**Key Results:**
- Reduced total vulnerability findings by 94.6%.
- Eliminated all 77 Critical findings.
- Eliminated all 46 Low findings.
- Reduced High findings by 306.
- Reduced Medium findings by 170.

## Work Performed

### 1. Wazuh Deployment & Endpoint Enrollment
- Deployed the Wazuh 5.0.0 OVA virtual machine.
- Configured network connectivity using Bridged Wi-Fi.
- Removed stale MSI and previous agent artifacts.
- Successfully enrolled the Windows endpoint as `windows-soc` (Agent ID: 003).

### 2. SIEM Monitoring & Troubleshooting
- Investigated agent-scoped Vulnerability Detection metrics.
- Distinguished endpoint-specific findings from global dashboard metrics.
- Managed Syscollector and Vulnerability Detection scan intervals.
- Troubleshot Wazuh service synchronization and dashboard health checks.
- Worked with `wazuh-indexer`, `wazuh-manager`, and `wazuh-dashboard`.

### 3. Vulnerability Remediation

**Application & Server Patching**
- Removed Mozilla Firefox.
- Updated Visual Studio Code.
- Addressed MongoDB server vulnerabilities beyond updating the GUI client.

**Python Runtime Consolidation**
- Removed redundant Python 3.11.9 and 3.12.3 installations.
- Standardized the environment on Python 3.13.5.
- Upgraded vulnerable dependencies, including:
  - PyNaCl
  - idna
  - requests
  - setuptools
  - pymongo
- Cleared the final Critical `certifi` vulnerability detection.

**Orphaned Virtual Environment Cleanup**
- Identified broken Python virtual environments referencing uninstalled Python 3.11 paths.
- Removed obsolete environments, including:
  - `golang\Mongo Project\venv`
  - `golang\Pharma warehouse\modules\venv`

### 4. Residual Vulnerability Analysis

After remediation, 34 findings remained.

Some of the major remaining CVEs included:

| CVE | Findings |
|---|---:|
| CVE-2026-58641 | 16 |
| CVE-2025-30399 | 4 |
| CVE-2026-25667 | 4 |
| CVE-2024-43590 | 2 |
| CVE-2022-0815 | 1 |

Remaining findings primarily involved Microsoft .NET 8.0.x components and residual package vulnerabilities awaiting further vendor or lifecycle remediation.

These findings were documented for continued investigation rather than being treated as resolved.

## Key SOC Analyst Learnings

- Understanding endpoint vulnerability detection and severity classification.
- Investigating vulnerability findings at the individual endpoint level.
- Differentiating historical security alerts from current vulnerability states.
- Identifying attack-surface exposure caused by redundant software installations.
- Performing application and dependency remediation.
- Troubleshooting SIEM agents, services, and scan synchronization.
- Validating remediation through subsequent vulnerability assessments.
- Documenting residual risks for continued monitoring.

**Author:** Yusuf Akhter Shaikh

**Date:** December 30, 2026
