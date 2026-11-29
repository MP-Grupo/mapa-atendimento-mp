# Cobranças paradas: diagnóstico e plano para ligar a régua

Levantado em 28/11/2026 na cópia dos dados de 28/11 01:51. Sem valores nem CPF. Credores e devedores só com iniciais.

## 1. O retrato

| Número | Fato |
|---|---|
| 81 | cobranças cadastradas; 80 na etapa "entrada" (C0), 1 em "kit" |
| 4 dias | de cadastro: 06/11 (6), 09/11 (33), 23/11 (32), 24/11 (10). Foi carga, não operação |
| 80 | no nome da Ellen (quem cadastrou); 1 no nome do Evaldo |
| 74 / 7 | via extrajudicial / judicial |
| 0 | réguas iniciadas; 0 com pasta ligada; 0 com valor preenchido |
| 42 | com data de vencimento e prescrição calculada; 39 sem vencimento (não dá para medir risco) |
| 3 | excluídas |

**Por que 80 estão na entrada:** foram cadastradas em lote só com credor e devedor ("Completar a ficha do crédito" é a próxima ação em 70 delas) e ninguém é dono da operação: a Ellen cadastrou, mas a cobrança é do Grupo (Evaldo), e o Evaldo quase não entra no Mapa (4 ações no mês). Sem dono, sem ficha completa e sem valor, a régua não tem como começar.

## 2. Por credor

| Credor (iniciais) | Fichas | Situação |
|---|---|---|
| A. P. I. L. (autopeças) | 19 | nenhuma com vencimento; tudo em C0 |
| E. L. | 13 | 11 com vencimento 2023 e 2024 (prescrição marcada 2028 e 2029: título de 5 anos) |
| E. P. C. C. V. L. (embutidos) | 10 | cheques de 2023 a 2025; 9 com prescrição **já passada** pelo cálculo do Mapa; próxima ação anotada "kit locupletamento no JEC" |
| C. V. | 6 | judiciais, cadastradas pelo Claude; 2 "confirmar título" |
| L. | 6 | cheques sem data |
| F. T. L. (frigorífico) | 5 | 1 em kit; 1 duplicata prescreve em **06/12/2026** |
| S. C. B. L. | 5 | vencimentos 2024 e 2025, prescrição 2029 e 2030 |
| A. C. E. M. E. L. | 4 | serviços, sem data |
| A. D. L. | 4 | 2 com prescrição passada (cheques de 2025) |
| J. W. G. (2), S. (2), L. Z. (2), U. P. M. L. (1), D. (1), M. L. (1) | 9 | L. Z.: prescrição passada; U. P. M. L. é o caso JEC já protocolado |

## 3. Perto de prescrever ou já prescrito (pelo cálculo do Mapa)

| Situação | Quantas | O que fazer |
|---|---|---|
| **Prescrição já passada** (cheques e promissórias de 2022 a 2025) | 16 | Não é fim: cabe locupletamento (2 anos do fim do prazo executivo) ou monitória e cobrança (5 anos). O Agente de Cobrança refaz a linha do tempo de cada uma (regra C2 da skill) e marca o que ainda dá |
| **Prescreve em até 12 meses** | 5 | F. T. L. × S. S. (06/12/2026, **8 dias**), F. T. L. × E. F. S. S. (05/2027, já em kit), A. P. × A. T. (07/2027), S. × M. A. D. (08 e 09/2027) |
| Prescrição em 2028 ou depois | 21 | régua normal |
| Sem vencimento | 39 | completar a ficha antes de qualquer coisa |

Atenção: o campo `prescricao` do Mapa é um cálculo automático pelo tipo do título; a data-limite real depende de protesto, pagamento parcial e do título em mãos. Cada uma precisa da conferência C2.

## 4. Plano para ligar a régua

| Passo | Quem | Quando | O que |
|---|---|---|---|
| 1 | Gabriel | agora | Decidir o responsável: passar as 80 para o Evaldo (campo `resp`), mantendo a Ellen como apoio de documentos. Sem código: o Evaldo ou o Gabriel trocam na ficha; em lote vira ficha pequena |
| 2 | Evaldo + Agente de Cobrança | semana 1 | Urgente: F. T. L. × S. S. (prescreve 06/12): conferir título e protestar ou ajuizar. Depois as 4 seguintes |
| 3 | Evaldo + Ellen | semanas 1 e 2 | Completar a ficha do crédito (C0) por credor, começando por A. P. (19) e E. L. (13): título, vencimento, valor, devedor qualificado, pasta |
| 4 | Agente de Cobrança | ao completar cada ficha | C2: linha do tempo de prescrição e via; marcar "régua", "kit judicial" ou "encerrar" |
| 5 | Evaldo | semana 2 | Ligar a régua D0 nas com título vivo e devedor localizado: botão "iniciar régua" (`regua.inicio`), mensagens prontas D0, D+3, D+7, D+15, D+30 |
| 6 | Alan | conforme kits | Revisar kits (modelo Simetti ou JEC) das já prescritas que ainda admitem monitória ou locupletamento |
| 7 | Gabriel | fim do mês | Relatório ao credor por grupo (A. P., E. L., E. P.) com o que foi cobrado, acordos e o que vai a juízo |

**O que falta no Mapa para isso:** botão "iniciar régua" visível na ficha (a régua existe no código, mas não tem disparo claro), campo de pasta do credor ligado (`9 - COBRANÇAS`), troca de responsável em lote, e o papel "grupo" para o Evaldo entrar vendo só cobranças (S3). Até lá, o Evaldo entra como sócio e vê mais do que deveria.
