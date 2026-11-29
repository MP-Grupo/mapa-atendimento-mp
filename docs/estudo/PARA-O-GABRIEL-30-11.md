# Para o Gabriel ler em 30/11 (escrito em 29/11, às 17h45)

## (a) O que subiu hoje

- **Atualização das 20h05: os Pacotes 64 a 70 também subiram**, entre 19h43 e 20h02, na ordem 66 → 65 → 68 → 70 → 69 → 67 → 64, porque você mandou publicar antes de pegar a estrada. Banco na rev 990 antes e depois de cada um; os quatro abriram sem erro em cada arquivo unido. A parte (b) abaixo descreve cada um; a parte (d) virou histórico. **Aviso à equipe (mande no grupo):** "Mapa atualizado: feche e abra o app (ou Ctrl+F5). Novidades: menu lateral novo com contadores, telas no mesmo padrão com Filtrar e Ordenar, janelas novas, régua de ligações no caso, página O que mudou (leia a faixa verde), Exportar nas listas, Atrasadas em um clique e Modelos de tarefa em três abas. Ellen: Cliente novo do WhatsApp no + Criar." Desfazer qualquer um: `git revert -m 1 <merge>` (merges no ESTADO).
- **Duas coisas continuam só esperando você** (nada foi aplicado): o conteúdo das 8 sequências (c.2) e o agrupamento do menu (c.1).
- **Pacote 63 · Cliente novo do WhatsApp** foi ao ar às 17h37 (merge `f4d13b0`), com o seu "aprovado". A Ellen ganhou um botão para cadastrar o cliente no dia em que o grupo do WhatsApp nasce: nome, assunto e dono; o Mapa cria a pessoa e o caso em "1. Contato". Enquanto a conversa fica só no grupo, o caso não aparece em nenhum "Parados"; quando o caso muda de etapa, ou quando alguém clica "Cliente veio para a esteira" dentro do caso, ele passa a contar como qualquer outro. Onde está: menu **+ Criar** (primeiro item), topo de **Atendimentos e casos**, atalho na **Hoje** da Ellen e na sua.
- Banco antes e depois: revisão 990, 51 seções, mesmos números. Nada mudou nos dados. Desfazer em 1 passo: `git revert -m 1 f4d13b0` no `main`.
- **Aviso de 1 linha para a equipe (mande no grupo):** "Mapa atualizado: feche e abra o app (ou Ctrl+F5). Ellen: novo botão **Cliente novo do WhatsApp** no + Criar e na sua Hoje: nome, assunto e dono, e o Mapa cria a pessoa e o caso; enquanto o cliente está só no grupo, o caso não conta como parado."
- Além do 63, hoje subiram pela sessão da tarde os Pacotes 53 a 62 (já estão no ESTADO).

## (b) Os Pacotes 64 a 70 (publicados às 19h43 a 20h02)

- **64 · Esqueleto de tela e lateral nova.** Tarefas, Atendimentos e casos e Cobranças ficam na mesma ordem (caminho › título › busca, Filtrar e Ordenar › visão › botão principal), e a lateral ganha ícones finos, contadores vermelhos e o recolher só ícones. Muda para todos; nada grava. Print: `p64-1-tarefas-esqueleto-lateral.jpg` (e `p64-6-lateral-recolhida.jpg`).
- **65 · O que mudou.** Página com as novidades (o que mudou, como usar, por que importa), contador de não lidas no menu e uma faixa "Novidade" na tela que mudou, que cada pessoa fecha. Muda para todos; grava só o "já li" de cada um. Print: `p65-1-faixa-hoje.jpg` e `p65-2-pagina.jpg`.
- **66 · Caso com tudo ligado.** No alto do caso, uma régua leva em um clique a pessoa, tarefas, prazos, cobranças, pasta, recados, análise e decisões; da tarefa, do prazo e da cobrança volta-se ao caso e à pessoa; botão "Copiar ONDE ESTAMOS" no caso e em Parados no seu nome. Muda para todos (Cobranças só para quem pode; Decisões só você); nada grava. Print: `p66-1-caso-ligacoes.jpg` e `p66-4-tarefa-ligada.jpg`.
- **67 · Modelos em tudo.** Em Tarefas, uma janela só com Modelo (uma tarefa pronta), Sequência (várias em ordem, com dono e prazo) e Recorrente; as 8 sequências da esteira aparecem como sugestões e só entram quando alguém clica Adicionar. Muda para quem cria tarefas; grava só quando a pessoa usa. Print: `p67-1-modelos-abas.jpg` e `p67-2-sequencias-sugeridas.jpg`.

- **68 · Padrão das janelas.** Toda janela que abre (caso, tarefa, prazo, cobrança, pessoa, + Criar e as outras) ganha a mesma moldura das telas: caminho › título › fechar no alto, corpo que rola com cada seção num cartão, botões fixos embaixo. Era o que você apontou no print do caso criminal. Muda para todos; só moldura, nada grava. Print: `p68-1-janela-caso.jpg` e `p68-2-janela-tarefa.jpg`.
- **69 · Tarefas: pequenos do Juridiq + "sem contrato".** Chip "Atrasadas (n)" de um clique; quem criou a tarefa recebe um post-it quando outro conclui; lápis para renomear no cartão; duas datas também na Lista; casos em produção sem "Contrato assinado" ganham a etiqueta "sem contrato" e um grupo nos Alertas da Central (hoje 25, a carteira antiga). Print: `p69-1-chip-atrasadas.jpg` e `p69-4-central-sem-contrato.jpg`.
- **70 · Exportar nas listas.** Botão Exportar em Tarefas, Atendimentos e casos, Prazos e Pessoas: baixa uma planilha .csv (abre no Excel) com o que a tela mostra, respeitando os filtros. Lembrete: planilha com nome de cliente fica só no seu computador ou em Dropbox/backup. Print: `p70-1-exportar-tarefas.jpg`.
- **64, a mais:** o esqueleto entrou também em Prazos, Pessoas, Agenda, Processos administrativos, Lembretes, Recados, Bloco rápido e Ideias; os nomes longos da lateral quebram em duas linhas. Print: `p64-10-prazos-esqueleto.jpg`.

