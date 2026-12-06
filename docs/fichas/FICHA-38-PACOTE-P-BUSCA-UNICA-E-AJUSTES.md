# Ficha 38 · Pacote P · Busca única de cliente e caso + Ajustes do Gabriel no caso e no prazo (06/12/2026)

**Pedida por:** Gabriel, 06/12/2026 ("pode fazer"), sobre os dois itens que tinham ficado de fora do Pacote O.

**Situação:** em teste no ramo `pacote-o-tarefas-janela` (que leva N, O e P). **Nada publicado. Nada gravado no banco.** Publicar junto com N e O, com "aprovado, publica".

## O que muda

| Parte | O quê |
|---|---|
| Busca única | Na janela da tarefa, "Ligada a" vira um campo só: escrever parte do nome do cliente ou do caso mostra até 5 casos e 5 clientes. Escolher um caso preenche o caso **e o cliente dele**; escolher um cliente tira um caso que seja de outro cliente. O que está ligado aparece em etiquetas ("Cliente: …", "Caso: …"), cada uma com × para tirar. Os campos de sempre continuam no formulário, escondidos, e o Salvar lê os dois. |
| Ajustes do Gabriel no caso | No fim da janela do caso, só para o Gabriel: quem criou e quando, "na etapa desde", e **autor, data e quem vê de cada andamento, de qualquer pessoa** (o texto continua no Editar do andamento). Botão próprio "Salvar ajustes". |
| Ajustes do Gabriel no prazo | No fim da janela do prazo, só para o Gabriel: quem criou e quando, quem cumpriu e quando (se cumprido), protocolado em, evento do protocolo, confirmado por e quando. Botão próprio "Salvar ajustes". |
| Conserto | No celular, as caixinhas escondidas atrás dos botões de pessoa ficavam esticadas e podiam criar rolagem para o lado (Pacote O); agora não passam da borda. |

## Campos novos (dentro de objetos que já existem; nenhuma seção nova; nada apagado)

- `casos[].ajustes` e `prazos[].ajustes`: lista `{em, quem, antes}` com o valor de antes de cada ajuste. As tarefas continuam usando `tarefas[].edits`.

## Resultado do teste (06/12, cópia de estudo sem banco, dados de 06/12 17h50)

- Busca única: escolher um caso preencheu caso e cliente; tirar o caso manteve o cliente; tarefa nova criada pela busca salvou ligada ao caso e ao cliente.
- Caso: autor de um andamento trocado para Alan e "quem vê" para Só sócios; ao reabrir, valores novos; aviso com Desfazer.
- Prazo: "Criado por" trocado; ao reabrir, valor novo.
- Como Gabriel, Ellen, Alan e Evaldo: busca única para todos; Ajustes (tarefa, caso, prazo) só para o Gabriel; sem erro.
- Celular (500 px): janela da tarefa cabe, nada passa da borda, botões de pessoa marcam e desmarcam.

Print da busca: `mapa-estudo/prints/pP-1-busca-unica.jpg`.
