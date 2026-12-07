# Ficha 42 · CRM WhatsApp 9955 no Mapa (evolução do Pacote 18)

Ramo: `pacote-42-crm-9955`. Só o `index.html`. **Publicada em 07/12/2026 às 19h22, merge `11a5590`.** Cópia antes: `2026-12-07-1915.json`. Teste com a cópia real: 53 seções antes e depois, sem erro. Desfazer: `git revert -m 1 11a5590`.
Origem: Ficha 42 v2 do cofre (`0 - CEREBRO/04 - PROJETOS/FICHA-42-CRM-9955-NO-MAPA-v2.md`), aprovada no chat em 07/12/2026.

## O que muda (só para o Gabriel; Ellen, Alan e Evaldo não veem)

1. Caixa com **Todos · Conversas · Grupos** e filas **Abertos · Esperando você · A responder · Promessas · Follow-up · Com a Ellen · Encerrados**.
2. Números do topo: Esperando você, Retornar hoje ou atrasado, Promessa em aberto, Conversas abertas. Linha vermelha e "Esperando você há X" quando passa de 24 h.
3. Busca por nome, assunto, histórico e texto das mensagens.
4. Leitura das mensagens reais do 9955 (`central_contatos` e `central_mensagens`, só leitura, regra só master). Enquanto a Kapso não ligar o número, aparece o aviso "9955 ainda não conectado". Conversa nova sem cartão aparece no topo com "Conversa nova · ainda sem cartão"; um clique cria o cartão.
5. Conversa em balões, áudio com lugar para a transcrição (chega na 2ª entrega), **anotação interna** (só a equipe vê) e **rascunho de resposta** com as 7 respostas aprovadas em 07/12; botão "Copiar e responder no celular". Nada é enviado pelo Mapa.
6. Ficha do contato: classificação (A classificar, Lead, Cliente ativo, Parceiro, Institucional, Pessoal, Ruído), prioridade, retornar até, responsável, área, etiqueta, follow-up, "É um grupo", promessas (com data e "feita"), Pessoa do Mapa e os casos dela, ligação com a conversa do 9955.
7. **Enviar para…**: Esteira (Ellen, abre "Novo caso"), Tarefa, Cobrança (C0), Compromisso, Pós-fechamento (fila "Para o Mapa" dentro do cartão, nada grava em casos).
8. **Encerrar / Reabrir.**

## Dados

- Campos novos só dentro de `crm.contatos[]`: `classe`, `prio`, `retornar`, `area`, `grupo`, `promessas[]`, `pessoaId`, `centralId`, `encerrado`, `paraMapa[]`, e `hist[].interna`. Nenhuma seção criada, removida ou renomeada; nenhuma permissão nova.
- Telefone nunca vai para o documento: o cartão guarda só o `centralId` (código interno da conversa).
- Em 07/12 o banco tinha `crm.contatos` vazio (rev 1396, 53 seções).

## Teste (07/12, 19h50)

- Cópia de estudo **sem banco** (config vazia, gravações desligadas), com 3 cartões e 2 conversas de exemplo inventadas. Sem erro de página.
- Conferido: filtros, Grupos, rascunho com nome, anotação interna, promessa, prioridade, Enviar para (os 5 abrem a janela certa), criar cartão da conversa nova, encerrar, aviso de não conectado, telefone fora do documento.
- Prints só no workspace da sessão (dados de exemplo).

## Publicar

Cópia em `Dropbox/backup/Mapa/`, contagem antes e depois, "aprovado, publica". Desfazer: `git revert -m 1 <merge>`.
Aviso à equipe: nenhum (tela só do Gabriel); para o Gabriel: Ctrl+F5.

## Pendências

- 2ª entrega: transcrição automática, documento para a pasta do cliente, respostas rápidas do JuriChat revisadas, mensagem agendada, painel de números.
- "Enviar para…" registra no histórico mesmo se a janela for cancelada (Esteira também encerra o cartão, como já fazia o Pacote 18).
