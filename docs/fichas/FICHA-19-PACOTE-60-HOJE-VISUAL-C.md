# Ficha 19 · Pacote 60 · Hoje do Gabriel no visual C (29/11/2026)

**Pedida por:** Gabriel ("Aprovado, publica o Pacote 60", 29/11, 16h08), depois de ver o print e a cópia de estudo. Base: `docs/estudo/HOJE-VISUAL-C.md` (proposta C escolhida em 29/11, com o que entra da A e da B e as três correções).

## O que faz

Só visual e organização da aba **"Durante o dia"** da tela Hoje, e **só para o Gabriel** (master real: `souMasterReal()`; o "Ver como" não liga o visual). Os cartões de sempre continuam todos lá, reorganizados:

1. **Faixa de abertura:** data, relógio, nome, resumo do dia (decisões, prazos na semana, parados no seu nome, audiências em 14 dias), a **primeira decisão** pendente e a **faixa da semana** (um botão por dia, com "1 item" / "N itens" / "livre"; clicar mostra o dia).
2. **Números grandes** (da B): decisões pendentes, análises do agente, prazos da semana, audiências em 14 dias, parados no seu nome, tarefas atrasadas.
3. **Duas colunas:** à esquerda, "O que precisa de você hoje" (decisões, tarefas vencidas, parados e audiências, cada uma com a etiqueta do motivo; clicar abre o caso), Decisões de hoje, Parados no seu nome, Suas audiências, Agora; à direita, o dia escolhido na faixa da semana com o **calendário do mês** (da A) que abre e fecha pelo botão "Ver o mês" (fechado por padrão), Protocolo da semana, Agenda de hoje, Equipe agora.
4. **Fileira de apoio:** Cobranças de hoje, Caixa rápida, Faxina das atrasadas, Post-its, Agenda da semana, Atalhos e qualquer cartão que outro pacote venha a acrescentar (nada some).
5. **Três correções:** "item/itens" em português; "desde DD/MM" num pedaço que não quebra de linha; **título de caso só com inicial ou primeiro nome** na tela (`p60Titulo`: os sobrenomes do cliente, como estão em `pessoas`, viram inicial; sequências de duas ou mais palavras com maiúscula viram iniciais, salvo a primeira palavra do título). O dado gravado não muda.
6. **Botões no alto:** "Visual clássico" (volta ao visual de antes; aparece então o botão "Visual novo" no alto da Hoje) e "Menos movimento" / "Mais movimento". Os dois guardam **só no aparelho** (`localStorage`: `mp-p60-off`, `mp-p60-mov`), nada no banco.

## Para quem

Gabriel (master real), aba "Durante o dia". **Ellen, Alan e Evaldo não veem nada**: a Hoje deles continua igual (conferido na cópia de estudo: nenhum elemento do 60 na tela dos três).

## O que grava

Nada no documento `estado.dados` e nada no banco. Nenhuma seção criada, removida ou renomeada.

## Peso

Medido na cópia de estudo (29/11): a camada visual custa **2 a 5 ms** por montagem da Hoje (a montagem inteira leva 14 a 55 ms); 60 quadros por segundo com e sem movimento; largura da página igual à da Hoje atual (sem rolagem horizontal nova). Por isso o movimento da C ficou ligado por padrão, com o botão para desligar.

## Como está no código

Um bloco só, no fim do `index.html`, antes de `/* INÍCIO */`: `/* ===== Pacote 60 · HOJE DO GABRIEL: VISUAL C ===== */`. Embrulha `render()`: depois da montagem normal, se for o Gabriel na aba "Durante o dia", reorganiza os cartões já montados (`p60Aplicar`). Fonte: `C:\Users\gabri\mapa-estudo\fontes\pacote60.js`. Ramo: `pacote-60-hoje-visual-c` (commit `3b10324`).

## Testes feitos (cópia de estudo, sem banco, dados da cópia das 15h34 e das 16h12)

- Gabriel: faixa, semana, 6 números, lista "O que precisa de você hoje" (11 itens), calendário abre e fecha, dia da semana clicável, títulos reduzidos ("Wil F.", "S. J.", "Inventário C. D."), 8 trechos "desde DD/MM" sem quebra, nenhum "items", sem erro no `__bootErr`.
- "Visual clássico" volta à Hoje de antes com o botão "Visual novo"; "Menos movimento" tira a animação da faixa e a entrada dos cartões.
- Ellen, Alan e Evaldo: Hoje igual à de antes, sem nenhum elemento do 60, sem erro.

## Publicação

Rito: cópia nova do banco antes (`Dropbox/backup/Mapa/2026-11-29-1612.json`, rev 989, idêntica ao banco pela impressão digital), `preparar.sh` (merge sem commit + trava de sintaxe), teste dos quatro na cópia de estudo, `confirmar.sh`, site conferido, contagem igual depois. Desfazer: `git revert -m 1 <merge>` no `main`. Resultado registrado em `docs/ESTADO.md`.

## Travou / fora do escopo

- O redutor de nomes é por regra, não por cadastro: um sobrenome sozinho num título (sem o nome do cliente em `pessoas`) passa. Corrigir o dado é faxina futura (Ficha 17).
- Ajustes pontuais do visual C, prometidos pelo Gabriel para a próxima rodada, entram em ficha nova.
- As outras telas (Atendimentos e casos, Tarefas, Cobranças) continuam no visual atual; vão tela por tela, em teste.
