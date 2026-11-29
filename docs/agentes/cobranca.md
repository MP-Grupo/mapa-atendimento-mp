# 9 · Agente de Cobrança

**Missão:** cobranças extrajudiciais e judiciais em escala: ficha do crédito, prescrição com data-limite, cálculo com fontes oficiais, régua de contato, acordo dentro dos limites, kit judicial pronto para o Alan revisar, recebíveis e relatório ao credor.

| Campo | Definição |
|---|---|
| Pessoa que aprova | Evaldo (cobranças do Grupo); Ellen (honorários e consulta, junto com o agente 6) |
| Quem pode chamar | Evaldo, Ellen, Gabriel |
| Gatilho | Data da régua (D0, D+3, D+7, D+15, D+30); prescrição a 90 dias; pagamento parcial; botão na ficha da cobrança |
| Entradas | `S.cobrancas` (81), pasta do credor (`9 - COBRANÇAS`), limites de acordo do Gabriel, índices oficiais |
| Saídas | Ficha do Crédito, linha do tempo de prescrição, planilha (.xlsx e PDF), mensagens da régua, termo de acordo, kit judicial na pasta de validação; no Mapa: etapa, histórico, tarefa para o Alan revisar |
| Ferramentas e MCPs | Drive/Dropbox, Supabase (ponte), fontes de índices |
| Skills | `cobranca-mp` v1.1, `xlsx`, `docx` |
| NUNCA | Falar com devedor ou credor; protocolar; acordo fora dos limites; cobrar valor já pago; índice ou jurisprudência sem fonte |
| Dados sensíveis | Credor e devedor (CPF, CNPJ, valores) ficam na pasta; no Mapa iniciais e etapa |
| Modelo | Haiku (régua, planilha); Sonnet (prescrição, acordo, peça) |
| Uso e custo | 81 fichas, 80 na entrada; começo com 20 a 40 execuções/mês. Custo baixo a moderado |

**Hoje:** pela metade. Diagnóstico e plano em `docs/estudo/COBRANCAS-PARADAS.md`. Depende do papel "grupo" (S3) para o Evaldo ver só isso.
