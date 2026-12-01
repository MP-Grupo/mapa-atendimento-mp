# Fase 3 · só desenho, nada construído (Rodada E, 01/12/2026)

Pedido do Gabriel em 30/11: desenhar, sem construir, cinco automações que dependem de coisas fora do Mapa (WhatsApp pela API, agentes rodando sozinhos, DJEN, lugar no banco fora do documento). Este documento diz **o que cada uma faria, o que já existe no Mapa para apoiar, o que falta, o risco e o que o Gabriel decide**. Nenhuma delas entra em ramo de teste antes de ficha própria aprovada; todas são faixa VERMELHA (banco, permissões ou serviço externo).

Regras que valem para todas (as mesmas da Rodada E): nunca enviar mensagem a cliente, devedor ou terceiro sem uma pessoa tocar em enviar (até a fase 3 virar realidade, com teste em simulação antes de ligar); nunca definir valor, protocolar ou excluir; régua só em horário comercial (seg a sex, 8h30 às 18h); tudo o que um agente faz fica registrado no caso com o nome do agente; dados de cliente só com iniciais ou primeiro nome; nunca senha nem código do eProc no Mapa.

## 1. Envio automático pelo WhatsApp 5629

**O que faria:** as mensagens prontas (Pacote 78) e as réguas (documentos 3/5/10, clientes sumidos 5/15/45, lembretes de 3 dias, status a cada 30 dias) sairiam sozinhas pelo número 5629, no horário comercial, e cada envio entraria no histórico do caso como "enviado pelo Mapa", com a resposta do cliente chegando de volta ao caso.

**Já existe:** as mensagens com campos automáticos e versões (78); os cartões que dizem quem avisar e quando (82, 83, 85, 88); o registro no caso a cada uso; o link `wa.me` que abre o WhatsApp da pessoa.

**O que falta:** (a) um número na API oficial do WhatsApp (Meta Cloud API) ou um provedor (Z-API, Twilio, 360dialog) com o 5629; (b) um serviço que rode fora do navegador (Edge Function do Supabase ou um servidor pequeno) com a chave do provedor guardada em Secrets, nunca no `config.js`; (c) uma fila no banco (tabela `envios`: para quem, texto, caso, quando, status, resposta) que o Mapa alimenta e o serviço consome; (d) o "opt-in" do cliente registrado na pessoa (o provedor exige); (e) modelos aprovados pela Meta para a primeira mensagem fora de 24 h.

**Risco:** bloqueio do número por envio em massa; mensagem errada sem ninguém ler antes; custo por conversa (Meta cobra por janela de 24 h). Mitigação: começar com "fila revisada" (o Mapa monta, a Ellen aprova em lote, o serviço envia) e só depois liberar as réguas automáticas, uma de cada vez.

**Gabriel decide:** provedor; se o 5629 vira número da API (ele deixa de ser um WhatsApp comum no celular); quais réguas podem ser automáticas e quais continuam com clique.

## 2. Vera atendendo primeiro no 5629

**O que faria:** quem escreve no 5629 fala primeiro com a Vera, no estilo estudado em `VERA-ENTRADA-WHATSAPP.md`: uma pergunta por vez (nome, assunto, resumo, documentos que já tem, urgência: a ficha de triagem do Pacote 84), cadastro da pessoa e do caso em 1. Contato (como o "Cliente novo do WhatsApp" do Pacote 63), pasta padrão e agendamento. Palavras-gatilho ("honorários", "valor", "quanto custa", "advogado agora", "urgente", "golpe") passam a conversa para a Ellen na hora, com o resumo. Cliente que volta cai com quem já atendeu (a pessoa já existe no Mapa: o caso tem `resp`). Painel de tempo de resposta (quanto a Vera demorou, quanto a Ellen demorou, quantas conversas passaram).

**Já existe:** a rotina da Vera no Claude do Gabriel (skills `revisor-atendimento-whatsapp`, tom e regras); o fluxo "Entrada pelo WhatsApp" nos Fluxos; o Cliente novo do WhatsApp (63); a ficha de triagem (84); as mensagens 1 a 8 (78).

**O que falta:** tudo do item 1 (API e serviço) mais um agente rodando no serviço (chamada à API da Anthropic com a chave em Secrets, como desenhado em `AGENTE-ANALISE-VIA-API.md`), com memória por conversa (tabela `conversas`: telefone, pessoa, caso, mensagens, estado, quem está no comando: Vera ou Ellen), o painel no Mapa (tela nova, lê `conversas`) e o **teste em simulação**: antes de ligar no número real, um modo em que a Vera responde num chat de teste dentro do Mapa (a Ellen faz de cliente) e cada resposta é avaliada.

**Risco:** a Vera dar parecer, valor ou prazo (proibido); conversa presa sem ninguém ver; cliente achando que fala com gente. Mitigação: ela se apresenta como assistente; lista fixa do que nunca responde; toda conversa aparece no painel com botão "assumir"; tempo máximo sem humano (ex.: 10 min em horário comercial) antes de passar para a Ellen.

**Gabriel decide:** o roteiro das perguntas (a ficha do 84 é o ponto de partida); a lista de palavras-gatilho; o tempo máximo da Vera sozinha; quando ligar (só depois da simulação aprovada por ele e pela Ellen).

