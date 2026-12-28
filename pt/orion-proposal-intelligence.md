[← Portfólio](../README.md) · [English version](../en/orion-proposal-intelligence.md)

<p align="center"><img src="../assets/capas/orion-proposal-intelligence.png" alt="Orion Proposal Intelligence" width="100%"></p>

# Orion Proposal Intelligence

**A IA redige. O motor de regras calcula o preço.**

| | |
|---|---|
| **Estágio** | Protótipo funcional do MVP, com algumas integrações simuladas |
| **Público** | Consultorias e empresas de tecnologia |
| **Modelo** | Acelerador interno da Orion, com SaaS como possibilidade futura |
| **Meu papel** | Concepção, regras, prioridades e validação |

## O problema

Propostas demoram, dependem de especialistas, e o primeiro contato comercial costuma acontecer sem contexto.

## A solução

O cliente descreve a necessidade e recebe um rascunho com escopo, equipe, cronograma e faixa de investimento.

```mermaid
flowchart LR
    A[Cliente descreve<br/>a necessidade]:::noite --> B[IA separa em<br/>frentes de trabalho]:::azul
    B --> C[Motor de regras<br/>calcula a estimativa]:::laranja
    C --> D[IA redige<br/>o rascunho]:::azul
    D --> E{Validação<br/>interna}:::laranja
    E --> F[Assessment<br/>com especialista]:::noite
    classDef azul fill:#004A9D,stroke:#0FB4EE,color:#FFFFFF
    classDef laranja fill:#EE6A01,stroke:#FFB21A,color:#050B1E
    classDef noite fill:#0E1C3D,stroke:#0FB4EE,color:#EEF3FA
```

## A decisão central

Um modelo de linguagem escreve bem, mas não deve inventar preço. Por isso separei as responsabilidades:

- **Regras calculam** preço, equipe e prazo. Cada rascunho registra a versão da tabela usada.
- **A IA redige**, com instruções para não citar preços, horas ou semanas, não alterar a equipe calculada e não inventar fatos sobre a empresa.
- **Uma pessoa valida** antes da conversa com o cliente.

## Telas

<p align="center"><img src="../assets/telas/proposal-inicio.png" alt="Página inicial do Orion Proposal Intelligence" width="92%"><br><sub>Página inicial: as etapas até o assessment e as linhas de serviço.</sub></p>

<p align="center"><img src="../assets/telas/proposal-formulario.png" alt="Formulário de identificação com consentimento LGPD" width="92%"><br><sub>Primeira etapa, com consentimento LGPD. Dados fictícios.</sub></p>

## O que funciona e o que é simulado

| Funciona | Simulado |
|---|---|
| Cálculo da estimativa | Consulta automática de CNPJ |
| Texto gerado por IA | Envio por e-mail e WhatsApp |
| Base de leads e painel interno | Integração com CRM |
| Geração de PDF | |

**Critérios de sucesso propostos, ainda não medidos:** rascunho em até 5 minutos, 60% de conclusão do formulário e contato em 24 horas úteis.

## Competências

AI Product Management · Generative AI · Prompt Design & Guardrails · Human-in-the-Loop · Requirements Definition · MVP Scoping · Lead Qualification

---

[← Portfólio](../README.md) · [English version](../en/orion-proposal-intelligence.md)
