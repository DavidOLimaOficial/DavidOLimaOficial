[← Portfólio](../README.md) · [English version](../en/orion-erp-intelligence.md)

<p align="center"><img src="../assets/capas/orion-intelligence.png" alt="Orion ERP Intelligence" width="100%"></p>

# Orion ERP Intelligence

**Conectar IA ao SAP Business One para gerar visões de gestão a partir de perguntas simples.**

| | |
|---|---|
| **Estágio** | Concepção |
| **Público** | Empresas que usam SAP Business One |
| **Meu papel** | Concepção do produto, escopo funcional e roadmap |

> É um produto independente do [Orion ERP 360](orion-erp-360.md). O ERP 360 é um ERP próprio. O ERP Intelligence é uma camada de IA sobre um ERP que a empresa já usa.

## O problema

Os dados já estão no ERP, mas o gestor depende de relatórios e planilhas para enxergar caixa, riscos e margens.

## A ideia

O gestor pergunta em linguagem natural, por exemplo *"o que vence nos próximos sete dias?"*, e recebe a análise. O SAP continua como está.

```mermaid
flowchart LR
    A[Pergunta do gestor]:::laranja --> B[Assistente de IA]:::azul
    B --> C[Conector MCP]:::noite
    C --> D[Service Layer]:::noite
    D --> E[(SAP Business One)]:::noite
    C -- valores calculados por regras --> B
    B --> F[Visão gerencial]:::laranja
    classDef azul fill:#004A9D,stroke:#0FB4EE,color:#FFFFFF
    classDef laranja fill:#EE6A01,stroke:#FFB21A,color:#050B1E
    classDef noite fill:#0E1C3D,stroke:#0FB4EE,color:#EEF3FA
```

## Escolhas de produto

- **A IA interpreta e as regras calculam.** Saldo, atraso e vencimento por faixa vêm do conector, não do modelo.
- **Escopo por perguntas de negócio.** Cada pergunta é classificada em *já responde*, *responde em parte* ou *não responde*, com a dependência que falta.
- **Sem promessa antecipada.** Previsões e tendências dependem de uma base histórica e ficaram para uma fase seguinte.

## Roadmap

1. Assistente para financeiro, compras e vendas
2. Base analítica e histórico
3. Portal, alertas, perfis de acesso e multiempresa

Antes de um uso em produção, ainda faltam usuário técnico só de leitura, log de auditoria, perfis de acesso e controles de LGPD.

## Competências

AI Product Management · AI Agents (MCP) · SAP Business One · Conversational Analytics · Business Analysis · Product Roadmap

---

[← Portfólio](../README.md) · [English version](../en/orion-erp-intelligence.md)
