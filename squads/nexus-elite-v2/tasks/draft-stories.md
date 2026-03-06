# Task: draft-stories
# TASK-FORMAT-SPEC-V1

## Metadata
```json
{
  "id": "draft-stories",
  "version": "1.0.0",
  "spec": "TASK-FORMAT-SPEC-V1",
  "agent": "@sm",
  "phase": "planning",
  "priority": "high",
  "input_requires": ["prd", "architecture-plan", "db-schema"],
  "output_produces": ["story-files"],
  "output_dir": "docs/stories/"
}
```

## Objetivo
Fracionamento do PRD e plano arquitetural em historias de desenvolvimento hiper-detalhadas. Cada historia deve ser autocontida com contexto completo embutido — o @dev nao deve precisar consultar documentos externos para executar.

## Historias a Gerar

### STORY-001: Bot Core — System Prompt e Fluxo Base
Implementar o system prompt completo do agente Gemini com os 10 steps do funil de vendas, gestao de variaveis de contexto e regras absolutas de comportamento.

### STORY-002: Bot — Coleta de Dados e Qualificacao
Implementar steps 01-04: abertura, coleta de perfil, objetivo/rotina e restricoes. Inclui extracao de variaveis, validacao e armazenamento no Supabase.

### STORY-003: Bot — Diagnostico com IA e Prova Social
Implementar step 05: geracao de diagnostico personalizado com micro-prova social contextual. Logica de selecao de template por perfil.

### STORY-004: Bot — Apresentacao de Planos e Comprometimento
Implementar steps 06-08: ponte emocional, apresentacao dos 3 planos com logica de recomendacao por perfil e etapa de comprometimento obrigatorio.

### STORY-005: Bot — Fechamento e Pos-venda Imediato
Implementar steps 09-10: envio do link de pagamento, reforco pos-venda e acionamento do fluxo de onboarding.

### STORY-006: Bot — Tratamento de Objecoes
Implementar deteccao e resposta para: preco_alto, vou_pensar, funciona_mesmo, tem_lesao, usa_ergogenicos, fora_do_escopo.

### STORY-007: Follow-up Automatico
Implementar sequencia de 4 mensagens com delays configurados (1h/24h/3d/7d), personalizacao por dados do lead e condicao de parada.

### STORY-008: Integracao Z-API/WhatsApp
Webhook receptor de mensagens, envio de respostas, gestao de sessoes e tratamento de erros de API.

### STORY-009: Dashboard — Estrutura Base e Auth
Setup React + Tailwind + Supabase Auth. Roteamento, layout base e protecao de rotas por aluno.

### STORY-010: Dashboard — Modulo Visao Geral
Componente de visao semanal: status de treinos, calorias, proteina e hidratacao.

### STORY-011: Dashboard — Modulo Treino
Divisao semanal, exercicios com series/reps, checklist de conclusao e historico de cargas.

### STORY-012: Dashboard — Modulo Dieta
6 refeicoes com macros, calorias totais e receitas personalizadas.

### STORY-013: Dashboard — Modulo Suplementacao
Checklist diario de suplementos com horarios, doses e confirmacao de ingestao.

### STORY-014: Dashboard — Modulo Evolucao
Registro de peso/medidas, upload de fotos e graficos de progresso temporal.

### STORY-015: Integracao de Pagamentos
Webhook Mercado Pago + Stripe para confirmacao de pagamentos e ativacao automatica do aluno.

### STORY-016: Painel Fernando (Admin)
Interface para Fernando visualizar novos alunos, receber formularios de avaliacao e gerenciar protocolos.

## Criterios de Aceitacao para Cada Historia
- [ ] Contexto arquitetural completo embutido no arquivo
- [ ] Modelo de dados referenciado explicitamente
- [ ] Criterios de aceitacao como checkboxes iteraveis
- [ ] Guia de implementacao com trechos de codigo-referencia
- [ ] Dependencias de outras historias declaradas
- [ ] Pontos de HITL (credenciais MCP) sinalizados

## Comando de Execucao
```
*draft "nexus-elite-v2"
```

## Output Esperado
16 arquivos em: `docs/stories/STORY-001.md` ate `docs/stories/STORY-016.md`
