# Ficha 40 · Pacote R · Arrumar o código da tela Tarefas (06/12/2026)

**Pedida por:** Gabriel, 06/12/2026 ("aprovado"), item 6 de `docs/estudo/PROXIMOS-AJUSTES-TAREFAS-06-12.md`, com ficha própria (regra do CLAUDE.md para reestruturação). Não divide o `index.html`, não troca tecnologia e não acrescenta dependência nem etapa de build.

**Situação:** em teste no ramo `pacote-o-tarefas-janela` (leva N, O, P, Q e R). **Nada publicado. Nada gravado no banco.**

## Problema

A tela Tarefas era montada por **6 camadas** que se embrulhavam umas nas outras, cada uma recortando e colando pedaços do HTML da anterior, e duas delas trocando a lista de tarefas por um tempo (filtros Atrasadas e Só VIP). A janela da tarefa tinha **9 camadas** iguais. Os dois defeitos achados em 06/12 (clique na tarefa travado pela marca do Pacote I; barra do lote dentro do Quadro) vieram desse empilhamento. Havia ainda código da primeira versão que nada mais chamava.

## O que foi feito

| Parte | Antes | Depois |
|---|---|---|
| Tela Tarefas | 6 camadas `viewTarefas2 = function(){ … base() … }` espalhadas em 5 pacotes | Cada camada virou um passo com nome, no mesmo lugar: `tcMiolo` (Por cliente / Quadro / Lista), `p38ComBarra`, `p69ComChip`; o Exportar e os filtros passam por uma função só, `pRTarefas`, que escreve a ordem num lugar só |
| Filtros Atrasadas e Só VIP | duas trocas temporárias de `tfLista` | uma troca só, com a lista de filtros ativos |
| Janela da tarefa | 9 camadas `tfModal2 = function(){ … base() … }` | 8 passos com nome (`cxJanelaDepois`, `tcJanelaDepois`, `p66JanelaDepois`, `pIJanelaDepois`, `pNJanelaDepois`, `pOJanelaDepois`, `pPJanelaDepois`, `pQJanelaDepois`), chamados em ordem pela lista `PR_JANELA_PASSOS`; se um passo falhar, os outros continuam (antes, um erro derrubava os de fora) |
| Código sem uso | Central antiga (`viewCentral`), tela e janela antigas de Tarefas (`viewTarefas`, `tfModal`, `tfLi`, ação `tfEdit`) e as primeiras versões de `tfLista`, `tfLi2`, `tfCard`, substituídas por versões mais novas | retirado (64 linhas); nenhum lugar chamava |
| Conserto junto | Quadro de cada cliente (Por cliente) mostrava só o primeiro dono | mostra as iniciais de todos os donos |

O mapa completo (ordem da tela e da janela) está no comentário do bloco do Pacote R, no fim do `index.html`.

## Como foi conferido que nada mudou

Conferência automática (`mapa-estudo/conferencia_tarefas.js`): abre a tela como Gabriel, Ellen, Alan e Evaldo em 9 estados (Por cliente, cliente aberto, Quadro, Lista, Lista com Atrasadas, Lista com Só VIP, Lista com seleção do lote, janela de tarefa existente, janela de tarefa nova) e tira a impressão digital (SHA-256) do que foi desenhado.

- Antes da arrumação, duas rodadas seguidas: 36 impressões iguais entre si (a conferência é estável).
- Depois da arrumação: **as 36 impressões idênticas às de antes**.
- Cliques que dependiam da ordem das camadas, testados à mão: Excluir pede justificativa; busca única liga caso e cliente; Salvar grava pessoas e Ajustes e mostra o histórico; para a Ellen, texto de tarefa de outra pessoa continua travado e sem Excluir.

## O que continua em camadas (fora deste pacote)

Os passos de desenho depois de cada `render()` (64, I, M, O, Q), porque valem para várias telas; e as 60 e poucas camadas de `render()` do Mapa inteiro. Se for mexer, ficha própria, usando a mesma conferência por impressão digital.
