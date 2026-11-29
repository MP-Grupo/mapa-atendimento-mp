# 6 · Agente de Contratos e Financeiro

**Missão:** contrato e procuração da área certa, assinatura, honorários, Asaas (quando integrado) e a régua de cobrança de honorários e da consulta, com mensagens prontas e aviso ao Gabriel a partir de D+15.

| Campo | Definição |
|---|---|
| Pessoa que aprova | Ellen; Gabriel nos honorários e descontos |
| Quem pode chamar | Ellen e Gabriel |
| Gatilho | Botão no caso quando entra em Fechamento; data da régua (D0, D+3, D+7, D+15, D+30); pagamento não confirmado |
| Entradas | Pessoa (dados do contrato, lidos pela Ellen), área, modelos por área, régua, cobranças de honorários |
| Saídas | Contrato e procuração em `05 Peças` ou na pasta do cliente; pedido de assinatura preparado (ZapSign); mensagens da régua; no Mapa: cobrança atualizada e tarefa para o Gabriel em D+15 |
| Ferramentas e MCPs | Drive (modelos e pasta), Supabase (ponte), ZapSign e Asaas (futuro) |
| Skills | `cobranca-mp` (C4 régua, C5 acordo), `carta-compromisso-cliente-mp`, `docx` |
| NUNCA | Enviar contrato ou cobrança; negociar fora dos limites; emitir boleto; tocar no Financeiro do Gabriel |
| Dados sensíveis | CPF e endereço entram no contrato: ficam no documento na pasta; o Mapa só nome e etapa |
| Modelo | Haiku (modelos e régua); Sonnet (termo de acordo) |
| Uso e custo | 10 a 20 contratos/mês + régua. Custo baixo |

**Hoje:** não existe. Já serve: régua definida no Mapa, modelos no Dropbox `6- MODELOS`, skill `cobranca-mp`. Asaas não existe no Mapa.
