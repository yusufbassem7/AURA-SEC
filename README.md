<div align="center">

<!-- HERO BANNER / LOGO PLACEHOLDER -->
<img src="./assets/banner.png" alt="AURA-Sec Banner" width="100%" />

# 🛡️ AURA-Sec
### **Autonomous Multi-Agent DevSecOps & Auto-Remediation Copilot**

*Detect • Map Blast Radius • Surgically Patch • Verify in Isolated Sandbox*

[![Architecture](https://img.shields.io/badge/Architecture-4--Agent_LangGraph-EAB308?style=for-the-badge&logo=python&logoColor=black)](https://github.com/yusufbassem7/AURA-SEC)
[![Security](https://img.shields.io/badge/Engine-SAST_%2B_DAST_Hybrid-0F172A?style=for-the-badge&logo=shield&logoColor=EAB308)](https://github.com/yusufbassem7/AURA-SEC)
[![Sandbox](https://img.shields.io/badge/QA_Sandbox-Docker_Isolated-0284C7?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/yusufbassem7/AURA-SEC)
[![Team](https://img.shields.io/badge/Team-AURA--Sec_Team-10B981?style=for-the-badge)](https://github.com/yusufbassem7/AURA-SEC)
[![License](https://img.shields.io/badge/License-All_Rights_Reserved-DC2626?style=for-the-badge)](https://github.com/yusufbassem7/AURA-SEC)

[Overview](#-overview) • [Live Demo](#-live-demo-video) • [4-Agent Architecture](#-4-agent-autonomous-architecture) • [Key Features](#-key-features) • [Screenshots](#-interface-showcase) • [Team](#-aura-sec-team)

</div>

---

## 📌 Overview

**AURA-Sec** is an autonomous, multi-agent cybersecurity platform built to function as an **Automated Security Engineer**. Unlike traditional static scanners that overwhelm developers with noisy, unverified vulnerability reports, AURA-Sec executes an end-to-end self-healing security lifecycle:

1. **Ingests** raw code snippets, full `.zip` project archives, or live deployed `https://` URLs.
2. **Audits** codebases (SAST) and live web applications (DAST) with smart deduplication.
3. **Maps** exploitability and lateral movement paths via an interactive **Blast Radius Graph**.
4. **Patches** vulnerabilities surgically without breaking core business logic.
5. **Verifies** every patch inside an isolated, network-disabled **Docker Sandbox (`--network=none`)** before packaging a ready-to-deploy `.zip` archive.

---

## 🎥 Live Demo Video

> **Tip for Repository Owner:** Drag and drop your recorded `.mp4` screen capture (45–60s) directly into the GitHub `README.md` web editor—GitHub will automatically host it and generate an embedded video player link!

<div align="center">
  <!-- Replace the link below by dragging & dropping your .mp4 video directly into GitHub's README editor -->
  <video src="https://github.com/user-attachments/assets/REPLACE_WITH_YOUR_DEMO_VIDEO.mp4" controls width="100%"></video>
</div>

---

## ⚙️ 4-Agent Autonomous Architecture

AURA-Sec orchestrates four specialized AI agents via **LangGraph**, streaming real-time telemetry to the workspace over **Server-Sent Events (SSE)**:

```mermaid
flowchart LR
    Input([Code / .ZIP / Live URL]) --> A1[🛡️ Agent 1: Guardrail & Smart Router]
    A1 -->|Security Audit| A2[🔍 Agent 2: Deep SAST & DAST Auditor]
    A1 -->|Conversational Query| Chat([💬 Multilingual Security Copilot])
    A2 -->|Deduplicated Findings| A3[🕸️ Agent 3: Attack Path & Blast Radius]
    A3 -->|Exploit Graph + CIA Score| A4[🔧 Agent 4: Surgical Patcher & Docker QA]
    A4 -->|Verified Fix| Output([📦 Patched .ZIP + Unified Diff])
```

| Stage | Agent | Core Responsibilities |
| :--- | :--- | :--- |
| **01** | **Guardrail & Smart Router** | Classifies input intent (`RAW_SNIPPET`, `ZIP_ARCHIVE`, `TARGET_URL`, or conversational chat), blocks SSRF internal IP probes, and prevents Zip-Slip path traversal attacks. |
| **02** | **Deep Security Auditor** | Combines **Semgrep + AST taint analysis** (SQLi, Command Injection, Path Traversal, XSS) with **Headless Chromium DAST** (HTTP security headers, cookies, DOM sinks, and WAF detection) + smart finding deduplication. |
| **03** | **Attack Path Mapper** | Transforms flat findings into an interactive **React Flow Blast Radius Graph**, illustrating entry points, privilege escalation edges, and CIA Triad impact scores. |
| **04** | **Auto-Remediation & QA** | Applies deterministic AST rules + proprietary neural patching, validates syntax and test suites inside an isolated **Docker Sandbox (`--network=none`)**, and generates a side-by-side **Unified Diff**. |

---

## ✨ Key Features

- **🩹 Self-Healing Code Remediation:** Moves beyond passive alerts by generating verified, downloadable `.zip` patches with Unified Diff inspection.
- **🌐 Live DAST & Authenticated WAF Scanning:** Crawls deployed web apps using headless browsers and supports custom `Advanced / WAF Headers` for authorized testing behind Cloudflare/WAF.
- **🧩 Zero-Noise Finding Deduplication:** Collapses overlapping SAST/AST alerts on identical lines into clean, prioritized findings with merged CWE references.
- **🕸️ Interactive Blast Radius Visualization:** Visualizes how an attacker pivots from an entry point to critical assets.
- **🔒 Air-Gapped Docker Sandbox QA:** Executes post-patch verification inside ephemeral, network-isolated containers (`--network=none`) with automatic host cleanup.
- **⚡ Real-Time Telemetry & Ambient UI:** Features live per-agent execution timers, ambient cosmic workspace visuals, and active code-audit matrix telemetry.

---

## 📸 Interface Showcase

> **How to add your screenshots:** Create an `assets/` folder in your repository and upload your screenshots with the filenames below (or drag & drop images directly into GitHub's editor).

<div align="center">

### 1. Command Workspace & 4-Agent Live Telemetry
<img src="./assets/01-hero-workspace.png" alt="AURA-Sec Workspace" width="90%" />

<br/>

### 2. Deduplicated Findings & Source-to-Sink Traces
<img src="./assets/02-audit-findings.png" alt="Audit Findings" width="90%" />

<br/>

### 3. Interactive Blast Radius Graph & Surgical Unified Diff
<table>
  <tr>
    <td width="50%" align="center">
      <b>Attack Path & Blast Radius</b><br/>
      <img src="./assets/03-blast-radius.png" alt="Blast Radius Graph" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>Surgical Patch & Sandbox QA</b><br/>
      <img src="./assets/04-surgical-diff.png" alt="Unified Diff" width="100%" />
    </td>
  </tr>
</table>

</div>

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Agent Orchestration** | Python, LangGraph, Proprietary Multi-Agent Reasoning Engine |
| **Static & Dynamic Analysis** | Semgrep, Python/JS AST Taint Engine, Playwright (Headless Chromium) |
| **Backend & Isolation** | FastAPI, Server-Sent Events (SSE), Docker Sandbox (`--network=none`) |
| **Frontend & Visualization** | Next.js, React, TypeScript, Tailwind CSS, Framer Motion, React Flow |

---

## 👥 AURA-Sec Team

Developed and engineered by **AURA-Sec Team**:

* **Yusuf (يوسف)**
* **Tulay (تولاي)**
* **Sidra (سدرة)**
* **Obai (اوبي)**

---

## 🔒 Intellectual Property & Usage Notice

**All Rights Reserved © 2026 AURA-Sec Team (Yusuf, Tulay, Sidra, Obai)**

This repository serves as an architectural showcase and documentation portal for **AURA-Sec**. The proprietary multi-agent orchestration engine, remediation rulesets, and backend source code are maintained in a private repository. Unauthorized reproduction, reverse engineering, or commercial distribution is strictly prohibited.

---

<div align="center">
  <b>Built with precision for Autonomous DevSecOps & Cyber Defense</b><br/>
  <sub>Developed by <b>AURA-Sec Team</b> — Yusuf • Tulay • Sidra • Obai</sub>
</div>
