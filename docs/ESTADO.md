# Estado atual do Mapa

Atualizado em 29/11/2026, 15h55 (ver `docs/HANDOFF-2026-11-28.md`, seção 0). No ar: **até o Pacote 61** (Ficha 16 publicada às 15h35 a 15h49; Pacote 60 às 16h14; Pacote 61 às 16h27). Banco na **rev 989** (51 seções); cópia exata do banco (rev 989) em `Dropbox/backup/Mapa/2026-11-29-1612.json`, gerada só lendo o banco e conferida pela impressão digital do documento inteiro. Regra de status de `fechamento_itens` ampliada em 29/11 às 15h00 (Ficha 15, concluída).

## Em teste, não publicado (28/11)

- ~~Pacote 61~~ **publicado em 29/11, 16h27** (merge `97cd6f5`; ver "Versão publicada" e `docs/fichas/FICHA-20-PACOTE-61-RECEPCAO-VERA.md`). Pendente: conferir no site a regra de uma vez por dia com o Gabriel.
- ~~Pacote 60~~ **publicado em 29/11, 16h14** (merge `c2e0b56`; ver "Versão publicada" e `docs/fichas/FICHA-19-PACOTE-60-HOJE-VISUAL-C.md`).
- ~~Pacotes 53 a 59~~ **publicados em 29/11, 15h35 a 15h49** (ordem 55 → 53 → 54 → 56 → 57 → 58 → 59; ver "Versão publicada" abaixo e `docs/fichas/FICHA-16-PACOTES-53-59.md`).
- **Ficha 15 · bug do fechamento: aplicada em 29/11 às 15h00** com o "aprovado" do Gabriel (o CHECK aceita `decidido` e `delegado`; 0 linhas alteradas; simulação sem gravar passou). Teste real feito às 15h13: a D9 ficou `decidido` no banco com a frase do Gabriel. **Concluída.** Desfazer em `docs/fichas/FICHA-15-BUG-STATUS-FECHAMENTO.md`.
- **3 propostas visuais da Hoje** (rodada visual, item 9): na cópia de estudo, com dados reais só em leitura: `http://localhost:5503/?como=Gabriel&visual=a` (calendário no centro), `&visual=b` (painel de cartões com números grandes) e `&visual=c` (ousada, com movimento e profundidade). Prints em `C:\Users\gabri\mapa-estudo\prints\visual-*.jpg`. **Escolha do Gabriel (29/11): a proposta C é a base**, com os números grandes e a lista "O que precisa de você hoje" da B e o calendário do mês da A como painel que abre; três correções registradas ("itens"; "desde DD/MM" sem quebra; título de caso só com inicial ou primeiro nome). Detalhe: `docs/estudo/HOJE-VISUAL-C.md`. Depois o estilo vai tela por tela, em teste.
- **Só desenho:** `docs/estudo/AGENTE-ANALISE-VIA-API.md` (primeiro agente pela API: Chamar na Equipe, Edge Function com chave em Secrets e teto, leitura do Dropbox, custo de ~US$ 0,76 a 1,76 por análise no Opus 5.5) e as Fichas 17 (13 prazos com nome completo) e 18 (renomear a coluna "5. Fechamento"), sem executar.
- Regras decididas em 29/11 já gravadas em `docs/ESTEIRA-COMPLETA.md` e `docs/pops/POP-TRIAGEM-E-RETORNO.md`.
- Desenhos prontos para decisão: `docs/estudo/VERA-ENTRADA-WHATSAPP.md` e `docs/estudo/AGENTE-COBRANCA-CONTATO.md`.
- Skill `casos-parados` ajustada no mesmo ramo (revisões em lote não contam como andamento; Protocolado com pendência entra na lista).
- O Pacote 35 foi publicado em 28/11 à noite (abaixo).
- **Ficha S1 · Sala:** SQL pronto em `docs/fichas/FICHA-S1-SALA.md`. **Adiada, sem data, por decisão do Gabriel em 28/11: a Rafa e a Lys precisam da Sala livre** (não são do grupo e não podem digitar senha). Nada da S1 foi rodado. Caminho possível quando voltar: o código ir embutido no link (`sala.html#c=CODIGO`, que o `sala.html` já lê e guarda), sem ninguém digitar nada. A porta segue aberta.
- Docs do dia (commit `5311112` na `main` e os do ramo) ainda sem push; sobem junto.

