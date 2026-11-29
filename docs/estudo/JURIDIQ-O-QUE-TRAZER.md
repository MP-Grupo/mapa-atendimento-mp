# O que trazer do Juridiq para o Mapa (fila das próximas rodadas) · 29/11/2026

Só documento, nada construído. Inspiração no Juridiq que o Gabriel usava: traz a **ideia e o jeito de funcionar** com a cara do Mapa (visual C); nada de código, marca, cores, ícones ou textos deles. Ordem = prioridade pedida pelo Gabriel. Em cada item: **já tem?** (o que o Mapa já faz de parecido) e **tamanho** (P = pequeno, até meio dia; M = médio, 1 a 2 dias; G = grande, mais de 2 dias ou precisa de banco/agente).

## 1. Tarefas

| Item | Já tem? | Tamanho |
|---|---|---|
| As duas datas no cartão (compromisso → fatal; fatal em vermelho quando vence) | Sim, parcial: a tarefa já guarda `dataComp` e `data` (fatal) e o cartão mostra "DD/MM → DD/MM" com a vencida em vermelho na visão Por cliente; falta igualar no Quadro e na Lista | P |
| Filtro de um clique "Atrasadas" | Parcial: "Revisar antigas" (30 dias ou vencida há 7) e o contador de atrasadas no menu; falta um chip "Atrasadas" na barra de Filtrar | P |
| Aviso a quem criou a tarefa quando ela é concluída | Não: `tfDone2` só grava `doneBy`; o aviso pode ser um post-it automático para `t.quem` | P |
| Central de recorrentes | Sim: aba Recorrente do Pacote 67 (lista, pausar, editar, sugestões) | feito |
| Editar o título direto no cartão | Não: hoje abre a janela | P |
| Tempo parado no cartão ("5d") | Sim: `kb-d` mostra dias na coluna nos casos; nas tarefas há `agIdade` (idade) só na revisão; falta o selo no cartão | P |
| Responsáveis em bolinhas com iniciais | Sim: `respInic()` já desenha a bolinha; falta usar em todos os cartões de tarefa | P |

## 2. Listas em geral

| Item | Já tem? | Tamanho |
|---|---|---|
| Selecionar vários e agir em lote | Parcial: Tarefas tem "Selecionar várias para delegar ou dar nova data" (Pacote 38) e a Central tem Atribuir em lote (56); falta em casos, prazos, cobranças e pessoas | M |
| "Exportar" em toda lista | Parcial: Cobranças tem "Exportar planilha" e Painel e dados baixa o .json; falta CSV em Tarefas, Casos, Prazos, Pessoas | M |
| Filtros rápidos de período (7, 15, 30 dias) | Parcial: Painel de gestão tem período (`ui.per`); as listas não têm chips de período | P |
| Contadores no topo (total, não lidas, lidas) | Parcial: Tarefas mostra "N quadros · N abertas"; O que mudou (65) mostra não lidas; padronizar nas 3 telas do esqueleto (64) | P |

## 3. Painel

| Item | Já tem? | Tamanho |
|---|---|---|
| Chave "Escritório × Meus dados" | Sim: Painel de gestão tem "Dados gerais / Meus dados" (`pgMeus`) | feito |
| Indicadores clicáveis, em vermelho quando é problema | Sim: `ind()` do Painel já é clicável e pinta em vermelho (`alerta`); a Central (49/56) tem 4 indicadores clicáveis | feito |
| Personalizar blocos | Sim: "Personalizar painel" (`pgPerso`) escolhe e ordena os blocos | feito |
| Minicalendário que marca dias com atraso | Parcial: Hoje visual C tem o calendário do mês que abre e fecha (60) com chips por tipo; falta marcar os dias com item vencido | P |

## 4. Produtividade

| Item | Já tem? | Tamanho |
|---|---|---|
| Concluídas no dia, semana e mês, com meta e barra, por pessoa (para a Central) | Parcial: Metas da equipe (`agMetas`, barra e %) e o relatório do fim do dia (Encerrar o dia) contam concluídas; falta a visão dia/semana/mês por pessoa na Central | M |

## 5. Automações

| Item | Já tem? | Tamanho |
|---|---|---|
| Regras "Quando → Então → Senão" em linguagem simples, como painel para ligar e desligar o que os agentes fazem | Parcial: os Fluxos (tela Fluxos) são a base técnica, com passos e responsáveis; a Equipe (44/48) descreve o que cada agente faz e nunca faz; falta o painel de regras com liga/desliga, que precisa dos agentes pela API (`docs/estudo/AGENTE-ANALISE-VIA-API.md`) | G |

## 6. Cliente

