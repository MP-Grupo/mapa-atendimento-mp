# Ficha 27 · Pacote 69 · Tarefas: pequenos do Juridiq + etiqueta "sem contrato" (29/11/2026, publicada às 19h55)

**Origem:** fila `docs/estudo/JURIDIQ-O-QUE-TRAZER.md`, itens 1 (Tarefas, os P) e 12a (aviso "sem contrato de honorários"), feitos na noite de 29/11 enquanto o Gabriel não podia aprovar nada, para decidir amanhã.

**Situação:** ramo `pacote-69-tarefas-juridiq` (sai do `main` `f4d13b0`), testado na cópia de estudo sem banco como Gabriel, sem erro no console. **Publicada no `main` em 29/11/2026, 19h55** (merge `15b4d07`), com o "faça a publicação do que você levantou até agora" do Gabriel (que já tinha ido para a estrada; nada mais podia ser aprovado item a item). Rito: banco na rev 990 antes e depois (igual à cópia das 16h44, mesma impressão digital), `preparar.sh`, teste dos quatro no arquivo unido (sem erro), `confirmar.sh` (Pages em 50 s), contagem depois idêntica. Desfazer: `git revert -m 1 15b4d07`.

## O que faz

1. **Chip "Atrasadas (n)"** na barra de Tarefas: um clique mostra só as vencidas (data fatal passada ou, sem fatal, data de compromisso passada), em qualquer visão (Por cliente, Quadro, Lista); outro clique volta ao normal. O número é a contagem ao vivo.
2. **Aviso a quem criou:** quando alguém conclui uma tarefa criada por outra pessoa, quem criou recebe um post-it ("Fulana concluiu a tarefa que você criou: …"), uma vez por tarefa. Concluir a própria tarefa, ou tarefa criada pelo sistema (recorrente), não avisa ninguém.
3. **Renomear no cartão:** no Quadro, passa o mouse no cartão e aparece um lápis ao lado do título; clique abre um campo no lugar; Enter salva, Esc cancela. Com CPF ou "senha" no texto, não grava (trava que já existe).
4. **Lista com as duas datas**, no padrão do Quadro: "compromisso → fatal", fatal em vermelho quando venceu. As bolinhas de iniciais do responsável e o "Nd" (dias aberta) já existiam no Quadro e ficaram como estavam.
5. **"Sem contrato" registrado:** caso em **Em produção** sem "Contrato assinado" marcado no Fechamento (e sem "contrato preparado" do Pacote 43) ganha a etiqueta **sem contrato** (amarela, discreta) no cartão da esteira e entra num grupo próprio dos **Alertas da Central de controle**: "Sem contrato de honorários registrado · N". Na base de hoje são **25 casos** (a carteira antiga nunca teve o Fechamento marcado): é dado real, não erro; a Central permite resolver abrindo cada caso.

## O que grava

Só o que a pessoa faz: título renomeado em `tarefas`; post-it automático em `postits` (com o campo `p69Tarefa` para não repetir). Nenhuma seção criada, removida ou renomeada.

## Testes feitos (cópia de estudo, 29/11, 18h05 a 18h15)

- Tarefas: chip "Atrasadas 76"; ligado, Por cliente mostra 46 quadros e o Quadro só Pendente 76; Lista mostra "04/11 → 06/11"; lápis aparece ao passar o mouse e abre o campo; Esc cancela.
- Central › Alertas: grupo "Sem contrato de honorários registrado · 25", cada linha com o caso, o primeiro nome do cliente, o responsável e Abrir.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p69-1-chip-atrasadas.jpg`, `p69-2-lista-duas-datas.jpg`, `p69-3-quadro-so-atrasadas.jpg`, `p69-4-central-sem-contrato.jpg`, `p69-5-renomear.jpg`.

## Travou / fora do escopo

- O post-it de conclusão não dá para provar na cópia de estudo (nada grava); o primeiro teste real é no site, com a Ellen concluindo uma tarefa do Gabriel.
- Os 25 "sem contrato" são a carteira antiga; se o Gabriel preferir só casos que entraram em produção depois de uma data (ex.: 01/11/2026), é uma linha.
- Ficaram para depois, da mesma fila: filtros de período (7, 15, 30 dias), contadores no topo e "aviso" em outras listas.

## Publicação

Só com "aprovado, publica": cópia nova do banco se a rev mudou, `preparar.sh pacote-69-tarefas-juridiq`, teste dos quatro, `confirmar.sh "Pacote 69" "<mensagem>"`, contagem igual depois. Desfazer: `git revert -m 1 <merge>`.
