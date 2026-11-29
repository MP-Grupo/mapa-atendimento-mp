# Ficha 15 · Bug do fechamento: o banco recusa "decidido" e "delegado" (item 0 da rodada de 29/11/2026)

**Faixa vermelha** (SQL direto no banco). **Situação: aplicada em 29/11/2026 às 15h00, com o "aprovado" do Gabriel.** Regra conferida no banco (sete valores), nenhuma linha alterada; simulação sem gravar passou (`decidido` e `delegado` aceitos, desfeitos com rollback; 45 pendentes e 3 aprovados como antes). **Teste real feito às 15h13:** o Gabriel decidiu a D9 (dia 26/11) na Hoje oficial com "Decidir com frase"; no banco a linha ficou `status = decidido`, `decidido_por = Gabriel`, `obs = "Gabriel (Mapa, 29/11 15:13): decidido: feito"`, `aplicado_em` vazio (a rotina da Vera aplica na segunda, 30/11, 18h47). **Ficha concluída.**

## O problema, confirmado no código e no banco (29/11, só leitura)

- Tabela `fechamento_itens`, regra `fechamento_itens_status_check`: aceita só `pendente`, `aprovado`, `recusado`, `adiado`, `mudar_dono`.
- O Pacote 36 (Decisões de hoje) grava `status = "decidido"` em "Decidir com frase" (e em Sim/Não grava `aprovado`/`recusado`, que passam) e `status = "delegado"` em "Delegar". O banco recusa as duas (erro de regra), e a tela mostra "Não consegui gravar a decisão. Tente de novo."
- O Pacote 53 (em teste) também grava `decidido` quando o Gabriel clica numa opção do agente. Por isso esta correção é pré-requisito das Fichas 16 e do ciclo agente ↔ Gabriel.
- Hoje no banco: 45 linhas `pendente` e 2 `aprovado`; nenhuma `decidido` ou `delegado` (as tentativas falharam).
- A rotina da Vera já lê `decidido` e `delegado` (`docs/agentes/vera.md`, "Status das decisões D#", ajustada pelo Gabriel em 29/11).

## SQL que corrige (rodar só com "aprovado")

```sql
begin;
alter table public.fechamento_itens drop constraint fechamento_itens_status_check;
alter table public.fechamento_itens add constraint fechamento_itens_status_check
  check (status = any (array['pendente','aprovado','recusado','adiado','mudar_dono','decidido','delegado']));
commit;
```

Só amplia a lista de valores aceitos. Não mexe em linha nenhuma, nem em permissão (RLS), nem em outra tabela. Leva menos de 1 segundo.

## Desfazer (volta à regra de antes)

```sql
begin;
alter table public.fechamento_itens drop constraint fechamento_itens_status_check;
alter table public.fechamento_itens add constraint fechamento_itens_status_check
  check (status = any (array['pendente','aprovado','recusado','adiado','mudar_dono']));
commit;
```

Só passa se nenhuma linha estiver com `decidido` ou `delegado`. Se houver, antes (também com "aprovado"): `update public.fechamento_itens set status = 'pendente' where status in ('decidido','delegado');`

## Teste depois do "aprovado"

1. Simulação sem gravar: `begin; update public.fechamento_itens set status = 'decidido' where id = <uma D# pendente>; rollback;` tem de passar sem erro.
2. Decisão real: o Gabriel clica em **Decidir** numa D# da Hoje e escreve a frase; eu confiro no banco `select id, codigo, status, obs, decidido_em from public.fechamento_itens where status in ('decidido','delegado')`.
3. Rotina do fechamento: a consulta da Vera (`status in ('aprovado','recusado','decidido','delegado') and aplicado_em is null`) passa a devolver a linha; o Gabriel confirma na rotina dele que o diário lê os dois valores.

## Formato combinado com o agente (DESAFOGA / RETOMA), sem mudança no banco

O campo `acao` é `jsonb`; não precisa de SQL. O agente grava, no item `tipo = decisao`, `dono = Gabriel`, `caso_id` preenchido:

```json
{"link": "Dropbox /2 - EM ANDAMENTO/Fulano/01 PARA PROTOCOLO", "resumo": "3 linhas do que achou e o que propõe",
 "opcoes": [{"id": "a", "txt": "Protocolar quando os documentos chegarem"}, {"id": "b", "txt": "Tentar mais uma proposta antes"}]}
```

- `link`: de preferência a **pasta** do caso (o Mapa usa `casos[].pastaUrl` como link principal e o arquivo só como secundário, porque pasta renomeada quebra o link do arquivo).
- `opcoes`: viram botões em Decisões de hoje (Pacote 53), com um campo curto "obs". A resposta do Gabriel fica na mesma linha: `status = decidido`, `obs = "... opção a: <texto> · obs: <o que ele escreveu>"`, `decidido_por`, `decidido_em`.
- Retomada: o agente lê primeiro os itens do caso com `status = decidido` e `obs`, e segue sem perguntar de novo.
- Casos que só existem no WhatsApp ficam fora (regra da Ellen: grupo novo = cartão no mesmo dia).
