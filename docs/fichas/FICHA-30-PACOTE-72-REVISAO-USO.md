# Ficha 30 · Pacote 72 · Revisão final do uso de 30/11 (30/11/2026, publicada às 18h30)

**Pedida por:** Gabriel (30/11, tarde), junto com o "aprovado, publica o 71": cinco itens achados no uso. Os itens 1 a 3 viram código (este pacote); o item 4 é a lista com prints (abaixo); o item 5 é permissão (faixa vermelha): só a proposta, nada executado.

**Situação:** ramo `pacote-72-revisao-uso` (sai do `main` `7ff829e`, já com o Pacote 71), só `index.html`. Testado na cópia de estudo sem banco como Gabriel, Ellen, Alan e Evaldo, sem erro no console e `__bootErr` vazio. **Publicada no `main` em 30/11/2026, 18h30** (merge `ffafbdc`), com o "aprovado, publica o 72" do Gabriel. Rito: cópia nova pela impressão digital (`Dropbox/backup/Mapa/2026-11-30-1815.json`, rev 1048, md5 do documento igual ao do banco), `preparar.sh`, teste dos quatro no arquivo unido (sem erro, `__bootErr` vazio), `confirmar.sh`, site servindo o bloco; contagem depois: rev 1051, 51 seções, casos 67, tarefas 255 (+9 pelos agentes do Gabriel), pessoas 308, prazos 89, cobranças 81, post-its 26, eventos 23, log 1033. Nada caiu. Desfazer: `git revert -m 1 ffafbdc`.

## O que faz

1. **Hoje › Começar o dia › passo 3 (Prazos).** O "Abrir" da linha "Sem confirmação: P1, P2 · com o Alan" abria a janela do protocolo **de quem clica**; para o Gabriel ela vinha vazia e fechava sozinha, por isso "não abria". Agora abre a janela **Protocolos sem confirmação**, com cada protocolo (código, partes, processo, data, com quem está) e dois botões: **Abrir e protocolar** e **Cobrar no WhatsApp**. O "Abrir e protocolar" do mesmo passo desenhava o detalhe num quadro que só existe na tela Prazos (clique sem efeito); agora leva a **Prazos › Protocolo da semana** com o detalhe do protocolo já aberto. Os outros botões dos 5 passos foram conferidos: Ver (lembretes), Reservar ou ver (sala), + Compromisso e Abrir a agenda, Ver a semana, Ler/Entendi/Ver (recados), + Fixar aviso, Feito/Encaminhar/Adiar da Caixa rápida, Ver a fila: todos abrem o que dizem. Nenhum tinha sido corrigido antes.
2. **Lateral da Folha:** o contador de **O que mudou** ficava grudado no nome ("O que mudou13") porque o arrumador da lateral do 64 lia o número junto com o texto. Agora é a mesma pílula vermelha dos outros contadores (Tarefas, Prazos, Recados).
3. **Lembretes** já estava no esqueleto desde o Pacote 64 (caminho "Equipe › Lembretes", título, botão à direita): nada a fazer. Entraram no esqueleto as três que ainda faltavam: **O que mudou**, **Como trabalhamos** e **Documentos por área**.
4. **Item "Jurídico" na lateral** (pedido do Gabriel à tarde, depois da Ellen dizer "no meu não aparece o Jurídico na lateral"): entra para Ellen, Alan, Evaldo e Gabriel, logo abaixo de Atendimentos e casos, no mesmo padrão dos outros itens (ícone, nome, pílula), tanto na lateral da Folha quanto na barra antiga (Vidro, inclusive na barra agrupada da equipe). Abre Atendimentos e casos já na aba Jurídico. O **contador vermelho só aparece com pendência da própria pessoa ali**: caso do Jurídico no nome dela (responsável ou responsável jurídico) com tarefa dela vencida, ou parado há 7 dias ou mais. **Nenhuma permissão muda**: quem não tem acesso a Atendimentos e casos (o Evaldo, pelo padrão) não ganha o atalho.
5. Ao sair da tela Prazos, o painel de detalhe do protocolo (que é desenhado fora da tela) fecha sozinho, para não ficar por cima da tela seguinte.

## O que grava

Nada. Nenhuma seção criada, removida ou renomeada; nenhuma permissão mexida.

