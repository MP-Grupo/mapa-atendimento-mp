# Ficha 10 · Pacotes 37 a 40 (rodada longa de 28/11/2026, noite)

**Pedida por:** Gabriel (rodada longa, regra "Autonomia por faixa") · **Situação:** os quatro pacotes estão construídos, cada um no seu ramo de teste, testados na cópia de estudo sem banco (dados da cópia das 23:34, decisões e documentos de exemplo). **Publicados em 29/11/2026, 00h, um por vez, na ordem 40 → 39 → 38 → 37** (merges `09e2d51`, `eb45df6`, `7a0a1a7`, `36ab1dd`; cópia das 23:53; contagem igual antes e depois de cada um, rev 960; site conferido sem erro no console depois de cada um). Prints enviados ao Gabriel no chat.

| Pacote | Ramo | Commit | Para quem | Ordem recomendada de publicação |
|---|---|---|---|---|
| 40 · Só iniciais nos cards do Protocolo | `pacote-40-iniciais` | `02d7dfa` | todos (só exibição) | 1º: nenhum risco, não grava nada |
| 39 · Aviso de versão nova | `pacote-39-versao` | `1b859fe` | todos | 2º: não grava nada no documento |
| 38 · Botões que travam | `pacote-38-botoes` | `44cdfec` | Gabriel e sócios (cobrança, prazos, tarefas) | 3º: grava só em campos que já existem |
| 37 · Esteira de entrada | `pacote-37-esteira` | `47f57b7` | Ellen (Hoje) e todos (caso e ficha da pessoa) | 4º: o maior; muda a Hoje da Ellen |

Cada ramo sai do `main` já com o Pacote 36. Publicar um por vez (merge no `main`, cópia e contagem antes, "aprovado, publica"); se for publicar todos, na ordem acima. Desfazer: `git revert -m 1` do commit de merge de cada um.

## Pacote 37 · Esteira de entrada (Ficha 04 reescrita, itens 1 a 4)

| Onde | O quê |
|---|---|
| Ficha da pessoa › Pastas e documentos | botão **Criar pasta padrão no Drive**: copia os nomes das 7 subpastas (00 Índice · 01 WhatsApp e áudios · 02 E-mails e anexos · 03 Processo eproc · 04 Documentos pessoais · 05 Peças · 06 Resultados da IA) e abre o Drive. A pessoa cria a pasta e cola o link (como já era). |
| Caso › Etapa | os mesmos botões **Criar pasta padrão** e **Abrir pasta** (o caso herda a pasta do cliente quando não tem a própria, regra que já existia). |
| Cartão do caso na esteira | a etiqueta "pasta" virou link **pasta ↗**, também quando a pasta vem da ficha do cliente. |
| Caso › Documentos pedidos ao cliente | botão **Usar a lista padrão (área)**: lista fixa por área (Geral + Família, Sucessões, Trabalhista, Previdenciário, Consumidor, Empresarial, Cobrança, Criminal, Imobiliário, Tributário, Cível), sem repetir o que já está; botão **Marcar como pedidos hoje**; "Copiar pedido para o WhatsApp" passa a marcar a data do pedido sozinho. |
| Hoje da Ellen › Durante o dia | cartão **Documentos a cobrar**: casos com documentos pedidos há 3, 5 e 10 dias sem resposta (D+3, D+5, D+10), com **Copiar mensagem** (texto da cobrança, mais firme a cada fase) e **Cobrei hoje**. Em D+10, ao registrar a cobrança, nasce uma tarefa para o Gabriel decidir (uma só por caso). |

Grava: `casos[].docsLista[].pedidoEm` e `cobradoEm[]`, `casos[].docsEscalado`, tarefa com `origem: "docs"`. Nenhuma seção nova. A constante `PASTAS_PADRAO` passa a ter os 7 nomes novos (só muda o texto de ajuda).

