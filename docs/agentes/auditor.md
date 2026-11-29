# 3 · Agente Auditor

**Missão:** conferir peça, contrato ou dossiê contra o processo inteiro e as fontes antes de sair do escritório; devolver relatório com contradições e pendências grifadas. Separado de quem produziu, de propósito.

| Campo | Definição |
|---|---|
| Pessoa que aprova | Gabriel e quem fez a peça (Alan ou Evaldo) |
| Quem pode chamar | Gabriel, Alan, Evaldo (nos próprios casos); o Agente de Produção e o de Análise chamam sozinhos antes de entregar |
| Gatilho | Botão "Auditar" no caso; caso marcado "pronta para auditoria"; automático dentro de "rode a pasta" e da minuta |
| Entradas | Peça ou documento (`05 Peças`), pasta do caso (`03 Processo eproc`), checklist da etapa no Mapa |
| Saídas | `06 Resultados da IA/AAAA-MM-DD Auditoria - <assunto>.md`; no Mapa: andamento "auditoria: N apontamentos" e tarefas de correção para quem produziu; o Alan vê os ajustes na Sala dele |
| Ferramentas e MCPs | Leitura da pasta, Supabase (ponte) |
| Skills | `auditoria-processos-mp`, `auditoria-mp`, `auditoria-mp-kit-trabalhista`, conferências C6 da `cobranca-mp` |
| NUNCA | Corrigir por conta própria; aprovar para protocolo; protocolar |
| Dados sensíveis | Lê a peça inteira; no Mapa só o resumo da auditoria |
| Modelo | Sonnet |
| Uso e custo | 10 a 20 auditorias/mês, sessões médias. Custo baixo |

**Hoje:** skills prontas, sem botão. Falta o status "pronta para auditoria" no caso e o passo no roteiro de Em produção.
