
# AI-Agent DAST — Implementation Documentation

## Overview
This document describes two implementation approaches for running Dynamic Application Security Testing (DAST) against an application within a GitLab CI/CD pipeline. Each approach is paired with the tools that support it and the corresponding Quality Gate logic used to decide whether the pipeline should pass or fail.

---

## Approach A — Docker Image Configuration (Local Network Communication)

### Description
With the help of Docker and its images, the application process is started directly inside the pipeline file (.gitlab-ci.yml). Once the application is running in real time, the agent is invoked with the required parameters alongside the command to perform the scan. Finally, the generated status/report is used to capture the scan results.

**Flow:**
1. Pipeline starts the target application (or a test instance) as a Docker service.
2. The DAST agent runs locally in the same network and scans the target.
3. A report (usually JSON) is generated.
4. The Quality Gate evaluates the report and decides pass/fail.

### Tools & Quality Gates

#### 1. OWASP ZAP 
- Execution: Official Docker image (zaproxy/zap-stable) inside the pipeline.
- Output: JSON report.
- Quality Gate: .site[].alerts[].risk == "High" in JSON → pipeline fails if any High-risk alert exists.

#### 2. Nuclei
- Execution: Official Docker image (projectdiscovery/nuclei) inside the pipeline.
- Output: JSON Lines.
- Quality Gate: .info.severity in JSON Lines → pipeline fails if any critical/high severity finding exists.

#### 3. Xygeni DAST
- Execution: Docker image (xygeni/xy-dast) inside the pipeline.
- Output: Exit code + report.
- Quality Gate: --fail-on high , exit_code → non-zero exit code fails the pipeline.

---

## Approach B — Manual Configuration as a Service (API Connection)

### Description
The service is controlled remotely. The tool is deployed independently on a server, and the pipeline invokes it solely via HTTP. After pulling the scan result captured through the HTTP command, the pipeline determines how many critical findings exist using the report.json to pass the security-related gates.

**Flow:**
1. DAST agent deployed as a standalone resident service.
2. Pipeline sends POST to start a scan.
3. Pipeline polls GET until scan completes.
4. Pipeline retrieves report.json via API.
5. Quality Gate evaluates result and decides pass/fail.

### Tools & Quality Gates

#### 1. UltraDAST
- Execution: Deployed independently; invoked via REST API (POST /api/scan, GET /api/scan/{task_id}).
- Output: JSON response from the API.
- Quality Gate: findings[].severity in API response → pipeline fails if any high/critical finding exists.

#### 2. Xygeni DAST
- Execution: Service wrapper or Docker with exit-code handling.
- Output: Exit code + report.
- Quality Gate: --fail-on high , exit_code → non-zero exit code fails the pipeline.

---

## Summary Table

| Approach   | Tool        | Quality Gate Mechanism                  |
|----------  |------       |------------------------                 |
| A (Docker) | OWASP ZAP   | .site[].alerts[].risk == "High" in JSON |
| A (Docker) | Nuclei      | .info.severity in JSON Lines            |
| A (Docker) | Xygeni DAST | --fail-on high → exit code              |
| B (API)    | UltraDAST   | findings[].severity in API response     |
| B (API)    | Xygeni DAST | --fail-on high → exit code              |

---

## Notes
- Approach A is simpler and needs no extra infrastructure beyond the GitLab Runner. Best for short, self-contained scans.
- Approach B requires a resident service but allows multiple pipelines to share one agent and supports long-running scans and custom AI logic.
- All Quality Gates follow the same principle: inspect the report/response, count high-severity findings, and fail the pipeline (exit 1) if any exist.
- In production, credentials must be stored as masked CI/CD variables in GitLab, never hardcoded in .gitlab-ci.yml.

+ EQUIXLY is the main tool that we are looking for but it's not open-source , and the nearest option between those tools and features
that we just organize is the UltraDAST , because if the agentic mechanism that they have .
