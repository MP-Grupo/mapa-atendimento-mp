# Dois pilotos

## Piloto A · "Rode a pasta" no Claude do Gabriel (esta semana, sem API)

- **O quê:** a skill `docs/skills/rode-a-pasta/SKILL.md` rodando no Claude do Gabriel, lendo a pasta do cliente no Drive, gravando em `06 Resultados da IA` e no Mapa pela ponte.
- **Por quê primeiro:** é a automação nº 1 do estudo (4 a 6 horas por semana), não depende de chave, de Edge Function nem de segurança nova, e usa a ponte que já existe.
- **Como testar:** segunda-feira, um caso real com pasta no padrão. Conferir: processo lido inteiro (cita o último evento), dois arquivos em `06`, auditoria sem pedir, itens no Mapa com `[Agente de Análise]` e iniciais. Se errar, `DESFAZER MAPA: <lote>`.
- **O que precisa antes:** pasta padrão do cliente de teste; skill copiada para o Claude do Gabriel; Drive acessível pelo Claude (pasta conectada ou conector).
- **Quando vira agente no Mapa:** depois de 2 semanas de uso e das fichas S1, S2 e registro por agente.

## Piloto B · Agente de Prazos, primeiro agente via API no Mapa (depois da S1 e da S2)

- **O quê:** a parte "ler publicação e criar prazo a conferir ligado ao caso", com o botão "Abrir no eproc" e o selo "minuta pronta, validar" da ficha 08.
- **Por quê:** baixo risco (prazo nasce "a conferir", nada vai ao cliente), uso diário (88 prazos em 30 dias), metade pronta no Mapa, custo muito baixo (Haiku).
- **Como testar com dados fictícios:** (1) criar o agente no Console com `config/prazos.json`, sem MCP, e mandar 5 publicações inventadas (processo 0000000-00.2026.8.24.0000, partes "A. B. x C. D.", uma ambígua); conferir tipo, data em dias úteis, "a conferir", iniciais. (2) ligar o MCP apontando para um **projeto de teste** do Supabase com cópia sem dados reais; conferir lote e desfazer. (3) Edge Function no projeto real com teto por sessão, uma semana em paralelo com o Alan colando como hoje. A documentação de Managed Agents não traz um modo de teste com dados falsos; o teste é uma sessão normal com entrada inventada.
- **O que precisa antes:** S1 e S2; registro por agente na ponte; chave em Secrets e Edge Function (Gabriel); lista de feriados do TJSC; aviso na Sala do Alan.
