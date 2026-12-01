# Ficha 32 · Rodada E · Pacotes 81 a 93 (Prioridade B, itens 8 a 20) · 01/12/2026 · em teste, não publicados

**Pedida por:** Gabriel (30/11/2026): "Em seguida, siga para a Prioridade B (itens 8 a 20) e o documento da fase 3, tudo em ramo de teste, sem publicar. Ao terminar, pare e me chame com os prints." Esta ficha cobre os treze itens; a fase 3 está em `docs/estudo/FASE-3-DESENHO.md` (só desenho).

**Situação:** treze ramos de teste, um por item, todos saindo do `main` `7cc63c3` (Pacote 80 publicado + docs) e **só com o `index.html`**; nada publicado, nada gravado no banco. Ramo de integração local `teste-rodada-e-b` = `main` + os treze, na ordem 81 → 93; testado na cópia de estudo sem banco como Gabriel, Ellen, Alan e Evaldo (`__bootErr` vazio, console sem erro). Prints em `C:\Users\gabri\mapa-estudo\prints\p81-*` a `p93-*`. Fontes dos blocos em `C:\Users\gabri\mapa-estudo\fontes\pacote81.js` a `pacote93.js`.

| Pacote | Item | Ramo | O que faz | Campos novos (dentro de objetos que já existem) |
|---|---|---|---|---|
| 81 | 8 | `pacote-81-fechar-o-dia-ellen` | Fechar o dia no formato dela (Feito hoje · Pendente · Travado, precisa de você · Amanhã), montado sozinho; botão Enviar no WhatsApp com o envio registrado | `prefs[Ellen].dia.whatsEm` |
| 82 | 9 | `pacote-82-docs-por-cliente` | D+10 vira decisão DD# do Gabriel (segue / espera / encerra); último documento recebido dispara o prazo do retorno sozinho | usa `casos[].perguntas` (77) |
| 83 | 10 | `pacote-83-clientes-sumidos` | Régua 5/15/45 dias na Hoje da Ellen, com mensagens da fase (espaços na Biblioteca, a preencher pelo Gabriel), "Mandei" e decisão DS# aos 45 dias | `casos[].sumido {d5,d15,d45}` |
| 84 | 11 | `pacote-84-triagem-no-caso` | Ficha de triagem pré-consulta como campos do caso (assunto, resumo, documentos que tem, urgência) + pedido da ficha pela mensagem pronta | `casos[].triagem` |
| 85 | 12 | `pacote-85-lembretes-avisar-cliente` | "Avisar cliente" (compromissos dos próximos 3 dias) na tela Lembretes e na Hoje da Ellen, com a mensagem "Lembrete de compromisso", WhatsApp e Avisei; cartão "Audiência em 48 horas" na Hoje do Gabriel e do Alan | `eventos[].avisadoCliente`, `prazos[].avisoAud` |
| 86 | 13 | `pacote-86-sequencias-por-etapa` | Sequência da etapa oferecida no caso (Aplicar cria as tarefas em ordem) **travada até o Gabriel aprovar `SEQUENCIAS-PROPOSTA.md`** (`P86_LIBERADO=false`); ao entrar em Retorno, tarefa da Ellen "preparar contrato, procuração e boleto" com o valor em branco | `casos[].seqAplicada`, `casos[].p86Ret` |
| 87 | 14 | `pacote-87-passagem-juridico` | Passar ao jurídico com item faltando vira decisão DP# ("liberar mesmo assim?"); a resposta "liberar" faz a passagem com o motivo do Gabriel; caso recebido e não confirmado em vermelho na Central; mensagem "O jurídico vai conduzir" pronta para a Ellen com Avisei | `casos[].passagem.avisouCliente` |
| 88 | 15 | `pacote-88-status-ao-cliente` | Casos sem status há 30 dias, com o Texto de status pronto (Copiar, WhatsApp, Enviei), para a Ellen e para quem conduz | `casos[].statusEm` |
| 89 | 16 | `pacote-89-conferencia-17h` | Às 17h, uma vez por dia, janela "Conferência das 17h" para a Ellen com os prazos do dia sem baixa e "Avisar o Alan"; botão "Conferir agora" no bloco das 17h | só `localStorage` |
| 90 | 17 | `pacote-90-encerramento-caso` | Lista de encerramento no caso em etapa final (honorários, repasse, originais, pasta, prazos zerados conferidos pelo Mapa); ao completar, tarefa para a Ellen pedir indicação/avaliação/feedback e campo que registra no histórico do cliente | `casos[].encerramento`, `pessoas[].hist` (28) |
| 91 | 18 | `pacote-91-cobrancas-contato` | Contato com o devedor em 1 clique (canal + resultado), lista dos últimos contatos na cobrança e "último contato" no cartão do credor | `cobrancas[].contatos` |
| 92 | 19 | `pacote-92-info-fixada` | O aviso fixado da pessoa aparece no topo de todo caso dela, com "Fixar aviso" para escrever sem sair do caso | usa `pessoas[].fixado` |
| 93 | 20 | `pacote-93-central-painel-ellen` | Aba "Ellen" na Central (só o Gabriel): atrasados dela, último Fechamento do dia recebido, feitos por dia na semana, decisões que ela mandou esperando | nada |

