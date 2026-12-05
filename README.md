
# MCP & AI Agent Security Auditor
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/5165fd16-7089-4113-bad0-1747c67ef1f6" />


![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Zero-SaaS](https://img.shields.io/badge/Zero--SaaS-100%25%20Local-black)
![OWASP](https://img.shields.io/badge/Coverage-OWASP%20MCP%20%26%20LLM%20Top%2010-red)

A lightweight, zero-dependency, self-hosted security scanner and red-team lab for detecting vulnerabilities across **AI Agents**, **LLM pipelines**, and **Model Context Protocol (MCP)** servers—covering Tool Poisoning, Rug Pulls, Prompt Injection, Confused Deputy flaws, and Command Injection.

![MCP Agent Auditor Preview](docs/dashboard-preview.png)

## Features
- **Zero External SaaS:** 100% offline static analysis, AST inspection, and SHA-256 manifest pinning—no API keys or telemetry sent to third parties.
- **Tool Poisoning Detection (`MCP03`):** Flags hidden directives, zero-width Unicode smuggling, exfiltration instructions, and indirect prompt injection buried inside MCP tool descriptions and JSON schemas.
- **Rug-Pull & Schema Drift Pinning (`MCP04`):** Cryptographically hashes approved MCP tool manifests (`--pin`) and alerts on silent post-approval schema tampering (`--verify`).
- **AST Command Injection Scanner (`MCP05`):** Parses local Python MCP servers to catch unsafe `subprocess(..., shell=True)`, `os.system()`, `eval()`, and `exec()` sinks.
- **Least-Privilege & Secret Audits (`MCP01`, `MCP02`, `MCP09`):** Detects hardcoded tokens/API keys, overly broad wildcard tool scopes, and unencrypted/shadow remote MCP endpoints.
- **CI/CD & SARIF-Ready:** Exits non-zero on High/Critical findings for GitHub Actions gating.

## Threat Coverage Matrix

| OWASP ID | Vulnerability Class | Detection Method |
| :--- | :--- | :--- |
| **MCP01** | Token Mismanagement & Secret Exposure | Regex + entropy scan across manifests & configs |
| **MCP02** | Privilege Escalation & Excessive Agency | Scope analysis for wildcard (`*`), shell, and write-all tools |
| **MCP03** | Tool Poisoning & Schema Manipulation | Hidden prompt heuristics & zero-width character inspection |
| **MCP04** | Supply Chain & Rug Pull Attacks | SHA-256 schema hash pinning & drift verification |
| **MCP05** | Command Injection & Execution | Python AST sink analysis (`os.system`, `shell=True`, `eval`) |
| **MCP06** | Prompt Injection via Contextual Payloads | Context boundary & instruction-override pattern matching |
| **MCP09** | Shadow & Unverified MCP Servers | Plaintext HTTP transport & unpinned remote host checks |

## Architecture

```text
[ MCP Manifests / JSON ] ──┐
                           ├──► [ mcp_auditor.py ] ──► [ Findings Report (CLI / JSON) ]
[ Local MCP Server Code ] ─┘          │
                                      ▼
                            [ .mcp-lock.sha256 ]  (Rug-Pull Drift Verification)


git clone [https://github.com/JoaquinHernandez/mcp-agent-auditor.git](https://github.com/JoaquinHernandez/mcp-agent-auditor.git)
cd mcp-agent-auditor
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Create cryptographic baseline
python3 scanner/mcp_auditor.py --manifest lab/vulnerable_mcp.json --pin .mcp-lock.json

# Verify no silent tool modifications occurred
python3 scanner/mcp_auditor.py --manifest lab/vulnerable_mcp.json --verify .mcp-lock.json
