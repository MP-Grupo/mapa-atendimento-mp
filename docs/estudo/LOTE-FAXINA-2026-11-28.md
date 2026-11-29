# Lote da faxina de 28/11/2026

**Gravado em 28/11 às 22:33, com "aprovado, lança" do Gabriel:** seção 1 (8 tarefas concluídas, rev 950, cópia "antes do Claude limpar") e seção 3 (tarefa do Evaldo `64611d9`, lote `cl261128223357`, rev 951, cópia "antes do Claude cl261128223357"). Base da contagem: cópia das 22:29. Seções 2 (prazos, o Gabriel faz pela tela) e 4 (14 da Ellen) ficaram para depois.

Decisões do Gabriel em 28/11: aprovada a faixa **1 (configuração e sistema)** e a **baixa em lote dos 7 prazos VENCIDO** (todos já protocolados; o nº do evento o Alan confirma depois). As 14 da Ellen ficam para ele ver a lista antes. A cobrança que prescreve em 06/12 vai para o Evaldo com tarefa pronta.

Tudo abaixo foi **simulado** (`p_simular = true`) contra o banco real em 28/11 às 22h: a simulação lê, confere os ids e não grava. A gravação só acontece com "aprovado, lança".

## 1. Faixa 1 · concluir no Mapa (8 tarefas)

Simulação `mapa_limpar` (op `concluir_tarefa`) passou nas 8. Ficam marcadas como concluídas pelo Gabriel, com a nota "(Claude) …" na observação e uma linha no log.

| id | Tarefa (começo) | Nota que fica |
|---|---|---|
| e212aa8 | Pacote 29 · conferir cobrança do protocolo | faxina de 28/11: protocolo publicado e em uso |
| d37c991 | Varredura da conta Google | arquivada: agentes rodam no Mapa, não no Google |
| 8cd6931 | Limpeza de arquivos (pasta de análise) | arquivada: vira tarefa da Ellen com a pasta padrão |
| 2611f16 | Fundo Petróleo só na minha tela | faxina de 28/11: Folha publicada (Pacotes 31 a 34) |
| 80d7d94 | IA da Ellen · passo 1 (Gem) | arquivada: substituída pelo Agente Manual no Mapa |
| ed4ae98 | "Minha tela" (Meu hoje, Retomar, Equipe, Fechar o dia) | faxina de 28/11: Hoje publicada; Equipe vira ficha própria |
| 43df791 | IA dentro do Mapa (porta única no Supabase) | arquivada: está no desenho via API (docs/agentes) |
| 88cd2cc | 1ª coisa do dia: contas do Google | arquivada: idem varredura Google |

Fora do lote, da mesma faixa: **7dfbbf9** (Otimizar Vera 9955) fica aberta com nova data 05/12 (troca de data é na tela, não tem função no banco); **3d0c885** (Pedidos da Ellen: aprovar a ordem) é decisão do Gabriel, 1 minuto. A tarefa "Entrada automática de atendimentos" já não está aberta.

Chamada pronta (o Gabriel roda ou aprova; muda só `true` para `false`):

```sql
select public.mapa_limpar('[
{"op":"concluir_tarefa","id":"e212aa8","obs":"faxina de 28/11: protocolo publicado e em uso"},
{"op":"concluir_tarefa","id":"d37c991","obs":"arquivada na faxina de 28/11: agentes rodam no Mapa, nao no Google"},
{"op":"concluir_tarefa","id":"8cd6931","obs":"arquivada na faxina de 28/11: vira tarefa da Ellen com a pasta padrao"},
{"op":"concluir_tarefa","id":"2611f16","obs":"faxina de 28/11: Folha publicada (Pacotes 31 a 34)"},
{"op":"concluir_tarefa","id":"80d7d94","obs":"arquivada na faxina de 28/11: substituida pelo Agente Manual no Mapa"},
{"op":"concluir_tarefa","id":"ed4ae98","obs":"faxina de 28/11: Hoje publicada; Equipe vira ficha propria"},
{"op":"concluir_tarefa","id":"43df791","obs":"arquivada na faxina de 28/11: esta no desenho via API (docs/agentes)"},
{"op":"concluir_tarefa","id":"88cd2cc","obs":"arquivada na faxina de 28/11: idem varredura Google"}
]'::jsonb, false);
```

Desfazer: a função guarda uma cópia em `copias` ("antes do Claude limpar") antes de gravar; restaurar por Painel e dados › Dados › Cópias automáticas.

## 2. Baixa em lote dos 7 prazos VENCIDO

No banco real hoje são **6 prazos do Protocolo** (P13, P14, P15, P16, P17 e P8) mais **1 audiência de 24/11** (sem código, processo …-68.2026.8.24.0033), todos com `done = false`.

