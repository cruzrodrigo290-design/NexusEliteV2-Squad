# Task: qa-review
# TASK-FORMAT-SPEC-V1

## Metadata
```json
{
  "id": "qa-review",
  "version": "1.0.0",
  "spec": "TASK-FORMAT-SPEC-V1",
  "agent": "@qa",
  "phase": "quality",
  "priority": "critical",
  "input_requires": ["implemented-story"],
  "output_produces": ["qa-approval", "qa-rejection"]
}
```

## Objetivo
Auditoria rigorosa de cada historia implementada pelo @dev. Confrontar artefato contra PRD, padroes arquiteturais e coding-standards. Integrar CodeRabbit para analise estatica secundaria.

## Barreiras de Qualidade

### Funcionais
- [ ] Todos os checkboxes da historia marcados como completos
- [ ] Comportamento do bot conforme system prompt (sem desvios)
- [ ] Fluxo de vendas sem possibilidade de enviar link antes do comprometimento
- [ ] Variaveis de contexto corretamente extraidas e armazenadas
- [ ] Follow-up disparando nos delays corretos

### Tecnicas
- [ ] Zero secrets hardcoded (API keys, tokens, passwords)
- [ ] Validacao de inputs do WhatsApp (sanitizacao)
- [ ] Tratamento de erros de API (Gemini, Z-API, Supabase)
- [ ] RLS do Supabase validado (aluno so acessa proprios dados)
- [ ] Cobertura de testes adequada
- [ ] CodeRabbit sem vulnerabilidades criticas abertas

### Negocio
- [ ] Nenhuma mensagem do bot menciona politica de nao-reembolso
- [ ] Garantia de Revisao Total apresentada corretamente
- [ ] Preco e beneficios dos planos sem divergencia do PRD
- [ ] Escalacao para Fernando funcionando nos triggers corretos

## Rejeicao
Se qualquer barreira falhar:
1. Gerar artefato de objecao detalhado
2. Repassar ao @dev via `*apply-qa-fix STORY-ID`
3. @dev corrige e resubmete
4. @qa re-audita — ciclo sem intervencao humana

## Comando de Execucao
```
*review STORY-ID
```
