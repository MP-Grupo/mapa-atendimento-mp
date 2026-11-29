# Ficha 26 · Pacote 68 · Padrão das janelas no visual C (29/11/2026, publicada às 19h49)

**Pedida por:** Gabriel (29/11, 17h50, com o print do caso "Criminal fraude em licitação"): "inclua a padronização dessa tela e de todas as que abrem para o formato das demais; ainda segue o padrão antigo".

**Situação:** ramo `pacote-68-janelas` (sai do `main` `f4d13b0`, já com o Pacote 63), testado na cópia de estudo sem banco como Gabriel (caso, tarefa, pessoa, cobrança, + Criar), sem erro no console. **Publicada no `main` em 29/11/2026, 19h49** (merge `139983f`), com o "faça a publicação do que você levantou até agora" do Gabriel (que já tinha ido para a estrada; nada mais podia ser aprovado item a item). Rito: banco na rev 990 antes e depois (igual à cópia das 16h44, mesma impressão digital), `preparar.sh`, teste dos quatro no arquivo unido (sem erro), `confirmar.sh` (Pages em 50 s), contagem depois idêntica. Desfazer: `git revert -m 1 139983f`. Espera o "aprovado, publica" do Gabriel.

## O que faz

1. **Toda janela que abre no Mapa** (caso, tarefa, prazo, cobrança, pessoa, + Criar, modelos, recorrentes, post-it, lembrete, sala, perfis, cópias e as demais, 90 janelas no código) passa a ter a **mesma estrutura das telas**: no alto, o **caminho** ("Atendimentos e casos › Caso", "Tarefas › Tarefa", "Prazos › Prazo", "Cobranças › Cobrança", "Pessoas › Pessoa", "Criar"…), o **título** e o botão **×** de fechar (Esc continua fechando).
2. **Corpo que rola** sozinho (a janela não cresce além da tela), com cada seção num **cartão** de cantos 6, borda 1, 14 px de respiro e sem sombra: no caso, Cadastro, Andamento do caso, Prazos deste caso, Recados, Análise do agente; nas outras janelas, as seções que já existiam.
3. **Rodapé fixo** com os botões, o principal à direita (32 px, cantos 8, texto 14 peso 500); campos de 34 px com cantos 8; chips e etiquetas arredondados. Tema claro e escuro.
4. **Nada muda no conteúdo nem na ordem** do que cada janela mostra: é só a moldura. O que outros pacotes acrescentam depois de a janela abrir (prazos do caso do Pacote 35, recados do 57, análise do 54, a régua de ligações do 66, a faixa do 63) entra no corpo pelo observador da janela, sem precisar mexer neles.
5. **Caminho por tipo de janela** definido por uma lista de regras (título ou conteúdo); janela sem regra fica só com o título (nada quebra).

## O que grava

Nada. Nenhuma seção criada, removida ou renomeada.

## Testes feitos (cópia de estudo, 29/11, 17h45 a 17h55)

- Caso (A. H., Trabalhista): caminho "Atendimentos e casos › Caso", título, ×, Cadastro e Andamento em cartões, rodapé Excluir / Cancelar / Salvar fixo; o corpo rola e o cabeçalho fica. Nova tarefa: caminho "Tarefas › Tarefa", formulário em duas colunas, rodapé. Adicionar pessoa: "Pessoas › Pessoa". + Criar: "Criar", grupos. Cobrança: "Cobranças › Cobrança". Esc e × fecham.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p68-1-janela-caso.jpg`, `p68-2-janela-tarefa.jpg`, `p68-3-criar.jpg`, `p68-4-janela-pessoa.jpg`, `p68-5-janela-cobranca.jpg`.

## Travou / fora do escopo

- A gaveta lateral antiga dos Fluxos (`#drawer`, usada nos atendimentos dos fluxos e nas ideias) não é janela e ficou como estava; entra numa rodada própria se o Gabriel quiser.
- As janelas "Copie o texto" (quando o navegador bloqueia a área de transferência) e "Confirmar" também ganham a moldura; são pequenas e ficam bem.
- Dentro do corpo, os formulários antigos continuam com os campos de sempre; renomear ou reordenar campos é outra conversa (ficha própria).

## Publicação

Só com "aprovado, publica": cópia nova do banco se a rev mudou, `preparar.sh pacote-68-janelas`, teste dos quatro, `confirmar.sh "Pacote 68" "<mensagem>"`, contagem igual depois (o pacote não grava nada). Desfazer: `git revert -m 1 <merge>`. Pode subir antes ou depois dos Pacotes 64 a 67 (não depende deles).
