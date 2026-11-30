# Revisão das telas · 30/11/2026, manhã

Pedido do Gabriel: "algumas páginas da Ellen não entraram no novo formato; vamos revisar todas as páginas". Conferido na cópia de estudo sem banco (site atualizado com o `main` publicado até o Pacote 70), entrando como Ellen nas duas aparências e como Gabriel nas telas só de sócios. Prints em `C:\Users\gabri\mapa-estudo\prints\rev-vidro-*.jpg` (o que a Ellen vê hoje) e `rev-folha-*.jpg` (o que ela veria com a Folha).

## Resposta curta

Há **duas causas**, uma de um clique e outra de um pacote:

1. **A equipe ainda está na aparência "Vidro".** No banco, `aparencia.ling` = `vidro` para todos. Fora da tela Hoje, a Ellen vê o fundo escuro com ilustração, a barra lateral antiga (grupos "Meu trabalho / Clientes / Equipe / Método") e os cartões antigos. O Pacote 64 restilizou essa barra, mas o visual novo inteiro (lateral da Folha, fundo claro e calmo, cabeçalho de 56 px) só liga com a Folha. **Solução: Aparência › Folha › Aplicar para todos** (um clique do Gabriel; muda para a equipe inteira, por isso espera a decisão dele).
2. **O esqueleto único (Pacote 64) cobriu 11 telas.** As outras 16 continuam com cabeçalho próprio, botão em lugar diferente, filtros soltos e, em três casos, título diferente do nome do menu. É o **Pacote 71**, proposto abaixo.

Nada mais está esperando para subir: tudo o que foi construído de sexta a domingo (Pacotes 53 a 70) está no ar. O banco está na rev 1024 (a equipe usou o Mapa hoje cedo); a Ellen entrou às 8h, viu a recepção e fechou as faixas "Novidade" dos Pacotes 61 a 64, o que prova que o "já li" grava no site real.

## Tela por tela

Legenda: ✔ no padrão (caminho › título › busca, Filtrar e Ordenar › botão principal à direita); ◐ parcial; ✘ fora do padrão. "Ellen vê" é como está hoje no site (Vidro).

| Tela (nome do menu) | Padrão | O que falta | Tamanho |
|---|---|---|---|
| Hoje (Folha, com Começar / Durante / Encerrar) | ✔ | Nada; é a tela nova. | – |
| Tarefas, Atendimentos e casos, Cobranças, Prazos, Pessoas, Agenda, Processos administrativos, Lembretes, Bloco rápido, Ideias | ✔ | Pessoas e Tarefas › Por cliente mostram nome completo (regra: inicial ou primeiro nome): ficha própria, já anotada. | P |
| Recados (post-its) | ◐ | Caminho certo ("Equipe › Recados"), mas o título da tela é "Post-its". Igualar ao menu. | P |
| **Meu dia (como era)** | ✘ | Cabeçalho antigo ("Bom dia, Ellen" com botões soltos: Agenda da sala, Novo atendimento, Anotar). Entrar no esqueleto: caminho "Dia a dia › Meu dia", saudação como título, botões à direita. | M |
| **Semana** | ✘ | Só um "Semana" miúdo em cima do título; sem barra. Caminho "Dia a dia › Semana". | P |
| **Documentos** | ✘ | Caminho errado ("Gestão › Documentos"), botão "+ Novo documento" à esquerda, filtros "Todas as pessoas / Todos os tipos" soltos. Caminho "Casos e prazos › Documentos", botão à direita, filtros dentro de Filtrar. | P |
| **Roteiros** | ✘ | Título "Clientes" (menu diz Roteiros); busca e chips de fluxo soltos; botão "+ Novo cliente" à direita, mas fora da barra. Caminho "Manuais e método › Roteiros". | M |
| **Fluxos** | ✘ | Sem caminho nem título; começa direto nas abas dos fluxos. Caminho "Manuais e método › Fluxos", título, abas na barra. (Tela essencial, não sai.) | M |
| Ficha da pessoa | ◐ | Caminho "Pessoas › nome" já existe; botões Tarefa / Compromisso / Caso / Ligar / Abrir podem ir para a direita no padrão. | P |
| **Painel e dados** (título "Gestão") | ✘ | Título diferente do menu; abas (Painel, Reunião semanal, Trilha, Biblioteca, Manual, Automação, Histórico, Dados e arquivo) como barra. **A aba Dados não pode sumir.** | P |
| Importar dados | ◐ | Caminho "Ajustes › Importar dados"; já é simples. | P |
| Aparência | ◐ | Caminho "Ajustes › Aparência"; abas Linguagem / Fundo / Ajustes finos na barra. | P |
| Em breve (5 telas) | ◐ | Caminho "Em breve › nome" já existe; título e selo "em construção" no padrão. | P |
| WhatsApp 9955 | ◐ | Para o Gabriel: caminho e barra. Para a Ellen hoje abre uma tela vazia "Esta tela é só do Gabriel": melhor tirar do menu dela. | P |
| Painel de gestão (central, sócios) | ◐ | Cabeçalho próprio ("Bom dia, Gabriel" com Agenda da sala / Perfis / Permissões / Dados gerais / Perfis da equipe); entrar no esqueleto com os botões à direita. | M |
| Central de controle (sócios) | ◐ | Já tem caminho e título; botões Equipe / Pontos de atenção para a direita; contadores no padrão de cartão. | P |
| Meu financeiro (sócios) | ◐ | Caminho e título já; conferir no site (na cópia sem banco não abre, é esperado). | P |

