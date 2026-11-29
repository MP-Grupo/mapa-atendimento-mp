# Ficha 09 · Decisões de hoje na Hoje + faxina guiada das atrasadas (Pacote 36)

**Data:** 28/11/2026 (noite) · **Pedida por:** Gabriel (ficha 2 da `ORDEM-DAS-FICHAS.md`) · **Situação:** publicada em 28/11/2026, 23h40 (merge `e6d8a29` no `main`), com cópia das 23:34 e contagem igual antes e depois (rev 959). Desfazer: `git revert -m 1 e6d8a29`.

## 1. O que entra (só na Hoje do Gabriel)

| Onde | O quê | Como funciona |
|---|---|---|
| Durante o dia, primeiro cartão da coluna da esquerda | **Decisões de hoje** | Lê os itens D# pendentes da tabela `fechamento_itens` (tipo `decisao`, dono Gabriel, status `pendente`). Cada item tem **Decidir** (Sim, Não, ou uma frase), **Delegar** (Alan, Ellen ou Evaldo; cria uma tarefa para o próximo dia útil) e **Nova data** (some até o dia escolhido). Link para o caso quando o `caso_id` existe no Mapa. Botão ↻ relê o fechamento. |
| Durante o dia, logo abaixo da Caixa rápida | **Faxina das atrasadas** | As tarefas vencidas do Gabriel, **agrupadas por caso** (ou pela pessoa, ou "Sem caso ligado"), maiores grupos primeiro. Em cada tarefa: **Feito**, **Nova data**, **Delegar** (o Encaminhar que já existe) e **Arquivar**. Em cada grupo: abrir o caso, "Nova data p/ todas" e "Arquivar todas" (pede confirmação). No fim, o grupo **Sem data** (inclui as "para triar") para datar, delegar ou arquivar. Cabeçalho mostra "N atrasadas em M grupos · X sem data · Y resolvidas hoje". |
| Começar o dia, passo 5 | uma linha a mais | "Também esperando você: N decisões do fechamento · faxina: N atrasadas em M grupos" com atalhos para os dois blocos. |

Na cópia de 28/11 22:57: 42 atrasadas em 30 grupos (SPE do loteamento com 5, três grupos com 2, o resto com 1) e 7 sem data (todas "para triar").

## 2. O que grava e onde

| Ação | Grava em | Detalhe |
|---|---|---|
| Decidir (Sim / Não / frase) | `fechamento_itens` (a mesma linha) | `status` = `aprovado` (Sim), `recusado` (Não) ou `decidido` (frase); `obs` ganha "Gabriel (Mapa, DD/MM HH:MM): sim: frase"; `decidido_por`, `decidido_em`. Uma linha no `log` do Mapa. |
| Delegar | `fechamento_itens` + `tarefas[]` | `status` = `delegado`, `novo_dono`, `obs`; tarefa nova para a pessoa (texto "[D#] …", data = próximo dia útil, `origem` = `decisao`, ligada ao caso quando houver). |
| Nova data (decisão) | `prefs["Gabriel"].dec` + `obs` | O item some da Hoje até a data; a linha continua `pendente` e a `obs` registra "nova data DD/MM". |
| Feito / Delegar (tarefa) | `tarefas[]` | As funções que já existem na Caixa rápida (`cxFeito`, `cxFwEnviar`). |
| Nova data (tarefa ou grupo) | `tarefas[]` | `dataComp` (ou `data`, como o Adiar já faz). |
| Arquivar (tarefa ou grupo) | `tarefas[]` | `arq = true`, `arqEm`, `arqBy` (campos que o Painel de gestão › Arquivadas já usa) e `arqNota` = "arquivada na faxina de DD/MM". Desfazer logo depois ou restaurar em Arquivadas. |

Nenhuma seção nova no documento `estado.dados`. Campos novos só dentro de `tarefas[]` (`arqNota`, `origem: "decisao"`) e `prefs["Gabriel"].dec`. Contagem igual antes e depois: o pacote não grava nada sozinho.

A leitura e a gravação em `fechamento_itens` usam a sessão da pessoa logada; as permissões do banco (RLS) já deixam `master` e `socio` ler e atualizar (`fechamento_itens_ler`, `fechamento_itens_decidir`, conferido só leitura em 28/11). Sem conexão, a Hoje avisa "Não consegui gravar a decisão" e nada muda.

## 3. O que ficou de fora (anotado no handoff)

- A rotina do fechamento (Vera, no Claude do Gabriel) hoje conhece só `pendente` e `aprovado`. Precisa aprender `recusado`, `decidido` e `delegado` para fechar o ciclo.
- A "baixa em lote dos 7 prazos vencidos" da ficha original não foi construída: o Gabriel já baixou 6 pela tela em 28/11; falta só a audiência de 24/11.
- Gravação real em `fechamento_itens` não dá para testar na cópia de estudo (sem banco): o primeiro teste é no site, com a primeira decisão do Gabriel.
- Textos das decisões vêm da rotina com nomes completos; a Hoje mostra como veio.

## 4. Como testar

Cópia de estudo (sem banco, sem `localStorage`, decisões de exemplo em `decisoes.json`): entrar como Gabriel, Durante o dia. Testado em 28/11: decidir (Sim com frase), delegar (tarefa criada para seg 30/11), nova data (item some, rodapé "1 adiada"), faxina (nova data, arquivar, delegar para Ellen, arquivar grupo com confirmação), passo 5 da manhã com os atalhos. Sem erro no console.

## 5. Publicar e desfazer

Cópia nova em `Dropbox/backup/Mapa/`, contagem das 51 seções antes e depois, "aprovado, publica"; merge do ramo no `main`. Desfazer: `git revert -m 1` do commit de merge. Aviso para a equipe: nada muda para Ellen, Alan e Evaldo (o pacote só aparece na Hoje do Gabriel).
