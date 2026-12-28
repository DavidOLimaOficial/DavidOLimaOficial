[← Portfolio](../README.en.md) · [Versão em português](../pt/orion-legal-intelligence.md)

<p align="center"><img src="../assets/capas/orion-legal-intelligence.png" alt="Orion Legal Intelligence" width="100%"></p>

# Orion Legal Intelligence

**From consultation to signed contract: AI prepares the drafts, the lawyer decides.**

| | |
|---|---|
| **Stage** | MVP in development. Validation with lawyers planned for 2027 |
| **Audience** | Solo lawyers and firms with 1 to 5 lawyers |
| **Model** | Subscription SaaS, planned |
| **My role** | Concept, positioning, priorities and MVP validation |

## The hypothesis

A solo lawyer is also the firm's salesperson and secretary. The product hypothesis is that clients are lost between consultation and contract, because proposals and documents take too long. **This is still to be tested with lawyers.**

## Discovery and strategy

- **Market:** I mapped 15 products in four groups. The conclusion was plain: no single feature was new.
- **Positioning:** so the focus is the firm's commercial flow, rather than being one more AI that drafts petitions.
- **Hypotheses:** five, each with a validation criterion.
- **Research preparation:** a 48-question script for 15 lawyers, to be used in 2027.

## A flow with human review

```mermaid
flowchart LR
    A[Client's account]:::noite --> B[AI extracts facts<br/>and open items]:::azul
    B --> C[AI suggests<br/>viability]:::azul
    C --> D[Draft<br/>proposal]:::azul
    D --> E{Lawyer<br/>reviewed?}:::laranja
    E -- no --> D
    E -- yes --> F[Sending unlocked]:::laranja
    classDef azul fill:#004A9D,stroke:#0FB4EE,color:#FFFFFF
    classDef laranja fill:#EE6A01,stroke:#FFB21A,color:#050B1E
    classDef noite fill:#0E1C3D,stroke:#0FB4EE,color:#EEF3FA
```

- A proposal can only be sent after the lawyer marks it as reviewed.
- Legal grounds start out as *not verified*.
- The model is instructed not to cite case numbers or specific rulings, and to omit provisions it is unsure about.
- The contract includes a clause acknowledging the use of AI.

## Design screens

<p align="center"><img src="../assets/telas/legal-funil.png" alt="Commercial pipeline with consultations, proposals and contracts" width="92%"><br><sub>Commercial pipeline, from consultation to contract. Design study with illustrative people and figures.</sub></p>

<p align="center"><img src="../assets/telas/legal-intake.png" alt="Transcribed consultation with AI-extracted data and document checklist" width="92%"><br><sub>Consultation: data extracted by AI, flagged "review before moving on". Design study with an illustrative case.</sub></p>

> These are design studies from November 2026, in Portuguese. Some features shown, such as consultation recording and integrations, are not part of what the MVP implements.

## Where it stands

- **In the MVP:** pipeline, step-by-step case, lawsuit module, Word and PDF export, and client notices through a WhatsApp link.
- **Planned:** automatic citation checking, court integrations, e-signature and billing.
- **Usage results:** not measured yet.

## Skills

AI Product Management · Generative AI · Responsible AI · Human-in-the-Loop · Product Strategy · Product Discovery · MVP Development

---

[← Portfolio](../README.en.md) · [Versão em português](../pt/orion-legal-intelligence.md)
