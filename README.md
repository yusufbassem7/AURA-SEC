<div align="center">

<!-- ANIMATED OBSIDIAN & GOLD HERO HEADER (SVG) -->
<img src="./assets/banner.jpg" alt="AURA-Sec — Autonomous Cyber Defense & Self-Healing Copilot" width="100%" />

<br/>

<!-- TYPING SVG ANIMATION IN GOLD -->
<a href="https://github.com/yusufbassem7/AURA-SEC">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=3000&pause=1000&color=EAB308&center=true&vCenter=true&width=780&lines=4-Agent+Autonomous+Security+Pipeline;SAST+%2B+DAST+Hybrid+Vulnerability+Engine;Interactive+Attack+Path+%26+Blast+Radius+Mapping;Surgical+Auto-Remediation+%26+Air-Gapped+Docker+QA" alt="Typing SVG" />
</a>

<br/>

<!-- CUSTOM OBSIDIAN & GOLD SHIELDS -->
[![Architecture](https://img.shields.io/badge/ARCHITECTURE-4--AGENT_LANGGRAPH-09090B?style=for-the-badge&logo=python&logoColor=EAB308&labelColor=18181B)](https://github.com/yusufbassem7/AURA-SEC)
[![Engine](https://img.shields.io/badge/ENGINE-SAST_%2B_DAST_HYBRID-09090B?style=for-the-badge&logo=shield&logoColor=EAB308&labelColor=18181B)](https://github.com/yusufbassem7/AURA-SEC)
[![Sandbox](https://img.shields.io/badge/QA_SANDBOX-DOCKER_ISOLATED-09090B?style=for-the-badge&logo=docker&logoColor=EAB308&labelColor=18181B)](https://github.com/yusufbassem7/AURA-SEC)
[![Team](https://img.shields.io/badge/TEAM-AURA--SEC_TEAM-09090B?style=for-the-badge&logo=github&logoColor=EAB308&labelColor=18181B)](https://github.com/yusufbassem7/AURA-SEC)
[![License](https://img.shields.io/badge/LICENSE-ALL_RIGHTS_RESERVED-78350F?style=for-the-badge&labelColor=09090B)](https://github.com/yusufbassem7/AURA-SEC)

<br/>

**[Overview](#-overview) &nbsp;•&nbsp; [Live Demo](#-live-demo-video) &nbsp;•&nbsp; [Workspace](#-command-workspace) &nbsp;•&nbsp; [Architecture](#-4-agent-autonomous-architecture) &nbsp;•&nbsp; [Features](#-key-features) &nbsp;•&nbsp; [Team](#-aura-sec-team)**

</div>

<img src="./assets/gold-divider.svg" width="100%" />

## ✦ Overview

> **AURA-Sec** is an autonomous, multi-agent cybersecurity platform built to function as an **Automated Security Engineer** — dressed in a precision **Obsidian & Gold** command interface.

Unlike traditional scanners that bury developers in noisy, unverified vulnerability lists, **AURA-Sec** executes an end-to-end self-healing security lifecycle:

1. **Ingests** raw code snippets, full `.zip` project archives, or live deployed `https://` URLs.
2. **Audits** source code (**SAST**) and live web applications (**DAST**) with zero-noise deduplication.
3. **Maps** exploitability and lateral movement paths via an interactive **Blast Radius Graph**.
4. **Patches** vulnerabilities surgically without breaking core application logic.
5. **Verifies** every patch inside an isolated, network-disabled **Docker Sandbox (`--network=none`)** before packaging a ready-to-deploy `.zip` archive.

<img src="./assets/gold-divider.svg" width="100%" />

## ✦ Live Demo Video

<div align="center">
  <!-- Drag and drop your .mp4 video directly here in GitHub's README editor to auto-embed the player -->
  <video src="https://github.com/user-attachments/assets/REPLACE_WITH_YOUR_UPLOADED_VIDEO_LINK.mp4" controls width="100%"></video>
</div>

<img src="./assets/gold-divider.svg" width="100%" />

## ✦ Command Workspace

<div align="center">
  <img src="./assets/workspace.jpg" alt="AURA-Sec Command Workspace" width="96%" />
  <br/>
  <sub><i>AURA-Sec Obsidian &amp; Gold Omnibox Workspace — Supporting Code Snippets, .ZIP Archives, and Live Target URLs</i></sub>
</div>

<img src="./assets/gold-divider.svg" width="100%" />

## ✦ 4-Agent Autonomous Architecture

AURA-Sec orchestrates four specialized AI agents via **LangGraph**, streaming real-time telemetry to the workspace over **Server-Sent Events (SSE)**:

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#18181B', 'primaryTextColor': '#FDE08D', 'primaryBorderColor': '#EAB308', 'lineColor': '#EAB308', 'secondaryColor': '#09090B', 'tertiaryColor': '#27272A'}}}%%
flowchart LR
    Input([Code / .ZIP / Live URL]) --> A1[🛡️ Agent 1: Guardrail & Smart Router]
    A1 -->|Security Audit| A2[🔍 Agent 2: Deep SAST & DAST Auditor]
    A1 -->|Conversational Query| Chat([💬 Multilingual Security Copilot])
    A2 -->|Deduplicated Findings| A3[🕸️ Agent 3: Attack Path & Blast Radius]
    A3 -->|Exploit Graph + CIA Score| A4[🔧 Agent 4: Surgical Patcher & Docker QA]
    A4 -->|Verified Fix| Output([📦 Patched .ZIP + Unified Diff])
```

| Stage | Agent | Core Responsibilities |
| :---: | :--- | :--- |
| **`01`** | **Guardrail & Smart Router** | Classifies input intent (`RAW_SNIPPET`, `ZIP_ARCHIVE`, `TARGET_URL`, or chat), blocks SSRF internal IP probes, and prevents Zip-Slip path traversal attacks. |
| **`02`** | **Deep Security Auditor** | Combines **Semgrep + AST taint analysis** (SQLi, Command Injection, Path Traversal, XSS) with **Headless Chromium DAST** (HTTP security headers, cookies, DOM sinks, WAF detection) + smart deduplication. |
| **`03`** | **Attack Path Mapper** | Transforms flat findings into an interactive **React Flow Blast Radius Graph**, illustrating entry points, privilege escalation edges, and CIA Triad impact scores. |
| **`04`** | **Auto-Remediation & QA** | Applies deterministic AST rules + proprietary neural patching, validates syntax and test suites inside an isolated **Docker Sandbox (`--network=none`)**, and generates a side-by-side **Unified Diff**. |

<img src="./assets/gold-divider.svg" width="100%" />

## ✦ Key Features

<table>
  <tr>
    <td width="50%">
      <h4>🩹 Self-Healing Code Remediation</h4>
      Moves beyond passive alerts by generating verified, downloadable <code>.zip</code> patches with side-by-side Unified Diff inspection.
    </td>
    <td width="50%">
      <h4>🌐 Live DAST &amp; WAF Header Support</h4>
      Crawls deployed web apps using headless browsers and supports custom <code>Advanced / WAF Headers</code> for authorized testing behind Cloudflare/WAF.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h4>🧩 Zero-Noise Finding Deduplication</h4>
      Collapses overlapping SAST/AST alerts on identical lines into clean, prioritized findings with merged CWE references.
    </td>
    <td width="50%">
      <h4>🔒 Air-Gapped Docker Sandbox QA</h4>
      Executes post-patch verification inside ephemeral, network-isolated containers (<code>--network=none</code>) with automatic host cleanup.
    </td>
  </tr>
</table>

<img src="./assets/gold-divider.svg" width="100%" />

## ✦ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Agent Orchestration** | `Python` • `LangGraph` • `Proprietary Multi-Agent Reasoning Engine` |
| **Static & Dynamic Analysis** | `Semgrep` • `Python/JS AST Taint Engine` • `Playwright (Headless Chromium)` |
| **Backend & Isolation** | `FastAPI` • `Server-Sent Events (SSE)` • `Docker Sandbox (--network=none)` |
| **Frontend & Visualization** | `Next.js` • `React` • `TypeScript` • `Tailwind CSS` • `Framer Motion` • `React Flow` |

<img src="./assets/gold-divider.svg" width="100%" />

## ✦ AURA-Sec Team

Engineered and developed by **AURA-Sec Team**:

* **Yusuf**
* **Tulay**
* **Sidra**
* **Obay**

---

<div align="center">

**All Rights Reserved © 2026 AURA-Sec Team (Yusuf, Tulay, Sidra, Obay)**  
<sub>This repository serves as an architectural showcase and documentation portal for <b>AURA-Sec</b>. The proprietary multi-agent engine and backend source code are maintained in a private repository.</sub>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:09090B,50:78350F,100:EAB308&height=100&section=footer" width="100%" />

</div>
