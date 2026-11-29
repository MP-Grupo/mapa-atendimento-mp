# Ficha 28 · Pacote 70 · Exportar nas listas (29/11/2026, publicada às 19h52)

**Origem:** fila `docs/estudo/JURIDIQ-O-QUE-TRAZER.md`, item 2 ("Exportar" em toda lista), feito na noite de 29/11 para decidir amanhã.

**Situação:** ramo `pacote-70-exportar` (sai do `main` `f4d13b0`), testado na cópia de estudo sem banco como Gabriel, sem erro no console. **Publicada no `main` em 29/11/2026, 19h52** (merge `e6accb7`), com o "faça a publicação do que você levantou até agora" do Gabriel (que já tinha ido para a estrada; nada mais podia ser aprovado item a item). Rito: banco na rev 990 antes e depois (igual à cópia das 16h44, mesma impressão digital), `preparar.sh`, teste dos quatro no arquivo unido (sem erro), `confirmar.sh` (Pages em 50 s), contagem depois idêntica. Desfazer: `git revert -m 1 e6accb7`.

## O que faz

1. Botão **Exportar** ao lado do botão principal em quatro telas: **Tarefas**, **Atendimentos e casos**, **Prazos e publicações** e **Pessoas** (Cobranças já tinha "Exportar planilha" e continua igual).
2. Baixa uma planilha **.csv** que abre direto no Excel (separador ponto e vírgula, acentos certos), com nome `mapa-<tela>-AAAA-MM-DD.csv`, só com **o que a tela está mostrando**: respeita a busca, a área, a pessoa, o responsável, a aba Em aberto / Cumpridos e o chip Atrasadas (quando o Pacote 69 estiver no ar).
3. Colunas: **Tarefas** (tarefa, situação, responsável, compromisso, fatal, pessoa, caso, área, prioridade, criada em/por, concluída em/por); **Casos** (caso, pessoa, etapa, responsável, responsável jurídico, área, nº do processo, etiquetas, dias na etapa, tarefas abertas, último andamento, criado em); **Prazos** (data, tipo, processo, partes, o que fazer, responsável, situação, cumprido em/por, caso no Mapa, publicado em, código do protocolo); **Pessoas** (nome, tipo, física/jurídica, telefone, e-mail, cidade, origem, casos ativos, tarefas abertas, cadastrada em).
4. Com filtro que não traz nada, avisa "Nada para exportar com os filtros de agora" e não gera arquivo.

## O que grava

Nada no Mapa (nem linha no log). O arquivo fica no computador de quem exportou. **Regra da casa:** é cópia de dados com nome de cliente; não entra no repositório nem no cofre do Obsidian; se for guardar, só em `Dropbox/backup/Mapa/` ou na pasta do cliente.

## Testes feitos (cópia de estudo, 29/11, 18h20)

- Botão presente nas quatro telas, ao lado do principal. Em Tarefas, com busca que não acha nada, o Exportar avisou "Nada para exportar" e não baixou arquivo (teste feito assim de propósito, para não deixar planilha com nomes de clientes na pasta Downloads do teste). A montagem das colunas foi conferida no código; o primeiro arquivo real é do Gabriel, no site.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p70-1-exportar-tarefas.jpg`, `p70-2-exportar-casos.jpg`, `p70-3-exportar-prazos.jpg`, `p70-4-exportar-pessoas.jpg`.

## Travou / fora do escopo

- Exportar em PDF e o gerador único de relatórios (assunto → filtros → campos) são o item 10 da fila: grandes, ficha própria.
- Cobranças mantém o botão antigo (já exporta com as colunas do método).

## Publicação

Só com "aprovado, publica": `preparar.sh pacote-70-exportar`, teste dos quatro, `confirmar.sh "Pacote 70" "<mensagem>"`, contagem igual depois. Desfazer: `git revert -m 1 <merge>`.