Fora da lista, de propósito: a **gaveta dos Fluxos** (`#drawer`) e os painéis **Pedidos / Chat / Sala** não são telas; e o **agrupamento do menu** (34 telas → 10) continua esperando aprovação item por item em `MENU-AGRUPAMENTO-PROPOSTA.md`; o Pacote 71 não muda grupo nem nome de item do menu, só faz a tela dizer o mesmo nome do menu.

## Proposta · Pacote 71 · Esqueleto nas telas restantes

**Construído na mesma manhã** (ramo `pacote-71-telas-restantes`, Ficha 29, 17 prints `p71-*`), como o Gabriel pediu ao repetir "vamos fazer a revisão para ajustar". Não publicado.

1. **Mesmo esqueleto** do 64 (caminho › título › busca, Filtrar e Ordenar › botão principal) em: Meu dia, Semana, Documentos, Roteiros, Fluxos, Painel e dados, Importar dados, Aparência, Em breve (5), WhatsApp 9955, Painel de gestão, Central de controle, Meu financeiro, Ficha da pessoa, Recados. Técnica igual à do 64: a tela continua montando o HTML de sempre e um arrumador reorganiza o cabeçalho depois (`p64Montar` ganha regras por tela); nada do conteúdo muda de lugar além do cabeçalho.
2. **Título igual ao menu** em três telas: "Post-its" → "Recados (post-its)", "Clientes" → "Roteiros", "Gestão" → "Painel e dados" (só o título da tela; nomes dos dados e das funções ficam).
3. **Menu da Ellen sem tela vazia:** "WhatsApp 9955" e "Aparência" saem da lateral dela (hoje abrem "Esta tela é só do Gabriel"). Para Alan e Evaldo nada muda.
4. **Nada grava.** Nenhuma seção criada, removida ou renomeada; nenhuma permissão mexida.
5. Ramo `pacote-71-telas-restantes`, só `index.html`; prints das 16 telas como Ellen e como Gabriel; teste dos quatro; publicação só com "aprovado, publica".

Tamanho: M (uma noite). Risco: baixo (só cabeçalhos); o único ponto de atenção é o Meu dia e o Painel de gestão, que têm cabeçalho muito diferente e precisam de regra própria.

## Ordem sugerida para hoje

1. Gabriel clica **Aparência › Folha › Aplicar para todos** (resolve a maior parte do que a Ellen vê, sem código).
2. Gabriel manda o **aviso de 1 linha** à equipe (texto no ESTADO).
3. "Aprovado" para o **Pacote 71** → ramo de teste → prints → "aprovado, publica".
4. Depois: nome completo de cliente na exibição (ficha própria, P), e as decisões abertas (agrupamento do menu, sequências, 25 casos sem contrato, contador de Prazos).
