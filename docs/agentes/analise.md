# 2 · Agente de Análise ("rode a pasta")

**Missão:** ler a pasta do caso inteira (transcrições, e-mails, processo página por página, documentos) e devolver linha do tempo, resumo, viabilidade, pendências e próximos passos com dono, já auditado, salvo em `06 Resultados da IA` e resumido no Mapa.

| Campo | Definição |
|---|---|
| Pessoa que aprova | Gabriel |
| Quem pode chamar | Gabriel; Alan e Evaldo nos casos em que são o responsável jurídico (o agente só lê o que eles podem ver) |
| Gatilho | Botão "Rode a pasta" no cartão do caso; comando no Claude do Gabriel enquanto é teste |
| Entradas | Pasta padrão do cliente no Drive (00 a 06), ficha e andamentos do caso no Mapa, nota do caso no cofre |
| Saídas | `06 Resultados da IA/AAAA-MM-DD Análise - <assunto>.md` e `... Auditoria - <assunto>.md`; no Mapa: andamento, pendências com dono, tarefas "Decidir:" para o Gabriel, prazos "a conferir" para o responsável jurídico |
| Ferramentas e MCPs | Leitura da pasta (Drive), Supabase (ponte) |
| Skills | `rode-a-pasta` (docs/skills), `analise-caso-mp`, `advogado-mp`, `triagem-whatsapp-cliente` |
| NUNCA | Jurisprudência sem "a conferir"; fato sem fonte; ler só parte do processo; mandar nada ao cliente; valores ou dados pessoais no Mapa |
| Dados sensíveis | Lê tudo do caso; o detalhe fica na pasta; no Mapa só iniciais e resumo |
| Modelo | Sonnet; Opus só a pedido para segunda opinião |
| Uso e custo | 10 a 20 casos/mês, sessões longas (PDF do eproc). O mais caro por chamada; custo mensal moderado |

**Hoje:** skill rascunhada e pronta para teste no Claude do Gabriel (piloto A). Depois vira este agente no Mapa.
