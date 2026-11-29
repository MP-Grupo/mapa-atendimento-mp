# Agentes do escritório virtual M&P (10 agentes por função)

Definição de 28/11/2026 (Envio ao Code, parte B). Substitui o quadro anterior "Pessoa · Função". Documentação, nada implementado. Formato técnico conforme a documentação de Managed Agents (beta), lida em 28/11/2026 em `platform.claude.com/docs/en/managed-agents/*`.

## Decisão principal: o Mapa é o escritório virtual

- **Todos os agentes rodam no Mapa.** Não moram no Claude pessoal de ninguém (o Claude do Alan e o da Ellen são de uso pessoal).
- **Agentes são por função, não por pessoa.** O Agente de Prazos ajuda o Alan nos casos do Alan e o Evaldo nos casos do Evaldo.
- **Permissão segue quem chama.** O agente só lê e grava o que a pessoa que o chamou pode ver. O Evaldo, ao chamar qualquer agente, só alcança as cobranças, os casos em que é o responsável jurídico e os casos em conjunto.
- **Gabriel (master) vê, chama, liga, desliga e acompanha todos**, com histórico por agente e por caso e o custo de cada um.
- Rodam no Console do Grupo M&P (API), chamados pelo Mapa por Edge Function no Supabase (chave só em Secrets). Cada execução não tem memória de conversa: lê só os dados do caso e da pasta.
- O Claude do Gabriel continua com as rotinas da Vera e as skills. O "rode a pasta" é testado primeiro lá (sem API) e depois vira o Agente de Análise dentro do Mapa.
- O agente prepara, organiza e avisa; a pessoa decide, protocola e envia; nunca dá parecer, chance, valor nem prazo ao cliente.
- Cada agente tem uma **pessoa que aprova** (recebe o resultado e decide), definida pelo caso ou pela função.

## Os 10 agentes

| # | id | Agente | Função | Auxilia (aprova) | Gatilho | Status hoje |
|---|---|---|---|---|---|---|
| 1 | `vera` | Vera · Assessora e WhatsApp | Dia do Gabriel, casos parados, e-mail, reuniões → tarefas, decisões D#; frente dos WhatsApps 9955 e de atendimento (hoje IA da Meta; integração depois) | Gabriel (e Ellen no WhatsApp) | Horário + chegada de mensagem | pela metade (rotinas do Cowork) |
| 2 | `analise` | Agente de Análise | "Rode a pasta": lê pasta, transcrições, e-mails e processo inteiro; linha do tempo, dossiê, viabilidade e estratégia | Gabriel | Botão no caso | rascunho de skill pronto para teste (`docs/skills/rode-a-pasta`) |
| 3 | `auditor` | Agente Auditor | Confere peça, contrato ou dossiê contra o processo inteiro antes de sair; relatório com contradições e pendências grifadas | Gabriel e quem fez a peça | Botão "Auditar" / caso "pronta para auditoria" | pronto nas skills, sem botão |
| 4 | `negocios` | Agente de Negócios | Método (OpMaster), propostas comerciais, marketing | Gabriel e Evaldo | Botão | não existe |
| 5 | `atendimento` | Agente de Atendimento | Cadastro, pasta padrão, checklist e cobrança de documentos, agenda, status do processo ao cliente | Ellen | Chegada de documento + régua de dias + botão | não existe |
| 6 | `contratos` | Agente de Contratos e Financeiro | Contrato, procuração, assinatura, honorários, Asaas, régua de cobrança de honorários | Ellen e Gabriel | Botão + data da régua | não existe |
| 7 | `prazos` | Agente de Prazos | Lê publicações e intimações (DJEN e tribunais), cria o prazo "a conferir" ligado ao caso, monta o pacote, alimenta o Protocolo da semana | Responsável jurídico do caso (Alan ou Evaldo) | Horário diário + botão | pela metade (entradas manuais existem) |
| 8 | `producao` | Agente de Produção | Pesquisa, minuta com os nossos modelos (conferindo o processo inteiro), preparação de audiência, pacote de protocolo | Responsável jurídico do caso (Alan ou Evaldo) | Botão no caso | pronto nas skills, sem botão |
| 9 | `cobranca` | Agente de Cobrança | Cobranças extrajudiciais e judiciais em escala, régua, kit judicial, recebíveis, relatório ao credor | Evaldo e Ellen | Data da régua + botão | pela metade (81 fichas, régua parada) |
| 10 | `manual` | Agente Manual | Responde "como faço?" com os POPs | Todos | Botão de ajuda | pronto no `pop-mp` v0.1 (sem Ellen e Evaldo) |

Um arquivo por agente nesta pasta (`<id>.md`) e um `config/<id>.json` de rascunho no formato da API, sem chave.

## Quem vê e chama o quê

| Pessoa | Vê e chama | O que o agente alcança quando ela chama |
|---|---|---|
| Gabriel (master) | os 10; liga e desliga; histórico e custo de cada um | tudo |
| Alan | Prazos, Produção, Auditor (pedir auditoria), Manual | casos em que é o responsável jurídico |
| Ellen | Atendimento, Contratos e Financeiro, Manual; vê o que a Vera encaminha | Atendimento, Pessoas, cobranças de honorários |
| Evaldo | Cobrança, Prazos, Produção, Negócios, Manual | cobranças, casos em que é o responsável jurídico, casos em conjunto |

## Fluxo de auditoria (Alan → Gabriel)

A minuta vai para `05 Peças`; o caso fica "pronta para auditoria"; o Agente Auditor grava o relatório em `06 Resultados da IA` e o resumo no Mapa; o Alan vê os ajustes na tela dele. Sem WhatsApp e sem baixar arquivo.

## Como o Mapa guarda a lista

Seção nova `S.agentes` no documento de dados (só acrescenta; trava 2). Campos: `id`, `nome` (editável), `funcao`, `aprova` (regra: pessoa fixa ou "responsável jurídico do caso"), `onde` (`mapa`; `claude` só para a Vera e o teste do rode a pasta), `skill`, `status`, `gatilho`, `permissoes` (herda de quem chama), `modelo`, `ligado`. Editável pelo master em Ajustes. Cor dos agentes: roxo, em quadrado. Cores das pessoas: Ellen rosa, Gabriel âmbar, Alan azul, Evaldo verde (tabela única `corPessoa`, ficha da tela Equipe).

## Registro de quem fez o quê

Hoje `mapa_aplicar` grava "(Claude) lançou …" sem o agente nem o id do objeto. Até a ponte ganhar os campos `agente` e `objeto`, todo texto lançado por agente começa com `[Nome do agente]`. A ficha "registro por agente" (ver `docs/fichas/ORDEM-DAS-FICHAS.md`) muda a função do banco.