**Nenhuma seção do documento foi criada, removida ou renomeada. Nenhuma permissão mudou. Nada grava sozinho:** tudo que grava é consequência de um clique (Mandei, Avisei, Enviei, Salvar triagem, Registrar contato, marcar item), com exceção de três consequências automáticas de cliques que já existiam e que o Gabriel pediu: o D+10 criar a decisão (82), o último documento disparar o D0 (82) e a resposta "liberar" fazer a passagem (87).

## Regras de automação desta rodada, como ficaram

- O Mapa faz sozinho: cria tarefa quando uma régua vence (86 no Retorno; 90 no encerramento), conta prazos e dias (83, 85, 88, 89), cria decisão na Hoje do Gabriel (82, 83, 87), monta textos prontos (78, 81, 88), registra quem fez o quê (todos).
- Nunca automático: enviar mensagem a cliente, devedor ou terceiro (sempre link do WhatsApp que a pessoa toca; o uso fica registrado no caso), definir valor (86 deixa em branco), protocolar, excluir.
- Réguas em horário comercial: os cartões aparecem a qualquer hora, mas a conferência das 17h (89) e a régua de sumidos só contam dias; o envio é sempre da pessoa.

## Pontos para o Gabriel decidir ou preencher

1. Textos das três mensagens da régua de sumidos (5, 15 e 45 dias) e os colchetes que ficaram das mensagens do 78 (telefone fixo; valor, duração e sinal da consulta; chave e titular do Pix): Painel e dados › Biblioteca › Editar na Biblioteca.
2. Texto do "Lembrete de compromisso" (85): escrevi um simples ("Oi, {{cliente}}! Passando para lembrar do seu compromisso com a gente: {{data}} às {{hora}}, {{local}}…"); ajuste se quiser.
3. Sequências (86): aprovar o conteúdo em `docs/estudo/SEQUENCIAS-PROPOSTA.md`; depois é trocar `P86_LIBERADO` para `true` (uma linha, ficha pequena).
4. Fase 3: as cinco decisões em `docs/estudo/FASE-3-DESENHO.md`.

## Testes feitos (cópia de estudo sem banco, 30/11, 21h40 a 22h)

- Os quatro abrem o arquivo unido dos treze pacotes sem erro.
- Ellen: Hoje em blocos com os cartões novos no lugar (Avisar cliente e Clientes sumidos em 11h Lembretes; Conferir agora em 17h); Encerrar o dia com o resumo no formato novo e o botão Enviar no WhatsApp; caso aberto com Triagem (salva e aparece "preenchida em 30/11 por Ellen"), aviso fixado e a linha da sequência travada; tela Lembretes com o cartão Avisar cliente.
- Gabriel: cartão Audiência em 48 horas (2 marcadas); Central › aba Ellen com as quatro seções; cobrança aberta com o registro em 1 clique ("30/11 WhatsApp · Prometeu pagar · Gabriel") e a lista; lista de encerramento num caso concluído (ver prints p90).
- Não testados na tela (só o caminho do código): o D+10 do 82 (precisa de 10 dias de régua), a resposta "liberar" do 87 (precisa de um caso em Fechamento com item faltando e as duas pessoas no mesmo dado) e a janela das 17h do 89 fora do horário.

## Publicação (só com "aprovado, publica")

Ordem sugerida: 81 → 93, um por vez, pelo `preparar.sh` / teste dos quatro / `confirmar.sh`, com cópia nova do banco antes do primeiro se a rev tiver mudado (a última cópia é `2026-11-30-1942.json`, rev 1053) e contagem depois de cada um. Antes do 93, acrescentar as treze novidades em `P65_NOVIDADES`. Desfazer qualquer um: `git revert -m 1 <merge>`.
