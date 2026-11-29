# Ficha 14 · Pacotes 49 a 52 e 39b (fila de 29/11/2026, 12h30)

**Pedida por:** Gabriel (rodada de 29/11, segunda mensagem da tarde, autonomia por faixa) · **Base:** decisões do Gabriel de 29/11 gravadas em `docs/ESTEIRA-COMPLETA.md` (etapas 6, 7 e 8) · **Situação:** **publicados em 29/11/2026, 13h20 a 13h31, na ordem 39b → 50 → 51 → 52 → 49** (ver "Publicação" no fim). Prints enviados ao Gabriel no chat.

| Pacote | Ramo | Para quem | Ordem recomendada de publicação |
|---|---|---|---|
| 39b · Verificador de versão mais leve | `pacote-39b-versao-leve` | todos | 1º: tira o peso da abertura |
| 50 · Passar ao jurídico, complementos | `pacote-50-passagem-2` | Gabriel, Ellen, Alan, Evaldo | 2º |
| 51 · Produção sem o Gabriel; Evaldo no caminho do Alan; lugar da minuta do agente | `pacote-51-producao` | Alan, Evaldo (Hoje e caso); sócios (kit) | 3º |
| 52 · Audiências do Gabriel; Ellen avisa o cliente | `pacote-52-audiencias` | Gabriel (audiências), Ellen (avisos) | 4º |
| 49 · Central de controle | `pacote-49-central` | só o Gabriel (master) | 5º: lê os campos dos pacotes 50, 51 e 52 |

Todos saem do `main` com os Pacotes 36 a 45 (os 46, 47 e 48 ainda esperam a cópia). Publicar um por vez, cópia e contagem antes, "aprovado, publica"; conflito esperado no fim do `index.html`, resolvido por união com o `publicar.sh`. Desfazer: `git revert -m 1` do merge.

## 39b · Verificador de versão mais leve

O Pacote 39 baixava o `index.html` inteiro (465 KB) 15 s depois de abrir e a cada 10 min só para comparar. Agora pergunta só a etiqueta do arquivo ao GitHub (pedido HEAD: data e tamanho, 0 KB, 6 ms); a primeira verificação passa para 60 s. A faixa "Versão nova" continua igual. Nada grava.

## 50 · Passar ao jurídico, complementos (etapa 6)

| O quê | Como |
|---|---|
| Quem recebe confirma em 1 dia útil | No caso, bloco "Passagem ao jurídico": botão **Assumi este caso** para quem conduz (ou um sócio). Confirmar fecha a tarefa "Caso recebido do atendimento" e registra o andamento. Sem confirmação depois do prazo: linha vermelha no caso, cartão **Passagens ao jurídico sem confirmação** na Hoje do Gabriel (com "Cobrar no WhatsApp") e alerta na Central. |
| Item faltando: só o Gabriel libera, com motivo | Na janela do pacote, quem não é master não passa com item faltando. O Gabriel vê o campo **Motivo da liberação** (obrigatório). Cada item que falta vira **tarefa "Pendência do pacote: …"** (relato, estudo e viabilidade para o Gabriel; documentos, cadastro, pasta, contrato, boleto e assinaturas para a Ellen), com prioridade alta e o motivo na observação. |
| Mensagem ao cliente | Botão **Copiar aviso ao cliente (jurídico vai conduzir)**: "Olá, <nome>! Boas notícias: o seu caso já está com o nosso jurídico. Quem vai conduzir é o Dr. <nome>…". A Ellen cola no WhatsApp. |
| Ficha do caso de uma página | Campo **Link da ficha do caso (1 página)** no caso e botão **Montar rascunho da ficha** (13 partes da ficha de repasse, preenchidas com o que o Mapa já sabe; o resto fica "(completar)"). |

Grava: `casos[].passagem.{ate, confirmadoEm, confirmadoPor, liberacao}`, `casos[].fichaUrl`, tarefas com `origem: "passagem-pend"`. Nenhuma seção nova.

## 51 · Produção (etapa 7)

