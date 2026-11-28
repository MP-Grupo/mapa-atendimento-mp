# Ficha de Pedido nº 05 — Pacote 32 · Hoje da Ellen

**Data:** 28/11/2026 · **Pedida por:** Gabriel ("Aprovado, construir", depois do desenho no navegador) · **Tipo:** tela nova para uma pessoa (não mexe em dados)

## 1. O que fazer
Abrir a tela **Hoje** (Começar, Durante e Encerrar o dia) também para a **Ellen**, com o conteúdo do desenho aprovado em 28/11/2026:

- **Começar o dia** (5 passos): Recados do Gabriel e da equipe · Agenda do Gabriel (hoje e na semana) · Quem precisa de retorno (clientes parados há mais de 7 dias na esteira de Atendimento) · Documentos (casos sem lista de documentos, documentos faltando, casos sem pasta) · Suas 3 tarefas.
- **Durante o dia:** a esteira de Atendimento por etapa, com o **roteiro da etapa** (a orientação e os itens de passagem que já estão nas colunas da esteira) e os clientes da etapa; Agora/Depois; Minhas tarefas (Caixa rápida); Pendências e missões; Agenda do Gabriel; Mensagens prontas (Biblioteca); Cobranças; Recados; atalhos.
- **Encerrar o dia:** o que você fez (contado pelo Mapa), o que travou, 3 coisas para amanhã, e o **resumo vai ao Gabriel como recado** (post-it), com a opção de não enviar. Na sexta, o botão do Resumo da semana que já existe.

A Ellen passa a entrar na Hoje ao abrir o Mapa. A **Meu dia antiga continua** no menu ("Meu dia (como era)"). O Gabriel confere pelo "Ver como Ellen".

## 2. Por quê
É a segunda sala da obra do escritório virtual: a página de quem faz o atendimento. Tudo que a Meu dia da Ellen mostra hoje continua existindo; a Hoje organiza na ordem do dia e abre o roteiro de cada etapa.

## 3. O que NÃO pode mudar
- Nenhuma seção criada, removida ou renomeada. As únicas gravações novas: "o que travou", as 3 prioridades e a data em `S.prefs["Ellen"].dia` (o mesmo lugar que a Hoje do Gabriel já usa) e o recado de fim de dia, que é um post-it comum em `S.postits`.
- Permissões iguais: a Ellen continua sem excluir nem validar. O menu dela na Hoje não mostra o grupo "Só sócios" (Gestão, Meu financeiro, Perfis) nem Painel e dados e Importar.
- A Hoje do Gabriel não muda. Alan e Evaldo continuam como estão (pacotes seguintes).
- Só `index.html` muda, num bloco novo no fim ("Pacote 32"); `sala.html`, `config.js` e `sw.js` intactos.

## 4. Passos
1. Ramo de teste `pacote-32-ellen`.
2. Bloco novo no fim do `index.html`: libera a Hoje para a Ellen, telas Começar/Durante/Encerrar da Ellen, menu da Ellen, botões novos (`data-hje`).
3. Teste na cópia de estudo (fora do banco), entrando como Ellen.
4. Contagem antes e depois (deve ser idêntica, porque o teste não grava).
5. Publicar só com "aprovado, publica". Desfazer: reverter o commit.

## 5. Como saber que ficou certo
- [x] Ellen entra na Hoje; as três abas abrem; Meu dia (como era) continua no menu.
- [x] Começar o dia mostra os números reais dela (recados, agenda do Gabriel, parados, documentos, tarefas).
- [x] Durante o dia: trocar de etapa muda o roteiro e os clientes; Abrir abre o cartão do caso; Mensagem pronta copia.
- [x] Encerrar o dia grava em `prefs.Ellen.dia` e cria um post-it para o Gabriel (testado só na cópia de estudo).
- [x] Gabriel continua vendo a Hoje dele; Alan e Evaldo não veem a Hoje.
- [x] Contagem igual à `docs/CONTAGEM-BASE.md`.

## 6. Quem é afetado
A Ellen (tela inicial nova; a antiga continua no menu). Aviso de 1 linha para ela depois de publicar (Ctrl+F5).

## 7. Execução
- **Construído e testado:** 28/11/2026, na cópia de estudo (fora do banco), entrando como Ellen, Gabriel e Alan. "Aprovado, construir" depois do desenho no navegador.
- **Cópia antes de publicar:** `Dropbox/backup/Mapa/2026-11-28-0151.json` (igual à cópia da contagem-base; o banco não mudou desde então: rev 947, 28/11 01:51).
- **Contagem antes e depois:** 51 seções, todos os números iguais à `docs/CONTAGEM-BASE.md`.
- **Publicado:** 28/11/2026, "Aprovado, publica". Commit `0bb7df8` no `main` (ramo `pacote-32-ellen`, avanço direto, sem conflito). Site conferido pelo GitHub Pages: versão nova servida, sem erros no console.
- **Desfazer:** reverter o commit `0bb7df8`.
- **Aviso à Ellen:** "Ellen, o Mapa ganhou a tela Hoje para você. Feche e abra o app (ou Ctrl+F5 no navegador); a Meu dia antiga continua no menu, em 'Meu dia (como era)'."
