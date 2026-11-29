# Ficha 12 · Pacotes 41 a 45 (nova fila de 29/11/2026, madrugada)

**Pedida por:** Gabriel (rodada de 29/11, autonomia por faixa) · **Base:** `docs/ESTEIRA-COMPLETA.md` (10 etapas validadas) e `docs/MAPA-DO-SISTEMA.md` · **Situação:** os cinco pacotes construídos, cada um no seu ramo de teste, testados na cópia de estudo sem banco (dados da cópia das 23:53 mais casos e decisões de exemplo). **Publicados em 29/11/2026, 11h46 a 11h51, um por vez, na ordem 45 → 44 → 42 → 43 → 41** (merges `57c8fa5`, `5daf119`, `c778003`, `7f25268`, `512549a`; cópia das 23:53 igual ao banco; contagem igual antes e depois de cada um, rev 960; site conferido sem erro no console depois de cada um). Prints enviados ao Gabriel no chat.

| Pacote | Ramo | Para quem | Ordem recomendada de publicação |
|---|---|---|---|
| 45 · Como trabalhamos | `pacote-45-como-trabalhamos` | todos (só leitura) | 1º: tela nova, não grava nada |
| 44 · Tela Equipe | `pacote-44-equipe` | todos; master liga/desliga e renomeia agentes | 2º: cria a seção `agentes` (51 → 52) na primeira abertura pelo master |
| 42 · Transcrição da consulta | `pacote-42-transcricao` | Gabriel e Ellen (caso) | 3º: só preenche o resumo que já existia |
| 43 · Esteira ajustada | `pacote-43-esteira-ajustada` | Gabriel, Ellen (Retorno e Fechamento); Ellen em Prazos | 4º: muda o que a Ellen vê em Prazos |
| 41 · Passar ao jurídico | `pacote-41-passagem` | Gabriel e Ellen (passam); Alan, Evaldo e Gabriel (recebem) | 5º: troca o botão da etapa 5 e cria recado e tarefa a quem recebe |

Todos saem do `main` com os Pacotes 36 a 40. Publicar um por vez (merge no `main`, cópia e contagem antes, "aprovado, publica"); os merges dão o mesmo conflito esperado no fim do `index.html`, resolvido por união com o `publicar.sh`. Desfazer: `git revert -m 1` do merge.

## Pacote 41 · Passar ao jurídico com o pacote de 9 itens (etapa 6)

| Onde | O quê |
|---|---|
| Caso › etapa 5. Fechamento | o botão "Fechou → passar ao Jurídico" vira **"… · pacote N/9"** e abre a conferência: relato, documentos, cadastro, pasta, estudo, viabilidade, contrato, boleto, tudo assinado. O Mapa marca o que já sabe (resumo ou consulta registrada, lista de documentos completa, ficha não provisória, pasta ligada, estudo e viabilidade no histórico, itens da etapa 5); o resto a pessoa marca à mão. |
| Mesma janela | **Quem conduz:** Alan, Evaldo ou Gabriel (escritório = Gabriel e Alan; Grupo = Alan, Evaldo e Gabriel). Campo de recado para quem recebe. |
| Ao passar | o caso vai para "Em produção", o responsável jurídico vira quem conduz, a tarefa "Caso recebido do atendimento: conferir o pacote e iniciar" vai para quem conduz, um **recado** (post-it azul) chega a quem conduz com o que falta, e o histórico do caso ganha o andamento "Passagem ao jurídico". A trava da etapa 5 (honorários, procuração e contrato) continua valendo. |

Grava: `casos[].passagem {conduz, em, quem, itens, falta, msg}`, `casos[].respJur`, registro no caso, 1 tarefa (a que já existia, com responsável e texto novos), 1 post-it. Nenhuma seção nova.

## Pacote 42 · Transcrição da consulta vira andamento (etapa 3)

Caso › Histórico de atendimento ganha **"Colar a transcrição da consulta"**: cola o texto do Transcritor (ou qualquer anotação) e clica **Montar o resumo em 3 partes**. O Mapa separa "o que o cliente contou", "o que foi pedido" e "o que ficou combinado" (por sinais no texto: perguntas e pedidos; combinados, prazos, documentos) e deixa o rascunho no campo do resumo, marcado como rascunho a conferir. A pessoa confere e clica em Registrar atendimento, como já era. Botão **Copiar pedido de resumo para a Vera** monta o pedido com o texto, para quem preferir o resumo feito pelo Claude.

A transcrição inteira **não é gravada** no documento (ficaria pesado); fica no arquivo da pasta, com o link no campo que já existe. Grava só o registro (`casos[].registros`) como antes. **Limite:** o rascunho é por regras simples, não por inteligência artificial; o resumo bom continua dependendo da pessoa ou da Vera. O resumo automático de verdade fica para o Agente de Análise (via API).

## Pacote 43 · Esteira ajustada (etapas 5 e 8)

