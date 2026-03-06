# Task: design-data-schema
# TASK-FORMAT-SPEC-V1

## Metadata
```json
{
  "id": "design-data-schema",
  "version": "1.0.0",
  "spec": "TASK-FORMAT-SPEC-V1",
  "agent": "@data-engineer",
  "phase": "architecture",
  "priority": "high",
  "input_requires": ["architecture-plan"],
  "output_produces": ["db-schema", "migration-scripts", "data-policies"]
}
```

## Objetivo
Projetar o modelo de dados completo para o Nexus Elite V2 no Supabase (PostgreSQL), incluindo tabelas de leads, alunos, protocolos, evolucao e pagamentos.

## Entidades Principais

### leads
id, whatsapp, nome, idade, sexo, peso, altura, objetivo, dias_treino,
horario, ergogenicos, restricoes, etapa_funil, flags[], created_at, updated_at

### alunos
id, lead_id, plano, data_inicio, data_fim, status, link_dashboard,
formulario_avaliacao_url, protocolo_entregue_at, created_at

### protocolos
id, aluno_id, treino_json, dieta_json, suplementacao_json, versao,
created_by (Fernando), created_at, revisoes[]

### evolucao
id, aluno_id, data, peso, medidas_json, fotos_urls[], observacoes

### pagamentos
id, aluno_id, plano, valor, metodo, status, gateway_ref, created_at

### followup_queue
id, lead_id, mensagem_num, agendado_para, enviado_em, respondeu

## Criterios de Aceitacao
- [ ] Schema completo com tipos, constraints e indices
- [ ] Scripts de migracao Supabase gerados
- [ ] Row Level Security (RLS) configurado por aluno
- [ ] Politicas de retencao de dados definidas (ativo + 12 meses)
- [ ] Relacionamentos e foreign keys validados
- [ ] Schema exportado para `.aiox-core/data/db-schema.sql`

## Output Esperado
Arquivo: `.aiox-core/data/db-schema.sql`
Arquivo: `.aiox-core/data/migration-001-initial.sql`
Arquivo: `.aiox-core/data/data-policies.md`
