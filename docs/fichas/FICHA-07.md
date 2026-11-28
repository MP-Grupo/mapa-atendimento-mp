# Ficha de Pedido nº 07 — Pacote 34 · Casa Folha (barra lateral, topo e tela de entrada)

**Data:** 28/11/2026 · **Pedida por:** Gabriel (apontamentos depois do Pacote 33; "Aprovado, construir" depois da prévia na cópia de estudo) · **Tipo:** só visual (não mexe em dados)

## 1. O que fazer
Responder aos quatro apontamentos do Gabriel de 28/11:

1. **Barra lateral fixa** no visual Folha, nas telas largas (1000 px ou mais), com os mesmos grupos e itens do menu de cada pessoa (Gabriel, Ellen e Alan continuam com os menus deles). O botão **Menu** recolhe e abre a barra; a escolha fica guardada só no aparelho. Em tela estreita (celular), continua a gaveta de hoje.
2. **Conteúdo encostado na barra**, sem o vão vazio do meio: a Hoje e as outras telas ficam alinhadas à esquerda, com largura máxima maior.
3. **Canto direito do topo** só com "+ Criar", "Recados" e um **botão com o nome da pessoa**. Dentro dele: tema Claro/Escuro, situação do salvamento, Desfazer, Salvar agora, Vera, Como usar, Ver como (só master), Aparência da equipe (master) ou Minha aparência (os outros), Painel e dados, Instalar o app, Trocar quem está usando. O botão ⋯, o botão de tema solto e o chip "Salvo" saem do topo (os controles antigos continuam existindo, escondidos, e são acionados pelo menu novo).
4. **Tela de entrada em Folha** (papel claro, uma cor petróleo, letra Geist), sem o vidro e as araucárias. Aparece quando o aparelho já viu a Folha aplicada (guardado em `localStorage` "mp-ap-ling").

## 2. Por quê
Depois dos Pacotes 31 a 33, o Mapa ainda abria no visual antigo (a aparência da equipe gravada no banco continua "Vidro", com as araucárias), o menu era uma gaveta solta, o conteúdo ficava numa coluna estreita no meio da tela e o canto direito juntava controles velhos num balão. A Casa Folha fecha a moldura em volta das salas.

## 3. O que NÃO pode mudar
- Nenhuma seção criada, removida ou renomeada no documento de dados. Nenhum campo novo. Nada é gravado no banco por este pacote.
- Únicas gravações novas, e só no aparelho (`localStorage`): "mp-hj-lado" (barra aberta ou recolhida) e "mp-ap-ling" (qual linguagem visual está aplicada, para a tela de entrada).
- Permissões iguais: Importar dados e Perfis seguem só do master; "Ver como" só aparece para o master.
- Todas as telas e botões continuam existindo; o menu da barra reaproveita a mesma lista da gaveta (inclusive "Em breve", que não sai antes da aprovação da Revisão do Mapa).
- Só `index.html` muda, num bloco novo no fim ("Pacote 34 · CASA FOLHA").

## 4. Passo do Gabriel antes de publicar (dado, não código)
A aparência da equipe no banco ainda é "Vidro". Para a casa inteira ficar em Folha, o Gabriel abre **Aparência**, escolhe **Folha** e clica **Aplicar para todos**. Sem isso, a Hoje fica em Folha e as outras telas continuam no Vidro. O Mapa grava isso sozinho em `S.aparencia`, no formato de sempre.

## 5. Passos
1. Ramo de teste `pacote-34-casa`.
2. Bloco novo no fim do `index.html`.
3. Teste na cópia de estudo (fora do banco), como Gabriel, Ellen e Alan; tela de entrada com `?tela=entrada`.
4. Contagem antes e depois (idêntica, porque o teste não grava).
5. Publicar só com "aprovado, publica". Desfazer: reverter o commit.

## 6. Como saber que ficou certo
- [x] Barra lateral aparece em tela larga, com o menu da pessoa; Menu recolhe e abre; em tela estreita volta a gaveta.
- [x] Conteúdo encostado na barra, sem o vão.
- [x] Botão com o nome abre o menu da pessoa; cada item faz o que fazia antes (tema, desfazer, salvar, ver como, ajuda).
- [x] Tela de entrada em Folha.
- [x] Gabriel, Ellen e Alan sem erro no console.
- [x] Contagem igual à `docs/CONTAGEM-BASE.md`.

## 7. Quem é afetado
Toda a equipe vê a barra e o botão com o nome (só com a Folha aplicada para todos). Aviso de 1 linha depois de publicar (Ctrl+F5).

## 8. Execução
- **Construído e testado:** 28/11/2026, na cópia de estudo (fora do banco), como Gabriel, Alan e Ellen; tela estreita volta à gaveta; sem erros no console.
- **Cópia antes de publicar:** `Dropbox/backup/Mapa/2026-11-28-0151.json` (banco na rev 947, 28/11 01:51, antes e depois).
- **Contagem:** idêntica à `docs/CONTAGEM-BASE.md` (o pacote não grava nada no banco).
- **Publicado:** 28/11/2026, "Aprovado, publica". Commit `9020de3` no `main` (ramo `pacote-34-casa`, avanço direto). Site conferido no GitHub Pages: versão nova servida, sem erros.
- **Desfazer:** reverter o commit `9020de3`.
- **Passo do Gabriel:** Aparência › Folha › Aplicar para todos (a tela de entrada muda para Folha na abertura seguinte de cada aparelho).
- **Aviso à equipe:** "O Mapa ganhou a barra de menu fixa à esquerda e o botão com o seu nome no canto direito (tema, salvar, ajuda). Feche e abra o app ou dê Ctrl+F5."

## 9. Correção 34.1 (mesmo dia)
- **Problema:** a barra lateral e o topo saíram escuros no Mapa do Gabriel, porque pegavam a cor do visual gravado para a equipe (Vidro); a faixa do app instalado continuava verde.
- **Correção:** barra e topo passam a usar sempre os tons da Folha (papel claro ou grafite, detalhes em cinza), independentes do visual da equipe; a cor da faixa do app acompanha o tema (meta `theme-color` e `theme_color` no `manifest.webmanifest`, de `#0d5c63` para `#f7f7f5`).
- **Testado:** cópia de estudo simulando o Vidro gravado, claro e escuro, sem erros.
- **Publicado:** 28/11/2026, "Aprovado, publica". Commit `fcc34d5` no `main` (ramo `pacote-34-1-tons`). Banco na rev 947 antes e depois. Desfazer: reverter `fcc34d5`.
