# Ficha 16 · Pacotes 53 a 59 · Agente que desafoga os casos + pendências (rodada de 29/11/2026, tarde)

**Pedida por:** Gabriel (rodada C de 29/11, com dois complementos: "fechar o ciclo agente ↔ Gabriel sem copiar e colar" e o conteúdo das etapas 9 e 10). **Situação:** sete pacotes construídos, cada um no seu ramo de teste, testados na cópia de estudo sem banco (dados da cópia de 29/11 14h01, idêntica ao banco na rev 971). **Publicados no `main` em 29/11/2026, 15h35 a 15h49**, um por vez, na ordem 55 → 53 → 54 → 56 → 57 → 58 → 59, com "aprovado, publica" do Gabriel: merges `a3c9718` (55), `089a790` (53), `d166a58` (54), `2d40753` (56), `5e86925` (57), `1e22e88` (58), `e794d2f` (59). Cópia-base: `Dropbox/backup/Mapa/2026-11-29-1534.json` (rev 988, idêntica ao banco). Contagem igual antes e depois de cada um (51 seções; só `tarefas` 188 → 190 e `log` 1013 → 1016 por uso normal). Desfazer um: `git revert -m 1 <merge>`. Prints em `C:\Users\gabri\mapa-estudo\prints\p53-*.jpg` a `p59-*.jpg` e enviados no chat.

**Pré-requisito no banco:** Ficha 15 (o CHECK de status aceitar `decidido` e `delegado`): **aplicada em 29/11 às 15h00** com o "aprovado"; conferido de novo antes desta publicação (sete valores no CHECK; 44 pendentes, 3 aprovados, 1 decidido).

| Pacote | Ramo | O que faz | Para quem | Ordem sugerida |
|---|---|---|---|---|
| 53 · Decisões de hoje mostram a análise | `pacote-53-decisoes-analise` | Com `acao.link`/`resumo`/`opcoes`: resumo em 3 linhas, **Abrir pasta** (pasta do caso; arquivo é secundário), Abrir caso, `caso_titulo` ao lado; **opções do agente viram botões + campo obs** e a resposta grava `decidido` + `obs` | Gabriel | 2º |
| 54 · Análise do agente no caso | `pacote-54-analise-no-caso` | No topo do caso: último andamento do agente (`canal`/`origem` claude), 3 linhas, Abrir pasta/arquivo, e o estado: **aguardando você · D#** (decisão pendente), **aguardando equipe · nomes** (tarefa aberta) ou sem pendência. Respeita "quem vê" | todos (o que cada um pode ver) | 3º |
| 55 · Parados no seu nome + DESAFOGA | `pacote-55-parados-desafoga` | Cartão na Hoje do Gabriel: casos dele fora de Concluído/Protocolado sem registro há mais de 7 dias ou com tarefa dele vencida; marcar até 5 e **copiar um só comando** `DESAFOGA A, B, C`; "copiar só este" por linha | Gabriel | 1º |
| 56 · Central: indicadores e lote | `pacote-56-central-lote` | Indicadores: casos em produção no nome do Gabriel, análises aguardando decisão, casos sem responsável jurídico, cobranças sem dono. Aba **Atribuir em lote** (Jurídico → Alan, Cobranças → Evaldo pré-marcados): Simular, gravar só digitando "aprovado", desfazer por lote | só master | 4º |
| 57 · Recados no caso + Texto de status | `pacote-57-recados-status` | "Recados deste caso" (post-it com campo `caso`, preservado ao carregar) e "Deixar recado"; botão **Texto de status** monta o texto ao cliente (etapa, último andamento visível, próximo passo, quem acompanha) para copiar; nunca envia | todos (Ellen em especial) | 5º |
| 58 · Documentos por área em Ajustes | `pacote-58-docs-por-area` | Ajustes › Documentos por área: a lista padrão (Pacote 37) editável por área, "*" marca principal, Voltar ao padrão, Nova área; guarda em `biblioteca.docsArea`; o caso passa a usar a lista editada | Gabriel e sócios editam; demais veem | 6º |
| 59 · Como trabalhamos, etapas 9 e 10 | `pacote-59-como-trabalhamos-9-10` | Conteúdo decidido pelo Gabriel em 29/11: acompanhamento e fim (9 passos) e setor de cobranças do Grupo (10 passos, limites do agente em destaque, régua de 30 dias com a divergência do método C0 a C6 apontada, perguntas "a definir com os sócios") | todos (só leitura) | 7º |

