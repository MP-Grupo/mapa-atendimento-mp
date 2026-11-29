# Ficha 22 · Pacote 64 · Esqueleto único de tela, lateral nova, busca global e + Criar (Rodada D, item 1 · 29/11/2026, em teste)

**Pedida por:** Gabriel (Rodada D, item 1): toda tela com a mesma ordem (caminho › título › busca, Filtrar e Ordenar › troca de visão › botão principal à direita); lateral com grupos, ícones de traço fino, item ativo destacado, contador vermelho só onde há pendência e botão de recolher para só ícones; barra de cima com busca global (casos, pessoas, tarefas) e um "+ Criar" único com menu agrupado. Medidas de referência dele; onde o visual C já define, vale o visual C. Começar por Tarefas, Atendimentos e casos e Cobranças.

**Situação:** ramo `pacote-64-esqueleto-telas` (sai do `main` `14879cf`), testado na cópia de estudo sem banco como Gabriel, Ellen, Alan e Evaldo, sem erro no console. **Publicada no `main` em 29/11/2026, 20h02** (merge `37c3b7e`), com o "faça a publicação do que você levantou até agora" do Gabriel (que já tinha ido para a estrada; nada mais podia ser aprovado item a item). Rito: banco na rev 990 antes e depois (igual à cópia das 16h44, mesma impressão digital), `preparar.sh`, teste dos quatro no arquivo unido (sem erro), `confirmar.sh` (Pages em 50 s), contagem depois idêntica. Desfazer: `git revert -m 1 37c3b7e`. A proposta de agrupamento do menu está em `docs/estudo/MENU-AGRUPAMENTO-PROPOSTA.md`, para aprovar item por item; **não foi aplicada**.

## O que faz

1. **Esqueleto nas 3 telas** (Tarefas, Atendimentos e casos, Cobranças), reorganizando o que cada uma já tem, sem tirar nada: linha 1, o caminho ("Hoje › Tarefas"); linha 2, o título, os botões secundários (Recorrentes, Modelos, Revisar antigas, Colunas, Quem acessa, Exportar planilha…) e o **botão principal à direita** (Nova tarefa, Novo caso, Nova cobrança); linha 3, a **busca** da tela, **Filtrar** (os selects de sempre, agora num menu que abre, com o número de filtros ligados e "Limpar filtros"), **Ordenar** (novo: Tarefas por data, mais recentes, pessoa ou título; casos por tempo na etapa, mais recentes, cliente ou título; cobranças por próxima ação, valor devido, devedor ou mais recentes) e, à direita, a **troca de visão** que já existia (Por cliente / Quadro / Lista; Por cliente / Por etapa). O texto de explicação da tela continua no balão do título (passar o mouse).
2. **Ordenar só reordena os cartões na tela** (nada grava); a escolha vale enquanto a pessoa está na tela. Em Tarefas na visão "Por cliente" o Ordenar não tem efeito (os quadros são por cliente).
3. **Lateral da Folha** (a que o Gabriel vê): 220 px; item de 36 px, cantos 8, 9 px de respiro lateral, 11 px entre ícone e nome; texto 14 px, peso 400 (500 no ativo); ativo na cor de destaque com fundo a 15%; **ícones de contorno, 18 px, traço 1,75** (os mesmos da barra antiga, mais alguns desenhados para Hoje, Semana, WhatsApp, Anotar, Financeiro, Perfis, Biblioteca, Manual, Trilha e Guia); título de grupo 12 px, peso 500, 60%, sem maiúsculas forçadas; **contador vermelho** (pílula de 20 px, 11 px negrito) só onde há pendência: Tarefas (atrasadas de quem entrou), Prazos (até 3 dias, como o Mapa já contava), Recados, Pedidos e Central (os números que a barra antiga já calculava). O botão "‹" **recolhe para só ícones** (60 px, com os contadores no canto); "›" abre de novo; a escolha fica só no aparelho (`localStorage mp-p64-mini`). A barra antiga (quem ainda está na aparência Vidro) recebe as mesmas medidas.
4. **Barra de cima:** 56 px com linha fina; "Buscar…" abre a busca global (Ctrl K), que agora acha também **pessoas, casos, tarefas abertas e cobranças** (estas só para quem tem acesso), além do que já achava (fluxos, mensagens, ideias). Clicar abre a ficha, o caso, a tarefa ou a cobrança.
5. **+ Criar agrupado:** Cliente e caso (Cliente novo do WhatsApp quando o Pacote 63 estiver no ar, Pessoa, Caso); Trabalho do dia (Tarefa, Compromisso, Prazo fatal, Lembrete); Recados e ideias (Post-it, Notinha, Pedido, Ideia); Cobranças e documentos (Cobrança, Documento, Processo administrativo). O que outro pacote acrescentar cai em "Outros".
6. **Cartões** nas 3 telas: cantos 6, borda 1, 14 px de respiro, sem sombra. Botão principal com 32 px, cantos 8, texto 14 peso 500. **Fonte:** a do visual C (Geist), sem troca.
7. **Nada removido, escondido ou renomeado.** Os grupos e nomes do menu são os de hoje; a mudança de agrupamento espera a aprovação da lista.

8. **Estendido às demais telas (29/11, 18h, commit `d1785bc`):** o mesmo esqueleto entrou em **Prazos e publicações**, **Pessoas** (com Ordenar: nome, mais recentes, mais casos), **Agenda**, **Processos administrativos**, **Lembretes**, **Recados**, **Bloco rápido** e **Ideias**. Em cada uma, o que a tela já tinha de busca, filtros e troca de visão vai para a barra; o que não tem, não aparece. Prints `p64-10-prazos-esqueleto.jpg`, `p64-11-pessoas-esqueleto.jpg`, `p64-12-processos-adm-esqueleto.jpg`.

## O que grava

Nada no documento de dados. No aparelho: só `mp-p64-mini` (lateral recolhida ou aberta). Nenhuma seção criada, removida ou renomeada.

## Testes feitos (cópia de estudo, 29/11, 17h05 a 17h10)

- Gabriel: Tarefas, Atendimentos e casos e Cobranças no esqueleto; Filtrar abre com áreas e pessoas; Ordenar por título reordena o quadro; + Criar agrupado; busca "Miguel" devolve pessoa, 7 casos e tarefas; lateral recolhe para só ícones e volta; tema claro e escuro.
- Ellen: lateral dela (menu da equipe) com ícones e contadores (8 tarefas, 14 prazos); Alan e Evaldo abrem sem erro.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p64-1-tarefas-esqueleto-lateral.jpg` a `p64-8-cobrancas-escuro.jpg`.

## Travou / fora do escopo

- Nomes longos de tela quebram em até duas linhas na lateral de 220 px (ajuste de 29/11, 17h45, commit `19b95ac`, a pedido do Gabriel); o nome inteiro também fica na dica ao passar o mouse. Renomear só com a lista aprovada.
- O Ordenar reordena o que está na tela; não muda a ordem gravada nem a de outras telas.
- As demais telas (Prazos, Pessoas, Documentos, Agenda…) continuam com o cabeçalho antigo até a próxima rodada, tela por tela.
- Contadores da lateral usam os cálculos que já existiam na barra antiga (inclusive "Prazos em até 3 dias"); se o Gabriel quiser só vencidos, é uma linha.

## Publicação

Só com "aprovado, publica", depois do Pacote 63: cópia nova do banco, `preparar.sh pacote-64-esqueleto-telas`, teste dos quatro, `confirmar.sh "Pacote 64" "<mensagem>"`, contagem igual depois (o pacote não grava nada). Desfazer: `git revert -m 1 <merge>`.