## 3. Agente de Atendimento cobrando documentos sozinho

**O que faria:** a régua 3/5/10 (Pacote 82) sairia pela API sem a Ellen clicar; os documentos que o cliente manda na conversa seriam nomeados pelo padrão do escritório e salvos na pasta do cliente (Drive, estrutura 01 a 05), com a caixinha do documento marcada no caso; no dia 10 a decisão DD# do Gabriel continua igual.

**Já existe:** a lista de documentos por área (58), a régua por cliente com "Cobrei hoje" (37 + 82), o D0 automático quando o último chega (82), a pasta padrão (37).

**O que falta:** os itens 1 e 2 (API, serviço, conversa) mais a integração com o Drive (conta de serviço do Google com acesso só à pasta de clientes; nomes pelo padrão "AAAA-MM-DD · tipo · cliente"), reconhecimento do tipo de documento (o agente lê a imagem ou o PDF e diz "RG", "comprovante de residência"; erro possível, então a Ellen confirma antes de marcar) e a regra de horário.

**Risco:** documento salvo na pasta errada ou com nome errado; mensagem de cobrança para quem já mandou (sincronia). Mitigação: o agente propõe (nome, pasta, caixinha), a Ellen confirma em um clique no Mapa; cobrança só se a caixinha continua desmarcada.

**Gabriel decide:** se o Drive pode ser acessado por conta de serviço; se a confirmação da Ellen é obrigatória sempre ou só no começo.

## 4. Agente de Prazos lendo o DJEN

**O que faria:** todo dia cedo, o serviço consulta o DJEN (Diário de Justiça Eletrônico Nacional) pelo nome do escritório e pelos advogados, transforma cada publicação em prazo "a conferir" ligado ao caso (pelo número do processo, como o `.xls` do eproc faz no Pacote 75) e avisa o Alan; o Protocolo da semana nasce sozinho na sexta.

**Já existe:** a importação do `.xls` do eproc com prévia e Confirmar (75); prazos ligados ao caso (35); o Protocolo da semana e a cobrança do protocolo (21, 25, 29); a tela "Em breve › Prazos DJEN" com o desenho.

**O que falta:** acesso ao DJEN que funcione automatizado (em 28/11 a API devolveu 403 ao acesso automatizado; o Gabriel ainda vai testar a consulta no navegador); o serviço que roda cedo (Edge Function agendada) com a chave em Secrets; a regra de contagem de prazo (dias úteis, feriados do TJSC e do TRT, prazo em dobro, suspensões) com **prévia e Confirmar** iguais ao 75, nunca gravando sem alguém olhar; o encaixe do número do processo quando o caso ainda não existe (criar "a classificar").

**Risco:** prazo contado errado é o pior risco do escritório. Mitigação: o agente só cria prazos "a conferir" com a publicação inteira anexada; o Alan confirma a data; relatório de divergência entre DJEN e eproc.

**Gabriel decide:** testar o DJEN no navegador (pendência antiga); se o Alan confirma um a um no começo (recomendado) ou em lote.

## 5. Palavra-chave do cliente contra o golpe do falso advogado

**O que pediu:** uma palavra combinada com cada cliente, para ele saber que é o escritório quem fala. **Avaliação: não cabe no documento do Mapa.** O `estado.dados` inteiro vai para quem lê a cópia (Dropbox, cópias automáticas, os agentes e o próprio navegador de cada pessoa); o CLAUDE.md proíbe senhas no Mapa, e uma palavra-chave é uma senha. Guardar o texto no caso ou na pessoa quebraria a regra.

**O que cabe, se o Gabriel quiser:** (a) uma tabela própria no banco (`palavras_cliente`: pessoa, palavra guardada com hash, quem cadastrou, data) com RLS que só deixa *verificar* (função `palavra_confere(pessoa, texto)` devolve sim/não) e nunca ler a palavra; (b) registro de cada verificação (quem consultou, quando, resultado) em tabela à parte; (c) no Mapa, só um botão "Conferir a palavra do cliente" na ficha, sem mostrar nada; (d) a IA nunca vê a palavra (o hash não volta ao documento). Isso é ficha própria VERMELHA (SQL, RLS, função nova) e precisa de combinado com os clientes de como eles usam a palavra (o cliente pergunta, a Ellen responde; ou a Ellen pergunta, o cliente responde). Alternativa sem banco: a mensagem "Não é golpe?" (Pacote 78) já orienta o cliente a confirmar pelo telefone fixo antes de pagar; para muitos casos isso basta.

**Gabriel decide:** se vale a tabela (e aceita que a palavra não aparece para ninguém, só confere), ou se a mensagem "Não é golpe?" com o telefone fixo resolve.

## Ordem sugerida, se tudo for aprovado

1. Fila revisada de envios (item 1, modo "a Ellen aprova em lote") — é a base de tudo.
2. Simulação da Vera dentro do Mapa (item 2, sem número real).
3. Agente de documentos propondo nome e pasta (item 3), ainda com confirmação.
4. DJEN só depois do teste no navegador (item 4).
5. Palavra-chave: decisão do Gabriel (item 5).

Cada passo com ficha própria, estrutura real do banco lida antes, SQL mostrado, "aprovado" explícito, teste em simulação e desfazer em 1 passo.
