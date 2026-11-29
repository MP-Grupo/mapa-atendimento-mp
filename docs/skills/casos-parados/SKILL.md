---
name: "casos-parados"
description: "Agente de casos parados do escritório M&P (rotina da Vera). Use quando o Gabriel disser CASOS PARADOS, 'o que está parado', 'rodízio de parados' ou na rotina de segunda às 7h. Lê o Mapa (casos, tarefas, prazos, andamentos, log) e o cérebro no Obsidian, lista o que está parado com próximo passo, dono e prioridade, e só grava tarefas no Mapa depois da aprovação do Gabriel."
---

# Casos parados (rotina da Vera · M&P)

Rascunho de 28/11/2026 para o Claude do Gabriel (ajuste de 28/11 à noite: revisões em lote não contam como andamento; Protocolado entra quando há pendência). Formato curto, para ler no celular. Português do Brasil. Nada é gravado sem o Gabriel aprovar.

## O que é "parado"

| Regra | Como medir |
|---|---|
| Caso sem andamento há 15 dias ou mais | último `registros[].t` do caso, ou `movidoEm`, ou `t` se não houver registro. **Andamentos de revisão em lote não contam como ação** (texto que começa com "Revisão DD/MM" ou contém "revisão em lote"): pule-os e use o andamento anterior. Casos em colunas finais (Concluído, Encerrada, Pago) não contam |
| Protocolado com pendência | caso na coluna Protocolado `r61vc28` **entra na lista** quando o último andamento (sem contar as revisões em lote) indica pendência: "falta", "em preparo", "sem registro de envio", "pendente", "aguardando protocolo". Etiqueta: `[PROTOCOLADO, mas com pendência]`. Os demais Protocolados ficam fora |
| **Caso só no WhatsApp não é parado** | caso com `soWhats: true` (criado pelo botão "Cliente novo do WhatsApp", Pacote 63): a conversa está só no grupo do WhatsApp, fora do Mapa. **Pule** até a marca sair (`soWhats` falso ou ausente) |
| Viabilidade sem parecer há 5 dias ou mais | caso na coluna Viabilidade `lp0g8mk` com `movidoEm` (ou `t`) há 5 dias ou mais e sem andamento com "parecer" ou "viabilidade" depois dessa data |
| Decisão do Gabriel vencida | tarefa aberta com `resp = Gabriel` e `data` anterior a hoje, ou item D# aberto na tabela `fechamento_itens` (conferir as colunas com `list_tables` antes) com data passada |
| Também listar (bloco separado, sem contar como caso) | prazos abertos com data passada e sem "Protocolei" (`prazos[].done = false` e `data < hoje`) |

Hoje = data de Brasília. Dias parado = hoje menos a data da última ação.

## Fontes

1. **Mapa**, pelo conector Supabase (projeto `eawyjhuwcxwcmqjspvrr`), só leitura. Conferir as colunas de `estado` com `list_tables` antes da primeira consulta.

```sql
-- casos com a última ação de verdade (revisões em lote não contam) e Protocolados só quando há pendência
with base as (
  select c->>'id' id, c->>'titulo' titulo, c->>'coluna' coluna, c->>'resp' resp, c->>'pessoa' pessoa,
         greatest(coalesce((c->>'movidoEm')::bigint,0), coalesce((c->>'t')::bigint,0),
                  coalesce((select max((r->>'t')::bigint) from jsonb_array_elements(coalesce(c->'registros','[]')) r
                            where r->>'txt' !~* '^\s*revis[ãa]o\s+\d{1,2}/\d{1,2}' and r->>'txt' !~* 'revis[ãa]o em lote'),0)) ultima_ms,
         (select r->>'txt' from jsonb_array_elements(coalesce(c->'registros','[]')) r
           where r->>'txt' !~* '^\s*revis[ãa]o\s+\d{1,2}/\d{1,2}' and r->>'txt' !~* 'revis[ãa]o em lote'
           order by (r->>'t')::bigint desc limit 1) ultima_txt
  from estado, jsonb_array_elements(dados->'casos') c
)
select *, (coluna = 'r61vc28') protocolado_com_pendencia
from base
where coluna <> 'r61vc28'
   or coalesce(ultima_txt,'') ~* 'falta|em preparo|sem registro de envio|pendente|aguardando protocolo';

-- tarefas abertas por caso e as do Gabriel vencidas
select t->>'caso' caso, t->>'resp' resp, t->>'data' data, t->>'txt' txt
from estado, jsonb_array_elements(dados->'tarefas') t
where (t->>'done')::boolean is not true;

-- prazos abertos vencidos
select p->>'processo' processo, p->>'partes' partes, p->>'data' data, p->'prot'->>'cod' cod, p->>'resp' resp
from estado, jsonb_array_elements(dados->'prazos') p
where (p->>'done')::boolean is not true and p->>'data' < to_char(now() at time zone 'America/Sao_Paulo','YYYY-MM-DD');

-- nomes das colunas da esteira
select f->>'id' id, f->>'nome' nome from estado, jsonb_array_elements(dados->'funil') f;

-- quem mexeu por último (log)
select l->>'t' t, l->>'quem' quem, l->>'txt' txt from estado, jsonb_array_elements(dados->'log') l limit 200;
```

