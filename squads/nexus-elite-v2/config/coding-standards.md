# Coding Standards — Nexus Elite V2

## Geral
- TypeScript estrito (`strict: true` no tsconfig)
- ESLint + Prettier obrigatorios
- Commits semanticos: feat/, fix/, chore/, docs/
- Zero secrets hardcoded (usar variaveis de ambiente sempre)
- Comentarios em pt-BR para logica de negocio

## Bot (Gemini API)
- Temperatura: 0.75 — nunca alterar sem validacao do @qa
- Max tokens: 700 por resposta
- Historico de conversa: max 20 turnos no contexto
- System prompt: imutavel em runtime — carregado do arquivo
- Variaveis de contexto: sempre sanitizar input do WhatsApp
- Nunca logar conteudo de mensagens do usuario (privacidade)

## Backend (Supabase)
- Row Level Security (RLS): SEMPRE ativo por tabela
- Foreign keys: SEMPRE com ON DELETE CASCADE ou RESTRICT explicitado
- Migrations: versionadas e reversiveis
- Indices: criar para todos os campos de busca frequente
- Nunca expor SUPABASE_SERVICE_KEY no frontend

## Frontend (React + Tailwind)
- Componentes funcionais com hooks
- Props tipadas com TypeScript interfaces
- Estado global: Context API ou Zustand (nao Redux)
- Tailwind: apenas classes utilitarias do core (sem plugins extras)
- Imagens: sempre com alt text (acessibilidade)
- Loading states: obrigatorios em todas as chamadas async

## Seguranca
- Inputs do WhatsApp: sanitizar antes de processar
- Tokens de pagamento: NUNCA no frontend
- CORS: configurado estritamente por dominio
- Rate limiting: implementar no webhook do WhatsApp
- Logs: nunca incluir dados pessoais (nome, CPF, telefone)

## Qualidade
- CodeRabbit: zero issues criticos para aprovacao
- Testes: cobrir fluxos criticos do bot (steps 08 e 09 principalmente)
- Error handling: todas as chamadas de API com try/catch explicito
- Retry logic: implementar para falhas de Gemini API e Z-API
