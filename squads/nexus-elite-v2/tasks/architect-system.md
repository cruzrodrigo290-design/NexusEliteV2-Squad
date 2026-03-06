# Task: architect-system
# TASK-FORMAT-SPEC-V1

## Metadata
```json
{
  "id": "architect-system",
  "version": "1.0.0",
  "spec": "TASK-FORMAT-SPEC-V1",
  "agent": "@architect",
  "phase": "architecture",
  "priority": "high",
  "input_requires": ["prd", "market-report"],
  "output_produces": ["architecture-plan", "service-matrix", "tech-stack"]
}
```

## Objetivo
Projetar a arquitetura completa do sistema Nexus Elite V2: bot de vendas WhatsApp, pipeline de dados do lead, dashboard do aluno e integracao com MCP services.

## Sistemas a Arquitetar

### 1. Bot de Vendas (WhatsApp + Gemini API)
- Canal: WhatsApp Business via Z-API / Evolution API
- LLM: Gemini 2.0 Flash (temperature: 0.75, max_tokens: 700)
- Gestao de contexto: historico de conversa por session_id
- Funil: 10 steps (abertura → coleta → diagnostico → planos → comprometimento → fechamento)
- Follow-up: 4 mensagens automaticas (1h / 24h / 3d / 7d)

### 2. Dashboard do Aluno
- Frontend: React + Tailwind (single-page app)
- Hosting: Vercel (gratuito no tier inicial)
- Auth: Supabase Auth
- Modulos: Visao Geral / Treino / Dieta / Suplementacao / Evolucao

### 3. Backend / API
- Database: Supabase (PostgreSQL)
- Functions: Supabase Edge Functions
- Storage: Supabase Storage (fotos de avaliacao)

### 4. Pagamentos
- Primario: Mercado Pago
- Alternativo: Stripe
- PIX: direto com 10% desconto

### 5. Aquisicao
- Plataforma: Meta Ads
- Tracking: Meta Pixel + Conversions API

## Criterios de Aceitacao
- [ ] Diagrama de arquitetura completo gerado
- [ ] Service matrix: cada servico com responsabilidade, custo e dependencias
- [ ] Tech stack validado contra restricoes de budget (preferencia free tiers)
- [ ] Pontos de HITL identificados (onde credenciais externas sao necessarias)
- [ ] Estimativa de custo mensal operacional: R$830-1.130
- [ ] Plano de escala: como arquitetura suporta 18+ alunos/mes
- [ ] Dependencias MCP mapeadas para cada integracao

## Comandos de Execucao
```
*assess-complexity "nexus-elite-v2"
*create-plan "nexus-elite-v2-architecture"
```

## Output Esperado
Arquivo: `.aiox-core/data/architecture-plan.md`
Arquivo: `.aiox-core/data/service-matrix.json`