## Dados (28/11, à noite)

- **29/11, 15h00 (Ficha 15, com "aprovado"):** regra `fechamento_itens_status_check` ampliada com `decidido` e `delegado`; nenhuma linha alterada; simulação sem gravar passou; teste real feito às 15h13 (D9 gravada como `decidido`).
- Faxina gravada com "aprovado, lança": 8 tarefas de configuração concluídas (rev 950) e tarefa do Evaldo para 01/12 (rev 951). Gabriel deu baixa pela tela em 6 prazos vencidos do Protocolo (rev 957, evento "a informar"). Contagem igual à cópia das 22:29, exceto `tarefas` 159 → 160. Nada removido.
- Conferência só leitura na noite de 28/11 (sessão nova): banco na rev 957, 51 seções, contagem igual à cópia das 22:29 (fora `tarefas` 160 e `log` 1000); contra a base de 27/11 só subiu (`eventos` 22, `tarefas` 160). `meu_papel()` existe no banco; o SQL da Ficha S1 pode rodar como está. Nada gravado.

## Versão publicada

- **Pacote 61 · Recepção da Vera** — 29/11/2026, 16h27, merge `97cd6f5` no `main`, com "Aprovado, publica o Pacote 61" do Gabriel. Base: cópia `Dropbox/backup/Mapa/2026-11-29-1612.json` (rev 989; o banco não mudou até a publicação). Antes do envio, o arquivo unido passou pela trava de sintaxe e abriu na cópia de estudo como Gabriel, Ellen, Alan e Evaldo (recepção de cada um só com o que é seu), sem erro. Contagem depois: 51 seções, idêntica (rev 989). Site abre sem erro no console. Detalhe em `docs/fichas/FICHA-20-PACOTE-61-RECEPCAO-VERA.md`.
  - **Muda para todos:** a janela de entrada da Vera vira recepção no visual C: saudação com nome e data; primeiro, em destaque, o que está atrasado de quem entrou (tarefas e prazos vencidos, cliente em iniciais, há quantos dias; clicar abre o item); depois compromissos, prazos e, para o Gabriel, decisões do dia; um botão só, "Entrar". Aparece uma vez por dia, no primeiro acesso de cada pessoa (grava `prefs[pessoa].entrada.recepcaoEm`, campo novo no objeto que já existia; nenhuma seção nova); reabrir pelo botão "Recepção da Vera" no alto da Hoje ou em ⋯ › Recepção da Vera. A voz continua (⋯ › Entrada e Vera).
  - **Pendente:** conferir no site, com o Gabriel, que a primeira abertura grava `recepcaoEm` e que a segunda entra direto.
  - Desfazer: `git revert -m 1 97cd6f5` no `main`.
- **Pacote 60 · Hoje do Gabriel no visual C** — 29/11/2026, 16h14, merge `c2e0b56` no `main`, com "Aprovado, publica o Pacote 60" do Gabriel. Base: cópia `Dropbox/backup/Mapa/2026-11-29-1612.json` (rev 989, idêntica ao banco pela impressão digital). Antes do envio, o arquivo unido passou pela trava de sintaxe e abriu na cópia de estudo como Gabriel (visual novo, botões Visual clássico e Menos movimento), Ellen, Alan e Evaldo (Hoje igual à de antes, nenhum elemento do 60), sem erro. Contagem depois: 51 seções, idêntica à de antes (rev 989, nada mudou). Site abre sem erro no console. Detalhe em `docs/fichas/FICHA-19-PACOTE-60-HOJE-VISUAL-C.md`.
  - Só visual e organização da aba "Durante o dia" da Hoje do master real: faixa de abertura (relógio, data, resumo, primeira decisão), faixa da semana, números grandes, "O que precisa de você hoje", calendário do mês que abre e fecha, duas colunas e fileira de apoio; três correções (itens; "desde DD/MM" sem quebra; título de caso só com inicial ou primeiro nome, na exibição). Nada gravado; nenhuma seção criada, removida ou renomeada. Ellen, Alan e Evaldo não mudam.
  - Desfazer: `git revert -m 1 c2e0b56` no `main`.
