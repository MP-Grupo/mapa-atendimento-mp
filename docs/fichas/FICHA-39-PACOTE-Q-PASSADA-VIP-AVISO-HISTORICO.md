# Ficha 39 · Pacote Q · Passada nas vencidas, cliente VIP, aviso de tarefa nova, histórico de ajustes e vários responsáveis em Recorrentes, Modelos e Anotar (06/12/2026)

**Pedida por:** Gabriel, 06/12/2026, aprovando os itens 1 a 5 de `docs/estudo/PROXIMOS-AJUSTES-TAREFAS-06-12.md` ("aprovo", "aprovado"). O item 6 (arrumar o código) é o Pacote R, com ficha própria (Ficha 40).

**Situação:** em teste no ramo `pacote-o-tarefas-janela` (leva N, O, P e Q). **Nada publicado. Nada gravado no banco.**

## O que muda

| Parte | O quê |
|---|---|
| Passada nas vencidas | Botão "Passada nas vencidas (n)" em Tarefas. Mostra uma tarefa vencida por vez (cliente, caso, datas, dono, quem criou, descrição, última nota) com **Feito**, **Nova data** (Hoje, Amanhã, +3 dias úteis, Segunda ou outra), **Passar** (para uma pessoa), **Arquivar** (sai das listas e fica em Arquivadas), **Pular** e "Abrir a tarefa inteira". Começa pelas do **lote do Claude**; o Gabriel pode marcar "de todos". Contador "n resolvidas agora · faltam n". Nova data leva a data de fazer e, se a fatal já passou, também a fatal; a data antiga fica no histórico da tarefa. |
| Cliente VIP | Na ficha do cliente, o Gabriel ou um sócio clica "Marcar como cliente VIP" uma vez. As tarefas (Lista, Quadro, Por cliente) e os cartões de caso dele ganham a etiqueta **VIP**; em Tarefas, o filtro **Só VIP** (cliente VIP ou área 06) com o número de abertas. |
| Aviso de tarefa nova | Quem passa a ser dono de uma tarefa por ação de outra pessoa (janela, Passar, Encaminhar, lote, Anotar, nota, caso, passada) recebe um post-it: "Fulano te colocou na tarefa: …" (ou "em n tarefas: …"), um por pessoa a cada gravação. Tarefas criadas sozinhas pelo sistema (esteira, avisos de protocolo, recorrentes) não avisam ao nascer. |
| Histórico de ajustes | Só o Gabriel vê: "Histórico de mudanças (n)" na janela da tarefa e dentro dos Ajustes do caso e do prazo, com o valor de antes, quem e quando. |
| Vários responsáveis | Recorrente e Modelo: o Responsável/Dono vira botões de pessoa (marca mais de um). Sequência em texto: "tarefa \| Alan + Ellen \| 3 \| Alta". Anotar e Caixa rápida: "#alan #ellen" cria uma tarefa só com os dois. A opção antiga "Sócios" sai dessas listas (continua valendo onde já estava). |

## Campos novos (dentro de objetos que já existem; nenhuma seção nova; nada apagado)

- `pessoas[].vip` (sim/não).
- `tarefas[].pQAvisados`: quem já recebeu o aviso de tarefa nova.
- `recorrentes[].resps` e `tfModelos[].itens[].resps`: lista de donos quando há mais de um.
- `tarefas[].edits` ganha registros da passada (`passada: true`) com as datas de antes.

## Resultado do teste (06/12, cópia de estudo sem banco)

- Passada (Gabriel, lote do Claude): começou com 67; Nova data, Arquivar, Feito, Passar e Pular, cada um tirou a tarefa da fila; "de todos" mostrou 156.
- Passar para a Ellen na passada gerou o post-it "Gabriel te colocou na tarefa" para ela.
- VIP: cliente marcado na ficha; "Só VIP 25"; 33 linhas com a etiqueta.
- Histórico: depois de um ajuste, "Histórico de mudanças (1) · Gabriel (ajuste): Criada por era Ellen".
- Recorrente semanal com Gabriel e Ellen criou a tarefa de 07/12 com os dois.
- Caixa rápida "… #alan #ellen amanha" criou uma tarefa com Alan e Ellen para 07/12.
- Como Gabriel, Ellen, Alan e Evaldo: sem erro em Hoje, Tarefas (passada, Só VIP, editor de Modelo com botões de pessoa), Casos, Pessoas, Central, Prazos e Recados. O botão VIP só aparece para Gabriel e sócios; "de todos" só para o Gabriel.

Print: `mapa-estudo/prints/pQ-1-passada.jpg`.
