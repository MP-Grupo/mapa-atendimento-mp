# Ficha 37 · Pacote O · Tarefas mais fáceis: janela nova, Ajustes do Gabriel e cartões (06/12/2026)

**Pedida por:** Gabriel, 06/12/2026. Ponto 4 dos ajustes de tarefas ("deixar as caixinhas mais fáceis, sem perder dados nem funções"), nas duas frentes (janela e cartões). Ele aprovou o desenho ("sim, gostei") e pediu um campo só dele para editar qualquer informação da tarefa sem precisar pedir ao Claude, **inclusive o que outra pessoa fez**.

**Situação:** em teste no ramo `pacote-o-tarefas-janela`, em cima do Pacote N (`pacote-n-tarefas-ajustes`). **Nada publicado. Nada gravado no banco.** Publicar junto com o N, com "aprovado, publica".

## O que muda

| Parte | O quê |
|---|---|
| Janela da tarefa | Mesmos campos, nova ordem: Título · **Quem faz** (pessoas em botões) · **Fazer em** e **Data fatal** com atalhos (Hoje, Amanhã, +3 dias úteis, Segunda) · **Ligada a** (pessoa e caso lado a lado) · Quem vê · **Mais detalhes** recolhido (Situação, Prioridade, Área, Descrição; abre sozinho quando a tarefa usa algum deles) · Notas · botão **Feito** no rodapé. Uso real (208 abertas): prioridade em 2, área em 3, descrição em 14. |
| Ajustes do Gabriel | Só o Gabriel vê (master real; nem no "ver como"). Edita: quem criou e quando; quem concluiu e quando (se já concluída); prazo ligado; situação especial (normal, para triar, arquivada); **texto e autor de cada nota, de qualquer pessoa**. Cada mudança entra em `tarefas[].edits` com o valor de antes, quem e quando (marca `ajuste: true`) e no log. Nada é apagado. |
| Cartões (Lista, Quadro, Por cliente) | Botões aparecem ao passar o mouse (no celular ficam sempre): **Amanhã**, **Passar**, Editar, + Nota. Clicar na **data** abre "Fazer em" (Hoje, Amanhã, +3 dias úteis, Segunda ou outra data). Clicar nas **iniciais** troca quem faz. Tudo com Desfazer. |

Já existia e continua: o Gabriel edita o texto de tarefas, andamentos do caso e post-its de qualquer pessoa.

## Campos

Nenhum campo novo além do uso de `tarefas[].edits` (já existia) com a marca `ajuste`. Nenhuma seção nova; nada apagado ou renomeado.

## Resultado do teste (06/12, cópia de estudo sem banco, dados de 06/12 17h50)

- Janela reorganizada como o desenho; "Mais detalhes" abriu sozinho numa tarefa com prioridade e área.
- Ajustes: nota de teste teve texto e autor trocados (para Ellen) e "Criada por" mudou para Alan; ao reabrir, os valores estavam lá; aviso "Tarefa salva, com os seus ajustes registrados no histórico".
- Cartões: Amanhã (toast "Fazer em 07/12"), data → Segunda, iniciais → Gabriel e Ellen; no Quadro, clicar na data abre o menu e não abre a janela do cartão.
- Feito na janela concluiu a tarefa e avisou quem criou.
- Ajustes aparecem só para o Gabriel; Ellen, Alan e Evaldo veem a janela nova sem eles. Passada sem erro em Hoje, Tarefas (Quadro, Por cliente, Lista, janela), Agenda, Central, Casos e Pessoas como os quatro.
- Conserto no caminho: os botões escondidos ocupavam espaço e cortavam a data à direita; agora só ocupam espaço na linha do mouse (0 datas cortadas em 238 linhas).

Prints: `mapa-estudo/prints/pO-1-janela.jpg`, `pO-2-ajustes-do-gabriel.jpg`, `pO-3-lista-mouse.jpg`.

## Ficou de fora

- "Ligada a" como uma busca só (cliente e caso juntos): ficaram lado a lado, cada um com a sua busca de hoje.
- Ajustes do Gabriel também no caso e no prazo: só se ele pedir.
