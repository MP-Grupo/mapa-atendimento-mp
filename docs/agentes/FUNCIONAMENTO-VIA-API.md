# Como os agentes rodam pela API dentro do Mapa (desenho, sem implementar)

Vale para os 10 agentes (a Vera continua também nas rotinas do Cowork). Formato conforme Managed Agents (beta, cabeçalho `anthropic-beta: managed-agents-2026-04-01`), lido em 28/11/2026.

## O caminho de um disparo

1. **Gatilho no Mapa.** Botão clicado por uma pessoa, data (régua, prazo), status de caso ("pronta para auditoria") ou rotina (DJEN 6h30). O Mapa não fala com a Anthropic: chama uma Edge Function do Supabase.
2. **Permissão segue quem chama.** A Edge Function recebe o login de quem clicou e monta o **recorte**: o que aquela pessoa pode ver (para o papel "grupo", o mesmo recorte de `grupo_carregar`; para a Ellen, Atendimento e Pessoas; para o Alan, os casos dele; para o Gabriel, tudo). Rotinas sem pessoa (DJEN, régua) rodam com o recorte do responsável do caso ou da cobrança. O agente recebe só esse recorte na mensagem inicial; o MCP do Mapa valida de novo cada leitura e gravação com o mesmo recorte.
3. **Edge Function `agente-disparar`.** Confere papel, se o agente está ligado em `S.agentes`, o teto do mês e cria a sessão (`POST /v1/sessions`) com o agente (`/v1/agents`), o ambiente, credenciais por `vault_ids` e **orçamento por sessão** (`budget: {type:"limit", max_list_cost:{amount:"<centavos>", currency:"USD"}}`). A chave da Anthropic fica só em Secrets.
4. **Ferramentas com freio.** Toolset da Anthropic com `web_fetch` e `bash` desligados quando não precisar; MCP do Mapa com leitura `always_allow` e gravação `always_ask` (a função decide com base no recorte). Negado vira erro para o agente.
5. **Resultado gravado com o nome do agente e do objeto.** Versão da ponte por agente (`mapa_lancar` com `agente`, `objeto` e `pedido_por`), em lote, com `mapa_desfazer`.
6. **Aviso à pessoa que aprova.** Recado na Hoje dela ("Agente de Prazos criou 2 prazos a conferir") e, se urgente, post-it para o Gabriel.

## Tabela `agente_execucoes` (proposta, não rodar)

```sql
create table public.agente_execucoes (
  id bigserial primary key,
  agente text not null,
  quando timestamptz not null default now(),
  pedido_por text not null,
  recorte text not null,
  gatilho text not null,
  caso text,
  cobranca text,
  sessao_id text,
  lote text,
  estado text not null default 'rodando',
  custo_centavos integer,
  tokens_entrada integer,
  tokens_saida integer,
  erro text
);
alter table public.agente_execucoes enable row level security;
create policy agexec_ler on public.agente_execucoes for select to authenticated
  using (meu_papel() = 'master' or pedido_por = (select nome from perfis where id = auth.uid()));
```

## Teto de gasto e o que acontece quando acaba

- **Por sessão:** orçamento da API (a sessão para em `budget_reached`). Sugestão: 50 centavos de dólar com Haiku, 2 dólares com Sonnet, 5 dólares para "rode a pasta".
- **Por agente e por mês:** a Edge Function soma `custo_centavos`; passou do teto, recusa e cria tarefa para o Gabriel.
- **Por organização:** limite de gasto da conta na Anthropic, definido pelo Gabriel.
- **Crédito acabou:** `estado = 'sem_credito'`, nada criado no Mapa, aviso ao Gabriel. Botões manuais e Colar publicações continuam funcionando.

## Custo estimado mensal com os 10 no Mapa

Preços de lista a confirmar na tabela da Anthropic no dia da contratação; aqui uso valores de referência (Haiku ≈ US$ 1 por milhão de tokens de entrada e US$ 5 de saída; Sonnet ≈ US$ 3 e US$ 15) mais US$ 0,08 por hora de sessão.

| Agente | Modelo | Execuções/mês | Tokens por execução (entrada / saída) | Custo/mês (US$) |
|---|---|---|---|---|
| Vera | Sonnet | 50 | 40 mil / 3 mil | 8 |
| Análise | Sonnet | 15 | 300 mil / 15 mil | 17 |
| Auditor | Sonnet | 15 | 200 mil / 8 mil | 11 |
| Negócios | Sonnet | 6 | 60 mil / 6 mil | 2 |
| Atendimento | Haiku | 60 | 15 mil / 1 mil | 1 |
| Contratos e Financeiro | Haiku | 40 | 20 mil / 3 mil | 1,5 |
| Prazos | Haiku | 40 | 10 mil / 1 mil | 0,6 |
| Produção | Sonnet | 20 | 250 mil / 20 mil | 21 |
| Cobrança | Sonnet | 40 | 60 mil / 6 mil | 11 |
| Manual | Haiku | 50 | 10 mil / 1 mil | 0,8 |
| Tempo de sessão | | ≈ 100 horas | | 8 |
| **Total** | | | | **≈ 80 a 100 por mês** (cerca de R$ 450 a 600) |

Com cache de prompt nos agentes que repetem o mesmo contexto (Auditor, Produção) o total cai. Teto inicial sugerido: US$ 150 por mês na organização.

## Como o Gabriel acompanha

- Tela Equipe: embaixo de cada agente, últimas execuções, quem pediu, caso, custo do mês, botão "ver lote" com "desfazer", interruptor ligar e desligar.
- Painel e dados › Histórico: "Agente de Prazos criou prazo X no caso Y (pedido por Alan)".
- Agendamentos (`/v1/deployments`, cron com fuso `America/Sao_Paulo`) só para rotinas fixas; o resto por gatilho.

## O que precisa existir antes do primeiro agente automático

1. S1 corrigida (sala). 2. S2: responsável jurídico, "em conjunto", campo `caso` no prazo. 3. Registro por agente no `mapa_aplicar`. 4. S3 (papel grupo) se o agente for do Evaldo. 5. Chave em Secrets e Edge Function com teto, criadas pelo Gabriel. 6. Teste com dados fictícios (ver `PILOTO.md`).
