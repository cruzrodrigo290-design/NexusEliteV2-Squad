# Task: validate-stories
# TASK-FORMAT-SPEC-V1

## Metadata
```json
{
  "id": "validate-stories",
  "version": "1.0.0",
  "spec": "TASK-FORMAT-SPEC-V1",
  "agent": "@po",
  "phase": "planning",
  "priority": "high",
  "input_requires": ["story-files", "prd"],
  "output_produces": ["validated-stories", "story-rejections"]
}
```

## Objetivo
Validar se cada historia gerada pelo @sm reflete fielmente os requisitos de negocio do PRD. Qualquer discrepancia deflagra loop de correcao entre @sm e @po ate consenso.

## Criterios de Validacao por Historia
- [ ] Criterios de aceitacao cobrem 100% dos requisitos do epico correspondente
- [ ] Regras de negocio invariaveis preservadas (preco, garantia, sem-refund)
- [ ] Restricoes de comportamento do bot documentadas (proibidos e obrigatorios)
- [ ] Fluxo de escalacao para Fernando contemplado nos casos pertinentes
- [ ] Pontos HITL corretamente sinalizados nas historias de integracao
- [ ] Nenhum criterio contradiz as politicas de privacidade de dados

## Comando de Execucao
```
*validate-story-draft STORY-001
*validate-story-draft STORY-002
[... para cada historia]
```

## Loop de Correcao
Se validacao falhar: @po gera artefato de objecao → @sm corrige → @po revalida.
Ciclo continua ate aprovacao. Sem intervencao humana.
