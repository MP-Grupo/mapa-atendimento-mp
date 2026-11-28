# Ficha de Pedido nº 06 — Pacote 33 · Sala do Alan

**Data:** 28/11/2026 · **Pedida por:** Gabriel ("Sala do Alan"; "Aprovado, construir" depois do desenho no navegador) · **Tipo:** tela nova para uma pessoa (não mexe em dados)

## 1. O que fazer
Abrir a tela **Hoje** (Começar, Durante e Encerrar o dia) também para o **Alan**, com o conteúdo do desenho aprovado em 28/11/2026:

- **Começar o dia** (5 passos): Recados · Protocolo de hoje (o que vence hoje ou está atrasado sem "Protocolei", o que vence amanhã) · Casos que chegaram (kits a confirmar, casos parados em produção) · Publicações e prazos novos (datas a conferir, audiências, próximos 14 dias) · Suas 3 tarefas.
- **Durante o dia ("Sua mesa"):** o Protocolo da semana por dia, com barra, próximo item, "Protocolei / não vou hoje" e o Radar da próxima semana; a esteira do Jurídico por etapa com o **roteiro da etapa** (os itens de passagem da coluna; se a coluna não tiver, um roteiro provisório marcado "rascunho") e os casos da etapa; Agora/Depois; Minhas tarefas (Caixa rápida); Prazos dos próximos 14 dias; Agenda; Recados; Pedidos ao Gabriel; Mensagens prontas; atalhos.
- **Encerrar o dia:** o que protocolou e fez (contado pelo Mapa), o que travou (puxa os motivos de "Não vou protocolar hoje"), 3 coisas para amanhã (prazos de amanhã primeiro), e o **resumo vai ao Gabriel como recado** (post-it), com a opção de não enviar. Na sexta, "Semana limpa?" e o Radar.

O Alan passa a entrar na Hoje ao abrir o Mapa. A **Meu dia antiga continua** no menu ("Meu dia (como era)"). O Gabriel confere pelo "Ver como Alan".

## 2. Por quê
Terceira sala do escritório virtual: a página de quem produz as peças e protocola. Tudo que o Alan usa hoje continua (Protocolo da semana, Prazos e publicações, o alerta das 10h/14h/16h30, a esteira, as tarefas); a Hoje organiza na ordem do dia.

## 3. O que NÃO pode mudar
- Nenhuma seção criada, removida ou renomeada. Nenhum campo novo no caso. As únicas gravações novas: "o que travou", as 3 prioridades e a data em `S.prefs["Alan"].dia` (mesmo lugar da Hoje do Gabriel e da Ellen) e o recado de fim de dia, um post-it comum em `S.postits`.
- Protocolar, marcar peça, justificar e confirmar kit continuam pelos mesmos botões e funções de hoje (`data-pt`, `data-pc2`, Caixa rápida).
- Permissões iguais: o Alan continua sócio. O menu dele na Hoje mantém "Só sócios" e Painel e dados; Importar dados e Perfis da equipe seguem só para o master, como hoje.
- A Hoje do Gabriel e a da Ellen não mudam. Evaldo continua como está.
- Só `index.html` muda, num bloco novo no fim ("Pacote 33").

## 4. Decisões tomadas por falta de resposta (o Gabriel pode mudar depois)
Das 6 perguntas do desenho, o Gabriel aprovou construir sem responder. Escolhi o caminho que não cria dado novo e não esconde nada:
1. Roteiro de "Em produção": entra como **rascunho** (etiqueta visível), a fechar com o Alan.
2. Prescrição e decadência: **sem campo novo**; o passo abre o cartão do caso para registrar como anotação comum.
3. Mesa do Alan mostra **todos os casos do Jurídico** (como a esteira hoje), com o número dos que estão no nome dele.
4. Resumo do dia **vai ao Gabriel como recado**, com a opção de desmarcar (igual à Ellen).
5. Menu: mantém "Só sócios" e Painel e dados (que o Alan já tem hoje); Importar dados e Perfis da equipe continuam só do master.
6. O caso com nome de pessoa no campo "área": **não mexi**. Fica para o Gabriel corrigir à mão quando quiser.

## 5. Passos
1. Ramo de teste `pacote-33-alan`.
2. Bloco novo no fim do `index.html`: libera a Hoje para o Alan, telas Começar/Durante/Encerrar do Alan, botões novos (`data-hja`).
3. Teste na cópia de estudo (fora do banco), entrando como Alan; conferir Gabriel e Ellen.
4. Contagem antes e depois (idêntica, porque o teste não grava).
5. Publicar só com "aprovado, publica". Desfazer: reverter o commit.

## 6. Como saber que ficou certo
- [x] Alan entra na Hoje; as três abas abrem; Meu dia (como era) continua no menu.
- [x] Começar o dia mostra os números reais dele (protocolo, casos, prazos, tarefas).
- [x] Durante o dia: o quadro da semana bate com o Protocolo da semana; trocar de etapa muda o roteiro e os casos; os botões abrem o que já existe.
- [x] Encerrar o dia grava em `prefs.Alan.dia` e cria um post-it para o Gabriel (testado só na cópia de estudo).
- [x] Gabriel e Ellen continuam vendo a Hoje deles; Evaldo não vê a Hoje.
- [x] Contagem igual à `docs/CONTAGEM-BASE.md`.

## 7. Quem é afetado
O Alan (tela inicial nova; a antiga continua no menu). Aviso de 1 linha para ele depois de publicar (Ctrl+F5).

## 8. Execução
- **Construído e testado:** 28/11/2026, na cópia de estudo (fora do banco), entrando como Alan, Gabriel, Ellen e Evaldo. "Aprovado, construir" depois do desenho no navegador.
- **Cópia antes de publicar:** `Dropbox/backup/Mapa/2026-11-28-0151.json` (o banco não mudou desde então: rev 947, 28/11 01:51).
- **Contagem antes e depois:** 51 seções, todos os números iguais à `docs/CONTAGEM-BASE.md`; banco na rev 947 depois de publicar.
- **Publicado:** 28/11/2026, "Aprovado, publica". Commit `7f74888` no `main` (ramo `pacote-33-alan`, avanço direto, sem conflito). Site conferido pelo GitHub Pages: versão nova servida, sem erros no console.
- **Desfazer:** reverter o commit `7f74888`.
- **Aviso ao Alan:** "Alan, o Mapa ganhou a tela Hoje para você, com o Protocolo da semana e a esteira do Jurídico. Feche e abra o app (ou Ctrl+F5); a Meu dia antiga continua no menu, em 'Meu dia (como era)'."
