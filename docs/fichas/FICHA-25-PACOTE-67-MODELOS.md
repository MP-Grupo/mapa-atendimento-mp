# Ficha 25 · Pacote 67 · Modelos em tudo: Modelo, Sequência e Recorrente (Rodada D, item 4 · 29/11/2026, em teste)

**Pedida por:** Gabriel (Rodada D, item 4): três tipos na tela de Tarefas: Modelo (uma tarefa pronta), Sequência (várias tarefas em ordem, com dono e prazo em dias) e Recorrente; usar o que já existe (`tfModelos`, `recorrentes`, `msgModelos`), sem seção nova; montar as sequências a partir da esteira, uma por etapa, e entregar a lista para aprovar o conteúdo antes de valer.

**Situação:** ramo `pacote-67-modelos` (sai do `main` `14879cf`), testado na cópia de estudo sem banco como Gabriel, sem erro no console. **Publicada no `main` em 29/11/2026, 19h58** (merge `17c965e`), com o "faça a publicação do que você levantou até agora" do Gabriel (que já tinha ido para a estrada; nada mais podia ser aprovado item a item). Rito: banco na rev 990 antes e depois (igual à cópia das 16h44, mesma impressão digital), `preparar.sh`, teste dos quatro no arquivo unido (sem erro), `confirmar.sh` (Pages em 50 s), contagem depois idêntica. Desfazer: `git revert -m 1 17c965e`. A lista das sequências está em `docs/estudo/SEQUENCIAS-PROPOSTA.md`, para aprovar.

## O que faz

1. **Uma janela só, "Modelos de tarefa", com três abas:** **Modelo** (uma tarefa pronta: nome, texto, dono, prazo em dias úteis, prioridade), **Sequência** (várias tarefas em ordem, cada uma com dono e prazo a partir da data base) e **Recorrente** (o Mapa cria sozinho: toda semana, todo dia útil ou todo dia N do mês). Cada aba mostra a contagem e um "Usar" / "Editar" por item; o botão do rodapé muda com a aba: Novo modelo, Nova sequência, Nova recorrente.
2. **Onde abre:** os botões que já existiam na tela de Tarefas, **"Modelos"** e **"↻ Recorrentes"**, passam a abrir esta janela na aba certa. Nenhum botão foi removido.
3. **Usa o que já existe, sem seção nova:** Modelo e Sequência são itens de `tfModelos` (o que tem 1 tarefa é Modelo; 2 ou mais, Sequência; o campo opcional `tipo` dentro do modelo só confirma); Recorrente é `recorrentes`, com a lista, pausar, editar e as sugestões de sempre. `msgModelos` (mensagem de aniversário) não foi mexido.
4. **Usar** (modelo ou sequência): janela com data base, pessoa e caso; prévia das datas; cria as tarefas já ligadas à pessoa e ao caso, com a observação "Sequência “X” · data base DD/MM/AAAA · passo k de n". O modelo antigo "Consulta → Estudo de viabilidade" continua e aparece como Sequência.
5. **Sequências da esteira como sugestões:** na aba Sequência, "Sugeridas pela esteira" lista as 8 sequências (Caso novo; Viabilidade e retorno; Fechamento; Passagem ao jurídico; Produção e protocolo; Audiência marcada; Encerramento do caso; Cobrança: régua de 30 dias), cada uma com "ver as tarefas" e **Adicionar**. **Só entram nos dados quando alguém clica em Adicionar**; o aviso na tela diz que a lista espera a aprovação do Gabriel. Prazo em dias úteis; a régua de cobrança usa **dias corridos** (campo opcional `corridos` no item, novo e aditivo).
6. **Travas que já existiam:** nome ou texto com CPF ou "senha" não entram no modelo de uma tarefa.

## O que grava

Só quando a pessoa age: novo modelo/sequência/recorrente em `tfModelos` ou `recorrentes` (seções que já existem; `tfModelos` nasce na primeira edição, como a CONTAGEM-BASE já previa), tarefas em `tarefas` ao "Usar". Nenhuma seção criada, removida ou renomeada.

## Testes feitos (cópia de estudo, 29/11, 17h35 a 17h40)

- Gabriel › Tarefas › Modelos: janela com as três abas (Modelo 0, Sequência 1, Recorrente 0); aba Sequência mostra o modelo antigo e as 8 sugeridas com "ver as tarefas"; "Adicionar" numa sugestão entra na lista com Desfazer; aba Recorrente com as 3 sugestões de sempre; "Novo modelo" abre o formulário de uma tarefa.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p67-1-modelos-abas.jpg`, `p67-2-sequencias-sugeridas.jpg`, `p67-3-recorrente.jpg`, `p67-4-novo-modelo.jpg`.

## Travou / fora do escopo

- As sequências **não** foram gravadas nos dados: esperam o conteúdo aprovado (`docs/estudo/SEQUENCIAS-PROPOSTA.md`, com 4 perguntas). Depois do "aprovado", ou alguém clica em Adicionar em cada uma, ou eu gravo as 8 de uma vez pelo caminho AMARELO (um "aprovado" por lote).
- Sequência da audiência conta para a frente (a partir do dia em que foi marcada); contar para trás (D-5, D-1 da audiência) é mudança pequena, se o Gabriel preferir.
- "Modelos em tudo" ficou na tela de Tarefas, como pedido; um atalho "Usar modelo" dentro do caso é pequeno e pode vir na próxima rodada.

## Publicação

Só com "aprovado, publica": cópia nova do banco, `preparar.sh pacote-67-modelos`, teste dos quatro, `confirmar.sh "Pacote 67" "<mensagem>"`, contagem igual depois (o pacote não grava nada sozinho). Desfazer: `git revert -m 1 <merge>`.