| O quê | Como |
|---|---|
| Alan e Evaldo validam e protocolam sem o Gabriel | O fluxo do Protocolo da semana já não tinha trava do Gabriel. O que tinha era o kit judicial da cobrança ("Aprovado pelo Dr. Gabriel para protocolo", só o master marcava): passa a ser **"Aprovado para protocolo (Gabriel, Alan ou Evaldo)"**, com o nome de quem aprovou no histórico da cobrança. |
| Evaldo segue o mesmo caminho do Alan | O Evaldo passa a abrir a **mesma Hoje do Alan** (Começar, Durante e Encerrar o dia com Protocolo de hoje e da semana, esteira do Jurídico, check-in), com os prazos e casos dele; as preferências ficam no nome dele. |
| Lugar da minuta do agente | No caso do Jurídico, bloco **Minuta do agente**: link da minuta (05 Peças), situação (aguardando, pronta para validar, validada, protocolada), relatório da auditoria (06 Resultados da IA) e "auditoria feita"; ao validar, "o que mudou na minuta" (nada, forma e texto, tese ou pedido, fatos ou documentos) e o motivo. Botões **Pedir minuta ao Agente de Produção** e **Pedir auditoria** montam o pedido e abrem para colar no Claude (fase 1, como o Chamar da Equipe). A Central lê daqui o selo da auditoria e o que mudou. |

Grava: `casos[].minutaAgente {url, status, auditoriaUrl, auditoriaOk, ajuste, pedidoEm}`, `cobrancas[].kit.aprovDr` por sócio (campo que já existia). Nenhuma seção nova.

## 52 · Prazos e audiências (etapa 8)

| O quê | Como |
|---|---|
| Audiências são do Gabriel | Audiência nova (colada ou à mão a partir de 29/11) nasce com o Gabriel como responsável (ele pode trocar na janela). Em Prazos e publicações, botão **Puxar as N sem dono para o Gabriel** para as audiências abertas ainda no padrão antigo. |
| Na semana do Gabriel, ligadas ao caso | Cartão **Suas audiências · próximos 14 dias** na Hoje do Gabriel (data, hora, processo, caso ligado, se tem roteiro), com **Abrir** e **Preparar**. |
| Roteiro de preparação | Na janela do prazo, campo **Roteiro de preparação (audiência ou perícia)** e botão **Copiar pedido de preparação (Agente de Produção)** (pedido para a skill de preparação de audiência). |
| Ellen avisa o cliente depois de cada protocolo | Ao protocolar (Alan ou Evaldo), nasce para a Ellen a tarefa "Avisar o cliente do protocolo P…" e o prazo fica marcado; a Hoje da Ellen ganha o cartão **Avisar clientes dos protocolos** com **Copiar mensagem** ("Olá, <nome>! Passando para avisar: hoje protocolamos … no seu processo …") e **Avisei**. Ela continua sem protocolar (Pacote 43). |

Grava: `prazos[].roteiro`, `prazos[].respAud`, `prazos[].prot.avisoCliente`, tarefas com `origem: "aviso-protocolo"`. Nenhuma seção nova.

## 49 · Central de controle (só master)

Menu › Só sócios › **Central de controle** (só o Gabriel vê; para os outros o item some e a tela redireciona). Quatro abas:

| Aba | O quê |
|---|---|
| Semana por pessoa | Gabriel, Alan, Evaldo e Ellen: prazos da semana, protocolados, adiantados, vencidos sem baixa, audiências em 14 dias, tarefas abertas e atrasadas, casos que conduz. |
| Alertas | só o que saiu do trilho: vencendo em até 2 dias sem minuta; sem baixa; caso recebido e não confirmado (Pacote 50); pacote liberado com pendência; documentos parados (D+3/5/10 vencidos ou 10 dias); sem dono (caso no Jurídico sem responsável jurídico; cobrança sem responsável); "você pediu para ver antes". Cada item com botão para abrir. |
| Produção | por responsável: cada peça do Protocolo da semana (e as protocoladas nos últimos 7 dias) com situação (sem minuta, minuta pronta, peça pronta, protocolada), selo da auditoria e o que mudou na minuta (do caso, Pacote 51), links da minuta e da peça, e o botão **Quero ver antes de protocolar**: marca o prazo, o responsável vê o aviso no card e, ao clicar em Protocolar, o Mapa pergunta se o Gabriel já viu; o Gabriel libera com "Vi, pode protocolar". Também lista as minutas do agente nos casos. |
| Acessos | **só mostra**: papéis da tabela `perfis` (nome, papel, conta abreviada), acesso às áreas por pessoa (o quadro que já existia em "Acesso às áreas", mais Cobranças), quem chama cada agente, regras fixas do papel. Aviso em vermelho: mudar permissão é faixa vermelha, com ficha e "aprovado". |