| Item | Já tem? | Tamanho |
|---|---|---|
| Fixar informação importante no perfil | Sim: campo `fixado` da pessoa aparece na lista e na ficha | feito |
| Palavra-chave do cliente contra o golpe do falso advogado (oculta, com registro de quem consultou; a IA nunca vê) | Não. Precisa de lugar no banco fora do documento `estado` (tabela própria com RLS e registro de consulta), porque o documento inteiro vai para quem lê a cópia e para os agentes | G (banco; ficha própria, VERMELHO) |
| Relatório de aniversariantes | Sim: aniversariantes do mês com mensagem (`agAniv`, `msgModelos.aniversario`) | feito |

## 7. Atendimento

| Item | Já tem? | Tamanho |
|---|---|---|
| Selo "atrasado há N dias" e etiquetas no cartão | Sim: cartão da esteira mostra "Nd" (vermelho a partir de 7) e etiquetas (`CS_ETQ`); falta o texto "atrasado há N dias" por extenso | P |
| Formulário público para o cliente preencher os dados antes de assinar | Não. Página pública nova (como a `sala.html`) gravando numa tabela própria com função do banco; dados de cliente fora do documento `estado` | G (banco; ficha própria) |

## 8. Mensagens prontas

| Item | Já tem? | Tamanho |
|---|---|---|
| Campos automáticos (cliente, data, hora, local, processo), prévia de como chega no WhatsApp e aviso de erro | Parcial: a Biblioteca usa `[nome]` e `[data]`; a Hoje da Ellen tem "Mensagem pronta" por etapa e o "Texto de status" (57); falta prévia estilo WhatsApp, mais campos e aviso de campo não preenchido | M |
| Até 3 versões da mesma mensagem, alternadas | Não: uma versão por mensagem | P |

## 9. WhatsApp e agentes

| Item | Já tem? | Tamanho |
|---|---|---|
| IA atende uma pergunta por vez; palavras-gatilho passam para a Ellen; teste do agente em simulação; documentos da conversa nomeados e enviados para a pasta do cliente; horário de funcionamento | Parcial, só desenho: `docs/estudo/VERA-ENTRADA-WHATSAPP.md` e `AGENTE-COBRANCA-CONTATO.md`; a tela WhatsApp 9955 (crm) registra conversas à mão; nada automático ainda | G (API e WhatsApp; ficha própria) |

## 10. Relatórios

| Item | Já tem? | Tamanho |
|---|---|---|
| Gerador único (assunto → filtros → campos → Excel ou PDF) | Parcial: Exportar planilha de Cobranças, "Resumo para o cliente" (credor), ficha do caso de 1 página (50), impressão de Como trabalhamos; falta o gerador | G |
| Papel timbrado do escritório nos PDFs | Não (a impressão usa o navegador) | P depois do gerador |
| Relatório que se gera sozinho (prestação de contas mensal ao credor) | Parcial: "Copiar resumo para o cliente" por credor e a decisão da etapa 10 (prestação mensal com boleto de honorários); falta agendar e gerar | M |

## 11. Conhecimento

| Item | Já tem? | Tamanho |
|---|---|---|
| Páginas editáveis do escritório, com modelos | Parcial: Como trabalhamos (45/47/59) e Manual (POP) são páginas, mas o texto vem do código; Documentos por área (58) já é editável na tela; falta tornar as páginas editáveis e guardar numa seção (precisa mostrar antes, é seção nova) | M |
| Telas vazias que ensinam | Sim, parcial: várias telas têm o aviso "Nenhum… ainda. Comece por…"; padronizar nas telas do esqueleto | P |
| Assistente com perguntas prontas em botões | Sim: o Assistente (conversa com a IA) tem atalhos `IA_ATALHOS`; a Equipe tem "Chamar" por agente | feito |

## 12. Pedidos do Gabriel, fora do Juridiq

| Item | Já tem? | Tamanho |
|---|---|---|
| (a) Aviso "sem contrato de honorários": cartão em produção sem contrato registrado ganha etiqueta e aparece na Central | Parcial: a coluna Contratação já exige "Contrato assinado" no portão (`chk`), e o Pacote 50 marca pendências liberadas; falta a etiqueta no cartão em produção quando o item não está marcado, e a linha na Central | P |
| (b) Registro do agente no log: gravar qual agente fez o quê em qual caso, no lugar de só "(Claude)" (Ficha 4 do quadro de cargos) | Não: `logA` grava `quem = ui.me` e os lançamentos das funções `mapa_*` entram como "(Claude)"; precisa de um campo `agente` no log e nas funções do banco (`mapa_lancar` etc.), ou ao menos o nome do agente no texto | M (parte no banco, VERMELHO) |

## Como usar esta fila

- Cada rodada pega os itens P primeiro (muitos cabem num pacote só por tela), depois um M; os G viram ficha própria.
- Itens "feito" só precisam de uma linha em "O que mudou" quando o Gabriel quiser destacar.
- Itens que mexem no banco (palavra-chave, formulário público, registro do agente) seguem o caminho VERMELHO: estrutura real lida antes, SQL mostrado, "aprovado" explícito.
