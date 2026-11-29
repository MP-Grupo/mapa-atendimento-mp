# Desenho · A Vera fazendo a entrada sozinha no WhatsApp (só desenho, nada construído)

**Data:** 29/11/2026 · **Pedido:** Gabriel (rodada de 29/11, item 6a) · **Etapa da esteira:** 1. Contato e 2. Agendamento (`docs/ESTEIRA-COMPLETA.md`). Linguagem de leigo; os números de custo são estimativas de novembro de 2026 e precisam ser confirmados com o fornecedor antes de qualquer contrato.

## 1. O que existe hoje

- O WhatsApp 9955 responde com a IA da Meta (fora do Mapa). A Ellen lê, cadastra a pessoa à mão, abre o caso em "1. Contato", agenda e cobra o sinal.
- O Mapa já tem onde tudo isso cai: ficha da pessoa, caso na esteira, agenda, sala de reunião, lista de documentos, pasta padrão (nomes) e a ponte `mapa_lancar` (que grava tarefas e andamentos com aprovação).

## 2. O que a Vera faria sozinha (meta)

1. Recebe a primeira mensagem, se apresenta como assistente do escritório e pergunta o essencial: nome, cidade, em poucas palavras o que aconteceu, melhor horário para a consulta.
2. Cria a pessoa (provisória) e o caso em "1. Contato", com o resumo do que a pessoa contou.
3. Propõe horários livres lidos da agenda do Gabriel, marca a consulta, manda a chave Pix ou o link do sinal e confirma quando o sinal cair.
4. Manda o lembrete na véspera e, se a pessoa pedir, remarca.
5. Passa para a Ellen em qualquer sinal de dúvida: a pessoa pede um humano, fala de valores ou de chance de ganhar, está em urgência (prisão, audiência amanhã, violência), ou a conversa passou de 10 mensagens sem fechar.

## 3. O que precisa existir (as 5 peças)

| Peça | O que é | Opções | Observação |
|---|---|---|---|
| **Canal oficial** | número de WhatsApp ligado à API oficial da Meta (WhatsApp Business Platform) | (a) o próprio 9955 migrado para a API; (b) um número novo só para a entrada, mantendo o 9955 como está | Nunca usar automação "não oficial" (programas que simulam o celular): a Meta bloqueia o número e o escritório perde o canal. |
| **Provedor (BSP) ou acesso direto** | quem liga o número à API | direto na Meta (Cloud API, sem mensalidade) ou por um provedor brasileiro (Zenvia, Take Blip, 360dialog, Twilio) | O provedor cobra mensalidade, mas resolve verificação da conta, modelos de mensagem e suporte. Para começar, o acesso direto é mais barato; o provedor é mais simples para quem não é técnico. |
| **Ponte** | o programa que recebe cada mensagem (webhook), chama a Vera e grava no Mapa | Edge Function no Supabase (já é o padrão do projeto; chave só em Secrets) | A ponte também lê a agenda e cria pessoa, caso e compromisso pela função `mapa_lancar`, sempre com o texto começando por `[Vera]`. |
| **Cérebro** | o Claude via API (Console do Grupo M&P) com a persona da Vera e as regras abaixo | modelo rápido e barato para a conversa (Haiku); um modelo maior só para resumir no fim | Sem memória entre conversas: a cada mensagem a ponte entrega o histórico daquela pessoa e os horários livres. |
| **Fila de supervisão** | tela no Mapa onde a Ellen vê as conversas em andamento e assume quando quiser | bloco na Hoje da Ellen ("Conversas da Vera") com botão "Assumir" | Na fase 1 e 2 a Ellen aprova cada resposta antes de sair. |

## 4. Regras (o que a Vera pode e não pode)

- **Horário:** responde a qualquer hora, mas só agenda e cobra sinal em horário comercial (segunda a sexta, 8h às 19h). Fora disso, acolhe e diz que a Ellen confirma no próximo dia útil.
- **Nunca:** dá parecer, chance de ganhar, valor de honorários ou prazo; promete resultado; fala sobre o caso com terceiros; pede CPF, senha ou documento pelo chat (documentos só pelo link da pasta, depois da consulta marcada).
- **Sempre:** se apresenta como assistente virtual do escritório com supervisão humana (LGPD e transparência); registra tudo no caso (resumo da conversa e link do histórico); oferece falar com uma pessoa a qualquer momento.
- **Limites:** 10 mensagens por conversa antes de passar para a Ellen; uma remarcação sem humano; nenhuma cobrança de valor além do sinal da consulta.
- **Tom:** o da Vera (primeira pessoa, cordial, sem juridiquês), com as mensagens-base da Biblioteca do Mapa ("Primeiro Contato" e as da etapa).

## 5. Custo estimado por mês (a confirmar)

| Item | Estimativa | Base |
|---|---|---|
| Mensagens no WhatsApp | R$ 0 a R$ 60 | respostas dentro de 24 horas da mensagem do cliente não são cobradas pela Meta; só lembretes e confirmações que o escritório inicia (modelos de "utilidade", centavos por mensagem). Com 150 contatos novos por mês e 2 lembretes cada, fica nessa faixa. |
| Claude via API | R$ 20 a R$ 80 | 150 conversas de 8 mensagens com modelo rápido, mais o resumo final. |
| Supabase (ponte) | R$ 0 | dentro do plano atual; sobe só se o volume crescer muito. |
| Provedor (se usar) | R$ 150 a R$ 500 | mensalidade típica de um provedor brasileiro; zero se for direto na Meta. |
| **Total** | **R$ 20 a R$ 640** | depende sobretudo de ter ou não provedor. |

## 6. Como ligar, por fases (sem susto)

1. **Fase 0 (1 semana, só no Cowork):** persona e roteiro da Vera prontos; a Ellen testa em "modo sugestão": a Vera sugere a resposta e a Ellen manda à mão. Mede: quantas sugestões saem sem correção.
2. **Fase 1 (canal oficial ligado, só lendo):** cada mensagem que chega vira "mensagem recebida" no caso; ninguém responde pela máquina ainda. Mede: cadastro certo em quantos por cento.
3. **Fase 2 (responde com aprovação):** a Vera escreve, a Ellen aprova com um clique na fila. Agenda e sinal já passam por aqui.
4. **Fase 3 (sozinha no horário comercial):** passa para a Ellen só nos sinais da regra. Fora do horário, só acolhe.

## 7. Riscos e como evitar

- Bloqueio do número pela Meta: só API oficial, só mensagens iniciadas pelo escritório com modelos aprovados.
- Cliente achar que falou com advogado: apresentação clara e proibição de parecer, valor e prazo.
- Dado sensível no chat: a Vera não pede e, se a pessoa mandar, a ponte guarda só na pasta do cliente, não no Mapa.
- Agenda errada: a Vera só propõe horários que a ponte leu da agenda naquele minuto e confirma antes de gravar.

## 8. O que o Gabriel decide

1. Número: migrar o 9955 ou criar um novo para a entrada.
2. Direto na Meta ou com provedor (e qual).
3. Orçamento mensal máximo.
4. Horário comercial da Vera e a lista do que ela pode prometer (só a consulta e o sinal).
5. Quem supervisiona na fase 2 (Ellen) e quando passar para a fase 3.
