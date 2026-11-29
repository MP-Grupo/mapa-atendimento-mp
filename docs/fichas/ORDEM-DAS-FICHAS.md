# Ordem das fichas de construção (proposta de 28/11/2026)

Cada ficha segue o rito do CLAUDE.md: ramo de teste, prévia, cópia, contagem, "aprovado, publica", registro. Nada começa antes do ok do Gabriel.

| Ordem | Ficha | O que entrega | Depende de | Tamanho |
|---|---|---|---|---|
| 1 | **S1 · Sala** (adiada sem data em 28/11: Rafa e Lys precisam da Sala livre) | `_sala_codigo_ok` conferindo o código; `sala_cancelar` exigindo login ou código; troca do código em `sala_config`; aviso para Rafa e Lys | nada | pequena, só banco; o Gabriel roda o SQL mostrado |
| 2 | **Decisões D# na Hoje + faxina das tarefas** (Ficha 09, Pacote 36, em teste em 28/11) | Bloco "Decisões de hoje" na Hoje do Gabriel lendo `fechamento_itens` (botões sim, não, delegar, com volta ao fechamento); faxina guiada das 49 tarefas atrasadas (`docs/estudo/FAXINA-TAREFAS.md`) e baixa em lote dos 7 prazos vencidos já protocolados | nada | média |
| 3 | **S2 · Responsável jurídico, "em conjunto" e campo caso no prazo** | Campo `respJur` (Alan ou Evaldo) e interruptor `conjunto` no cartão do caso; campo `caso` no prazo (Colar publicações e Protocolo da semana ligam pelo processo); aliases `tipo`, `eproc`, `caso` na importação | nada | média, aditiva |
| 4 | **Ficha 08 · Prazos adiantados** (publicada em 28/11 com a S2, Pacote 35) | Botão "Abrir no eproc", "Abrir minuta" no card, selo "minuta pronta, validar", registro antes × depois ao marcar Peça pronta | 3 (campo caso) ou pode ir junto com a 3 | pequena; alvo domingo à noite |
| 5 | **Ficha 04 · Esteira de entrada** (itens 1 a 4 publicados como Pacote 37 em 29/11) | Pasta padrão no Drive, links na pessoa e no caso, checklist por área, cobrança de documentos D+3/D+5/D+10 com mensagem pronta, recados no caso | 3 | média |
| 6 | **Tela do Escritório virtual (Equipe com os agentes)** (Ficha 11 aprovada em 29/11; construída como Pacote 44, em teste) | Cartão por pessoa com a cor dela, agentes em roxo embaixo, pendentes, botão "Chamar" (copia o pedido e abre o Claude), `S.agentes` em Ajustes, tabela única `corPessoa` no Mapa e no sala.html | 3 (para saber de quem é o caso) | grande |
| 7 | **Registro por agente no `mapa_aplicar`** | Campos `agente`, `objeto` e `pedido_por` no log e nos itens; `quem` = quem aprova; histórico por agente e por caso | 6 (para mostrar) | pequena, só banco (mostrar SQL, Gabriel roda) |
| 8 | **S3 · Papel "grupo"** | Papel `grupo`, `grupo_carregar` e `grupo_salvar`, trava em `salvar_estado`, canal Grupo no chat, troca do Evaldo; cópia e contagem antes | 3 | grande, banco + front |
| 9 | **Piloto do Agente de Prazos via API** | Edge Function com teto, chave em Secrets (Gabriel), agente no Console, uma semana em paralelo | 1, 3, 7; 8 se o Evaldo usar | média |
| 10 | **S4 · Dados sensíveis** | CPF, RG, endereço e nascimento saem do documento geral para tabela protegida com política por papel; ficha da pessoa lê por função | 8 | grande, com migração |

Em paralelo, sem ficha (só o Gabriel): aplicar a Folha para todos; piloto A do "rode a pasta" no Claude dele; copiar as skills `rode-a-pasta` e `casos-parados`; agendar "Casos parados" para segunda 7h.
