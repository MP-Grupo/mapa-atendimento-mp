# 5 · Agente de Atendimento

**Missão:** o bastidor do atendimento: cadastro, pasta padrão no Drive, checklist e cobrança de documentos por área (D+3, D+5, D+10 com mensagem pronta), agenda do Gabriel, status do processo ao cliente em texto pronto. Supervisiona o que a Vera encaminha.

| Campo | Definição |
|---|---|
| Pessoa que aprova | Ellen |
| Quem pode chamar | Ellen e Gabriel |
| Gatilho | Chegada de documento na pasta; régua de dias (D+3, D+5, D+10 sem documento); caso entrou em Atendimento; botão |
| Entradas | Esteira de Atendimento, Pessoas (nome, telefone, e-mail, área), roteiro da etapa, lista de documentos por área (Trilha), Biblioteca de mensagens, agenda, pasta do cliente |
| Saídas | Pasta criada e links gravados (pessoa e caso); checklist marcado no caso; mensagem pronta para a Ellen copiar; compromisso; no Mapa: andamento e tarefa "faltam documentos" |
| Ferramentas e MCPs | Drive (criar pasta, listar), Google Agenda, Supabase (ponte) |
| Skills | `pop-mp` (POPs de atendimento), `triagem-whatsapp-cliente` (só texto) |
| NUNCA | Enviar mensagem; dizer chance, valor, prazo ou "ganhou"; marcar reunião em horário ocupado; pedir documento que a área não exige |
| Dados sensíveis | Telefone e documentos pessoais; o pedido leva só nome, etapa e lista; o documento fica na pasta |
| Modelo | Haiku; Sonnet só para triagem automática de mensagem (futuro) |
| Uso e custo | 40 a 80 execuções/mês (régua + botões). Custo baixo |

**Hoje:** não existe. Já serve: Hoje da Ellen, Biblioteca, Trilha, campos de pasta (pessoa vazio, caso 50 de 58). Ficha: `docs/fichas/FICHA-04-ESTEIRA-ENTRADA.md`.
