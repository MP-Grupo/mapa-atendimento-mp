# ENVIO AO CODE · 28/11/2026 (parte B, versão final)

**PRIORIDADE: faça PRIMEIRO os itens 6-A (skill "rode a pasta") e 6-G (agente de casos parados). Eu quero testar os dois HOJE e deixá-los rodando na segunda-feira. Em seguida, também prioritário, o item 6-H (prazos da semana já adiantados para o Alan na segunda-feira). Entregue esses dois prontos para teste antes do resto, me avise, e só depois siga com os demais itens.**
Continuação do retorno do Code ao ENVIO-CODE-2026-11-28.md. Substitui o que conflitar.

Pode commitar agora os 22 arquivos de docs/ que você criou. Depois disso, tudo o que está abaixo é DOCUMENTAÇÃO e PLANEJAMENTO: não altere index.html, sala.html nem config.js; não rode SQL que grave; não crie chave; não chame a API da Anthropic; não crie agente no Console. Mostre antes, commite só docs/ depois do meu ok.

## 1. Respostas às suas 3 perguntas
1. S1 (Sala): sim. Prepare a ficha da correção para eu aprovar e rodar, com a troca do código em sala_config e o aviso de 1 linha para quem usa a sala (Rafa, Lys). Só me mostre antes.
2. Decisões D# na Hoje: entram ANTES da tela Equipe. O meu gargalo é decisão. Observação: as 49 tarefas atrasadas são em boa parte lixo de quando o sistema não tinha as funções certas; inclua na ficha uma faxina guiada (revisar, concluir, arquivar) antes de medir de novo.
3. Pasta padrão: Google Drive para caso novo (decisão de 28/11), mesma estrutura que você propôs; o Dropbox vira arquivo. O Transcritor precisa enxergar a pasta do Drive no computador.

## 2. DECISÃO NOVA E PRINCIPAL: o Mapa é o escritório virtual
- **Todos os agentes rodam no Mapa.** O Mapa é o escritório virtual onde os agentes trabalham. Eles não ficam no Claude pessoal de ninguém (o Claude do Alan e o da Ellen são de uso pessoal deles).
- **Agentes são por FUNÇÃO, não por pessoa.** Eles não são "do Alan" nem "da Ellen": eles cumprem uma função e auxiliam quem trabalha nela. Ex.: o Agente de Prazos ajuda o Alan nos casos do Alan e o Evaldo nos casos do Evaldo.
- **Permissão segue quem chama, não o agente.** O agente só lê e grava o que a pessoa que o chamou pode ver. O Evaldo, ao chamar qualquer agente, só alcança as cobranças, os casos em que é o responsável jurídico e os casos em conjunto.
- **Gabriel (master) vê, chama, liga, desliga e acompanha todos**, com histórico por agente e por caso e o custo de cada um.
- Os agentes rodam no Console do Grupo M&P (API), chamados pelo Mapa por Edge Function no Supabase (chave só em Secrets). Cada execução não tem memória das conversas de ninguém: lê só os dados do caso e da pasta.
- O meu Claude continua com as rotinas da Vera e com as skills. O "rode a pasta" será testado primeiro no meu Claude (rápido, sem API) e depois vira o Agente de Análise dentro do Mapa.

## 3. Quadro final: 10 agentes por função (substitui os 11 "Pessoa · Função")
Nome por função, editável depois em Ajustes. Cada agente tem uma "pessoa que aprova" (quem recebe o resultado e decide), definida pelo caso ou pela função. O agente prepara, organiza e avisa; a pessoa decide, protocola e envia; nunca dá parecer, chance, valor nem prazo ao cliente.

| # | Agente | Função | Auxilia | Gatilho |
|---|---|---|---|---|
| 1 | Vera · Assessora e WhatsApp | Dia do Gabriel, casos parados, e-mail, reuniões → tarefas, decisões D#; frente dos WhatsApps 9955 e de atendimento (hoje IA da Meta, integração depois) | Gabriel (e Ellen no WhatsApp) | Horário + chegada de mensagem |
| 2 | Agente de Análise | "Rode a pasta": lê a pasta do caso, transcrições, e-mails e o processo; linha do tempo, dossiê, viabilidade e estratégia | Gabriel | Botão no caso |
| 3 | Agente Auditor | Confere peça, contrato ou dossiê contra o processo inteiro antes de sair; relatório com contradições e pendências grifadas | Gabriel e quem fez a peça | Botão "Auditar" / caso "pronta para auditoria" |
| 4 | Agente de Negócios | Método (OpMaster), propostas comerciais, marketing | Gabriel e Evaldo | Botão |
| 5 | Agente de Atendimento | Cadastro, pasta padrão, checklist e cobrança de documentos, agenda, status do processo ao cliente | Ellen | Chegada de documento + régua de dias + botão |
| 6 | Agente de Contratos e Financeiro | Contrato, procuração, assinatura, honorários, Asaas, régua de cobrança de honorários | Ellen e Gabriel | Botão + data da régua |
| 7 | Agente de Prazos | Lê publicações/intimações (DJEN e tribunais), cria o prazo "a conferir" ligado ao caso, monta o pacote do caso, alimenta o Protocolo da semana | Responsável jurídico do caso (Alan ou Evaldo) | Horário diário + botão |
| 8 | Agente de Produção | Pesquisa, minuta com os nossos modelos (conferindo o processo inteiro), preparação de audiência, pacote de protocolo | Responsável jurídico do caso (Alan ou Evaldo) | Botão no caso |
| 9 | Agente de Cobrança | Cobranças extrajudiciais e judiciais em escala, régua, kit judicial, recebíveis, relatório ao credor | Evaldo e Ellen | Data da régua + botão |
| 10 | Agente Manual | Responde "como faço?" com os POPs | Todos | Botão de ajuda |