**Ficou de fora (anotado no handoff):** criar a pasta no Drive pelo Mapa (precisa de integração; fica para o Agente de Atendimento); editar a lista padrão em Ajustes (hoje é fixa no código); recados no caso e "Texto de status" (itens 5 e 6 da Ficha 04).

## Pacote 38 · Botões que travam

| Onde | O quê |
|---|---|
| Cobranças › ficha da cobrança | linha **Responsável: Ellen · Gabriel · Alan · Evaldo** logo abaixo do cabeçalho; um clique troca, grava no histórico da cobrança e no log. |
| Prazos e publicações (lista) | botão **Cumprida** (audiência) ou **Cumprido** (prazo) visível em cada linha, embaixo da data; vira **Reabrir** depois. Usa a mesma ação da caixinha que já existia. |
| Tarefas | botão **Selecionar várias para delegar ou dar nova data**: aparece uma caixa de seleção em cada tarefa (na visão Por cliente), com "Marcar as atrasadas do filtro", "Marcar todas", escolha da pessoa e da data, **Delegar N** e **Só a nova data**. Serve para passar as 14 da Ellen de uma vez. |

Grava só em campos que já existem: `cobrancas[].resp` e `hist`, `prazos[].done`, `tarefas[].resp`, `enc`, `data`/`dataComp`. **Conferido só na visão Por cliente** das Tarefas; nas visões Lista e Quadro a seleção pode não aparecer.

## Pacote 39 · Aviso de versão nova

A cada 10 minutos (e ao voltar para a aba, no máximo a cada 2 minutos) o Mapa busca o `index.html` publicado e compara com o que está aberto. Quando muda, aparece a faixa **"Versão nova do Mapa disponível · Clique para atualizar"** no rodapé. Ao clicar: apaga o estilo guardado no aparelho (`mp-ap-css`, `mp-ap-accent`, `mp-ap-font`, `mp-ap-rascunho`, `mp-ap-teste`) e recarrega. Na primeira abertura depois de uma publicação, a mesma limpeza acontece sozinha e o estilo é refeito a partir do que vale para todos. O tema claro/escuro escolhido pela pessoa (`mp-tema`) é mantido. Não grava nada no documento nem no banco; o `sw.js` continua sem cache.

Limite: o GitHub Pages pode segurar a versão antiga por até 10 minutos; a faixa aparece até 10 minutos depois da publicação. O aviso "Ctrl+F5" para a equipe continua valendo nesta publicação; a partir dela, não precisa mais.

## Pacote 40 · Só iniciais nos cards do Protocolo

Função `p40Partes`: nome de pessoa vira "Primeiro S. N."; empresa e órgão público ficam inteiros (mesma regra do `protNome` da importação). Aplicada só na exibição: cards e detalhe do Protocolo da semana, check-in do protocolo, Sala do Alan e linhas de Prazos e publicações. O dado gravado em `prazos[].partes` não muda e a janela de edição continua mostrando o texto inteiro. Na cópia das 23:34, 13 prazos ainda têm nome completo gravado; a tela passa a mostrar só as iniciais.

## Testes feitos (cópia de estudo, 28/11 à noite)

- 37: Hoje da Ellen com 3 casos de exemplo (D+3, D+5, D+10); "Cobrei hoje" em D+10 criou a tarefa do Gabriel; caso aberto com lista padrão (6 itens) e "Marcar como pedidos hoje"; cartões da esteira com "pasta ↗". Sem erro no console.
- 38: troca de responsável para Evaldo refletida no cabeçalho; 33 botões Cumprido/Cumprida na lista de Prazos; 2 tarefas delegadas para a Ellen com data 02/12 em um clique.
- 39: faixa apareceu ao trocar o arquivo servido; "Clique para atualizar" recarregou e apagou o estilo antigo de teste.
- 40: cards do Protocolo e linhas de Prazos só com iniciais; sem erro no console.

Nenhum dos quatro foi testado no site oficial nem com o banco (cópia de estudo com `persist` e `schedulePush` desligados).
