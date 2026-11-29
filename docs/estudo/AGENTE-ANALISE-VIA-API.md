# Primeiro agente pela API: o Agente de Análise (só desenho, 29/11/2026)

Pedido do Gabriel (rodada de 29/11, item 8a): proposta para o primeiro agente que roda **dentro do Mapa, pela API**, começando pelo Agente de Análise, que hoje roda no Claude do Gabriel pelo comando DESAFOGA (Piloto A). Nada aqui foi construído; é a base de uma ficha futura, que só anda com "aprovado".

## O que ele faz (os mesmos 3 produtos de hoje)

1. Lê a pasta do cliente no Dropbox (transcrições, e-mails, processo exportado, documentos) e escreve a **análise** na pasta (`06 - Resultados da IA`), no padrão do DESAFOGA: linha do tempo, dossiê, viabilidade, estratégia.
2. Lança no Mapa o **andamento** com resumo, link da pasta e `canal: "claude"`, e as **tarefas** de Alan e Ellen.
3. Cria a **decisão** em `fechamento_itens` (`tipo = decisao`, `dono = Gabriel`, `caso_id`, `acao = {link, resumo, opcoes}`) que aparece em Decisões de hoje (Pacote 53) e no cartão do caso (Pacote 54).

**Nunca:** envia nada a cliente, protocola, dá parecer com chance de êxito ao cliente, altera valor ou prazo. A decisão é do Gabriel; a execução é da equipe.

## Como se liga ao Mapa

- **Botão "Chamar" na tela Equipe** (Pacote 44), no cartão do Agente de Análise: abre a janelinha com o caso (ou o cliente) e o botão "Analisar agora". Hoje o Chamar copia o pedido para colar no Claude (fase 1); nesta fase 2 ele dispara a Edge Function.
- **Edge Function no Supabase** (`agente-analise`), chamada pelo Mapa com a sessão do usuário (chave anon + login). A função confere o papel (`meu_papel()` = master ou socio), lê a pasta do Dropbox, chama a API da Anthropic, grava a análise na pasta e devolve o resumo. A **chave da API fica em Secrets** do Supabase; nunca no `config.js`, nunca no documento `estado`.
- **Teto de custo:** limite diário e mensal em reais na própria função (variável de ambiente), contador na tabela proposta `agente_execucoes` (`docs/agentes/FUNCIONAMENTO-VIA-API.md`); ao bater o teto, a função responde "teto atingido" e o Mapa mostra o aviso. Sugestão de partida: R$ 20 por dia e R$ 200 por mês.
- **Gravação no Mapa:** pelas funções `mapa_*` que já existem (`mapa_lancar` para andamento, tarefas e decisão), com `lote` e `agente: "analise"`, para desfazer em lote como hoje.
- **Leitura do Dropbox:** token de aplicativo do Dropbox, também em Secrets, só leitura, restrito às pastas de clientes. O Mapa já tem o `pastaUrl` do caso; a função converte para o caminho da pasta.

## O que sai do Dropbox para a API (transparência)

Vai para a API da Anthropic, dentro do pedido de análise: o texto dos arquivos da pasta do caso (transcrições, e-mails, PDFs convertidos em texto), o resumo do caso no Mapa e os andamentos. **Não vai:** senhas, código do eProc, CPF/RG além do que já estiver nos próprios documentos, dados de outros clientes. Recomendação: a função mascara CPF, RG e dados bancários antes de enviar, e o texto enviado fica registrado por 30 dias (política da API) e não é usado para treinar modelos. Vale uma linha no contrato de honorários e na LGPD do escritório dizendo que a análise usa IA com esse tratamento.

## Custo estimado por análise (preços da API em 29/11/2026)

Uma pasta típica tem de 150 mil a 400 mil tokens de texto (cerca de 100 a 300 páginas); a análise devolve ~8 mil tokens.

| Modelo | Preço (por milhão de tokens: entrada / saída) | Pasta pequena (150 mil) | Pasta grande (400 mil) |
|---|---|---|---|
| Claude Opus 5.5 (recomendado para a análise) | US$ 4 / US$ 20 | ~US$ 0,76 (R$ 4,50) | ~US$ 1,76 (R$ 10,50) |
| Claude Sonnet 5.5 (triagem e resumos curtos) | US$ 2 / US$ 10 | ~US$ 0,38 (R$ 2,30) | ~US$ 0,88 (R$ 5,30) |

Conversão aproximada a R$ 6 por dólar. Rodar a mesma pasta de novo no mesmo dia custa menos (cache de leitura, ~10% do preço de entrada). Em lote fora de hora (API de lotes) sai pela metade. Com 20 análises por mês no Opus: ~R$ 100 a R$ 200 por mês; o teto proposto cobre isso com folga.

## Ordem sugerida (quando o Gabriel quiser abrir a ficha)

1. Ficha própria com "aprovado": criar a Edge Function, os Secrets (chave da API e token do Dropbox) e a tabela `agente_execucoes` (SQL mostrado antes, faixa vermelha).
2. Uma semana em paralelo: o DESAFOGA no Claude do Gabriel continua; a função roda só em casos escolhidos por ele; comparar as duas análises.
3. Só depois: o botão Chamar passa a disparar a função para Alan e Evaldo também (acesso por papel, faixa vermelha).

Pré-requisitos já no ar ou em teste: campo `acao` lido pelo Mapa (Pacote 53), cartão do caso (Pacote 54), Parados no seu nome (Pacote 55), e o conserto do CHECK de status (Ficha 15).
