[← Portfólio](../README.md) · [English version](../en/orion-tax-intelligence.md)

<p align="center"><img src="../assets/capas/orion-tax-intelligence.png" alt="Orion Tax Intelligence" width="100%"></p>

# Orion Tax Intelligence

**O ERP calcula o imposto. O Orion Tax mostra o que está errado antes de virar custo.**

| | |
|---|---|
| **Estágio** | MVP web funcional, em acesso restrito |
| **Público** | Médias indústrias e distribuidoras |
| **Tema** | Reforma Tributária brasileira (CBS e IBS) |
| **Meu papel** | Estratégia, regras, prioridades e validação |

## O problema

O ERP calcula o imposto, mas não aponta se o cadastro fiscal está correto nem o que a Reforma muda em preço, margem e caixa.

## Escolhas de produto

- **Entrada simples:** o diagnóstico parte do XML da NF-e, um padrão nacional. Funciona com qualquer ERP.
- **Privacidade:** o arquivo é processado no navegador e não sai dele.
- **Sem IA generativa, por decisão.** Regra fiscal precisa ser rastreável, então o produto usa um motor de regras.
- **Alíquotas são parâmetros.** O usuário ajusta conforme a regulamentação evolui.

## Telas

<p align="center"><img src="../assets/telas/tax-diagnostico.png" alt="Diagnóstico da Reforma Tributária com resumo executivo" width="92%"><br><sub>Diagnóstico de uma empresa fictícia, com erros incluídos de propósito. Os valores são de demonstração.</sub></p>

<p align="center"><img src="../assets/telas/tax-inicio.png" alt="Página inicial do Orion Tax Intelligence" width="92%"><br><sub>Página inicial, com o calendário da transição usado pelo produto.</sub></p>

<details>
<summary><strong>Ver o simulador</strong></summary>

<p align="center"><img src="../assets/telas/tax-simulador.png" alt="Simulador de item do Orion Tax Intelligence" width="92%"><br><sub>Simulação por item, com projeção ano a ano.</sub></p>

</details>

## O que já faz

- Audita o cadastro fiscal e ordena os erros por gravidade.
- Simula a transição ano a ano, de 2026 a 2033, por item ou por planilha.
- Exporta em PDF e em Excel com fórmulas abertas.

O resultado é uma estimativa para diagnóstico. Não substitui apuração oficial nem parecer tributário.

## Competências

Product Strategy · Regulatory Product Management · Business Analysis · MVP Development · Privacy by Design · B2B

---

[← Portfólio](../README.md) · [English version](../en/orion-tax-intelligence.md)