Os prints estão em `C:\Users\gabri\mapa-estudo\prints\`. A cópia de estudo de cada ramo abre em `http://localhost:5505/?como=Gabriel` depois de `git checkout <ramo>` e `bash C:/Users/gabri/mapa-estudo/atualizar.sh`.

## (c) Decisões que esperam por você

1. **Agrupamento do menu**, item por item: [MENU-AGRUPAMENTO-PROPOSTA.md](MENU-AGRUPAMENTO-PROPOSTA.md). Nada some; só muda de grupo. Até você aprovar, o Pacote 64 mantém os grupos de hoje.
2. **As 8 sequências de tarefas e as 4 perguntas** (donos padrão Alan ou Evaldo; audiência contar para a frente ou para trás; régua de 30 dias validar com o Evaldo; manter ou trocar o modelo antigo): [SEQUENCIAS-PROPOSTA.md](SEQUENCIAS-PROPOSTA.md).
3. **A fila do que trazer do Juridiq**, com "já tem?" e tamanho de cada item: [JURIDIQ-O-QUE-TRAZER.md](JURIDIQ-O-QUE-TRAZER.md). Só para ordenar as próximas rodadas; nada foi construído.
4. Pequena: onde fica o "já li" do O que mudou. Está em `prefs[pessoa].novidades`, dentro do que já existe (sem seção nova). Se preferir uma seção própria, diga.

## (d) Ordem em que foram publicados (histórico) e o risco de cada um

1. **66 · Caso ligado** primeiro. Risco baixo: só leitura e navegação; se algo falhar, falha um botão da régua, o resto do caso continua. Desfazer em 1 passo.
2. **65 · O que mudou** em seguida. Risco baixo: grava só `prefs[pessoa].novidades` quando alguém clica Li; a faixa pode incomodar no começo, mas fecha com um ×. Antes de publicar, eu acrescento as novidades 63 a 67 na lista.
3. **67 · Modelos** depois. Risco baixo a médio: troca a janela dos botões Modelos e Recorrentes; nada entra nos dados sem clique. Publicar só depois de você aprovar o conteúdo das sequências, senão as sugestões aparecem sem valer.
3a. **68 · Padrão das janelas** logo depois do 65. Risco baixo a médio: muda a moldura de todas as janelas de uma vez, mas não o conteúdo; se algo ficar estranho numa janela rara, desfazer é 1 passo. Publicar antes do 64 (combinam) e conferir no arquivo unido com o 66 (a régua do 66 passa a ficar dentro do corpo da janela).
3b. **70 · Exportar** em seguida. Risco baixo: só lê e baixa um arquivo; nada grava.
3c. **69 · Tarefas** depois. Risco baixo a médio: grava o título renomeado e um post-it automático; a etiqueta "sem contrato" vai aparecer em 25 casos antigos, então vale avisar o Alan e o Evaldo que é dado real, não erro.
4. **64 · Esqueleto e lateral** por último. Risco médio: é o que mais muda de cara para todo mundo (lateral, barra de cima, três telas); o Ordenar e o Filtrar são novos para a equipe. Vale avisar antes e, se preferir, publicar numa manhã em que você possa ver a reação. Também é o que mais depende da lista do menu aprovada (não precisa esperar por ela, mas fica mais redondo junto).

Resumo da ordem: **66 → 65 → 68 → 70 → 69 → 67 → 64.** Todos têm desfazer em 1 passo (`git revert -m 1 <merge>`), nenhum cria, remove ou renomeia seção de dados, e cada um sobe sozinho, com cópia e contagem antes e depois.

## (e) Revisão depois da publicação: o que mais falta (20h10)

1. **Um clique seu, hoje ou amanhã: Aparência › Folha › Aplicar para todos.** Sem isso a Ellen, o Alan e o Evaldo veem a barra antiga fora da Hoje; o visual novo inteiro (lateral com ícones e contadores) só aparece para você.
2. **Nomes completos de cliente** ainda aparecem em Tarefas › Por cliente, na lista de Pessoas e na busca: a regra é inicial ou primeiro nome. Pequeno; faço numa ficha própria quando você aprovar.
3. **Sugestões de sequência já estão visíveis** na janela Modelos (aba Sequência). Só entram se alguém clicar em Adicionar. Se preferir que fiquem escondidas até você aprovar a lista, é uma linha; diga.
4. **25 casos "sem contrato"** vão aparecer na Central e na esteira: é a carteira antiga, não erro. Se quiser só casos recentes, é uma linha.
5. **Contador de Prazos na lateral** conta prazos até 3 dias (como a barra antiga). Se preferir só vencidos, uma linha.
6. Continuam com você: agrupamento do menu, conteúdo das sequências, Atribuir em lote na Central (47 casos e 80 cobranças sem dono), Fichas 17 e 18, audiência de 24/11, cobrança F. T. L., 14 tarefas da Ellen, Transcritor, DJEN; segunda, o Alan testa o eproc.
7. Próxima rodada sugerida (pequenos da fila do Juridiq): filtros de período e contadores nas listas, calendário da Hoje marcando atrasos, selo "atrasado há N dias", 3 versões por mensagem pronta.

Detalhe no HANDOFF, seção "Revisão de 29/11, 20h10".
