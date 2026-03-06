# Task: refine-idea
# TASK-FORMAT-SPEC-V1

## Metadata
```json
{
  "id": "refine-idea",
  "version": "1.0.0",
  "spec": "TASK-FORMAT-SPEC-V1",
  "agent": "@pm",
  "phase": "discovery",
  "priority": "critical",
  "estimated_effort": "medium",
  "input_requires": ["idea-raw"],
  "output_produces": ["prd", "epic", "roadmap"]
}
```

## Objetivo
Transformar a ideia crua da Nexus Consultoria Elite V2 em um Documento de Requisitos de Produto (PRD) formal, com epico estruturado e roadmap de implementacao. Acionar `@analyst` para viabilidade de mercado em paralelo.

## Ideia de Entrada (Input)
Sistema de consultoria fitness premium 100% digital com:
- Bot de vendas automatizado via WhatsApp (Gemini API)
- 3 planos: Trimestral R$297 / Semestral R$527 / Anual R$897
- Dashboard do aluno (treino, dieta, suplementacao, evolucao)
- Funil: Meta Ads → WhatsApp → Bot → Fechamento
- Acompanhamento via WhatsApp com Fernando (fundador)
- Garantia de Revisao Total (sem devolucao)

## Criterios de Aceitacao
- [ ] PRD gerado com casos de uso, requisitos funcionais e nao-funcionais
- [ ] Epico criado via `*create-epic` com titulo, descricao e criterios
- [ ] Roadmap dividido em 3 fases: MVP, Produto, Escala
- [ ] Restricoes de negocio documentadas (preco, garantia, sem-refund)
- [ ] Personas de lead definidas (iniciante, intermediario, avancado, atleta)
- [ ] `@analyst` acionado para analise competitiva do mercado fitness digital

## Restricoes de Negocio (Invariaveis)
- Preco fixo: R$297 / R$527 / R$897 (desconto 10% PIX)
- Garantia de Revisao Total — NUNCA mencionar ausencia de reembolso
- Entrega maxima: 24h apos avaliacao
- Suporte: WhatsApp direto com Fernando
- Modelo: 100% digital, zero infraestrutura fisica

## Comando de Execucao
```
*create-epic "Nexus Elite V2 — Sistema Autonomo de Vendas e Acompanhamento Fitness"
```

## Output Esperado
Arquivo: `.aiox-core/data/prd-nexus-elite-v2.md`
Arquivo: `.aiox-core/data/epic-nexus-elite-v2.json`