## Item 4 · Tour como Ellen na Folha, depois do 71 (23 telas, prints `p72-tour-01` a `22`)

No padrão (caminho › título › busca, Filtrar e Ordenar › botão à direita): Agenda, Tarefas, Atendimentos e casos, Prazos, Cobranças, Pessoas, Processos administrativos, Lembretes, Bloco rápido, Recados, Ideias, Painel e dados (Manual, Trilha), Como trabalhamos, Documentos por área; Hoje (Começar / Durante / Encerrar) tem o desenho próprio da Folha, de propósito.

Ficavam fora e este pacote corrige: **O que mudou** (cabeçalho próprio, sem caminho) e o contador "O que mudou13" na lateral.

Continuam fora, de propósito ou para ficha própria: os painéis **Pedidos** e **Chat da equipe** (abrem à direita, com cabeçalho próprio e cantos antigos: não são telas; ficha própria se o Gabriel quiser no padrão); a janela **Guia da rotina** (já no padrão das janelas do 68); **nomes completos de cliente** em Pessoas, Tarefas › Por cliente e na ficha (ficha própria, já anotada).

## Item 5 · "Ellen não vê o Jurídico": o que o código mostra

- O controle **Acesso às áreas** (`areaAcesso`) tem 7 áreas: Atendimentos e casos, Roteiros, Fluxos, Pessoas e fichas, Ideias, Processos administrativos, Painel e dados. **Não existe área "Jurídico"**; o quadro Jurídico é uma aba dentro de Atendimentos e casos. No banco, só o Alan tem marcações (porque o padrão dele é "não" em casos, roteiros e fluxos); a Ellen não aparece porque o **padrão dela já é "sim" em todas as 7 áreas**.
- Na cópia de estudo, entrando como Ellen com os dados reais: ela abre Atendimentos e casos, vê a aba **Jurídico** (46 casos em Em produção, Protocolado, Concluído), abre um caso, **registra andamento, atribui tarefa, muda a etapa ("Avançar para Protocolado") e edita o cadastro**. Não há trava de código que a impeça disso; as travas do papel *equipe* são as de sempre: não exclui, não valida, não protocola (Pacote 43: "Só o responsável protocola") e, na Hoje dela, a esteira mostrada é a de Atendimento.
- **Proposta:** nada a mudar em `areaAcesso` (não há o que liberar). Se o que o Gabriel viu foi a **lateral** (não existe item "Jurídico" no menu de ninguém) ou a **Hoje da Ellen** (que mostra só a esteira de Atendimento), isso é tela, não permissão: um pacote pequeno pode pôr um atalho "Jurídico" na lateral dela (abre Atendimentos e casos já na aba Jurídico) ou os casos do Jurídico com responsável Ellen na Hoje dela. Espera o Gabriel dizer o que viu e onde.

## Testes feitos (cópia de estudo, 30/11, 18h)

- Gabriel: Começar o dia › passo 3 › Abrir abre "Protocolos sem confirmação" com P1 e P2 (com o Alan); "Abrir e protocolar" (na janela e no passo) leva a Prazos › Protocolo da semana com o detalhe do P1 aberto; ao ir para outra tela o painel some. O que mudou, Como trabalhamos e Documentos por área com caminho e título no padrão.
- Ellen: lateral com "O que mudou" e a pílula 13; item Jurídico na Folha e na barra antiga, abrindo a aba Jurídico; Lembretes no padrão. Alan: item Jurídico abre a aba. Evaldo: sem o item (não tem acesso a casos). Gabriel: item presente. As quatro pessoas entram sem erro.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p72-1-abrir-protocolos.jpg`, `p72-2-abrir-e-protocolar.jpg`, `p72-3-o-que-mudou.jpg`, `p72-4-lateral-ellen-pilula.jpg`, `p72-5-lateral-ellen-juridico.jpg`, `p72-6-barra-antiga-ellen-juridico.jpg`.

## Publicação

Só com "aprovado, publica": cópia nova do banco se a rev mudou (impressão digital), `preparar.sh pacote-72-revisao-uso`, teste dos quatro, `confirmar.sh "Pacote 72" "<mensagem>"`, contagem igual depois. Desfazer: `git revert -m 1 <merge>`.
