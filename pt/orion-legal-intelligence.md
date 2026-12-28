[← Portfólio](../README.md) · [English version](../en/orion-legal-intelligence.md)

<p align="center"><img src="../assets/capas/orion-legal-intelligence.png" alt="Orion Legal Intelligence" width="100%"></p>

# Orion Legal Intelligence

**Da consulta ao contrato assinado: IA que prepara as minutas e advogado que decide.**

| | |
|---|---|
| **Estágio** | MVP em desenvolvimento. Validação com advogados prevista para 2027 |
| **Público** | Advogados autônomos e escritórios de 1 a 5 advogados |
| **Modelo** | SaaS por assinatura, planejado |
| **Meu papel** | Concepção, posicionamento, prioridades e validação do MVP |

## A hipótese

O advogado autônomo também é vendedor e secretário do próprio escritório. A hipótese do produto é que ele perde clientes entre a consulta e o contrato, pela demora na proposta e nos documentos. **Ela ainda será testada com advogados.**

## Discovery e estratégia

- **Mercado:** mapeei 15 produtos em quatro grupos. A conclusão foi direta: nenhuma funcionalidade isolada era inédita.
- **Posicionamento:** por isso o foco é o fluxo comercial do escritório, e não ser mais uma IA que redige petições.
- **Hipóteses:** cinco, cada uma com critério de validação.
- **Preparação da pesquisa:** roteiro com 48 perguntas para 15 advogados, a aplicar em 2027.

## Fluxo com revisão humana

```mermaid
flowchart LR
    A[Relato do cliente]:::noite --> B[IA extrai fatos<br/>e pendências]:::azul
    B --> C[IA sugere<br/>viabilidade]:::azul
    C --> D[Proposta<br/>em rascunho]:::azul
    D --> E{Advogado<br/>revisou?}:::laranja
    E -- não --> D
    E -- sim --> F[Envio liberado]:::laranja
    classDef azul fill:#004A9D,stroke:#0FB4EE,color:#FFFFFF
    classDef laranja fill:#EE6A01,stroke:#FFB21A,color:#050B1E
    classDef noite fill:#0E1C3D,stroke:#0FB4EE,color:#EEF3FA
```

- O envio da proposta só é liberado depois que o advogado marca que revisou.
- Os fundamentos nascem como *não verificados*.
- O modelo é instruído a não citar números de processos nem julgados específicos e a omitir dispositivos incertos.
- O contrato inclui cláusula de ciência sobre o uso de IA.

## Telas de design

<p align="center"><img src="../assets/telas/legal-funil.png" alt="Funil comercial com consultas, propostas e contratos" width="92%"><br><sub>Funil comercial, da consulta ao contrato. Estudo de tela com pessoas e números ilustrativos.</sub></p>

<p align="center"><img src="../assets/telas/legal-intake.png" alt="Consulta transcrita com dados extraídos pela IA e checklist documental" width="92%"><br><sub>Consulta: dados extraídos pela IA, com o aviso "Revise antes de seguir". Estudo de tela com caso ilustrativo.</sub></p>

> São estudos de design de novembro de 2026. Alguns recursos exibidos, como gravação da consulta e integrações, não fazem parte do que está implementado no MVP.

## Onde está hoje

- **No MVP:** funil, caso em etapas, módulo de processos, exportação em Word e PDF e aviso ao cliente por link de WhatsApp.
- **Planejado:** verificação automática de citações, integração com tribunais, assinatura eletrônica e cobrança.
- **Resultados de uso:** ainda não medidos.

## Competências

AI Product Management · Generative AI · Responsible AI · Human-in-the-Loop · Product Strategy · Product Discovery · MVP Development

---

[← Portfólio](../README.md) · [English version](../en/orion-legal-intelligence.md)
