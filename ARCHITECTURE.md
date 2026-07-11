# Architecture Overview

This document outlines the high-level architecture of the Aegis-AI system. It is designed to demonstrate how we achieve complex, secure, and resilient multi-agent orchestration without exposing the proprietary implementation details of our core engine or agent prompts.

## Core Design Principles

1.  **Modularity**: Agents are specialized. An intelligence-gathering agent does not write reports, and a reporting agent does not execute vulnerability scans.
2.  **Least Privilege**: Each agent is sandboxed with access only to the specific tools (APIs, scripts, parsers) it requires for its designated task.
3.  **Observability**: Every interaction, state change, and tool execution is logged and auditable.
4.  **Resilience**: The system gracefully handles external API failures, agent hallucination attempts, and malformed inputs.

## The Orchestration Layer

The heart of Aegis-AI is the Orchestrator. Instead of a monolithic script, we use a sophisticated orchestration engine (conceptually similar to advanced state machines or directed acyclic graphs) that manages the lifecycle of a threat analysis request.

### Workflow Execution

1.  **Trigger**: The workflow is initiated via an external event (e.g., a webhook from a SIEM alert, an N8N automation node, or a scheduled cron job).
2.  **State Initialization**: A secure context is created. This context holds the initial threat data but is immutable for individual agents—they can only append findings.
3.  **Agent Delegation**: The Orchestrator routes the context to the appropriate specialized agent based on the current state.
4.  **Synthesis**: Once all specialized agents have completed their sub-tasks, a Synthesis Agent compiles the findings into a coherent, actionable report.

## Specialized Agents

### 1. The Threat Intelligence Gatherer
*   **Role**: Enriches initial alerts (like an IP address or file hash) with context.
*   **Tools**: Authorized to securely query external Threat Intelligence platforms (e.g., VirusTotal, OTX) using short-lived API keys.
*   **Security Boundary**: Cannot execute code; can only perform HTTP GET requests to predefined domains.

### 2. The Vulnerability Analyzer
*   **Role**: Cross-references gathered intelligence with known CVE databases and internal asset registries.
*   **Tools**: Authorized to query internal sanitized databases.
*   **Security Boundary**: Strictly isolated from the public internet.

### 3. The Report Generator
*   **Role**: Translates technical findings into human-readable, executive summaries and actionable remediation steps.
*   **Tools**: None. Operates purely on the synthesized data context.
*   **Security Boundary**: No external network access.

## Data Flow and State Management

We utilize a secure, encrypted state-store to pass information between agents.

```mermaid
sequenceDiagram
    participant Trigger
    participant Orchestrator
    participant IntelAgent
    participant AnalyzerAgent
    participant ReportingAgent
    participant StateStore

    Trigger->>Orchestrator: New Alert (e.g., suspicious IP)
    Orchestrator->>StateStore: Initialize Secure Context
    Orchestrator->>IntelAgent: Delegate Gathering Task
    IntelAgent->>IntelAgent: Execute Allowed Tools
    IntelAgent->>StateStore: Append Intel Data
    IntelAgent-->>Orchestrator: Task Complete
    Orchestrator->>AnalyzerAgent: Delegate Analysis
    AnalyzerAgent->>StateStore: Read Intel Data
    AnalyzerAgent->>AnalyzerAgent: Analyze Threat
    AnalyzerAgent->>StateStore: Append Analysis Results
    AnalyzerAgent-->>Orchestrator: Task Complete
    Orchestrator->>ReportingAgent: Delegate Reporting
    ReportingAgent->>StateStore: Read Full Context
    ReportingAgent->>ReportingAgent: Generate Summary
    ReportingAgent-->>Orchestrator: Report Ready
    Orchestrator->>Trigger: Deliver Final Report
```

## Secret Management

Aegis-AI never hardcodes secrets. We utilize strict environment-variable injection at runtime, combined with robust `.env` file management for local deployments. Secrets are never passed directly to the LLM context unless explicitly required by a specialized tool wrapper, which sanitizes them before any logging occurs.

For more information on our security practices, see [SECURITY.md](./SECURITY.md).
