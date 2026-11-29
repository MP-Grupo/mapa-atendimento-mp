# Ficha 13 · Pacotes 46 a 48 (fila de 29/11/2026, 12h)

**Pedida por:** Gabriel (rodada de 29/11, segunda mensagem, autonomia por faixa) · **Situação:** três pacotes construídos, cada um no seu ramo de teste, testados na cópia de estudo sem banco (dados da cópia das 23:53 mais casos de exemplo). **Publicados em 29/11/2026, 12h58 a 13h03, na ordem 48 → 46 → 47** (ver "Publicação" no fim). Prints enviados ao Gabriel no chat.

| Pacote | Ramo | Para quem | Ordem recomendada de publicação |
|---|---|---|---|
| 48 · Equipe: Faz e Nunca em cada agente | `pacote-48-equipe-faz` | todos (só exibição) | 1º |
| 46 · Regras do retorno | `pacote-46-regras` | Ellen e Gabriel (mensagem de documentos, cartão e caso) | 2º: antes do 47, para a amostra da mensagem já sair com o texto novo |
| 47 · Como trabalhamos por dentro | `pacote-47-como-trabalhamos-fundo` | todos (só leitura) | 3º |

Todos saem do `main` com os Pacotes 36 a 45. Publicar um por vez (merge, cópia e contagem antes, "aprovado, publica"); conflito esperado no fim do `index.html`, resolvido por união com o `publicar.sh`. Desfazer: `git revert -m 1` do merge.

## Regras decididas pelo Gabriel em 29/11 (já nas docs)

1. **O prazo do retorno conta da entrega de todos os documentos solicitados.** Principais e complementares ficam só como organização da lista. Gravado em `docs/ESTEIRA-COMPLETA.md` e `docs/pops/POP-TRIAGEM-E-RETORNO.md` (commit `b746b36`).
2. **Retorno em 5 a 7 dias úteis, conforme a complexidade: 5 é a meta, 7 é o limite.** A esteira avisa ao chegar em 5 e só marca atraso depois de 7.

**Conferência no código:** a contagem (D0) só começa quando alguém marca "Todos os documentos recebidos" na etapa Viabilidade (`esMarcar` → `esD0`); marcar os documentos um a um na lista não dispara nada. As datas que já existiam servem às duas regras: `viabAte` = D0 + 5 dias úteis (meta) e `retornoAte` = D0 + 7 dias úteis (limite). A trava já seguia a regra.

## Pacote 46 · Regras do retorno (só exibição e texto)

| Onde | O quê |
|---|---|
| Mensagem de pedido de documentos (caso › Copiar pedido; Hoje da Ellen › Documentos a cobrar, D+3, D+5, D+10) | sai "com eles já começamos o estudo" e "podem vir depois"; ficam "Principais:" e "Complementares:"; entra a frase "O prazo do nosso retorno começa a contar quando todos chegarem." |
| Cartão do caso na esteira (Viabilidade e Retorno com D0) | em vez de duas etiquetas (viab./estudo e retorno), uma só: "retorno: meta DD/MM · limite DD/MM"; âmbar quando a meta passou; vermelho ("retorno atrasado · limite era DD/MM") só depois do limite. |
| Caso › Etapa | a linha "Pasta pronta em … · viabilidade até … · retorno até …" vira "Todos os documentos recebidos em … · retorno: meta … (5 dias úteis) · limite … (7 dias úteis)". |

Não muda dado nenhum: `d0`, `viabAte` e `retornoAte` continuam iguais; as tarefas "Rodar viabilidade" (Gabriel, meta) e "Agendar o retorno" (Ellen, limite) continuam nascendo como antes. Ficou com a redação antiga (dado ou aviso, trocar com ficha): a dica da coluna 4. Retorno e os toasts ao marcar D0.

## Pacote 47 · Como trabalhamos por dentro

Cada um dos 10 cartões ganha **Abrir por dentro**; o painel abre acima dos cartões, com 8 partes clicáveis, uma por vez, e setas para a etapa anterior e a próxima:

