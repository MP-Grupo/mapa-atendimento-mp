# Ficha 36 · Pacote N · Ajustes das tarefas pedidos pelo Gabriel (06/12/2026)

**Pedida por:** Gabriel, 06/12/2026, depois da publicação dos Pacotes A a M. Quatro pontos: (1) "Clientes VIP" em Área e poder incluir áreas quando quiser; (2) marcar quem vê uma vez no cliente ou no caso e valer para tudo; (3) na nota, já passar uma tarefa para alguém (ex.: Ellen ligar na procuradoria sobre o ITCMD); (4) deixar as caixinhas mais fáceis. Os pontos 1 a 3 estão neste pacote; o 4 ficou em desenho para ele escolher.

**Situação:** em teste no ramo `pacote-n-tarefas-ajustes` (saído do `main` `b426c36`). **Nada publicado. Nada gravado no banco.** Publicação só com "aprovado, publica".

## Decisões do Gabriel (06/12, no chat)

1. Marcado no cliente ou no caso, vale para **tudo**: o que existe e o que vier.
2. O **cartão do caso continua aparecendo** para todos; some só o conteúdo (tarefas, andamentos, notas).
3. Ponto 4: rever **as duas** coisas, a janela da tarefa e os cartões.
4. Área nova: **só o Gabriel** cria.

## O que muda

| Parte | O quê |
|---|---|
| N1 · Áreas | "06 · Clientes VIP" entra na lista. Para o Gabriel, a lista de Área da janela da tarefa termina com "+ Nova área…": escreve o nome, Criar, e a área ganha o próximo número (07, 08…). Vale em todas as listas de área (janela, filtro, recorrentes). |
| N2 · Quem vê no cliente e no caso | No caso (acima do Andamento do caso) e na ficha do cliente (abaixo do título): "Quem vê o conteúdo": Todos, Só sócios ou Escolher pessoas. Grava na hora. Vale para as tarefas, andamentos e notas, os que existem e os que vierem; no cliente, para todos os casos dele. Responsável e quem criou cada item sempre veem. Na janela da tarefa aparece "Segue o caso: Só sócios" e "Abrir também esta tarefa para:" com quem ficou de fora. Só o Gabriel e os sócios veem e mudam o seletor; a Ellen não vê sinal nenhum. |
| N3 · Nota que vira tarefa | Na janela "+ Nota": "Passar para alguém fazer" (Ninguém, Gabriel, Alan, Evaldo, Ellen) e a data (hoje por padrão). Ao salvar, a nota fica na tarefa e nasce uma tarefa para a pessoa, ligada ao mesmo cliente e caso e com o mesmo "quem vê". Um aviso só, com Desfazer. |
| Brechas fechadas | Andamento "só sócios" aparecia para a Ellen na ficha do cliente (histórico), no Exportar casos, na síntese dos fatos e no painel da fila da Hoje. Agora os 9 lugares que leem o histórico do caso seguem a mesma regra. |

## Campos novos (todos dentro de objetos que já existem; nenhuma seção nova; nada apagado ou renomeado)

- `biblioteca.tfAreas`: lista `{k, n, quem, t}` das áreas criadas pelo Gabriel.
- `casos[].ve`, `casos[].veQuem`, `pessoas[].ve`, `pessoas[].veQuem`: quem vê o conteúdo.
- `tarefas[].veQuem` passa a servir também para "abrir também para" quando o caso ou cliente está restrito.
- `tarefas[].notas[].tarefa`: `{id, para}` quando a nota virou tarefa; a tarefa nova tem `origem: "nota"`.

## Resultado do teste (06/12, cópia de estudo sem banco)

Dados: cópia `Dropbox/backup/Mapa/2026-12-06-1750.json`; para o ponto 2, um arquivo de teste fora do repositório com um caso marcado "Só sócios" (6 tarefas abertas de outros, 2 da Ellen, 1 delas aberta para a Ellen) — apagado depois.

- Área: "06 · Clientes VIP" na lista; "+ Nova área…" criou "07 · Holding e sucessão" e já deixou escolhida.
- Nota: "ligar na procuradoria a respeito do ITCMD" para a Ellen virou tarefa dela, com aviso único.
- Caso "Só sócios": a Ellen vê só as 3 tarefas dela (2 dela + a aberta para ela) e nenhum andamento; o Gabriel vê as 8 tarefas e os 6 andamentos; o Alan vê "Abrir também para: Ellen"; a Ellen não vê o seletor nem o aviso "Segue o caso".
- Ficha do cliente: seletor aparece e grava ("Pronto: vale para tudo deste cliente").
- Passada sem erro em Hoje, Tarefas (Quadro, Lista, Por cliente), Agenda, Central, Prazos, Casos, Pessoas (com a ficha) e Recados como Gabriel, Ellen, Alan e Evaldo (32 combinações).

## Rito para publicar

Cópia nova do banco pela impressão digital → `preparar.sh pacote-n-tarefas-ajustes` → passada dos quatro → `confirmar.sh "Pacote N · TAREFAS, AJUSTES"` → contagem → ESTADO. Desfazer: `git revert -m 1 <merge>`.
