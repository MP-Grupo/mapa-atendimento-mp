# ENVIO AO CODE · 28/11/2026 (versão única, final)

TUDO NESTE ARQUIVO É SÓ LEITURA E DOCUMENTAÇÃO. Não altere index.html, sala.html nem config.js; não rode SQL que grave; não crie chave; não chame a API da Anthropic; não crie agente no Console. Arquivos novos só em docs/, e só faça commit depois de me mostrar a lista e eu dar ok. Este próprio arquivo pode ficar em docs/envios/.

## 1. Complemento do texto que chegou cortado
- No Claude existem os projetos "ADVOGADO AGENTE DE IA" e "AGENTE DE COBRANÇAS M&P". São espaços de trabalho com uma conversa por caso (não são agentes). É lá que os casos ficam parados. Regra nova: toda conversa de caso termina gravando o resumo no Mapa pela ponte (mapa_lancar).
- Cada pessoa tem o próprio Claude individual (Gabriel, Alan e Ellen; Evaldo a confirmar). O Mapa é o lugar comum. Por ora, só o Claude do Gabriel grava no Mapa; os outros devolvem texto e a pessoa lança. No futuro, uma ponte por pessoa, limitada ao que é dela (depois da segurança).

## 2. Decisões
- Prazo: criar o campo "caso" no prazo (aditivo), em vez de casar só pelo número do processo.
- Chat: canal "Grupo" separado para o Evaldo, na ficha do papel grupo.
- Responsável jurídico por caso: todo caso em produção tem um responsável, Alan OU Evaldo. Os agentes de prazos e produção de cada um trabalham só nos casos dele.
- Evaldo (sócio do Grupo, não do escritório) vê: as cobranças, os casos em que é o responsável jurídico e os casos marcados "em conjunto com o Grupo", com os prazos, as tarefas e os andamentos desses casos. Não vê os outros casos, a lista completa de Pessoas, o Financeiro nem a Gestão. Não vou fechar as áreas dele pela tela agora.
- Gabriel (master) tem acesso a TODOS os agentes de todas as pessoas: vê, chama e acompanha o histórico de cada um. Alan e Ellen veem os seus e o "Equipe · Manual".
- Cores: Ellen rosa, Gabriel âmbar, Alan azul, Evaldo verde no Mapa inteiro e no sala.html, numa tabela única (corPessoa). Fica para a ficha da tela Equipe, em modo teste.
- Agentes no começo: só pelo Claude ("Chamar" copia o pedido e abre o Claude). API e Edge Function depois, com a chave criada por mim.

## 3. Quadro final: 11 agentes (substitui os 10)
Nome = "Pessoa · Função", editável depois em Ajustes (exceção: Vera). O agente prepara, organiza e avisa; a pessoa decide, protocola e envia; nunca dá parecer, chance, valor nem prazo ao cliente.
1. Vera · Assessora e WhatsApp: dia do Gabriel, casos parados, e-mail, reuniões viram tarefas; frente dos dois WhatsApps (9955 e atendimento da Ellen). Hoje é a IA da Meta no 9955, fora do Mapa.
2. Gabriel · Análise: consulta (transcrição), viabilidade, estratégia. Claude do Gabriel.
3. Gabriel · Auditor: confere tudo antes de sair (separado de propósito). Claude do Gabriel.
4. Gabriel · Negócios: método (OpMaster) e marketing. Claude do Gabriel.
5. Ellen · Atendimento: bastidor do atendimento (cadastro, pasta, documentos, agenda, status do processo); supervisiona o que a Vera encaminha. Claude da Ellen + Mapa (parte automática, futura).
6. Ellen · Contratos e financeiro: contrato, procuração, assinatura, honorários, régua de cobrança. Claude da Ellen + Mapa.
7. Alan · Prazos: intimações e prazos dos casos do Alan. Mapa.
8. Alan · Produção: pesquisa, minuta, audiência, protocolo dos casos do Alan. Claude do Alan.
9. Evaldo · Cobrança e negócios: cobranças, recebíveis, propostas, relatórios. Mapa + Claude dele.
10. Evaldo · Prazos e produção: intimações, prazos, minuta, audiência e protocolo dos casos do Evaldo. Mapa + Claude dele.
11. Equipe · Manual: dúvidas de procedimento de todos. Claude de cada um.

