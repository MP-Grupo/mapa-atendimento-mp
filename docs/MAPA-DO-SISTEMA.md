# Mapa do sistema, pela esteira (29/11/2026)

Roteiro: `docs/ESTEIRA-COMPLETA.md`. Para cada etapa, o que o Mapa já faz, onde fica na tela, que dados usa e o que falta. Atualizar a cada pacote publicado.

Legenda de situação: **pronto** (no ar) · **em teste** (ramo, esperando "aprovado, publica") · **falta** (sem ficha ou só desenho).

## 1. Contato (Ellen · meta: a Vera faz a entrada)

| Já faz | Onde | Dados |
|---|---|---|
| Cadastro da pessoa e abertura do caso na esteira de Atendimento | Pessoas; Atendimentos e casos (coluna 1. Contato); "+ Novo atendimento" na Hoje da Ellen | `pessoas`, `casos`, `funil` |
| Anotação rápida com cliente novo (vira ficha "a completar") | Caixa rápida / Anotar (janelinha) | `tarefas` (origem caixa/anotar), `pessoas.provisoria` |
| Pasta padrão no Drive (botão copia os 7 nomes e abre o Drive) | Ficha da pessoa › Pastas; caso › Etapa | `pessoas[].pastas`, `casos[].pastaUrl` · **pronto (Pacote 37, 29/11)** |
| WhatsApp 9955 (IA da Meta, fora do Mapa) | tela WhatsApp 9955 | fora do documento |

Falta: a Vera fazendo a entrada sozinha pelo WhatsApp (só desenho: `docs/estudo/VERA-ENTRADA-WHATSAPP.md`); criar a pasta no Drive pelo Mapa (integração).

## 2. Agendamento (Ellen)

| Já faz | Onde | Dados |
|---|---|---|
| Compromisso na agenda, sala de reunião, lembretes | Agenda; Sala de reunião (`sala.html`); Lembretes | `eventos`, `lembretes`, tabela `sala_reservas` |
| Itens de passagem da etapa (sinal, confirmação) | caso › Etapa 2. Agendamento e consulta (portão) | `casos[].chk` |
| Mensagem pronta da etapa | Hoje da Ellen › Roteiro desta etapa; Biblioteca | `biblioteca.mensagens` |

Falta: confirmação e lembrete automáticos ao cliente (Agente de Atendimento); conferência do sinal (Asaas, Agente de Contratos e Financeiro).

## 3. Primeira consulta (Gabriel)

| Já faz | Onde | Dados |
|---|---|---|
| Registrar atendimento no caso (tipo, data, link do arquivo, resumo) | caso › Histórico de atendimento | `casos[].registros` |
| Transcritor M&P (modo pasta) grava a transcrição na pasta do cliente | fora do Mapa (`docs/estudo/TRANSCRITOR-MODO-PASTA.md`) | arquivo .txt na pasta |

**Pronto (Pacote 42, 29/11):** colar a transcrição no caso; o Mapa monta o roteiro do resumo em 3 partes (por regras simples) e a pessoa registra. Falta: o resumo feito por agente, sem ninguém editar.

## 4. Documentos e viabilidade (Ellen cobra, Gabriel estuda)

| Já faz | Onde | Dados |
|---|---|---|
| Lista de documentos do caso, essencial/complementar, pedido pronto para o WhatsApp | caso › Documentos pedidos ao cliente | `casos[].docsLista` |
| Lista padrão por área, data do pedido, cobrança D+3/D+5/D+10 na Hoje da Ellen com mensagem pronta e tarefa ao Gabriel em D+10 | Hoje da Ellen › Documentos a cobrar | `docsLista[].pedidoEm`, `cobradoEm[]` · **pronto (Pacote 37, 29/11)** · lista por área editável em Ajustes **em teste (Pacote 58)** |
| Prazo de viabilidade e retorno (D0, viabilidade até, retorno até) | caso › Etapa | `casos[].d0`, `viabAte`, `retornoAte` |
| "Rode a pasta" (análise completa da pasta) | skill no Claude do Gabriel (`docs/skills/rode-a-pasta`) | resultado em `06 Resultados da IA` e, pela ponte, no caso |