Todos saem do `main` (`7216159`). Publicar um por vez: `preparar.sh` (merge sem commit + união + sintaxe), teste na cópia de estudo, `confirmar.sh`; contagem antes e depois; "aprovado, publica". Desfazer: `git revert -m 1` do merge.

## O que grava (nenhuma seção nova)

- 53: `fechamento_itens.status = decidido`, `obs`, `decidido_por`, `decidido_em` (tabela, não o documento). 54: nada. 55: nada (só área de transferência).
- 56: `casos[].respJur`, `cobrancas[].resp`, `prefs.Gabriel.lotesResp` (para desfazer).
- 57: `postits[]` com o campo opcional `caso` (o normalize passa a preservar esse campo: uma linha do núcleo, aditiva). 58: `biblioteca.docsArea`. 59: nada.

## Testes feitos (cópia de estudo, 29/11, como Gabriel, Ellen, Alan e Evaldo)

- 53: D5 com análise, opções a/b, obs "20%", opção a gravou "decidido"; "Abrir pasta" usa a pasta do caso; sem análise, as outras decisões ficam iguais.
- 54: caso com decisão pendente mostra "aguardando você · D6"; caso com tarefas abertas mostra "aguardando equipe · Ellen, Alan"; andamento só para sócios não aparece para a Ellen; Alan e Evaldo abrem sem erro.
- 55: 9 casos listados, 5 pré-marcados, botão "Copiar comando DESAFOGA (5)", limite de 5 com aviso, "copiar só este".
- 56: indicadores 18 / 1 / 48 / 80; lote simulado; sem "aprovado" nada grava; com "aprovado" 48 casos e 80 cobranças trocam de dono e o lote aparece; Desfazer devolve tudo.
- 57: recado criado dentro do caso aparece no caso; Texto de status montado para Gabriel e Ellen (nome capitalizado, andamento em até 220 letras, próximo passo em palavras do cliente).
- 58: 12 áreas; edição salva; o caso passa a usar a lista editada em "Usar a lista padrão"; Ellen só lê.
- 59: etapa 9 e 10 abrem por dentro com o texto novo, sem nomes.

Antes de publicar, cada arquivo unido foi aberto de novo na cópia de estudo (dados da cópia das 15h34) como Gabriel, Ellen, Alan e Evaldo, sem erro: 55 (cartão só para o Gabriel), 53 (Abrir pasta, Abrir caso e 4 botões de opção), 54 ("aguardando você" para o Gabriel; a Ellen vê o bloco sem o andamento só de sócios), 56 (indicadores 20 · 2 · 50 · 80, simulação sem gravar), 57 (Texto de status com 8 linhas para Gabriel e Ellen), 58 (12 áreas; a Ellen só lê), 59 (etapas 9 e 10 para Gabriel e Ellen). O site oficial abriu sem erro no console depois de cada merge; o primeiro uso real de cada botão no site é do Gabriel e da equipe.

## Travou / fora do escopo

- Casos que só existem no WhatsApp não aparecem em "Parados" (regra da Ellen: grupo novo = cartão no mesmo dia).
- O botão "copiar" depende da área de transferência do navegador; na cópia de estudo o teste conferiu o texto montado, não o colar.
- A régua nova de cobrança (dia 21 e dia 30) diverge do método C0 a C6; a tela mostra a divergência e nada foi alterado no método: a validar com o Evaldo.
