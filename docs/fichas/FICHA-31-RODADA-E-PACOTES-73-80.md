# Ficha 31 · Rodada E · Pacotes 73 a 80 (Visual em todas as telas + esteira da Ellen, Prioridade A) · 30/11/2026

**Pedida por:** Gabriel (30/11/2026, à noite): "Rodada E · Visual em todas as telas + esteira da Ellen". Objetivo: a Ellen trabalhar o dia inteiro no Mapa a partir de 07/12/2026. Esta ficha cobre o Pacote 73 e os sete itens da **Prioridade A** (Pacotes 74 a 80). A Prioridade B (itens 8 a 20) e a fase 3 (só desenho) ficam para a sequência, depois do "aprovado, publica" desta fila.

**Situação:** oito ramos de teste, um por pacote, todos saindo do `main` `a9ba9b2` (Pacote 72 publicado) e **só com o `index.html`**; nada publicado, nada gravado no banco (rev 1052 antes e depois, mesma impressão digital `73898cd0…`). Ramo de integração local `teste-rodada-e` = `main` + os oito, na ordem 73 → 74 → 75 → 76 → 77 → 78 → 79 → 80, testado na cópia de estudo sem banco como Gabriel, Ellen, Alan e Evaldo (`__bootErr` vazio, console sem erro). Prints em `C:\Users\gabri\mapa-estudo\prints\p73-*` a `p80-*` (73 arquivos). Fontes dos blocos em `C:\Users\gabri\mapa-estudo\fontes\pacote73.js` a `pacote80.js`.

| Pacote | Ramo | O que faz | Grava? |
|---|---|---|---|
| 73 | `pacote-73-visual-c-todas` | Folha clara em todas as telas, para todos; Vidro vira escolha pessoal | nada sozinho (escolha pessoal em `prefs[pessoa].apLing`, campo que já existia) |
| 74 | `pacote-74-menu-fixo` | menu lateral igual em todas as telas | nada |
| 75 | `pacote-75-prazos-avisar-xls` | "Avisar o Alan" no prazo; Importar aceita .xls/.xlsx do eproc | recado + `prazo.avisos` + registro no caso, só ao clicar |
| 76 | `pacote-76-hoje-ellen-blocos` | Hoje da Ellen em blocos do dia | nada |
| 77 | `pacote-77-perguntar-ao-gabriel` | "Perguntar ao Gabriel" no caso → decisão na Hoje dele | `caso.perguntas` (campo novo no caso), recados, registro no caso, só ao clicar |
| 78 | `pacote-78-mensagens-prontas` | campos automáticos, prévia do WhatsApp, aviso de campo errado, 3 versões, uso registrado | `mensagem.versoes` e `mensagem.prox` (campos novos na mensagem da biblioteca), registro no caso, só ao usar |
| 79 | `pacote-79-tarefa-clara` | duas datas também na Hoje; aviso a quem criou em qualquer conclusão | recado + `tarefa.p79Avisado`, só ao concluir |
| 80 | `pacote-80-autonomia-ellen` | página "Autonomia da Ellen" em 3 colunas | nada |

**Nenhuma seção do documento `estado.dados` foi criada, removida ou renomeada. Nenhuma permissão (`perfis`, RLS, `areaAcesso`) mudou. Nada no banco além do documento de sempre.** Campos novos, todos dentro de objetos que já existem: `prazos[].avisos`, `casos[].perguntas`, `biblioteca.mensagens[].versoes`, `biblioteca.mensagens[].prox`, `tarefas[].p79Avisado`.

---

## Pacote 73 · Visual C (Folha clara) em todas as telas, para todos