Falta: Agente de Análise dentro do Mapa (botão no caso, via Edge Function).

## 5. Retorno e fechamento (Gabriel fecha; Ellen prepara)

| Já faz | Onde | Dados |
|---|---|---|
| Colunas 4. Retorno e 5. Fechamento, com portão (honorários, procuração, contrato) e trava para o jurídico | Atendimentos e casos; caso › Etapa | `funil`, `casos[].chk` |
| Mensagens de retorno (viável / não viável) | Hoje da Ellen › Mensagem pronta da etapa | `biblioteca.mensagens` |

**Pronto (Pacote 43, 29/11):** bloco "Fechamento · passo do Gabriel" no Retorno (Fechou / Não fechou) e a lista do que a Ellen prepara (contrato, procuração, boleto). Falta: Agente de Contratos e Financeiro. **Pronto (Pacote 46, 29/11):** retorno com meta (5 dias úteis) e limite (7) no cartão e no caso; mensagem de documentos sem "já começamos o estudo" e com o aviso de que o prazo conta de todos os documentos.

## 6. Passagem ao jurídico (Gabriel e Ellen passam)

| Já faz | Onde | Dados |
|---|---|---|
| Botão "Passar ao jurídico" (só com os 3 itens do portão) | caso › Etapa 5. Fechamento | `casos[].coluna`, `casos[].jur` |
| Responsável jurídico (Alan ou Evaldo) e "em conjunto com o Grupo" | caso › Editar dados · **pronto (Pacote 35)** | `casos[].respJur`, `conjunto` |

**Pronto (Pacote 41, 29/11):** o botão da etapa 5 confere o pacote de 9 itens, pergunta quem conduz (Alan, Evaldo ou Gabriel) e avisa quem recebe com recado e tarefa. Falta: Agente Auditor conferindo o pacote. **Pronto (Pacote 50, 29/11):** quem recebe confirma em 1 dia útil (alerta ao Gabriel); liberação com item faltando só pelo Gabriel, com motivo e pendências; aviso ao cliente; ficha de 1 página.

## 7. Produção (Alan e Evaldo; Gabriel em alguns)

| Já faz | Onde | Dados |
|---|---|---|
| Esteira do Jurídico (colunas B) com roteiro da etapa; Sala do Alan na Hoje | Atendimentos e casos; Hoje do Alan · **pronto (Pacote 33)** | `funil`, `casos`, `prefs["Alan"].dia` |
| Minuta ligada ao prazo ("Abrir minuta", selo "minuta pronta, validar", registro do que mudou) | Prazos › Protocolo da semana · **pronto (Pacote 35)** | `prazos[].prot.minuta`, `minutaPronta`, `ajuste` |
| Skills de produção e auditoria | Claude do Gabriel (`advogado-mp`, `preparacao-audiencia-mp`, `auditoria-*`) | fora do Mapa |

**Pronto (Pacote 51, 29/11):** Evaldo na mesma Hoje do Alan; kit judicial aprovado por sócio; bloco Minuta do agente no caso (link, situação, auditoria, o que mudou; pedidos ao Agente de Produção e ao Auditor, fase 1). Falta: agentes via API.

## 8. Prazos, protocolos e audiências (Alan e Evaldo; Ellen auxilia)

| Já faz | Onde | Dados |
|---|---|---|
| Colar publicações do dia, data sugerida em dias úteis, "data conferida", enviar aos sócios | Prazos › Prazos e publicações | `prazos` |
| Protocolo da semana (importar CSV/MD/JSON, P1…Pn, Peça pronta, intimações, Protocolar com nº do evento, check-in 10h/14h/16h30, Radar) | Prazos › Protocolo da semana · **pronto (Pacotes 29 a 35)** | `prazos[].prot`, `protRadar` |
| Botão "Abrir no eproc", caso ligado ao prazo | **pronto (Pacote 35)**; link a confirmar com o Alan | `prazos[].casoId`, `eproc` |
| "Cumprida" visível na linha da audiência; só iniciais nos cards | **pronto (Pacotes 38 e 40, 29/11)** | exibição |

