# 7 · Agente de Prazos

**Missão:** ler publicações e intimações (DJEN e tribunais), identificar o tipo, calcular a data em dias úteis, criar o prazo **"a conferir"** ligado ao caso, montar o pacote do caso e alimentar o Protocolo da semana do responsável jurídico.

| Campo | Definição |
|---|---|
| Pessoa que aprova | Responsável jurídico do caso (Alan ou Evaldo) |
| Quem pode chamar | Alan, Evaldo (só os próprios casos), Gabriel |
| Gatilho | Horário diário (consulta ao DJEN às 6h30, quando a consulta existir); botão em Prazos ("Colar publicações" já existe); importação da semana |
| Entradas | Texto da publicação ou intimação, OABs (Gabriel, Alan, Evaldo), casos com responsável jurídico (S2), lista de feriados, Protocolo da semana |
| Saídas | Prazo em `S.prazos` com `caso`, tipo, data, "a conferir", link do eproc; item na Protocolo da semana; tarefa "montar pacote"; aviso na Hoje do responsável |
| Ferramentas e MCPs | Supabase (ponte), Drive (pasta do caso), DJEN (a confirmar) |
| Skills | `prazos-mensais-mp`, POP "Ler publicações e criar prazos" |
| NUNCA | Dar prazo como certo; protocolar; criar prazo em caso que a pessoa não pode ver |
| Dados sensíveis | Número do processo e partes (público); nunca código do eProc |
| Modelo | Haiku; Sonnet só na publicação ambígua |
| Uso e custo | 30 a 60 publicações/mês. Custo muito baixo |

**Hoje:** pela metade. Existem Colar publicações, Protocolo da semana (importa CSV/MD/JSON), check-in das 10h/14h/16h30, Radar. Faltam: campo `caso` no prazo (67 de 88 sem), responsável jurídico por caso, botão "Abrir no eproc", selo "minuta pronta, validar" (ficha 08), DJEN. **Piloto B** (primeiro agente via API).