- **Quem está no escuro hoje:** a aparência é uma só para a equipe (`aparencia.ling = "vidro"`, `tema = "escuro"`, rev 1052); ninguém tem escolha própria em `prefs`. Ou seja, **Ellen, Alan e Evaldo estão na Vidro** (fundo escuro com araucárias, barra antiga fora da Hoje). O Gabriel vê a Folha só porque o aparelho dele guarda um rascunho local da tela Aparência.
- **O que muda:** o código passa a tratar a Vidro gravada como **Folha clara** (papel claro, cartões brancos, verde M&P, letra Geist) em todas as telas, para todo mundo, **sem mudar o dado** (`S.aparencia` continua como está; o Gabriel pode aplicar outra linguagem para todos quando quiser, e ela é respeitada). Uma vez por aparelho, quem abre na Folha entra no **tema claro** (marca `mp-p73-claro`; depois o botão de tema continua mandando).
- **A Vidro fica como opção:** em ⋯ › **Minha aparência** (agora também para o Gabriel), cada pessoa pode escolher "Vidro M&P" só para si (campo `prefs[pessoa].apLing`, que a aparência pessoal já usava); ao escolher, entra no tema escuro; ao voltar ao padrão, volta ao claro. Em Aparência (tela do Gabriel) a Vidro continua na lista.
- **Tela por tela (prints `p73-antes-ellen-vidro-01…09` = como a Ellen vê hoje; `p73-depois-ellen-01…29`, `p73-depois-gabriel-01…10`, `p73-depois-alan-01`, `p73-depois-evaldo-01`):** Hoje (Começar/Durante/Encerrar), Agenda (Calendário: chips e cartões de evento legíveis no claro), Tarefas, Atendimentos e casos, Jurídico, Prazos (lista e Protocolo da semana), Cobranças, Pessoas, Documentos, Processos administrativos, Equipe, Recados, Lembretes, Bloco rápido, Como trabalhamos, Fluxos, Roteiros, Ideias, Biblioteca, Manual, Trilha, O que mudou, Documentos por área, Guia da rotina; janelas: caso aberto, ficha da pessoa, + Criar, Recepção da Vera, Minha aparência, menu ⋯; sócios: Central de controle, Painel de gestão, Aparência, Importar, Em breve. Tudo no claro, sem resto escuro. A faixa de abertura da Hoje do Gabriel (visual C, Pacote 60) continua escura de propósito (é o desenho aprovado em 29/11).
- **Risco e desfazer:** na primeira abertura depois de publicar, o aparelho ainda tem o estilo antigo guardado (`mp-ap-css`) e pode piscar escuro por um instante até o Mapa aplicar a Folha; o Pacote 39 limpa esse cache a cada versão nova. Desfazer: reverter o merge; cada aparelho volta ao que tinha.

## Pacote 74 · Menu lateral fixo, igual em todas as telas (item 1)

- **Causa da queixa nº 1 da Ellen:** a tela Hoje usava a lateral nova (grupos "Dia a dia / Casos e prazos / Equipe / Manuais e método / Ajustes") e, na Vidro, as outras telas voltavam para a barra antiga (grupos "Meu trabalho / Clientes / Equipe / Método / Ajuda", em outra ordem). Cada troca de tela trocava o menu inteiro. Segunda causa: a barra antiga abria e fechava grupos sozinha ao entrar numa tela; terceira: contadores que apareciam empurravam os nomes.
- **O que muda:** a casca com a lateral nova vale em **todas** as telas e em qualquer aparência (Folha ou Vidro pessoal). O menu é um só, montado da mesma lista fixa; só o item ativo e os contadores mudam. Os contadores ficam fora do fluxo do texto (não empurram nada). Conferido como Ellen: os 31 itens ficam na mesma posição em Hoje, Agenda, Tarefas, Atendimentos e casos, Prazos, Pessoas, O que mudou e Como trabalhamos (`p74-1`); como Gabriel com Vidro pessoal, a lateral continua a mesma em todas as telas (`p74-2`, `p74-3`).

## Pacote 75 · Prazos: "Avisar o Alan" + Importar o mês em .xls do eproc (item 2)