| Parte | O que mostra | De onde vem |
|---|---|---|
| Prazos | linha do tempo da etapa (D+3/D+5/D+10, D0, meta 5 e limite 7, trava da etapa 5, check-in 10h/14h/16h30, régua D-5 a D+45, 15 dias de caso parado…) | POPs, esteira completa, Pacotes 35 a 46 |
| Documentos | etapa 4: as listas por área do Mapa (Geral + 11 áreas, principais e complementares); demais etapas: o que a etapa exige (pacote de 9 itens, ficha de repasse em 13 partes, ficha do crédito…) | listas do Pacote 37, POP Repasse, POP Cobrança |
| Mensagens prontas | as da Biblioteca do Mapa (Primeiro Contato, Viabilidade), o pedido de documentos e as cobranças D+5 e D+10 montados pelo Mapa com um caso de exemplo, o recado de passagem ao jurídico, os botões de cobrança; botão Copiar | Mapa |
| Decisões | o que a etapa pede e de quem (viabilidade, fechou/não fechou, quem conduz, validar minuta, protocolar, limites de acordo…) | POPs Triagem, Distribuição, Repasse, Cobrança |
| O agente | entrega e limites ("nunca") dos agentes da etapa | `docs/agentes/*.md` |
| Pasta do cliente | as 7 subpastas e quais a etapa usa | Pacote 37, POP Cobrança |
| Um caso real | o caso mais antigo que está hoje nessa etapa no próprio Mapa (só iniciais, área, dias na etapa, documentos, pasta, último andamento, meta e limite), "hoje" e "com a esteira" | dados ao vivo + esteira completa |
| O dia de cada um | o que muda para Ellen, Gabriel, Alan e Evaldo nessa etapa | esteira completa, Pessoas e funções |

Onde não existe conteúdo real, aparece **"a escrever com o Gabriel"**: lembrete da véspera e confirmação do horário (etapa 2), resumo do caso para o Gabriel (3), proposta e parecer por escrito (5), mensagem de apresentação de quem conduz (6), modelos de peça por área (7), texto de status ao cliente (9), os 5 modelos da régua (10), prazo para responder o primeiro contato e como se verifica conflito de interesse (1 e 3), encerramento e arquivo (9). Nada foi inventado. Só leitura: nada é gravado.

## Pacote 48 · Equipe: Faz e Nunca

Em cada cartão de agente, a descrição longa dá lugar a duas linhas: **Faz:** (missão do arquivo do agente) e **Nunca:** (linha NUNCA do mesmo arquivo). Vale também para a lista já gravada em `agentes` (procura pelo id). Só exibição.

## Testes feitos (cópia de estudo, 29/11, 12h)

- 46: caso no Retorno com D0 há 6 dias: etiqueta "retorno: meta 28/11 passou · limite 01/12" em âmbar; linha nova no caso; mensagem de cobrança D+10 da Hoje da Ellen sem "já começamos" e com a frase nova.
- 47: etapa 4 aberta por dentro com as 8 partes; Documentos com as listas por área; Mensagens com as três amostras e Copiar; Um caso real com um caso de verdade (iniciais, 5 dias na etapa, sem lista de documentos, pasta ligada); O dia de cada um; navegação para a etapa 5.
- 48: como Alan, 10 cartões com Faz / Nunca e Chamar só em Auditor, Prazos, Produção e Manual.

Sem erro no console. Nenhum dos três foi testado no site oficial.

## Publicação (29/11/2026, 12h58 a 13h03)

| Pacote | Merge no `main` | Hora | Conflito no fim do `index.html` | Site |
|---|---|---|---|---|
| 48 | `f5add72` | 12h58 | nenhum (primeiro a entrar depois do 41) | no ar em 40 s |
| 46 | `5779dd5` | 13h00 | esperado, resolvido por união (48 antes, 46 depois) | no ar em 50 s |
| 47 | `36ddbeb` | 13h02 | esperado, resolvido por união (46 antes, 47 depois) | no ar em 50 s |

Base: cópia de 28/11 23:53 (contagem idêntica ao banco na rev 960). Contagem depois de cada um: 51 seções, nenhum número menor; banco em 962 desde 12h59 por uso normal (`log` 1007, `tarefas` 162). Em cada merge, antes do commit, o `publicar.sh` passou o `index.html` unido pelo `checar_js.py` (`node --check` nos 4 blocos de script): 0 erros. Site aberto no navegador depois de cada um: tela de entrada, sem erro no console. Ordem dos blocos no fim do arquivo: 36, 40, 39, 38, 37, 45, 44, 42, 43, 41, 48, 46, 47. Desfazer qualquer um: `git revert -m 1 <merge>` e `git push`.