O fluxo de auditoria Alan → Gabriel fica assim: a minuta vai para 05 Peças, o caso fica "pronta para auditoria", o Agente Auditor grava o relatório em 06 Resultados da IA e o resumo no Mapa, e o Alan vê os ajustes na tela dele. Sem WhatsApp e sem baixar arquivo.

## 4. O que fazer agora (documentação, sem tocar no site)
1. Commit dos 22 arquivos de docs/ que já existem.
2. Reescreva docs/agentes/ para o quadro de 10 por função: README.md, uma ficha por agente (renomeie os arquivos; Prazos e Produção viram um agente cada, atendendo Alan e Evaldo pelo responsável jurídico do caso), FUNCIONAMENTO-VIA-API.md (incluindo "permissão segue quem chama" e o custo estimado com todos no Mapa) e os config.json de rascunho para os 10.
3. Reescreva docs/pops/AGENTES-DO-ESCRITORIO.md e PESSOAS-E-FUNCOES.md a partir do novo README.
4. Ajuste PILOTO.md: dois pilotos. (a) "Rode a pasta" no meu Claude, já nesta semana, sem API; (b) Agente de Prazos como primeiro agente via API no Mapa, depois da S1 e da S2.
5. Proponha a ORDEM DAS FICHAS de construção, considerando: S1 Sala → Decisões D# na Hoje (com faxina das tarefas) → S2 responsável jurídico + "em conjunto" + campo caso no prazo → tela do Escritório virtual (Equipe com os agentes) → registro por agente no mapa_aplicar → S3 papel grupo → piloto do Agente de Prazos via API → S4 dados sensíveis.
6. Mostre a lista de arquivos alterados e espere o meu ok para o commit e para começar a primeira ficha.

## 5. Como responder
Resumo de até 10 linhas, lista de arquivos, ordem das fichas proposta, custo estimado mensal com os 10 agentes no Mapa, no máximo 3 perguntas. Espere o meu ok.

Regras do projeto: cliente só com iniciais ou o primeiro nome; nunca senha nem código do eProc; comentário nunca na mesma linha do código; chave anon apenas no front; a chave da Anthropic nunca vai no front, no GitHub nem em arquivo do repositório.

## 6. Inclusões desta mesma rodada (também só documentação ou rascunho, nada no site)
Faça depois dos itens 1 a 5 do item 4 e inclua na resposta.

A. **Skill "rode a pasta" (rascunho):** escreva docs/skills/rode-a-pasta/SKILL.md para eu testar no meu Claude na segunda-feira. Entrada: o caminho de uma pasta de cliente (estrutura padrão 00 a 06). Passos: ler o índice, as transcrições (.txt), os e-mails e os PDFs do processo (lendo o processo INTEIRO); montar linha do tempo, resumo do caso, pendências e próximos passos com dono; salvar o resultado em 06 Resultados da IA; gravar o resumo no Mapa pela ponte (com o nome do agente). Rodar a auditoria antes de entregar, sem eu pedir, com contradições e pendências grifadas. Cliente só com iniciais no Mapa.

B. **Ficha 04 reescrita (esteira de entrada):** use o que já existe (50 de 58 casos com pastaUrl; pessoas[].pastas vazio) e inclua: pasta padrão no Drive, link da pasta do cliente na pessoa e da subpasta no caso, checklist de documentos por área, cobrança de documentos em D+3, D+5 e D+10 aparecendo para a Ellen com a mensagem pronta para copiar, recados no caso. Só a ficha, sem implementar. Salve em docs/fichas/FICHA-04-ESTEIRA-ENTRADA.md.

C. **Faxina das tarefas atrasadas:** gere docs/estudo/FAXINA-TAREFAS.md com as tarefas atrasadas do Gabriel (só iniciais), cada uma com a sugestão "concluir", "arquivar", "manter com nova data" ou "delegar para <pessoa>" e o motivo. Eu aprovo depois; você não altera nada no Mapa. Inclua também os prazos que aparecem "VENCIDO" no Protocolo da semana (ex.: P8, P13, P14): todos foram protocolados, porque eu pedi à equipe para segurar o sistema durante os ajustes. Liste-os para eu aprovar a baixa em lote.

D. **Cobranças paradas:** diagnóstico das 81 cobranças (por que 80 estão na entrada, quais estão perto de prescrever, quem é o responsável) e um plano para ligar a régua, em docs/estudo/COBRANCAS-PARADAS.md. Sem valores nem CPF no arquivo.

