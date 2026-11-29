# Desenho · Agente de Cobrança contatando devedores (só desenho, nada construído)

**Data:** 29/11/2026 · **Pedido:** Gabriel (rodada de 29/11, item 6b) · **Etapa da esteira:** 10. Setor de cobranças (carteira dos clientes credores do Grupo, não honorários). Linguagem de leigo; custos são estimativas de novembro de 2026, a confirmar.

## 1. O que existe hoje

- 81 fichas de crédito na tela Cobranças, com etapas C0 a C8, cálculo, régua, acordo, kit judicial e relatório ao credor; responsável em 1 clique (Pacote 38). A régua está parada: 80 cobranças sem dono de fato (decisão: Evaldo).
- Mensagens prontas de lembrete e de atraso já existem nos botões da ficha ("Copiar lembrete", "Copiar cobrança"): hoje alguém copia e manda pelo WhatsApp.
- Skill `cobranca-mp` (régua, acordo, kit judicial) no Claude do Gabriel.

## 2. O que o agente faria (meta)

1. Todo dia útil de manhã, monta o **lote do dia**: quem está em D0, D+5, D+10, D+15 e D+30 da régua, com a mensagem certa para cada um, já com nome do credor, valor atualizado e opções de pagamento.
2. Alguém aprova o lote (Evaldo) e o Mapa envia pelo canal oficial.
3. As respostas dos devedores caem numa fila; o agente classifica (quer pagar, quer parcelar, contesta, pede para parar, não é o devedor) e **rascunha** a resposta; na fase 1 o Evaldo ou a Ellen aprova cada uma.
4. Tudo fica registrado na ficha da cobrança: data, hora, canal, texto enviado, resposta, quem aprovou.
5. Acordo e kit judicial continuam com as pessoas, como já é.

## 3. Regras (inegociáveis)

- **Só o devedor:** nunca fala com parente, vizinho, patrão ou colega; se a resposta vier de outra pessoa, para e avisa a equipe.
- **Horário:** dias úteis das 8h às 20h e sábado das 8h às 14h; nunca domingo nem feriado; no máximo 1 mensagem por dia e 3 por semana por devedor.
- **Sem constrangimento:** sem ameaça, sem exposição, sem palavras que humilhem, sem "urgência" falsa. O Código de Defesa do Consumidor proíbe constranger ou ameaçar o devedor (artigos 42 e 71) e manda identificar quem cobra.
- **Só mensagens aprovadas:** 5 modelos (aviso amigável, lembrete, proposta, aviso de medidas, encaminhamento) aprovados pelo Gabriel; o agente só preenche campos, não inventa texto. Qualquer frase fora do modelo vai para aprovação humana.
- **Identificação:** sempre diz quem é (escritório), em nome de quem cobra (credor) e dá um canal para falar com uma pessoa.
- **Parar quando pedirem:** "não quero mais receber" encerra o contato automático e avisa a equipe; contestação da dívida pausa a régua e abre tarefa para o responsável.
- **Alçada:** desconto e parcelamento só dentro do limite que o credor autorizou na ficha (campo `lim` que já existe); fora disso, só humano.
- **Nada de dado sensível no Mapa:** telefone e nome ficam na ficha como hoje; sem CPF nas mensagens; cliente só com iniciais nas telas.
- **Registro de tudo:** se não ficou registrado, não aconteceu.

## 4. O que precisa existir

| Peça | O que é | Observação |
|---|---|---|
| Canal oficial | número de WhatsApp do Grupo na API oficial da Meta, separado do número do escritório | Mensagens de cobrança iniciadas pela empresa precisam de modelo aprovado pela Meta; a política da Meta restringe cobrança agressiva, então os 5 modelos devem ser neutros. Confirmar com o provedor se o número de cobrança terceirizada é aceito; se não, o plano B é SMS (Zenvia) e e-mail. |
| Ponte | Edge Function no Supabase que monta o lote, envia e recebe respostas | chave só em Secrets; grava na ficha pela ponte. |
| Tabela própria de mensagens | `cobranca_mensagens` (fora do documento `estado`, para não pesar): quem, quando, texto, resposta, aprovado por | é mudança de banco: ficha própria e SQL mostrado antes (vermelho). |
| Fila de aprovação | tela no Mapa (na Cobranças ou na Hoje do Evaldo): lote do dia e respostas a aprovar | um clique por item; "aprovar lote" com simulação antes (amarelo). |
| Cérebro | Claude via API para classificar respostas e rascunhar dentro dos modelos | nunca envia sozinho na fase 1 e 2. |

## 5. Custo estimado por mês (a confirmar)

| Item | Estimativa | Base |
|---|---|---|
| Mensagens iniciadas pelo Grupo | R$ 20 a R$ 170 | 81 cobranças × até 5 toques = cerca de 400 mensagens; modelo de "utilidade" custa centavos, modelo de "marketing" cerca de R$ 0,40. |
| Respostas e conversa | R$ 0 | dentro de 24 horas da mensagem do devedor, não é cobrado pela Meta. |
| Claude via API | R$ 10 a R$ 40 | classificar e rascunhar 400 itens com modelo rápido. |
| Provedor (se usar) | R$ 150 a R$ 500 | mensalidade; zero se direto na Meta. |
| **Total** | **R$ 30 a R$ 710** | |

## 6. Por fases

1. **Fase 0 (já dá para começar, sem agente):** régua rodando à mão com os botões que existem; responsável definido nas 80 cobranças; 5 modelos aprovados.
2. **Fase 1:** o agente monta o lote do dia e o Mapa envia depois do "aprovado" do Evaldo; respostas lidas por pessoa.
3. **Fase 2:** o agente classifica as respostas e rascunha; pessoa aprova cada resposta.
4. **Fase 3:** respostas simples (confirmar recebimento, mandar o link de pagamento) saem sozinhas; o resto continua com aprovação.

## 7. Riscos

- Reclamação no Procon ou ação por cobrança abusiva: horário, tom e identificação resolvem a maior parte; o registro completo é a defesa.
- Número bloqueado pela Meta: só modelos aprovados e volume baixo por devedor.
- Falar com quem não é o devedor: regra de parar na primeira dúvida.
- Alçada estourada: limite por credor travado na ficha.

## 8. O que o Gabriel decide

1. Número do Grupo para cobrança e se vai por provedor.
2. Os 5 modelos de mensagem (texto final).
3. Horário e frequência (a sugestão acima).
4. Alçada por credor e quem aprova o lote (Evaldo).
5. Quando sair da fase 1 para a 2 e para a 3.
6. Prestação de contas ao credor (relatório mensal, já existe o botão de relatório).
