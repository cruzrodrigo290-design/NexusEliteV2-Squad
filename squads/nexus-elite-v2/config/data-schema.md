# Schema de Dados — Referencia para Agentes

## Variaveis de Contexto do Lead (Bot)
| Variavel | Tipo | Descricao |
|---|---|---|
| nome | string | Nome coletado no STEP 01 |
| idade | number | Anos |
| sexo | 'M' \| 'F' | Sexo biologico |
| peso | number | kg |
| altura | number | cm |
| objetivo | string | Emagrecimento/Hipertrofia/Recomposicao/Performance |
| dias_treino | number | Dias disponiveis por semana |
| horario | string | Manha/Tarde/Noite |
| ergogenicos | string[] \| null | Lista de recursos ou null |
| restricoes | string[] \| null | Lesoes/limitacoes ou null |
| plano_escolhido | 'trimestral' \| 'semestral' \| 'anual' | Plano selecionado |
| etapa_atual | number | Step atual (1-10) |
| objecoes_levantadas | string[] | Objecoes ja tratadas |
| data_entrada | Date | Inicio da conversa |

## Flags de Funil
| Flag | Valor | Significado |
|---|---|---|
| FL_001 | lead_qualificado | Conversa iniciada |
| FL_002 | dados_coletados | Perfil completo coletado |
| FL_003 | diagnostico_entregue | Diagnostico enviado |
| FL_004 | planos_apresentados | Planos mostrados |
| FL_005 | plano_escolhido | Lead escolheu plano |
| FL_006 | comprometimento_confirmado | Comprometimento obtido |
| FL_007 | pagamento_realizado | Pagamento confirmado |
| FL_008 | avaliacao_recebida | Formulario preenchido |
| FL_009 | protocolo_entregue | Protocolo enviado |
| FL_010 | aluno_ativo | Aluno usando Dashboard |

## Planos
| id | Nome | Preco | PIX | Parcelas | Meses |
|---|---|---|---|---|---|
| PLN-001 | Trimestral | R$297 | R$267 | 3x | 3 |
| PLN-002 | Semestral | R$527 | R$474 | 6x | 6 |
| PLN-003 | Anual | R$897 | R$807 | 12x | 12 |