- **Avisar o Alan:** botão em cada prazo não baixado, no cartão da semana, no card completo e na janela do prazo (`p75-1`, `p75-2`). O alvo é o responsável do prazo (Alan por padrão; se quem clica é o próprio responsável, o aviso vai ao Gabriel). Abre uma janelinha com a mensagem; ao confirmar: recado azul para a pessoa, registro no prazo (`avisos`: quem, quando, texto; o cartão mostra "avisado 1x · último 30/11 por Ellen") e, se o prazo está ligado a um caso, andamento no histórico do caso. Nada sai do Mapa.
- **Importar o mês (.xls):** "Importar a semana" (agora "Importar a semana ou o mês de protocolo") aceita o `.xls`/`.xlsx` do painel do advogado do eproc (citacaoIntimacao), além dos formatos de antes. Usa o mesmo leitor de planilhas da importação de pessoas (carregado da internet na hora, como lá). Acha a linha de cabeçalho com "processo", entende os nomes do eproc (número do processo, data final/limite, órgão julgador, evento, classe, polos ativo/passivo, prazo em dias, data da ciência/intimação) e, se faltar a data final, calcula pela ciência + dias úteis (corridos quando a classe é criminal). Cada linha vai para a semana do próprio vencimento, então o mês inteiro entra de uma vez; o código P# continua a numeração da semana. Teste (`p75-3` a `p75-5`): um `.xls` no formato que o eproc exporta (tabela) com 2 processos foi reconhecido e importado em 2 semanas. **Atenção:** não tive o arquivo real do eproc do Gabriel; o leitor foi montado pelos nomes de coluna usuais. Se o primeiro arquivo real não entrar, mandar o arquivo (sem precisar abrir) que eu ajusto os nomes numa linha.

## Pacote 76 · Hoje da Ellen em blocos do dia (item 3)

- A aba **Durante o dia** da Hoje da Ellen vira a linha do tempo pedida: 8h30 Abrir · 8h45 Prazos · 9h30 WhatsApp · 11h Lembretes · 13h30 Documentos · 15h Contratos · 15h30 Grupo M&P · 16h30 Dúvidas e passagem · 17h Conferência de prazos · 17h30 Fechar o dia (`p76-1` a `p76-4`).
- Cada bloco reúne: os cartões de sempre que caem nele (Recados; Protocolo da semana e Avisar clientes dos protocolos; Documentos a cobrar; Cobranças; Agenda do Gabriel e Pendências e missões), o conteúdo próprio (Abrir: Recepção da Vera e atrasados primeiro; WhatsApp: Cliente novo e os casos só no WhatsApp; Lembretes: lembretes do dia e compromissos do Gabriel; Contratos: quem está em Fechamento e o que falta; Dúvidas e passagem: passagens sem confirmação e perguntas ao Gabriel; Conferência: prazos do dia sem baixa com "Avisar o Alan"; Fechar: contagem do dia e o botão Encerrar o dia) e as **tarefas dela que pertencem ao bloco** (pela origem ou pelo texto; as que não casam com nenhum bloco ficam em "Outras tarefas do dia", em Dúvidas e passagem). Cada bloco tem o contador "n de m feitos" do dia. O bloco da hora atual fica em destaque; os que já passaram ficam recolhidos (um clique abre); no fim do dia o Fechar o dia fica aberto.
- "Agora", "Minhas tarefas" (com a caixinha de anotar), "Mensagens prontas" e "Atalhos" ficam na coluna da direita; a esteira ("Atendimento", com as etapas e o roteiro) fica abaixo da linha do tempo. "Visual clássico" volta ao formato de antes, só no aparelho. Começar o dia e Encerrar o dia não mudam. Nada grava.

## Pacote 77 · "Perguntar ao Gabriel" no caso (item 4)

