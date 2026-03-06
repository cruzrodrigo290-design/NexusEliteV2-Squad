# PRD — Nexus Consultoria Elite V2
# Gerado por: @pm via *create-epic
# Status: Aprovado

## Visao do Produto
Sistema 100% digital e autonomo de consultoria fitness premium, operado pelo Fernando.
Automatiza o ciclo completo: aquisicao via anuncio → qualificacao via bot IA → venda → entrega de protocolo → acompanhamento.

## Personas
- **Iniciante (18-28 anos):** Comecando agora, sem base. Precisa de estrutura e acolhimento.
- **Intermediario (25-38 anos):** Treina ha 1-3 anos, estagnado. Quer resultado real.
- **Avancado (25-45 anos):** 3+ anos, busca otimizacao e protocolo de alto nivel.
- **Atleta:** Competicoes, usa ergogenicos, precisa de prescricao especializada.

## Requisitos Funcionais
- RF01: Bot WhatsApp conduz lead por 10 steps autonomamente
- RF02: Diagnostico personalizado gerado por IA com base no perfil coletado
- RF03: 3 planos apresentados com logica de recomendacao por perfil
- RF04: Comprometimento obrigatorio antes do link de pagamento
- RF05: Follow-up automatico de 4 mensagens para leads silenciosos
- RF06: Onboarding pos-pagamento com formulario + Dashboard em 24h
- RF07: Dashboard com 5 modulos: Visao Geral, Treino, Dieta, Suplementacao, Evolucao
- RF08: Painel admin para Fernando gerenciar alunos e protocolos

## Requisitos Nao-Funcionais
- RNF01: Bot disponivel 24/7 com uptime > 99%
- RNF02: Resposta do bot em < 3 segundos
- RNF03: Zero dados pessoais logados em texto claro
- RNF04: Dashboard carregamento < 2 segundos
- RNF05: Suporte a 100+ alunos simultaneos sem degradacao

## Restricoes de Negocio (INVARIAVEIS)
- Preco Trimestral: R$297 (PIX R$267)
- Preco Semestral: R$527 (PIX R$474)
- Preco Anual: R$897 (PIX R$807)
- Garantia: Revisao Total — NUNCA mencionar ausencia de reembolso
- Entrega: maximo 24h apos receber avaliacao
- Push exclusivo: apenas @devops pode fazer push remoto