- **Pacotes 55, 53, 54, 56, 57, 58 e 59** — 29/11/2026, 15h35 a 15h49, um por vez, nessa ordem, com "aprovado, publica" do Gabriel (sessão da tarde de 29/11). Base: cópia `Dropbox/backup/Mapa/2026-11-29-1534.json`, gerada pelo Claude só lendo o banco (rev 988): 47 seções idênticas à cópia das 14h01 pela impressão digital; `casos`, `tarefas`, `log` e `atualizadoEm` buscados do banco; impressão digital do documento inteiro conferida igual à do banco. Antes de cada envio, o `index.html` unido passou pela trava de sintaxe (`preparar.sh`) e foi aberto na cópia de estudo sem banco como Gabriel, Ellen, Alan e Evaldo, mais a tela de cada pacote (Hoje, caso, Central, Documentos por área, Como trabalhamos), sem erro. Contagem depois de cada um: 51 seções, nenhum número caiu (rev 988 → 989 às 15h44 por uso normal do Gabriel: `tarefas` 188 → 190, `log` 1013 → 1016; o resto idêntico). Merges no `main`: `a3c9718` (55, 15h35), `089a790` (53, 15h37), `d166a58` (54, 15h40), `2d40753` (56, 15h41), `5e86925` (57, 15h44), `1e22e88` (58, 15h46), `e794d2f` (59, 15h49). Site abre sem erro no console (tela de entrada). Detalhe em `docs/fichas/FICHA-16-PACOTES-53-59.md`.
  - 55: cartão "Parados no seu nome" na Hoje do Gabriel (casos dele sem registro há mais de 7 dias ou com tarefa dele vencida), marcar até 5 e copiar um só comando DESAFOGA. 53: as Decisões de hoje mostram a análise do agente (resumo em 3 linhas, Abrir pasta, Abrir caso) e as opções do agente viram botões com obs, gravando `decidido` na tabela `fechamento_itens`. 54: no topo do caso, o último andamento do agente e o estado da conversa (aguardando você · D#, aguardando equipe · nomes ou sem pendência), respeitando quem vê. 56: Central com 4 indicadores (em produção no nome do Gabriel, análises aguardando decisão, casos sem responsável jurídico, cobranças sem dono) e aba Atribuir em lote (Simular; grava só com "aprovado"; desfazer por lote). 57: Recados deste caso, Deixar recado e botão Texto de status (monta o texto para copiar; nunca envia). 58: Ajustes › Documentos por área (lista padrão editável por área em `biblioteca.docsArea`; sócios editam, demais leem). 59: Como trabalhamos, etapas 9 e 10 com o conteúdo decidido pelo Gabriel, sem nomes.
  - Nenhuma seção criada, removida ou renomeada; só o 56 (com "aprovado" na tela) e o 58 (ao salvar uma lista) gravam no documento; o 57 grava post-its com o campo `caso`.
  - Desfazer um: `git revert -m 1 <merge>`. Blocos no fim do `index.html`, na ordem 36, 40, 39, 38, 37, 45, 44, 42, 43, 41, 48, 46, 47, 39b, 50, 51, 52, 49, 55, 53, 54, 56, 57, 58, 59.
- **Pacotes 39b, 50, 51, 52 e 49** — 29/11/2026, 13h20 a 13h31, um por vez, nessa ordem, com "aprovado, publica" do Gabriel. Base: cópia de 29/11 13h14 em `Dropbox/backup/Mapa` (contagem idêntica ao banco na rev 965). Antes de cada envio, o `index.html` unido passou pela trava de sintaxe e foi aberto na cópia de estudo sem banco (Gabriel, Ellen, Alan e Evaldo, mais as telas Atendimentos e casos, Cobranças, Prazos e a Central com as 4 abas), sem erro. Contagem depois de cada um: 51 seções, nenhum número caiu (rev 965 → 967 às 13h24 por uso normal: `log` 1021 → 1026, `tarefas` 167 → 170; o resto idêntico). Merges no `main`: `e429c48` (39b, 13h20), `25eb5b7` (50, 13h23), `1d4de7b` (51, 13h25), `5ead011` (52, 13h27), `0e6408d` (49, 13h30). Site abre sem erro no console. Detalhe em `docs/fichas/FICHA-14-PACOTES-49-52.md`.
  - 39b: o verificador de versão pergunta só a etiqueta do arquivo (0 KB) e a primeira verificação passa para 60 s. 50: quem recebe o caso confirma em 1 dia útil (alerta ao Gabriel); liberação com item faltando só pelo Gabriel, com motivo e pendências; aviso ao cliente; ficha de 1 página. 51: Evaldo abre a mesma Hoje do Alan; kit judicial aprovado por Gabriel, Alan ou Evaldo; bloco Minuta do agente no caso. 52: audiências novas nascem com o Gabriel, botão para puxar as sem dono, cartão na Hoje dele e roteiro de preparação; a Ellen avisa o cliente depois de cada protocolo. 49: Central de controle só para o Gabriel (semana por pessoa, alertas, produção com "quero ver antes de protocolar", acessos só leitura: nenhuma permissão mudou).
- **Pacotes 48, 46 e 47** — 29/11/2026, 12h58 a 13h03, um por vez, nessa ordem, com "aprovado, publique" do Gabriel depois do reinício. Base: cópia de 28/11 23:53 (idêntica ao banco na rev 960; a cópia nova que o Gabriel disse ter salvo não apareceu em `Dropbox/backup/Mapa` até 13h05). Contagem antes e depois de cada um: 51 seções, nenhum número caiu; o banco passou de 960 a 962 às 12h59 por uso normal (`log` 1000 → 1007, `tarefas` 160 → 162). Merges no `main`: `f5add72` (48), `5779dd5` (46), `36ddbeb` (47); site abre sem erro no console. Novo no `publicar.sh`: trava de sintaxe (`checar_js.py`, `node --check` em cada bloco de script do `index.html` unido) antes de qualquer commit. Detalhe em `docs/fichas/FICHA-13-PACOTES-46-48.md`.
  - 48: em cada agente da tela Equipe, duas linhas "Faz" e "Nunca" (texto de `docs/agentes/`). 46: a mensagem de documentos deixa de dizer "já começamos o estudo" e avisa que o prazo do retorno começa quando todos chegarem; no cartão e no caso, "retorno: meta DD/MM · limite DD/MM" (5 e 7 dias úteis). 47: cada etapa do Como trabalhamos abre por dentro em 8 partes (Prazos, Documentos, Mensagens prontas, Decisões, O agente, Pasta do cliente, Um caso real, O dia de cada um); 13 textos continuam "a escrever com o Gabriel".
- **Pacotes 45, 44, 42, 43 e 41** — 29/11/2026, 11h46 a 11h51, um por vez, nessa ordem, com "aprovado, publica" do Gabriel, cópia das 23:53 (igual ao banco, rev 960, que não mudou desde então) e contagem igual antes e depois de cada um (51 seções). Merges no `main`: `57c8fa5` (45), `5daf119` (44, também `sala.html`), `c778003` (42), `7f25268` (43), `512549a` (41). Detalhe em `docs/fichas/FICHA-12-PACOTES-41-45.md`.
  - 45: tela Como trabalhamos (10 etapas em cartões). 44: tela Equipe (pessoas na cor de cada uma, 10 agentes com Chamar, pendentes; a seção `agentes` nasce na primeira abertura pelo master: 51 → 52 seções, esperado). 42: colar a transcrição da consulta e montar o resumo em 3 partes. 43: Fechou / Não fechou no Retorno, Ellen prepara contrato, procuração e boleto; Ellen vê o Protocolo da semana para acompanhar e cobrar. 41: Passar ao jurídico com o pacote de 9 itens, quem conduz e aviso a quem recebe.
  - Desfazer um: `git revert -m 1 <merge>`. Blocos no fim do `index.html`, na ordem 36, 40, 39, 38, 37, 45, 44, 42, 43, 41.
- **Pacotes 37, 38, 39 e 40** — 28/11/2026 23h56 a 29/11 00h01, um por vez, na ordem 40 → 39 → 38 → 37, com "aprovado, publica" do Gabriel, cópia das 23:53 (`mapa-atendimento-copia-2026-11-29T02h53.json`) e contagem igual antes e depois de cada um (51 seções, rev 960). Merges no `main`: `09e2d51` (40), `eb45df6` (39), `7a0a1a7` (38), `36ab1dd` (37). Detalhe em `docs/fichas/FICHA-10-PACOTES-37-40.md`.
  - 40: só iniciais nos cards do Protocolo e nas linhas de Prazos (exibição). 39: faixa "Versão nova do Mapa disponível · Clique para atualizar" e limpeza do estilo guardado no aparelho. 38: responsável da cobrança em 1 clique, "Cumprida" visível em Prazos, selecionar várias tarefas e delegar de uma vez. 37: pasta padrão no Drive, lista de documentos por área, "Documentos a cobrar" (D+3, D+5, D+10) na Hoje da Ellen.
  - Desfazer um: `git revert -m 1 <merge>` do pacote. Os blocos ficam no fim do `index.html`, na ordem 36, 40, 39, 38, 37.
- **Pacote 36 · Decisões de hoje + faxina guiada** — 28/11/2026, 23h40, commit de merge `e6d8a29` no `main` (código em `920d074`; ver `docs/fichas/FICHA-09-DECISOES-FAXINA.md`). Junto: `CLAUDE.md` ganhou a seção "Autonomia por faixa" (`cf53b09`) e a skill `casos-parados` ajustada.
  - Só na Hoje do Gabriel: cartão "Decisões de hoje" (D# do fechamento com Decidir, Delegar e Nova data) e "Faxina das atrasadas" (vencidas por caso, grupo Sem data, arquivar com nota). Nada muda para Ellen, Alan e Evaldo.
  - Cópia das 23:34 em `Dropbox/backup/Mapa/mapa-atendimento-copia-2026-11-29T02h34.json`; contagem igual antes e depois (51 seções, rev 959).
  - Desfazer: `git revert -m 1 e6d8a29` no `main`.
- **Pacote 35 · Prazos adiantados + caso no prazo** — 28/11/2026, 23h, commit de merge `bb04cdd` no `main` (código em `bc29d2a`; ver `docs/fichas/FICHA-08-PRAZOS-ADIANTADOS.md`, seção 7). Antecipado de domingo para sábado à noite com "aprovado, publica" do Gabriel.
  - Ficha do caso: nº do processo, responsável jurídico (Alan ou Evaldo), "Em conjunto com o Grupo" e seção "Prazos deste caso". Prazo: select "Caso no Mapa" (`casoId`). Importar semana: aliases `tipo`, `eproc`, `caso`, `grau`. Card da semana, card completo e Sala do Alan: botão "Abrir no eproc", selo "minuta pronta, validar", caso ligado; ao marcar Peça pronta com minuta, pergunta "o que você mudou?" (`prot.ajuste`).
  - Tudo aditivo, dentro de `casos[]` e `prazos[].prot`. Nenhuma seção criada, removida ou renomeada; o pacote não grava nada sozinho. Cópia das 22:57 em `Dropbox/backup/Mapa/`; contagem igual antes e depois (51 seções, rev 958).
  - **Pendente:** o Alan testa o link do eproc na segunda (se não abrir logado, muda uma linha em `protEprocUrl`).
  - Desfazer: `git revert -m 1 bb04cdd` no `main`.
- **Pacote 34 · Casa Folha** — 28/11/2026, commits `9020de3` e `fcc34d5` (34.1: barra e topo sempre nos tons da Folha, faixa do app sem o verde) no `main` (ver `docs/fichas/FICHA-07.md`).
  - Barra lateral fixa em Folha nas telas largas (o botão Menu recolhe e abre; em tela estreita continua a gaveta), conteúdo encostado na barra, canto direito só com "+ Criar", "Recados" e o botão com o nome da pessoa (tema, salvamento, Desfazer, Salvar, Vera, Como usar, Ver como, Aparência, Painel e dados, Instalar, Trocar de usuário). Tela de entrada em Folha.
  - Só visual. Nenhuma seção criada, removida ou renomeada; nada gravado no banco (rev 947 antes e depois). Lembranças novas só no aparelho: barra aberta/recolhida e visual aplicado.
  - **Pendente do Gabriel:** em Aparência, escolher Folha e "Aplicar para todos" (a aparência da equipe no banco ainda é "Vidro", por isso o Mapa ainda abre com as araucárias fora da tela Hoje).
  - Desfazer: reverter o commit `9020de3`.
- Anterior: **Pacote 33 · Sala do Alan** — 28/11/2026, commit `7f74888` no `main` (ver `docs/fichas/FICHA-06.md`).
  - O Alan passa a entrar na tela **Hoje** com o conteúdo dele: Protocolo de hoje e da semana (quadro por dia, "Protocolei / não vou hoje", Radar), esteira do Jurídico com o roteiro da etapa (o de "Em produção" é rascunho, a fechar com o Alan), casos parados, prazos a conferir e dos próximos 14 dias, tarefas; resumo do dia vai ao Gabriel como recado.
  - A Meu dia antiga continua no menu dele. Gabriel, Ellen e Evaldo não mudam. Menu do Alan mantém "Só sócios" e Painel e dados.
  - Gravações novas só em `prefs["Alan"].dia` e em post-its comuns. Nenhuma seção criada, removida ou renomeada; nenhum campo novo no caso. Contagem igual à base (banco na rev 947 antes e depois).
  - Desfazer: reverter o commit `7f74888`.
- Anterior: **Pacote 32 · Hoje da Ellen** — 28/11/2026, commit `0bb7df8` no `main` (ver `docs/fichas/FICHA-05.md`).
  - A Ellen passa a entrar na tela **Hoje** (Começar, Durante e Encerrar o dia) com o conteúdo dela: recados, agenda do Gabriel, clientes parados, documentos, 3 tarefas; esteira por etapa com o roteiro; resumo do dia vai ao Gabriel como recado.
  - A Meu dia antiga continua no menu dela ("Meu dia (como era)"). Gabriel, Alan e Evaldo não mudam.
  - Gravações novas só em `prefs["Ellen"].dia` e em post-its comuns. Nenhuma seção criada, removida ou renomeada. Contagem igual à base antes e depois (banco na rev 947).
  - Desfazer: reverter o commit `0bb7df8`.
- Anterior: **Pacote 31 · Visual Folha e tela Hoje** — 28/11/2026 (ver `docs/fichas/FICHA-04.md`).
  - Linguagem visual **Folha** (clara e escura) na Aparência; a equipe só vê ao "Aplicar para todos".
  - Tela **Hoje** (Começar, Durante e Encerrar o dia), só para o master; a Meu dia antiga continua.
  - Com a Folha ligada: barra de cima fina com Menu, Voltar e ⋯; Recados no lugar dos post-its; Agenda, Atendimento, Prazos e Cobranças afinados.
  - "Onde parei" e as 3 prioridades ficam em `prefs[pessoa].dia`. Nenhuma seção criada, removida ou renomeada.
- Anterior: Pacote 30 · Tarefas e casos por cliente — 24/11/2026, commit `18a28ac`.
- Site publicado pelo GitHub Pages a partir do `main`.

## Últimas fichas

- **Ficha 20** — Pacote 61, Recepção da Vera (29/11/2026, publicado às 16h27).
- **Ficha 19** — Pacote 60, Hoje do Gabriel no visual C (29/11/2026, publicado às 16h14).
- **Ficha 18** — Renomear a coluna "5. Fechamento" (29/11/2026, desenho).
- **Ficha 17** — 13 prazos com nome completo gravado (29/11/2026, desenho).
- **Ficha 16** — Pacotes 53 a 59, agente que desafoga + pendências (29/11/2026, publicados às 15h35 a 15h49).
- **Ficha 15** — Bug do fechamento: CHECK de status (29/11/2026, aplicada às 15h00 e concluída às 15h13).
- **Ficha 14** — Pacotes 49 a 52 e 39b (29/11/2026, publicados às 13h20 a 13h31).
- **Ficha 13** — Pacotes 46 a 48 (29/11/2026, publicados às 12h58 a 13h03).
- **Ficha 12** — Pacotes 41 a 45 (publicados em 29/11/2026).
- **Ficha 11** — tela Equipe com os 10 agentes (aprovada em 29/11/2026; construída como Pacote 44).
- **Ficha 10** — Pacotes 37 a 40 (publicados em 29/11/2026).
- **Ficha 09** — Pacote 36, Decisões de hoje + faxina guiada (publicada em 28/11/2026).
- **Ficha 08** — Pacote 35, Prazos adiantados + caso no prazo (S2), publicada em 28/11/2026. **Ficha S1** (Sala) adiada sem data.
- **Ficha 07** — Pacote 34, Casa Folha: barra lateral, menu da pessoa e tela de entrada (28/11/2026).
- **Ficha 06** — Pacote 33, Sala do Alan (28/11/2026). Seis decisões tomadas como rascunho (ver a ficha), o Gabriel pode mudar.
- **Ficha 05** — Pacote 32, Hoje da Ellen (28/11/2026).
- **Ficha 04** — Pacote 31, visual Folha e tela Hoje (28/11/2026).
- **Ficha 01** — cópia de segurança e contagem dos dados (27/11/2026). Contagem-base em `docs/CONTAGEM-BASE.md`.
- Fichas 02 e 03 não foram executadas (a 03 foi substituída pelo rumo do Pacote 31).

## Obra em andamento (ver `docs/pops/` e `docs/desenhos/`)

- Planta do escritório virtual em 9 salas e ordem dos pacotes 31 a 39.
- POPs: Triagem e retorno (falta aprovar o modelo do relatório), Distribuição dos casos (pronto), Repasse ao Jurídico (rascunho), Cobrança extrajudicial (7 perguntas abertas), Pessoas e funções, Agentes do escritório.

## Pendências

- **Do Gabriel (28/11):** marcar a audiência de 24/11 como cumprida; trocar o responsável da cobrança F. T. L. × S. S. para Evaldo; Aparência › Folha › Aplicar para todos; decidir as 14 tarefas para a Ellen (`docs/estudo/LOTE-FAXINA-2026-11-28.md`); testar o Transcritor modo pasta; agendar "Vera · Casos parados" segunda 7h (as skills já estão instaladas); testar o DJEN no navegador.
- **Do Gabriel, confirmadas na noite de 28/11:** marcar a audiência de 24/11 como cumprida; trocar o responsável da cobrança F. T. L. para o Evaldo; aplicar a Folha para todos; decidir as 14 tarefas da Ellen; testar o Transcritor modo pasta.
- **Segunda 30/11:** Alan testa o link do eproc e confirma as intimações dos 6 prazos baixados (o Protocolar marcou como vinculadas sem conferência no eproc; preencher o nº do evento). Na semana de 30/11, P1 e P2 vencem na segunda, 30/11, e P14 vence na terça, 01/12.
- **Nomes completos de partes nos cards do Protocolo** (regra: só iniciais ou primeiro nome): faxina futura, com ficha própria.
- A pasta `.claude/` fica fora de qualquer commit.
- **Revisão do Mapa**: reorganização do menu (34 telas → 10) e limpeza, aguardando aprovação item por item. Fluxos e Painel e dados não saem.
- **Repositório privado** (plano Team do GitHub, US$ 4/mês): decisão do Gabriel.
- Versão para celular: planejada, ainda sem ficha.
- Próximos pacotes: menu em salas; Atendimento com o POP de cada etapa; Cobrança (régua C e alçada por credor); Equipe; Gestão; Manuais e método; agentes do Mapa apontando para as skills do Cowork. Validar POPs de Cobrança e Repasse com Alan e Evaldo; fechar com o Alan o roteiro de "Em produção" (hoje rascunho na Hoje dele).
- Um caso do Jurídico tem um nome de pessoa no campo "área": o Gabriel corrige à mão quando quiser (não mexido).
- Decidido em 28/11: primeiro contato com a Ellen. Falta: aprovar o modelo do "breve relatório" (5 partes) e responder as 7 perguntas da Cobrança (alçada, conflito, quem envia, D+30, valor mínimo, prestação de contas, 80 cobranças Ellen→Evaldo).
