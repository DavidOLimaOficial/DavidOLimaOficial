[← Portfolio](../README.en.md) · [Versão em português](../pt/orion-erp-intelligence.md)

<p align="center"><img src="../assets/capas/orion-intelligence.png" alt="Orion ERP Intelligence" width="100%"></p>

# Orion ERP Intelligence

**Connecting AI to SAP Business One to turn simple questions into management insights.**

| | |
|---|---|
| **Stage** | Concept |
| **Audience** | Companies running SAP Business One |
| **My role** | Product concept, functional scope and roadmap |

> This is independent from [Orion ERP 360](orion-erp-360.md). ERP 360 is an ERP of its own. ERP Intelligence is an AI layer on top of an ERP the company already uses.

## The problem

The data is already in the ERP, but managers rely on reports and spreadsheets to see cash, risks and margins.

## The idea

A manager asks in natural language, for example *"what is due in the next seven days?"*, and gets the analysis. SAP stays as it is.

```mermaid
flowchart LR
    A[Manager's question]:::laranja --> B[AI assistant]:::azul
    B --> C[MCP connector]:::noite
    C --> D[Service Layer]:::noite
    D --> E[(SAP Business One)]:::noite
    C -- values computed by rules --> B
    B --> F[Management insight]:::laranja
    classDef azul fill:#004A9D,stroke:#0FB4EE,color:#FFFFFF
    classDef laranja fill:#EE6A01,stroke:#FFB21A,color:#050B1E
    classDef noite fill:#0E1C3D,stroke:#0FB4EE,color:#EEF3FA
```

## Product choices

- **AI interprets, rules calculate.** Balances, delays and aging come from the connector, not from the model.
- **Scope defined by business questions.** Each question is classified as *answered*, *partly answered* or *not answered*, with the missing dependency.
- **No early promises.** Forecasts and trends need a historical database, so they moved to a later phase.

## Roadmap

1. Assistant for finance, purchasing and sales
2. Analytical database and history
3. Portal, alerts, access profiles and multi-company support

Before production use, it still needs a read-only technical user, an audit log, access profiles and data protection (LGPD) controls.

## Skills

AI Product Management · AI Agents (MCP) · SAP Business One · Conversational Analytics · Business Analysis · Product Roadmap

---

[← Portfolio](../README.en.md) · [Versão em português](../pt/orion-erp-intelligence.md)