## 4. Como eu trabalho de verdade (base do estudo e das fichas)
Exemplo 1 (caso do Zé, negociação com banco): o cliente manda mensagens, áudios e documentos no WhatsApp; os documentos do banco chegam por e-mail. Eu baixo os anexos do e-mail, copio a conversa, transcrevo os áudios, abro uma conversa no projeto "ADVOGADO AGENTE DE IA" (ou no projeto do cliente, quando ele tem muitos casos) e colo tudo lá. Quando há processo, entro no eproc, exporto o processo e jogo o PDF na conversa. O caso fica morando na conversa.

Exemplo 2 (grupo de WhatsApp com 10 arquivos e áudios): salvo arquivo por arquivo com "Guardar como" numa pasta em Transferências; abro cada áudio no Transcritor M&P (ferramenta minha, local, que transcreve e copia o texto); colo a transcrição na conversa do Claude; arrasto todos os arquivos; escrevo a orientação e mando rodar. São 15 a 20 ações manuais antes de a IA começar, e a pasta fica fora da pasta do cliente.

Também extraio coisas de outros sites e por MCPs do mesmo jeito: tudo passa por mim e acaba colado numa conversa.

Objetivo: sair de 20 ações para 3. (1) Exportar a conversa do WhatsApp com mídia (.zip) direto na pasta do cliente; (2) o Transcritor transcreve a pasta inteira de uma vez; (3) eu digo "rode a pasta <cliente>" e o Claude lê a pasta direto do meu computador, analisa, salva o resultado na mesma pasta e grava o resumo no Mapa.

## 5. O que fazer agora, nesta ordem (tudo só leitura ou documentação)

### 5.1 Pendências do inventário
(b) O que diverge entre os 11 agentes e docs/pops/AGENTES-DO-ESCRITORIO.md e PESSOAS-E-FUNCOES.md.
(c) Como registrar QUAL agente fez cada ação, ligado ao caso ou à tarefa (hoje o S.log grava só "(Claude)", sem id do objeto).
(d) Onde ficam de fato os links de pasta (casos[].pastaUrl 0 de 58 × pessoas[].pastas). A Ficha 04 depende disso.

### 5.2 Segurança S1 (diagnóstico, urgente)
Confira se chat_enviar, chat_listar e as funções sala_* respondem SEM login (só com a chave anon, que é pública no config.js). Diga o que vaza e proponha a correção (só mostre o SQL, não rode). Registre também, só como plano, as próximas: S2 campo responsável jurídico (Alan/Evaldo) + interruptor "em conjunto" + campo caso no prazo; S3 papel "grupo" + grupo_carregar/grupo_salvar + trava no salvar_estado + canal Grupo no chat + troca do Evaldo, com cópia e contagem antes; S4 tirar CPF, RG e endereço do documento geral e guardar numa tabela protegida.

### 5.3 Transcritor M&P e pasta padrão do cliente
A. Transcritor M&P: descubra onde está o código dele (no repositório; no banco existem transcritor_registrar e transcritor_config; procure também neste computador) e descreva como funciona hoje. Proponha um "modo pasta": transcrever todos os áudios (.ogg, .opus, .mp3, .m4a) de uma pasta e salvar um .txt com o mesmo nome ao lado de cada um. Só a proposta, sem alterar.
B. Pasta padrão do cliente: proponha a estrutura (01 WhatsApp e áudios · 02 E-mails e anexos · 03 Processo eproc · 04 Documentos pessoais · 05 Peças · 06 Resultados da IA) e como ela se liga ao caso no Mapa (o campo de link de pasta do item d). Nada de caso solto em Transferências.

