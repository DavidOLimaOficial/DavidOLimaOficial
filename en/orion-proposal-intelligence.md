[← Portfolio](../README.en.md) · [Versão em português](../pt/orion-proposal-intelligence.md)

<p align="center"><img src="../assets/capas/orion-proposal-intelligence.png" alt="Orion Proposal Intelligence" width="100%"></p>

# Orion Proposal Intelligence

**AI writes. A rules engine sets the price.**

| | |
|---|---|
| **Stage** | Functional MVP prototype, with some simulated integrations |
| **Audience** | Consultancies and technology companies |
| **Model** | Internal accelerator at Orion, with SaaS as a future option |
| **My role** | Concept, rules, priorities and validation |

## The problem

Proposals take time and depend on specialists, and the first sales conversation often starts without context.

## The solution

The client describes a need and receives a draft with scope, team, timeline and investment range.

```mermaid
flowchart LR
    A[Client describes<br/>the need]:::noite --> B[AI splits it into<br/>workstreams]:::azul
    B --> C[Rules engine<br/>calculates estimate]:::laranja
    C --> D[AI writes<br/>the draft]:::azul
    D --> E{Internal<br/>validation}:::laranja
    E --> F[Assessment<br/>with a specialist]:::noite
    classDef azul fill:#004A9D,stroke:#0FB4EE,color:#FFFFFF
    classDef laranja fill:#EE6A01,stroke:#FFB21A,color:#050B1E
    classDef noite fill:#0E1C3D,stroke:#0FB4EE,color:#EEF3FA
```

## The key decision

A language model writes well, but it should not make up prices. So I split the responsibilities:

- **Rules calculate** price, team and timeline. Each draft records the version of the price table it used.
- **AI writes**, with instructions not to mention prices, hours or weeks, not to change the calculated team and not to invent facts about the company.
- **A person validates** before the conversation with the client.

## Screens

<p align="center"><img src="../assets/telas/proposal-inicio.png" alt="Orion Proposal Intelligence home page" width="92%"><br><sub>Home page: the steps up to the assessment and the service lines.</sub></p>

<p align="center"><img src="../assets/telas/proposal-formulario.png" alt="Identification form with data protection consent" width="92%"><br><sub>First step, with data protection (LGPD) consent. Fictitious data.</sub></p>

## What works and what is simulated

| Works | Simulated |
|---|---|
| Estimate calculation | Automatic company registry (CNPJ) lookup |
| AI-generated text | Sending by email and WhatsApp |
| Lead database and internal panel | CRM integration |
| PDF generation | |

**Proposed success criteria, not measured yet:** draft within 5 minutes, 60% form completion and contact within 24 business hours.

## Skills

AI Product Management · Generative AI · Prompt Design & Guardrails · Human-in-the-Loop · Requirements Definition · MVP Scoping · Lead Qualification

---

[← Portfolio](../README.en.md) · [Versão em português](../pt/orion-proposal-intelligence.md)
