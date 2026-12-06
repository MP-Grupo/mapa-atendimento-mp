# O que ainda falta no Mapa · lista única (06/12/2026, 19h40)

Levantado lendo o `ESTADO.md`, as Fichas 33 a 39, as duas revisões (telas 01/12 e Tarefas 06/12) e o próprio `index.html`.
**Nada foi mexido para montar esta lista.** O Pacote R está sendo escrito agora por outra sessão; este documento não toca nele.

No ar hoje: Pacotes **A a M** (17h52) e **N0** (18h51).

---

## A · Pronto e esperando só o "publica"

| | O quê | Onde está | Observação |
|---|---|---|---|
| A1 | ~~Pacotes N, O, P, Q e R~~ | **publicados às 19h29** (merge `87699ce`) | Saiu do ar da lista: já está no site. |
| A2 | **Pacotes 81 a 93** — 13 pacotes da Rodada E, Prioridade B | 13 ramos de teste, prontos desde **30/11** | **Nunca publicados.** Fechar o dia da Ellen, documentos por cliente, clientes sumidos, triagem no caso, lembrete de avisar o cliente, sequências por etapa, passagem ao jurídico, status ao cliente, conferência das 17h, encerramento do caso, contatos da cobrança, informação fixada, Central/Painel da Ellen. |

**Alerta do A2:** esses 13 ramos saíram do `main` de 30/11. De lá para cá o `index.html` cresceu uns 1.500 linhas (Rodadas F, G e os Pacotes M a R). Eles **não** entram com um merge simples: precisam de um ensaio de união e de um teste novo, pacote por pacote. É o maior item parado que existe hoje.

---

## B · Coisas que só dá para conferir no site, com dados de verdade

A cópia de estudo não tem esses dados, então ficaram **construídos mas não vistos funcionando**.

| | O quê | Por que não deu para ver |
|---|---|---|
| B1 | **Blocos 1, 2 e 3 da Hoje do Evaldo** (contatos de hoje, vão subir, acordos a confirmar) | Na cópia nenhuma cobrança está na etapa "Régua" com data de início, e nenhuma tem acordo com parcelas. Vieram vazios. |
| B2 | **Selo "a conferir" + botão Conferi** na Análise e na Minuta do agente | Nenhum caso da cópia tem análise do agente nem link de minuta. |
| B3 | **Sala de reunião** e **Meu financeiro** | Só abrem com login. A versão de teste com banco (porta 5507, não grava) está parada no dia 01/12 e nunca foi aberta com a sua senha. |

---

## C · Consertos pequenos

**Correção da primeira versão desta lista (19h45):** eu tinha marcado quatro consertos olhando o HTML de base.
Fui conferir na tela e **três já estavam feitos** por pacotes mais novos, que corrigem depois, por cima.
A lista certa é esta:

| | O quê | Situação conferida na tela |
|---|---|---|
| ~~C1~~ | Botão "Trazer da Plataforma antiga" | **Já resolvido** pelo Pacote M (`pMArrumar`): o botão é retirado da tela. Não aparece. |
| ~~C2~~ | Filtro "Área" aparecendo sem necessidade | **Já resolvido** pelo Pacote M: o filtro só some quando nenhuma tarefa tem área. Hoje 17 tarefas têm área, então ele aparece — e está certo assim. |
| **C3** | **Coluna "Em andamento" do Quadro de Tarefas**: tem **1 cartão** entre 233. | **Em aberto, e é decisão sua:** se tirar a coluna, ninguém mais arrasta uma tarefa para "em andamento" (o campo continua no banco e na janela). Se deixar, fica uma coluna quase vazia ocupando um terço da tela. |
| ~~C4~~ | Nomes completos de partes nos cartões do Protocolo | **Já resolvido** pelo Pacote 40: os cartões mostram "Alceu R. x Marcio D. D.", primeiro nome e iniciais. A pendência do ESTADO é de 28/11, antes desse pacote. |
| **C5** | Um caso do Jurídico tem **nome de pessoa no campo "área"**. | Em aberto; é uma correção sua, à mão, na ficha do caso. |

## D · Decisões suas que estão segurando trabalho pronto ou quase

| | A decisão | O que ela destrava |
|---|---|---|
| D1 | **Régua de cobrança**: hoje o Mapa avisa no dia 30 e sobe no 45; a régua que você descreveu sobe no dia 30. Validar com o Evaldo. | A Hoje do Evaldo sai de "régua a validar" e passa a valer. |
| D2 | **Aprovar `SEQUENCIAS-PROPOSTA.md`** (sequências por etapa). | Destrava o Pacote 86. |
| D3 | **Textos que faltam**: as 3 mensagens de cliente sumido, os colchetes e as 8 mensagens do Pacote 78. | Destrava partes do 78 e do 83. |
| D4 | **As 5 decisões da fase 3** (WhatsApp 5629, Vera no 5629, agente de documentos, agente de prazos/DJEN, palavra-chave antigolpe). | Tira a fase 3 do papel. |
| D5 | **Modelo do "breve relatório" (5 partes)** e as **7 perguntas da Cobrança** (alçada, conflito, quem envia, D+30, valor mínimo, prestação de contas, as 80 cobranças Ellen → Evaldo). | Fecha os POPs de Cobrança e Repasse. |
| D6 | **Um .xls real do eproc** para conferir os nomes das colunas. | Pacote 75 (importação de prazos). |
| D7 | **Reorganização do menu** (34 telas → 10) — aprovar item por item. Fluxos e Painel e dados não saem. | Limpeza grande do menu. |
| D8 | **Repositório privado** no GitHub (plano Team, US$ 4/mês). | Hoje o código está público. |
| D9 | **Versão para celular**: planejada, ainda sem ficha. Os três consertos do Pacote L e o do Pacote P resolveram o pior, mas não é uma versão pensada para o telefone. | Ficha própria. |

---

## E · Coisas suas dentro do Mapa (anotadas em 28/11, podem já estar feitas)

Marcar a audiência de 24/11 como cumprida · trocar o responsável da cobrança F. T. L. × S. S. para o Evaldo · decidir as 14 tarefas da Ellen (`LOTE-FAXINA-2026-11-28.md`) · testar o Transcritor modo pasta · testar o DJEN no navegador · agendar "Vera · Casos parados" na segunda às 7h.

---

## O que eu faria, nesta ordem

1. **Não há Pacote S que valha a pena hoje.** Dos consertos pequenos sobrou só o C3, e C3 é uma escolha sua, não um defeito.
2. **Logo depois:** você abre a 5507 com a sua senha e a gente fecha B1, B2 e B3 de uma vez, com dados reais. É o que mais rende por minuto seu.
3. **Decisão de fôlego:** o que fazer com os **Pacotes 81 a 93** (A2). São 13 coisas prontas paradas há uma semana. Ou a gente reaproveita ramo por ramo sobre o `main` de hoje, ou escolhe os 4 ou 5 que mais ajudam e deixa o resto.
4. **Quando sobrar tempo seu:** o bloco D, que é só decisão e destrava muita coisa já construída.