**Pronto (Pacote 43, 29/11):** a Ellen vê o Protocolo da semana inteiro para acompanhar e cobrar, sem os botões de protocolar; cartão na Hoje dela. **Pronto (Pacote 52, 29/11):** audiências do Gabriel (responsável padrão, cartão na Hoje, roteiro de preparação); Ellen avisa o cliente depois de cada protocolo. Falta: Agente de Prazos lendo o DJEN (API devolveu 403; teste no navegador pendente).

## 9. Acompanhamento e fim (quem conduz; Ellen avisa o cliente)

| Já faz | Onde | Dados |
|---|---|---|
| Andamentos e histórico do caso; casos parados na Hoje do Gabriel, da Ellen e do Alan | caso; Hoje (Começar o dia) | `casos[].registros`, `movidoEm` |
| Decisões D# do fechamento com Decidir, Delegar e Nova data; faxina das atrasadas | Hoje do Gabriel · **pronto (Pacote 36)** · análise do agente na decisão (opções viram botões) e no caso (estado da conversa) **em teste (Pacotes 53 e 54; precisa da Ficha 15)** | tabela `fechamento_itens`, `tarefas`, `prefs["Gabriel"].dec` |
| Skill casos parados (segunda 7h) | Claude do Gabriel (`docs/skills/casos-parados`) | lê o Mapa, grava pela ponte |

**Em teste (Pacotes 55, 57 e 59):** "Parados no seu nome" com o comando DESAFOGA em lote na Hoje do Gabriel; recados dentro do caso e botão "Texto de status" para a Ellen copiar; etapas 9 e 10 por dentro com as regras decididas em 29/11. Falta: encerramento e repasse com POP próprio (`docs/pops/POP-REPASSE-AO-JURIDICO.md` é rascunho); perguntas "a definir com os sócios".

## 10. Setor de cobranças (Evaldo e Ellen; carteira dos credores do Grupo)

| Já faz | Onde | Dados |
|---|---|---|
| 81 fichas de crédito, etapas C0 a C8, cálculo, régua, acordo, kit judicial, protocolo, relatório ao credor | Cobranças · **pronto** | `cobrancas`, `cobAcesso`, tabela `financeiro` |
| Responsável em 1 clique na ficha | **pronto (Pacote 38, 29/11)** | `cobrancas[].resp` |
| Skill `cobranca-mp` (kit judicial, régua) | Claude do Gabriel | fora do Mapa |

Falta: régua rodando (D0 a D+30) com responsável definido (80 cobranças sem dono de fato; decisão: Evaldo); papel "grupo" para o Evaldo (S3); Agente de Cobrança contatando devedores (só desenho: `docs/estudo/AGENTE-COBRANCA-CONTATO.md`).

## Transversal

| Já faz | Onde |
|---|---|
| Visual Folha, Hoje por pessoa (Gabriel, Ellen, Alan), Casa Folha | **pronto (Pacotes 31 a 34.1)** |
| Aviso de versão nova e limpeza do estilo guardado no aparelho; verificação leve, só a etiqueta do arquivo | **pronto (Pacotes 39 e 39b, 29/11)** |
| Recados (post-its), chat, pedidos, avisos fixados | Recados; Chat da equipe; Pedidos |
| Painel e dados: cópias automáticas, baixar e restaurar cópia | Painel e dados › Dados (nunca sai) |
| Permissões por papel e acesso às áreas | `perfis`, `areaAcesso` |
| Central de controle (só master): semana por pessoa, alertas, produção, acessos só leitura | **pronto (Pacote 49, 29/11)**; indicadores (casos em produção no nome do Gabriel, análises aguardando decisão) e atribuição de responsável em lote com "aprovado" e desfazer **em teste (Pacote 56)** |

**Pronto (29/11):** tela **Equipe** com as pessoas e os 10 agentes (Pacote 44, Ficha 11) e tela **Como trabalhamos** com as 10 etapas (Pacote 45). **Pronto (29/11, 13h):** Faz / Nunca em cada agente (Pacote 48) e cada etapa do Como trabalhamos aberta por dentro, em 8 partes (Pacote 47; 13 textos ainda "a escrever com o Gabriel"). Falta: menu em salas (34 telas → 10), versão para celular, dados sensíveis em tabela protegida (S4).