- No caso aberto, seção **Perguntar ao Gabriel**: quem não é o Gabriel escreve a dúvida e até três opções (a, b, c) e clica Enviar (`p77-1`, `p77-2`). A pergunta ganha o código **DE1, DE2…** (D + inicial de quem perguntou + número; DA para o Alan, DV para o Evaldo), para não confundir com os D# da Vera, e fica guardada no caso (`perguntas`), no histórico do caso e num recado azul para o Gabriel.
- Na Hoje do Gabriel ela aparece em **Decisões de hoje**, no mesmo formato das decisões do agente (Pacote 53): texto, caso, "desde", opções como botões, campo de obs, e os botões Decidir / Delegar / Nova data de sempre (`p77-4`). Responder (por opção ou por frase) grava a resposta na pergunta, registra no histórico do caso (visível a todos) e manda um recado verde para quem perguntou; Delegar cria a tarefa como nas decisões; Nova data adia. O Gabriel também responde dentro do caso (`p77-5`). O selo "aguardando o Gabriel" do topo do caso (Pacote 54) e o bloco Dúvidas e passagem da Hoje da Ellen (`p77-3`) contam as perguntas.
- As perguntas não entram na tabela `fechamento_itens` (que é da Vera, e a Ellen não tem permissão de escrever nela): ficam no documento de sempre. Nenhuma permissão muda.

## Pacote 78 · Mensagens prontas (item 5)

- **Oito espaços novos, só com título** (o texto virá aprovado pelo Gabriel): Andamento do processo · Posso falar com o Dr. Gabriel? · Não é golpe? · Valor da consulta · Lista de documentos · Ficha de triagem pré-consulta · Sinal com Pix · O jurídico vai conduzir o seu caso. Aparecem em Painel e dados › Biblioteca como "Espaços a preencher" (`p78-4`) e só entram nos dados quando alguém clica **Criar o espaço** (testado: criou "Andamento do processo").
- **Toda mensagem pronta ganha:** campos automáticos `{{cliente}}`, `{{data}}`, `{{hora}}`, `{{local}}`, `{{processo}}`, `{{documentos}}` (chips para inserir; os antigos `[nome]` e `[data]` continuam valendo); **Prévia no WhatsApp** (balão verde, com dados de exemplo); **aviso vermelho de campo escrito errado** enquanto digita (ex.: `{{documento}}`), e um toast ao sair do campo; **até 3 versões** (Versão 2 e 3), que se alternam a cada uso (`p78-2`, `p78-3`).
- **No caso aberto:** seção "Mensagens prontas para este caso" com Ver (balão com os dados reais do caso: primeiro nome, próximo compromisso da pessoa, processo, documentos que faltam), Copiar e **WhatsApp** (abre o `wa.me` do telefone da ficha com o texto preenchido; quem envia é a pessoa, tocando no link). Cada uso fica registrado no histórico do caso com o título e a versão (`p78-1`). Copiar na Biblioteca e na Hoje da Ellen também alterna as versões.

## Pacote 79 · Tarefa mais clara (item 6)

- O Pacote 69 (publicado) já tinha: as duas datas (compromisso → fatal, fatal em vermelho quando vence) no Quadro, na Lista e no Por cliente; o chip **Atrasadas** de um clique; e o aviso a quem criou quando outro conclui pela caixinha. Faltava e entrou: as duas datas também nas linhas de tarefa da **Hoje** (Agora, Minhas tarefas, blocos do dia, Caixa rápida); e o aviso a quem criou em **qualquer** conclusão feita no aparelho (Feito da Hoje, arrastar para Concluída, janela da tarefa, "Avisei" dos protocolos), uma vez só por tarefa (marca `p79Avisado` na tarefa, que sobrevive ao recarregar; o recado leva só o primeiro nome do cliente). Fica no histórico: "avisou X que concluiu a tarefa …".
- Tarefas criadas pelos agentes ("(Claude)") ou por recorrência não geram aviso (não há a quem avisar).

## Pacote 80 · Como trabalhamos · Autonomia da Ellen (item 7)