Grava só `prazos[].prot.verAntes {quem, em, liberadoEm}`. Nenhuma seção nova.

## Testes feitos (cópia de estudo, 29/11)

- 39b: etiqueta lida em 6 ms com 0 KB; faixa continua funcionando.
- 50: passagem com 4 itens faltando: sem motivo não passa; com motivo passou, 4 pendências abertas, cartão na Hoje do Gabriel, "Assumi este caso", aviso ao cliente copiado.
- 51: Evaldo abriu a mesma Hoje do Alan (Sua mesa, 3 abas, Protocolo); bloco Minuta do agente no caso do Jurídico, situação "validada" abriu "o que mudou", pedido ao Agente de Produção copiado; como Evaldo, a caixa "Aprovado para protocolo (Gabriel, Alan ou Evaldo)" do kit ficou habilitada.
- 52: "Puxar as 1 sem dono para o Gabriel" em Prazos; cartão "Suas audiências" na Hoje do Gabriel com a audiência de 02/12 e "sem roteiro"; campo do roteiro e pedido de preparação copiado; como Ellen, cartão "Avisar clientes dos protocolos" com a mensagem pronta e "Avisei".
- 49: Central com as 4 abas; semana por pessoa (Alan 16 prazos); alertas (10 vencendo sem minuta, 3 documentos parados, 47 sem dono); produção com "Quero ver antes de protocolar" marcado no P1; acessos com áreas, agentes e regras; como Alan o item do menu não aparece.

Antes de cada envio, o `index.html` unido (com os pacotes já no ar) foi aberto na cópia de estudo sem banco: Gabriel, Ellen, Alan e Evaldo, mais as telas Atendimentos e casos (50), Cobranças (51), Prazos (52) e a Central com as 4 abas (49), sem erro. No site oficial, só a abertura (tela de entrada, sem erro no console) foi conferida depois de cada publicação.

## Publicação (29/11/2026, 13h20 a 13h31)

| Pacote | Merge no `main` | Hora | Conflito no fim do `index.html` | Site |
|---|---|---|---|---|
| 39b | `e429c48` | 13h20 | esperado, união (47 antes, 39b depois) | no ar em 50 s |
| 50 | `25eb5b7` | 13h23 | esperado, união | no ar em 40 s |
| 51 | `1d4de7b` | 13h25 | esperado, união | no ar em 40 s |
| 52 | `5ead011` | 13h27 | esperado, união | no ar em 50 s |
| 49 | `0e6408d` | 13h30 | esperado, união | no ar em 40 s |

Base: cópia de 29/11 13h14 (`mapa-atendimento-copia-2026-11-29T16h14.json`), contagem idêntica ao banco na rev 965. Contagem depois de cada um: 51 seções, nenhum número menor (rev 965 → 967 às 13h24 por uso normal: `log` 1021 → 1026, `tarefas` 167 → 170; o resto idêntico). Procedimento novo, em duas etapas: `preparar.sh <ramo>` (merge sem commit, união, trava de sintaxe com `node --check` nos 4 blocos de script, INÍCIO único), teste na cópia de estudo, `confirmar.sh <marcador> "<msg>"` (commit, push, espera do Pages). Na Central (49), a aba Acessos só lê a tabela `perfis` e o quadro `areaAcesso`; conferido no código do arquivo unido: as únicas gravações do bloco são `prazos[].prot.verAntes` ("quero ver antes" e "vi, pode protocolar"). Ordem dos blocos no fim do arquivo: 36, 40, 39, 38, 37, 45, 44, 42, 43, 41, 48, 46, 47, 39b, 50, 51, 52, 49. Desfazer qualquer um: `git revert -m 1 <merge>` e `git push`.