### 5.4 Estudo: como o Gabriel trabalha e o que os agentes podem fazer por ele
Fontes (só leitura):
- Dados do Mapa: S.log (histórico), tarefas, casos, prazos, cobranças, recados, agenda. Quem faz o quê, quanto, em que horário, o que fica parado, o que volta para mim, o que o "(Claude)" lança.
- Meu cérebro no Obsidian (pasta 0 - CEREBRO no Dropbox, se estiver acessível neste computador): diários, "Onde parei", notas de casos e projetos.
- docs/pops, docs/ESTADO.md e as skills M&P, se as pastas estiverem acessíveis.
- Os dois exemplos reais do item 4.
Você NÃO consegue ler minhas conversas e projetos do claude.ai; isso eu complemento depois (na segunda-feira vou gravar a tela de um dia de trabalho).
Entregue em docs/estudo/ESTUDO-ROTINA-GABRIEL.md (cliente só com iniciais ou primeiro nome, nada de CPF, valores ou detalhes sensíveis):
1. Retrato do meu dia e da semana: o que eu faço, quanto e quando.
2. As tarefas repetitivas e de coleta, com estimativa de tempo.
3. O que fica parado e por quê.
4. Para cada um dos 11 agentes: o que ele pode tirar de mim, com exemplos reais (iniciais).
5. O fluxo "rode a pasta": qual agente faz cada parte, o que fica comigo e o que passa para a Ellen.
6. Top 10 automações, em ordem de horas economizadas por semana, com o que precisa existir para cada uma.
7. O que deve continuar comigo (decisão, cliente, estratégia).

### 5.5 Ficha 06: definição dos agentes (Managed Agents)
Leia a documentação oficial de Managed Agents (platform.claude.com/docs › Managed Agents: overview, agent setup, tools, MCP connector, permission policies, skills, scheduled runs). Crie docs/agentes/:
- README.md: os 11, a regra geral, quem vê o quê, onde cada um roda.
- Um arquivo por agente (docs/agentes/<id>.md): missão em 2 linhas; dono; quem pode chamar; gatilho; entradas (o que lê e de onde); saídas (o que devolve e onde grava); ferramentas e MCPs; skills; o que NUNCA faz; dados sensíveis e como mascarar; modelo sugerido (Haiku para simples e repetitivo, Sonnet para análise); estimativa de uso e custo por mês. Use o estudo do 5.4 para preencher com a realidade.
- Para os que vão rodar via API (5, 6, 7, 9 e 10, na parte automática): um config.json de rascunho no formato da API de Managed Agents (name, model, system, tools, mcp_servers, skills), sem chave.
- Desenho do funcionamento via API (texto, sem implementar): gatilho no Mapa → Edge Function no Supabase (chave só em Secrets) → sessão do agente → resultado gravado no Mapa com o nome do agente → aviso à pessoa. Com teto de gasto mensal, tabela agente_execucoes (agente, quando, pedido por, caso, custo), o que acontece se o crédito acabar e como eu acompanho tudo.
- Proposta de 1 agente piloto (baixo risco, uso diário, que tire trabalho de mim), como testar com dados fictícios no Console e o que precisa estar pronto antes.

## 6. Como responder
- Um resumo de até 15 linhas com o que mais importa.
- Respostas de (b), (c) e (d).
- Resultado da S1 (o que vaza e a correção proposta).
- Transcritor: onde está e a proposta do modo pasta. Pasta padrão proposta.
- Os principais achados do estudo e o top 10.
- A lista de arquivos criados em docs/estudo/ e docs/agentes/ (sem commit ainda).
- O piloto proposto.
- No máximo 3 perguntas para mim.
- Espere o meu ok antes de commit ou de qualquer próximo passo.

Regras do projeto: cliente só com iniciais ou o primeiro nome; nunca senha nem código do eProc; comentário nunca na mesma linha do código; chave anon apenas no front; a chave da Anthropic nunca vai no front, no GitHub nem em arquivo do repositório.
