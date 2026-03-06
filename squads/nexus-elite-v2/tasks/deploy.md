# Task: deploy
# TASK-FORMAT-SPEC-V1

## Metadata
```json
{
  "id": "deploy",
  "version": "1.0.0",
  "spec": "TASK-FORMAT-SPEC-V1",
  "agent": "@devops",
  "phase": "deployment",
  "priority": "critical",
  "input_requires": ["qa-approval-all-stories"],
  "output_produces": ["deployed-system", "git-commit", "deployment-report"]
}
```

## Objetivo
Consolidar todos os commits locais aprovados pelo QA, executar pipeline CI/CD e fazer push unico e atomico ao repositorio remoto. @devops e o UNICO agente com permissao de push.

## Targets de Deploy

### Dashboard (Vercel)
- Build: `npm run build`
- Deploy: Vercel CLI ou GitHub Actions
- URL: `dashboard.nexuselitev2.com.br`
- Env vars: SUPABASE_URL, SUPABASE_KEY, NEXT_PUBLIC_*

### Supabase
- Migrations: `supabase db push`
- Edge Functions: `supabase functions deploy`
- Storage buckets: criacao via SDK

### Bot (servidor ou serverless)
- Webhook Z-API apontando para endpoint
- Deploy: Vercel Functions ou Railway
- Env vars: GEMINI_API_KEY, ZAPI_TOKEN, SUPABASE_*

## Criterios de Aceitacao
- [ ] Todas as historias com status QA-APPROVED
- [ ] Zero secrets no repositorio (audit pre-push)
- [ ] Migrations executadas sem erro
- [ ] Webhook Z-API testado com mensagem real
- [ ] Dashboard acessivel na URL de producao
- [ ] Variaveis de ambiente configuradas via plataforma (nao em codigo)
- [ ] `*close-story` executado para todas as historias

## Comando de Execucao
```
*push "feat: nexus-elite-v2 initial deploy — bot + dashboard + integrations"
*close-story STORY-001
*close-story STORY-002
[... todas as historias]
```

## Restricao Critica
@dev, @pm, @analyst NAO possuem permissao de push remoto.
Somente @devops pode executar `*push`.