- Página nova em **Manuais e método › Autonomia da Ellen** (e botão em Como trabalhamos), em três colunas: **Faz sozinha, com supervisão** (14 itens) · **Prepara, e o Gabriel aprova** (8) · **Nunca** (8), cada item com o lugar onde isso acontece no Mapa (`p80-1`). O texto está no código, como as etapas do Como trabalhamos; muda com ficha.
- Embaixo, **Registrado pela Ellen** (para o Gabriel e para a própria Ellen): os últimos 15 registros dela nos casos, com "Abrir", e a contagem de hoje (`p80-2`): é assim que tudo o que ela faz sozinha fica visível para acompanhar (histórico do caso, Painel e dados › Histórico, Central de controle).

---

## Testes feitos (cópia de estudo sem banco, 30/11, 18h50 a 20h)

- Os quatro (Gabriel, Ellen, Alan, Evaldo) abrem o arquivo unido dos oito pacotes sem erro (`__bootErr` vazio, console limpo).
- 73: Ellen com a Vidro gravada abre na Folha clara em todas as 25 telas e 4 janelas conferidas; Gabriel idem, inclusive Central, Painel de gestão, Aparência (a Folha aparece marcada como atual, sem "Aplicar" pendente), Importar e Em breve; "Minha aparência" → Vidro M&P → volta às araucárias e à barra antiga... com o 74, a lateral nova fica; Padrão da equipe → volta ao claro.
- 74: posições dos 31 itens do menu da Ellen idênticas em 8 telas.
- 75: "Avisar o Alan" no cartão P1 → recado, "avisado 1x" no cartão, aviso no card completo; importação de um `.xls` de teste com 2 processos (um com data final, outro só com ciência + 5 dias) → "2 semanas importadas: 2 novas".
- 76: blocos montados com os cartões certos (Recados em Abrir; Protocolo da semana e Avisar clientes em Prazos; Documentos a cobrar em Documentos; Cobranças em Grupo; Agenda do Gabriel e Pendências em Dúvidas e passagem), tarefas por bloco e contadores; Feito nas linhas funciona.
- 77: Ellen cria DE2 no caso (lista "esperando", recado ao Gabriel, bloco Dúvidas e passagem); Gabriel vê DE1 em Decisões de hoje, responde pela opção a com obs → no caso: "respondida", resposta no histórico; recado verde à Ellen.
- 78: Biblioteca com 8 espaços, chips, versões, prévia e aviso de `{{documento}}`; criado um espaço; no caso: Ver mostra o balão com o primeiro nome do cliente.
- 79: 9 linhas da Hoje com "DD/MM → DD/MM"; conclusão pelo Feito da Hoje registra "concluiu…" e, quando o criador é outra pessoa da equipe, "avisou X…" (no teste da cópia, as tarefas da Ellen tinham sido criadas por ela mesma ou pelos agentes, então o aviso não disparou para elas; o caminho foi conferido no código e no teste como Gabriel).
- 80: página com 3 colunas e a lista "Registrado pela Ellen" (15 itens) como Gabriel e como Ellen.

## Publicação (só com "aprovado, publica")

Ordem sugerida: **73 → 74 → 75 → 76 → 77 → 78 → 79 → 80**, um por vez, pelo `preparar.sh` / teste dos quatro / `confirmar.sh`, com cópia nova do banco pela impressão digital antes do primeiro (a rev está em 1052; a última cópia é `2026-11-30-1815.json`, rev 1048) e contagem depois de cada um. Desfazer qualquer um: `git revert -m 1 <merge>`. Ao publicar, acrescentar a novidade de cada um em `P65_NOVIDADES` (O que mudou) e avisar a equipe (1 linha): "Mapa atualizado (Ctrl+F5): visual claro em todas as telas para todos (quem preferir o escuro antigo: ⋯ › Minha aparência › Vidro M&P); menu lateral igual em toda tela; Ellen: Hoje em blocos do dia, Perguntar ao Gabriel dentro do caso, Avisar o Alan no prazo, mensagens prontas com campos automáticos e prévia; Como trabalhamos › Autonomia da Ellen."