E. **Texto padrão de "fechar conversa":** escreva docs/pops/FECHAR-CONVERSA.md com um bloco curto que eu vou colar nas instruções dos projetos "ADVOGADO AGENTE DE IA" e "AGENTE DE COBRANÇAS M&P": ao terminar cada conversa de caso, gravar no Mapa (pela ponte, com o nome do agente) o resumo, o próximo passo, o dono e a data, e salvar o resultado na pasta do cliente. Inclua também o nome padrão da conversa: "Cliente · assunto".

F. **Transcritor em "modo pasta":** em C:\Users\gabri\transcritor-whatsapp\, NÃO altere a versão em uso. Se for simples, prepare a mudança numa cópia separada (ex.: transcritor-whatsapp-modo-pasta\) com o modo pasta proposto (clique direito › "Transcrever esta pasta", um .txt por áudio, índice CONVERSA_TRANSCRITA.txt, zip do WhatsApp descompactado, um registro no Mapa no fim, funcionando também na pasta do Drive). Me diga como testar. Se não for simples, só a proposta detalhada.

G. **Agente de casos parados (para testar hoje):** escreva docs/skills/casos-parados/SKILL.md, para rodar no meu Claude (rotina da Vera). Ele lê o Mapa (casos, tarefas, prazos, andamentos, S.log) e o cérebro no Obsidian ("Onde parei", diários, notas de casos) e entrega: lista dos casos parados (sem andamento há 15 dias ou mais, viabilidade sem parecer há 5 dias ou mais, decisão minha vencida), com cliente (só iniciais), última ação e data, dias parado, próximo passo sugerido, dono sugerido (Gabriel, Ellen, Alan ou Evaldo) e prioridade. Para cada caso, um botão de ação em texto ("delegar", "decidir agora", "arquivar"). Grava no Mapa, pela ponte com o nome do agente, uma tarefa para cada caso que eu aprovar (nunca sem a minha aprovação). Formato curto, para ler no celular. Inclua como agendar para rodar toda segunda às 7h e como testar agora com os dados reais (só leitura no teste).

H. **Prazos adiantados para o Alan a partir de segunda (PRIORIDADE logo após A e G):** o levantamento dos prazos será feito no meu Claude, com o eproc logado no meu navegador (skill prazos-mensais-mp), lendo os autos inteiros e deixando uma minuta de validação por prazo na pasta do caso no Drive. Do seu lado, prepare:
1. O formato exato do arquivo que o Mapa importa no "Protocolo da semana" (CSV/MD/JSON), com: processo, cliente (iniciais), tipo de prazo, data fatal, dias úteis restantes, responsável jurídico, link da minuta na pasta, link para abrir o processo no eproc e status ("minuta pronta, validar").
2. ATENÇÃO, reaproveitar: o "Protocolo da semana" já tem, por prazo, o link "Minuta" (abre o documento no Drive), "Pasta do prazo", o "abrir no eproc" dentro da minuta, "Peça pronta", "Protocolar", "VENCIDO há Nd" e o check-in que cobra o Alan (10h, 14h e 16h30), de que eu gosto. NÃO recrie nada disso. Confira o que falta e só complete. Ficha pequena, em modo teste, para o Mapa ter, em Prazos e na Sala do Alan (só se ainda não existir): botão "Abrir no eproc" (link montado pelo número do processo; diga qual formato de link do eproc TJSC funciona com o login do usuário), botão "Abrir minuta" e o status "minuta pronta, validar". Mostre o modo teste para eu aprovar; se der, a publicação fica para domingo à noite, com o meu ok, para o Alan encontrar tudo na segunda.
3. Nada é protocolado por agente; o Alan valida, ajusta e protocola.
4. Entrada dos prazos SEM depender de mim: desenhe como o Agente de Prazos consulta todo dia o DJEN (comunica.pje.jus.br, público, pesquisa pelo número da OAB com UF, ex.: SC053800 e a OAB do Alan e do Evaldo) e cria no Mapa o prazo "a conferir" ligado ao caso; e como importar a planilha mensal de processos que eu exporto do eproc (como reserva). Diga se o DJEN tem consulta automatizável (API/página) e os limites. Só desenho.
5. Menos ajustes para o Alan: proponha como registrar o que o Alan muda em cada minuta (antes × depois, motivo) para melhorar os modelos e a skill de prazos a cada semana, e como a auditoria roda antes de a minuta chegar a ele.

I. **Identidade visual antiga no meu computador:** no Mapa que eu uso no meu computador (app instalado), a aparência ainda é a antiga, mesmo depois do pacote 34.1 publicado. Descubra o motivo (cache do app/service worker, versão guardada, "Folha para todos" não aplicada) e me diga o passo exato para eu e a equipe vermos a aparência nova. Se precisar de ajuste no código (ex.: forçar a atualização da versão), prepare em modo teste e me mostre antes.

Na resposta (item 5), acrescente uma linha para cada item de A a I: feito, arquivo e o que eu preciso fazer.