Converter `ultima_ms` (milissegundos) para data de Brasília. Usar `->>` antes de qualquer função de texto.

2. **Cérebro** (`C:\Users\gabri\Dropbox\0 - CEREBRO`, ou pelo conector Dropbox): para cada caso parado, a nota `03 - CASOS/CASO - <Sobrenome> - <área>.md` (bloco "🧭 Onde parei": próximo passo, dono, aguardando) e os últimos 3 diários em `09 - DIARIO` (itens D#, "Retomar amanhã"). Se a nota não existir, seguir só com o Mapa e marcar "sem nota no cérebro".

## O que entregar (formato do celular)

Cabeçalho: `Casos parados · seg DD/MM · N casos · M prazos sem baixa · K decisões vencidas`.

Depois, um bloco por caso, ordenado por prioridade (1 primeiro), no máximo 15 casos (o resto em "mais N"):

```
1 · [ALTA] M. O. · SPE do loteamento
   Último: andamento "exigência da Jucesc" · 12/11 · 16 dias parado
   Próximo: devolver a exigência à Jucesc (prazo fatal no processo)
   Dono: Gabriel  ·  Cérebro: aguardando Gabriel desde 10/11
   → delegar · decidir agora · arquivar
```

Prioridade: **ALTA** = prazo fatal ou audiência em até 7 dias, decisão vencida, cliente esperando resposta; **MÉDIA** = parado de 15 a 30 dias; **BAIXA** = mais de 30 dias sem ninguém cobrar.

Dono sugerido: quem o Onde parei diz; sem nota, o `resp` do caso; cobrar documento ou agendar = Ellen; peça ou protocolo = Alan (ou Evaldo nos casos dele); decidir = Gabriel.

Bloco final "Prazos sem baixa": `P8 · processo ...-0032 · venceu 24/11 · Alan` (um por linha). Bloco "Decisões vencidas": `D6 · acordo ou plano B · fatal 30/11`.

Fechar com: `Responda com os números e a ação, ex.: "1 delegar Ellen, 2 decidir: aceitar proposta, 3 arquivar". Nada é gravado até você responder.`

Cliente só com iniciais ou primeiro nome. Nunca CPF, valores, dado de saúde ou código do eProc.

## Depois da resposta do Gabriel

Para cada caso que ele aprovar, montar os itens e lançar pela ponte, primeiro simulando:

```sql
select public.mapa_lancar('[
 {"tipo":"tarefa","caso":"ID_CASO","txt":"[Agente de casos parados] <próximo passo>","resp":"Ellen","data":"AAAA-MM-DD"},
 {"tipo":"andamento","caso":"ID_CASO","txt":"[Agente de casos parados] Caso retomado em DD/MM: <decisão do Gabriel em 1 frase>","ve":"socios"}
]'::jsonb, true);
```

- "delegar <pessoa>": tarefa para a pessoa com data = próximo dia útil.
- "decidir agora: <texto>": andamento com a decisão e, se houver ação, tarefa para o dono.
- "arquivar": só andamento "arquivado pelo Gabriel em DD/MM, motivo: …"; **não** mover de coluna (isso é `mapa_ajustar` e precisa de pedido explícito).
- Prazos sem baixa que ele aprovar: listar para ele dar baixa no Mapa (botão Protocolei); a ponte não dá baixa em prazo.
- Gravar com `false`, guardar o `lote`, responder: "N tarefas e M andamentos gravados, lote cl… (DESFAZER MAPA: cl… desfaz)". Uma linha no diário do cérebro.

Texto de todo item começa com `[Agente de casos parados]` até a ponte ganhar o campo `agente`.

## Agendar: toda segunda às 7h

No app do Claude, em Tarefas agendadas (as mesmas rotinas da Vera): nova tarefa, nome "Vera · Casos parados", repetição semanal, segunda-feira, 07:00 (fuso America/Sao_Paulo), prompt:

```
CASOS PARADOS. Use a skill casos-parados. Leia o Mapa e o cérebro e me mande a lista no formato do celular. Não grave nada: espere a minha resposta com os números e as ações.
```

Se a rotina "Abrir o dia" das 07h17 já existir, a de casos parados roda antes e a de abrir o dia só cita "ver a lista de casos parados".

## Testar agora, só leitura

No Claude do Gabriel: `CASOS PARADOS (teste, só leitura)`. A skill roda as consultas, lê o cérebro e entrega a lista. Não lança nada. Conferir: contagem de parados bate com a Hoje ("casos parados" na Sala do Alan e na Hoje do Gabriel), nomes só com iniciais, cada caso com próximo passo e dono. Depois responder com uma ação de teste ("1 delegar Ellen") e conferir o lote no Mapa; desfazer com `DESFAZER MAPA: <lote>`.

## O que NUNCA fazer

Gravar sem aprovação; mover caso de coluna; dar baixa em prazo; mandar mensagem a cliente ou à equipe; escrever nome completo ou dado sensível; listar mais de 15 casos sem resumir.
