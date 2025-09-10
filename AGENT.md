# Uttishta Agent - Documentation

## Overview

The Uttishta Agent is a multi‑agent research system that turns a user's question into a coordinated investigation across literature, patents, and the web. It then validates the coverage and, when helpful, produces visual insights. This guide removes code and focuses on clear, visual explanations of how the system works.

## High‑Level Workflow

```mermaid
graph TD
    A[START] --> B[Supervisor]
    B --> C[Literature]
    B --> D[Patent]
    B --> E[Web Search]
    C --> F[Validator]
    D --> F
    E --> F
    F --> G{Complete?}
    G -->|Needs Visualization| H[Visualization]
    H --> F
    G -->|Missing Info| B
    G -->|Yes| I[END]

    style B fill:#f3e5f5
    style F fill:#e8f5e8
    style H fill:#e1f5fe
```

### What happens at a glance

- Supervisor interprets the query and plans who should work on what.
- Literature, Patent, and Web Search run in parallel when relevant.
- Validator checks completeness and quality, and decides next steps.
- Visualization activates only when there’s enough literature/patent data to visualize.
- The loop stops when coverage is sufficient and a final report is ready.

## System Components

- Supervisor: Orchestrates the plan and routing.
- Literature: Analyzes academic sources and synthesizes findings.
- Patent: Maps the IP landscape and trends.
- Web Search: Gathers up‑to‑date market and news context.
- Validator: Ensures coverage, quality, and decides whether to iterate or visualize.
- Visualization: Turns literature/patent insights into charts, maps, and timelines.

## Interaction Timeline

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant S as Supervisor
    participant L as Literature
    participant P as Patent
    participant W as Web Search
    participant V as Validator
    participant Z as Visualization

    U->>S: Ask a research question
    S->>S: Create plans per domain
    S->>L: Send literature plan (if relevant)
    S->>P: Send patent plan (if relevant)
    S->>W: Send web plan (if relevant)
    par Parallel research
        L-->>S: Literature findings
        P-->>S: Patent findings
        W-->>S: Web findings
    end
    S->>V: Aggregate findings for validation
    V->>V: Check coverage and quality
    alt Needs visuals
        V->>Z: Request visualizations
        Z-->>V: Visual outputs
    else Missing info
        V-->>S: Request another iteration
        S->>S: Update plans and repeat
    end
    V-->>U: Final report (END)
```

## Node Responsibilities

### Supervisor

- Understands the user’s goal and defines domain‑specific research plans.
- Selects which specialist nodes to run and in what order/parallelism.
- Routes the workflow based on complexity and gaps.

### Literature

- Reviews scholarly sources (journals, conferences, theses).
- Synthesizes methods, findings, impact, and citation context.
- Feeds structured insights to the Validator and Visualization.

### Patent

- Surveys patent data for prior art, trends, and competitive signals.
- Analyzes families, citations, and geographic coverage.
- Supplies IP landscape insights for validation and visualization.

### Web Search

- Gathers current market/news context from credible web sources.
- Complements academic and patent perspectives with recency and breadth.
- Handles errors gracefully and degrades to simpler strategies when needed.

### Validator

- Aggregates findings and checks coverage, depth, and quality.
- Identifies gaps and decides: iterate, visualize, or finalize.
- Enforces a maximum of three iterations to avoid loops.

### Visualization

- Produces charts and maps from literature/patent data (e.g., trends, networks, timelines).
- Activates only when there is sufficient, meaningful research data.

## Decision Logic (Validator)

```mermaid
graph TD
    A[Collect results] --> B[Assess coverage & quality]
    B --> C{Gaps present?}
    C -->|Yes| D[More iterations allowed?]
    D -->|Yes| E[Return to Supervisor for another pass]
    D -->|No| F[Finalize with best-effort report]
    C -->|No| G{Would visuals add clarity?}
    G -->|Yes| H[Send to Visualization]
    H --> B
    G -->|No| I[Finalize and End]
```

## Data and State

The system maintains a shared state throughout the workflow:

- Chat ID: Unique session identifier.
- User Query: The original question or task.
- Messages: Conversation context as needed.
- Planning: Per‑domain plans prepared by the Supervisor (web, patent, literature, visualization).
- Research Results: Findings from each specialist node.
- Final Report: The consolidated output delivered at the end.
- Iteration Count: Current loop number (max 3).
- Missing Info: Tracked gaps identified by the Validator.

## When Visualization Runs

```mermaid
graph LR
    L[Literature Data] --> Z[Visualization]
    P[Patent Data] --> Z
    Z --> O[Visual Insights]

    style Z fill:#e1f5fe
```

## Technical Settings

- LLM family: Google Gemini 1.5 Flash.
- Typical temperatures by node:

  - Supervisor: 0.3 (balanced planning/creativity)
  - Literature: 0.3 (balanced analysis)
  - Patent: 0.3 (balanced IP analysis)
  - Web Search: 0.3 (diverse search strategies)
  - Validator: 0.2 (conservative checks)
  - Visualization: 0.3 (creative visual insights)

---

This guide focuses on how the Uttishta Agent operates, the roles of each node, the decision logic, and the data it manages—illustrated with diagrams for clarity.