| Onde | O quê |
|---|---|
| Caso › etapa 4. Retorno | bloco **"Fechamento · passo do Gabriel, no retorno"**: botões **Fechou → preparar a contratação** e **Não fechou** (só Gabriel e sócios) e a lista do que a **Ellen prepara** (contrato, procuração, boleto ou Pix). Fechou: andamento "Fechou no retorno" e o caso vai para a etapa 5. Não fechou: andamento e o caso vai para Não fechou. |
| Caso › etapa 5. Fechamento | nota "O fechamento é do Gabriel, no Retorno (fechou em DD/MM). Aqui a Ellen prepara contrato, procuração e boleto e passa ao jurídico com o pacote" e a mesma lista de preparação. Os nomes das colunas **não mudam** (seriam dado; renomear "5. Fechamento" para "5. Contratação" fica para uma ficha com aprovação). |
| Prazos › Protocolo da semana (Ellen) | a Ellen passa a ver a semana inteira (antes via só os prazos no nome dela), sem os botões de Peça pronta, intimações, Protocolar, link da peça, importar e desfazer; com a faixa "Você acompanha e cobra. Quem protocola é o responsável" e o botão **Cobrar Alan no WhatsApp**. No card completo, só os links de pasta e minuta. Se algum botão de ação escapar, o clique é barrado com aviso. |
| Hoje da Ellen › Durante o dia | cartão **Protocolo da semana** (feitos de total, próximo, Ver a semana, Cobrar Alan). |

Grava: `casos[].fech {status, quem, em, prep}` e registros no caso. Nenhuma seção nova; `funil` intacto.

## Pacote 44 · Tela Equipe: o escritório virtual (Ficha 11)

Menu › Equipe › **Equipe (escritório virtual)**: cartões das 4 pessoas na cor de cada uma (função em uma frase, tarefas abertas e atrasadas, casos que conduz, prazos da semana, recados abertos; botões + Recado e Tarefas), bloco **Esperando alguém** (decisões do fechamento, documentos a cobrar, prazos vencidos sem baixa, tarefas atrasadas por pessoa) e os **10 agentes em roxo** (função, quem aprova, onde roda, status, gatilho, skills). Cada pessoa vê o botão **Chamar** só nos agentes que pode chamar (tabela do `docs/agentes/README.md`); o master vê todos, liga/desliga e renomeia. **Chamar** (fase 1) monta o pedido com o caso escolhido e quem pede, copia e abre o Claude; nada roda pelo Mapa.

Dados: **seção nova `agentes`** (a única desta fila), criada pelo master na primeira abertura com os 10 do README (contagem passa de 51 para 52, explicado). Tabela única de cores `COR_PESSOA` no `index.html` e no `sala.html` (os mesmos valores que a sala já usava; as classes c1 a c6 passam a sair da tabela). "Hoje de fulano" só avisa para usar o Ver como (abrir a Hoje de outra pessoa direto fica para depois).

## Pacote 45 · Tela "Como trabalhamos"

Menu › Manuais e método › **Como trabalhamos**: as 10 etapas da esteira em cartões (quem faz, agente, o que acontece, onde queremos chegar), a regra de quem conduz e a regra de ouro, botões **Copiar o texto** e **Imprimir**, atalho para a Equipe. Só leitura; nada é gravado. Conteúdo igual ao `docs/ESTEIRA-COMPLETA.md`.

## Desenhos (só documento, nada construído)

- `docs/estudo/VERA-ENTRADA-WHATSAPP.md`: o que precisa para a Vera fazer a entrada sozinha no WhatsApp (canal oficial, provedor ou acesso direto, ponte no Supabase, cérebro via API, fila de supervisão), regras, custo estimado por mês, fases e o que o Gabriel decide.
- `docs/estudo/AGENTE-COBRANCA-CONTATO.md`: o Agente de Cobrança contatando devedores (lote do dia aprovado pelo Evaldo, horário, só o devedor, mensagens aprovadas, tudo registrado, alçada por credor), peças, custo, fases e decisões.

## Testes feitos (cópia de estudo, 29/11 de madrugada)

- 41: caso na etapa 5 com os 3 itens marcados; pacote 5/9 conferido pelo Mapa; marcado "Estudo" à mão; conduz Evaldo; passou: caso em "Em produção", etiqueta Evaldo, linha "Passou ao jurídico em 29/11", recado e tarefa criados.
- 42: transcrição de exemplo colada; roteiro em 3 partes montado com tipo Consulta; registrado no histórico.
- 43: caso no Retorno; "Contrato preparado" marcado; "Fechou" levou à etapa 5 com a nota e o item marcado; como Ellen, Protocolo da semana com 16 cards sem botões de ação, faixa e Cobrar Alan; card completo só com links; cartão na Hoje dela.
- 44: tela Equipe como Gabriel (4 pessoas, 6 pendentes, 10 agentes), janela Chamar com caso e pedido. Como Ellen: Chamar só na Vera, Atendimento, Contratos e Financeiro, Cobrança (ela aprova junto com o Evaldo) e Manual; sem ligar/desligar. Corrigido no teste: a checagem de master passou a ser `souMasterReal()`, porque `hjPode()` é aberto para Ellen e Alan pelos Pacotes 32 e 33 (o mesmo ajuste entrou no Pacote 43 para o botão Fechou).
- 45: tela aberta pelo menu, 10 cartões, copiar texto.

Sem erro no console em nenhum. Nenhum dos cinco foi testado no site oficial nem com o banco.