| id | Código | Vencimento | Processo (final) | O que a baixa grava |
|---|---|---|---|---|
| dxi2b46 | P13 | 26/11 | …-20.2026.8.24.0032 | done, protEm 26/11, protEv "a informar" |
| usygtvi | P14 | 26/11 | …-04.2024.8.24.0055 | idem |
| 7q1t728 | P15 | 26/11 | …-48.2026.8.24.0032 | idem |
| kecq06n | P16 | 26/11 | …-27.2024.8.24.0032 | idem |
| 6a7z6r5 | P17 | 26/11 | …-78.2026.8.24.0015 | idem |
| 7ncp2ha | P8 | 27/11 | …-72.2026.8.24.0012 | idem |
| p8ujylb | (audiência) | 24/11 | …-68.2026.8.24.0033 | done (audiência realizada) |

**Não existe função no banco para baixar prazo** (as funções `mapa_*` só criam itens, ajustam caso, concluem tarefa e juntam pessoas). Dois caminhos, o Gabriel escolhe:

- **A. Pela tela (recomendado, sem SQL):** Prazos › Protocolo da semana › semana de 23/11 › em cada card, "Protocolar" e confirmar com o evento em branco (fica "a informar"); o Alan preenche depois pelo "desfazer + Protocolar" com o número. A audiência: Prazos e publicações › marcar cumprida. São 7 cliques.
- **B. Por SQL (um `update` direto em `estado.dados`):** sinal vermelho do CLAUDE.md; só com "aprovado" explícito e cópia antes. O comando seria mostrado inteiro antes de rodar.

## 3. Tarefa pronta para o Evaldo (cobrança que prescreve em 06/12)

Cobrança `e1pxbxg` · credor F. T. L. (frigorífico) × devedora S. S. (A. E.) · vencimento 06/12/2023 · prescrição calculada 06/12/2026 · etapa entrada · sem título e sem valor na ficha · responsável atual Ellen.

Simulação `mapa_lancar` passou (tipo tarefa, resp Evaldo, data 01/12/2026, visível para sócios). Chamada pronta:

```sql
select public.mapa_lancar('[{"tipo":"tarefa","resp":"Evaldo","data":"2026-12-01","ve":"socios",
"txt":"URGENTE · Cobrança F. T. L. × S. S.: a duplicata venceu em 06/12/2023 e a prescrição executiva cai em 06/12/2026. Até 04/12: (1) pegar com o credor o título original (duplicata aceita? protestada? comprovante de entrega?); (2) completar a ficha em Cobranças › F. T. L. (título, valor, devedor qualificado); (3) decidir: protesto + execução se o título estiver vivo, ou já preparar monitória/JEC. Sem contato com o devedor antes de conferir o título. Dúvida: falar com o Gabriel.",
"obs":"Rascunho da faxina de 28/11. Responsável desta semana: Evaldo (decisão do Gabriel)."}]'::jsonb, false);
```

Depois de lançada: trocar o `resp` da cobrança `e1pxbxg` para Evaldo na própria ficha (Cobranças › F. T. L. › responsável). A Ellen continua de apoio nos documentos.

## 4. As 14 que iriam para a Ellen (só mostrar; nada muda até o ok)

Trocar o responsável de tarefa não tem função no banco; se o Gabriel aprovar, a troca é pela tela (abrir a tarefa › Responsável) ou por uma ficha pequena de "delegar em lote".

| id | Tarefa (resumo, só iniciais) | Nova data sugerida |
|---|---|---|
| uu8ms90 | Pedir documentação (X. F.) | 02/12 |
| b26b278 | W. G.: pedir procuração, hipossuficiência, holerite e gastos | 02/12 |
| 3ba2cd8 | L.: pedir CTPS digital, documentos, comprovante e assinaturas | 02/12 |
| 0898728 | M. O. (SPE): enviar contrato corrigido à contabilidade | 02/12 |
| 334aaca | M. O. (SPE): aguardar a contabilidade subir o contrato e confirmar DBE | 05/12 |
| 23792e9 | M. O. (SPE): pedir à contabilidade os ajustes do conselho e capa | 05/12 |
| f2a0405 | M. O. (SPE): perguntar se houve retorno da Caixa | 02/12 |
| 0392a18 | M. O. (SPE): assinatura nova no assinador depois da versão nova | quando subir |
| 6ff7639 | D. C.: cobrar os dados bancários e repassar à advogada correspondente | 02/12 |
| ff6ceee | L. S.: confirmar se segue com o inventário e se pagou o boleto | 02/12 |
| e16f9ca | F. S.: confirmar recebimento e preparar o repasse (Gabriel aprova o valor) | 03/12 |
| ea5d9b0 | R. M.: confirmar o nome do segundo filho com a cliente | 02/12 |
| 1d8b49a | F. P.: cobrar o áudio da empresa e passar ao Alan | 02/12 |
| 7da8850 | M. I.: perguntar se a CASAN respondeu | 02/12 |

## 5. Ordem de execução quando vier o ok

1. Cópia (.json) em `Dropbox/backup/Mapa/`.
2. Faixa 1: `mapa_limpar(..., false)`.
3. Tarefa do Evaldo: `mapa_lancar(..., false)`.
4. Baixa dos 7 prazos pela tela (caminho A) ou SQL aprovado (caminho B).
5. Conferir no Mapa: 8 tarefas concluídas, 1 tarefa nova do Evaldo, 7 prazos cumpridos; contagem das seções igual (nada removido).
