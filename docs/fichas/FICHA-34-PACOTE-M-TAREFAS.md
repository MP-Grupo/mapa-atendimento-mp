# Ficha 34 · Pacote M · Tarefas: vários responsáveis, quem vê e arrumações (06/12/2026)

**Pedida por:** Gabriel, 06/12/2026. Ele pediu tarefa com mais de uma pessoa, poder esconder uma tarefa da Ellen ou de qualquer outro, e uma revisão da tela Tarefas inteira. Revisão em `docs/estudo/REVISAO-TAREFAS-06-12.md`. Ele aprovou a direção ("gostei, dá para ter todas essas opções"), decidiu as seis questões no chat e escreveu **"aprovado"** para começar.

**Situação:** em teste no ramo `pacote-rodada-f-telas` (o mesmo de A a L, ainda não publicado), um commit "Pacote M". **Nada publicado. Nada gravado no banco.** Publicação só com "aprovado, publica".

## O que muda para a equipe

| Parte | O quê | Onde a pessoa vê |
|---|---|---|
| M1 · Vários responsáveis | Na janela da tarefa, "Responsáveis" vira caixinhas (Gabriel, Alan, Evaldo, Ellen). O primeiro marcado é quem responde. A tarefa aparece na Hoje, na Caixa rápida, no Anotar e na Agenda de cada um, com as iniciais de todos. Um Feito conclui para todos; os outros donos recebem o post-it verde. "Encaminhar" ganha "passar para" (como hoje) ou "chamar junto" (acrescenta a pessoa). "Atribuir tarefa" no histórico do caso cria **uma** tarefa com as pessoas marcadas. | Janela da tarefa, Tarefas, Hoje, Agenda, histórico do caso, Equipe e Semana |
| M2 · Quem vê | Campo novo na janela: **Todos · Só sócios · Só eu (quem criou) · Escolher pessoas**. Quem está fora não vê a tarefa em nenhuma tela, nem na busca, nem no Exportar, nem na conversa com a IA, e não recebe nenhum sinal de que ela existe. Responsáveis e quem criou sempre veem; o Gabriel (master) vê tudo. Só quem criou e os sócios mudam esse campo. | Todas as telas que mostram tarefa |
| M3 · Arrumações | (a) Uma regra só de "atrasada": data fatal passada, ou, sem data fatal, data de compromisso passada. (b) Uma regra só de excluir: Gabriel sempre; sócio com "Pode excluir" no perfil; a Ellen nunca. (c) Na barra de Tarefas, Recorrentes, Modelos, Arquivadas, Excluídas e Exportar ficam dentro de "Mais". (d) O filtro de Área some enquanto nenhuma tarefa da tela tem área. (e) O botão "Trazer da Plataforma antiga" some. | Tela Tarefas, contadores da Equipe e da Semana, bolinha do menu |

## Decisões do Gabriel (06/12, no chat)

1. Um Feito para todos.
2. "Atribuir tarefa" do caso cria uma tarefa só.
3. "Quem vê" muda por quem criou e pelos sócios.
4. Nenhum sinal para quem não vê.
5. "Sócios" sai da lista de donos na janela da tarefa; tarefas antigas com "Sócios" continuam funcionando, nada é convertido.
6. Tarefa compartilhada conta 1 para cada dono na Equipe e na Semana.

## Campos (todos dentro de `tarefas[]`; nenhuma seção nova; nada apagado ou renomeado)

- `resps`: lista de nomes, só quando há mais de um dono. `resp` continua existindo e é sempre o primeiro da lista.
- `ve`: já existe (`todos`, `socios`, `eu`); ganha o valor `lista`.
- `veQuem`: lista de nomes, lida só quando `ve` é `lista`.
- `pMAvisados`: lista de quem já recebeu o post-it de "concluída", para não repetir.

**Efeito imediato nos dados de hoje:** 3 tarefas já gravadas como "só sócios" (vieram do lote do Claude) deixam de aparecer para a Ellen. Nenhuma delas é dela. Nenhuma tarefa tem dono "Sócios" hoje.

## O que não entrou (anotado para depois)

- Post-it "Fulano te colocou na tarefa" ao ser acrescentado (só existe o de "concluída").
- Recorrentes, Modelos, Anotar e Colar lista continuam com um dono só e ainda oferecem "Sócios".
- Reorganizar as camadas da tela Tarefas e limpar o código antigo sem uso: ficha própria.

## Rito

1. Bloco em `C:\Users\gabri\mapa-estudo\fontes\pacoteM.js` + trocas de uma linha nos pontos que perguntam "o dono é fulano?" (lista na revisão, seção 2.3).
2. `checar_js.py`, `atualizar.sh`, teste como Gabriel, Ellen, Alan e Evaldo na cópia de estudo sem banco, prints `pM-*`.
3. Contagem das seções da cópia antes e depois.
4. Desfazer em 1 passo: reverter o merge no `main`. Os campos novos ficam nas tarefas e a versão anterior os ignora.
