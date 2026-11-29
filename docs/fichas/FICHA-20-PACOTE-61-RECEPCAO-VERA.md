# Ficha 20 · Pacote 61 · Recepção da Vera (29/11/2026, publicada às 16h27)

**Pedida por:** Gabriel (29/11, 16h08): "a abertura da Vera vira uma recepção", em ramo de teste, sem publicar. **Situação:** construída no ramo `pacote-61-recepcao` (1 commit), testada na cópia de estudo sem banco como Gabriel, Ellen, Alan e Evaldo. **Publicada no `main` em 29/11/2026, 16h27** (merge `97cd6f5`), com "Aprovado, publica o Pacote 61" do Gabriel. Cópia-base: `Dropbox/backup/Mapa/2026-11-29-1612.json` (rev 989; o banco não mudou entre a cópia e a publicação, impressão digital idêntica). Teste dos quatro na cópia de estudo antes do envio; site aberto sem erro no console; contagem depois igual (51 seções, rev 989). Desfazer: `git revert -m 1 97cd6f5`. **Pendente:** conferir no site, com o Gabriel, a regra de uma vez por dia (gravação de `recepcaoEm` e segunda abertura direta).

## O que faz

A janela que a Vera mostrava ao entrar ("Resumo do seu dia", botões Ouvir e Começar) passa a ser uma **recepção**, no visual C (faixa escura com o orbe da Vera, cartões em vidro, entrada suave):

1. **Saudação** com o nome de quem entrou, data e hora.
2. **Em destaque, primeiro: "Atrasado no seu nome"**: tarefas atrasadas de quem entrou (as mesmas da Caixa rápida: `hjAtrasadas()`) e prazos vencidos sem baixa com responsável igual a quem entrou. Cada linha: etiqueta (tarefa ou prazo), cliente **só em iniciais** (`p47Ini` sobre a pessoa ligada; partes do prazo por `p40Partes`), texto curto pelo redutor de nomes do Pacote 60, e **"há N dias"**. Clicar abre o item (tarefa: janela da tarefa; prazo: janela do prazo) e a recepção sai de cena. Mostra 6 de cada; "E mais N: ver a fila" leva à Hoje.
3. **Depois, "Seu dia"**: compromissos de hoje com hora (agenda, sala, administrativos, lembretes com hora), prazos que vencem hoje, decisões pendentes (só o Gabriel, as mesmas do cartão "Decisões de hoje"; clicar vai ao cartão), tarefas de hoje e lembretes do dia. Tudo o que a abertura antiga dizia continua: pedidos esperando e, quando não há prazo hoje, o prazo mais perto.
4. **Um botão só: "Entrar"** (fecha). A voz da Vera continua: fala sozinha se a pessoa deixou (⋯ › Entrada e Vera) e há um "ouvir" pequeno no rodapé.
5. **Uma vez por dia, no primeiro acesso de cada pessoa**, em qualquer aparelho: o "já viu hoje" fica em `prefs[pessoa].entrada.recepcaoEm` (campo novo dentro do objeto `entrada`, que já existia; nenhuma seção nova) e também no aparelho (`localStorage mp-vera-dia-<pessoa>`, como antes). No modo "ver como" nada é gravado. Nas outras aberturas do dia o Mapa entra direto.
6. **Reabrir:** botão "Recepção da Vera" no alto da Hoje (na faixa do visual novo do Gabriel; na linha de subtítulo da Hoje clássica de Ellen, Alan e Evaldo) e em ⋯ › "Recepção da Vera" (era "Resumo do dia").
7. **Cada pessoa vê só o que é dela**, pelas regras que já existem: tarefas por `cxMinhas()`, prazos pelo responsável, compromissos pelo filtro de responsável que a Vera antiga já usava (Todos, a pessoa, Sócios para sócios), decisões só para o master.

## O que grava

Só `prefs[pessoa].entrada.recepcaoEm = "AAAA-MM-DD"` (uma vez por dia por pessoa, pelo `save()` normal). Nenhuma seção criada, removida ou renomeada.

## Testes feitos (cópia de estudo, 29/11, dados da cópia das 16h12)

- Gabriel: "Boa tarde, Gabriel.", 39 itens atrasados (6 mostrados, "E mais 33"), "Seu dia" com 6 itens (compromisso das 09:00 e 4 decisões D1, D5, D6, D7); clicar numa tarefa atrasada abriu a janela da tarefa e fechou a recepção; "Entrar" fecha; botão "Recepção da Vera" na faixa do visual C reabre; `localStorage` marcado com a data.
- Ellen: 10 itens atrasados (iniciais dos clientes: "A. P.", "D.", "J. J.", "L. T."), dia livre; sem decisões (não é master); botão de reabrir na linha de subtítulo.
- Alan: 29 tarefas atrasadas, nenhum prazo vencido no nome dele, dia livre. Evaldo: 1 item, dia livre. Nenhum erro no `__bootErr` para os quatro.
- Prints: `C:/Users/gabri/mapa-estudo/prints/p61-recepcao-gabriel.jpg` e `C:/Users/gabri/mapa-estudo/prints/p61-recepcao-ellen.jpg`.

## Travou / fora do escopo

- Na cópia de estudo (sem banco) a abertura automática não roda (depende do carregamento do banco); foi testada pelo botão de reabrir. O primeiro teste da abertura automática de uma vez por dia é no site, depois de publicar.
- Prazos vencidos só entram quando o responsável é quem entrou; prazos sem responsável não aparecem para ninguém (o Gabriel vê os dele). Se quiser que o Gabriel veja também os sem dono, é uma linha.
- Ajustes pontuais do visual C prometidos pelo Gabriel entram junto na próxima rodada.

## Publicação

Só com ficha aprovada e "aprovado, publica": cópia nova do banco, `preparar.sh pacote-61-recepcao`, teste dos quatro, `confirmar.sh`, contagem igual depois. Desfazer: `git revert -m 1 <merge>`.
