# Ficha 23 · Pacote 65 · "O que mudou": novidades dentro do Mapa (Rodada D, item 2 · 29/11/2026, em teste)

**Pedida por:** Gabriel (Rodada D, item 2): página "O que mudou", com contador de não lidas por pessoa e, em cada novidade, o que mudou, como usar e por que importa; faixa "Novidade" na tela afetada, que a pessoa fecha; preencher com os Pacotes 53 a 61; a cada publicação, o Claude escreve a novidade; dizer onde fica o "já li".

**Situação:** ramo `pacote-65-o-que-mudou` (sai do `main` `14879cf`), testado na cópia de estudo sem banco como Gabriel e Ellen, sem erro no console. **Publicada no `main` em 29/11/2026, 19h46** (merge `fd33732`), com o "faça a publicação do que você levantou até agora" do Gabriel (que já tinha ido para a estrada; nada mais podia ser aprovado item a item). Rito: banco na rev 990 antes e depois (igual à cópia das 16h44, mesma impressão digital), `preparar.sh`, teste dos quatro no arquivo unido (sem erro), `confirmar.sh` (Pages em 50 s), contagem depois idêntica. Desfazer: `git revert -m 1 fd33732`.

## Onde fica o "já li" (resposta ao Gabriel)

Em **`prefs[pessoa].novidades = {lidas:{id:data}, fechadas:{id:data}}`**: um campo novo dentro do objeto de preferências de cada pessoa, que já existe e já guarda `dia` (Onde parei), `entrada` (Vera, recepção) e `inicio`. **Nenhuma seção nova no documento de dados**: é o mesmo caminho usado pelo Pacote 61 para `recepcaoEm`. Grava pelo `save()` normal; no modo "ver como" nada é gravado (regra que já existe). Se preferir uma seção própria (`novidades` na raiz), é uma troca de duas linhas, mas aí é seção nova e precisa de "aprovado".

## O que faz

1. **Página "O que mudou"** no menu Manuais e método (e na barra antiga, ao lado de Ideias): as novidades da mais recente para a mais antiga; cada uma com etiqueta **nova** ou **lida**, número do pacote e data, e três blocos: **O que mudou**, **Como usar**, **Por que importa**; botão **Abrir <tela>** (vai para a tela afetada) e botão **Li**. No alto, **Marcar todas como lidas**.
2. **Contador de não lidas por pessoa** no item do menu (pílula vermelha), tanto na lateral da Folha quanto na barra antiga. Cada novidade diz **para quem** é: "todos" ou só o Gabriel (Decisões de hoje, Parados no seu nome, Central, Hoje visual C). A Ellen, o Alan e o Evaldo só contam e veem as que são deles.
3. **Faixa "Novidade"** no alto da tela afetada (Hoje, Atendimentos e casos, Central de controle, Como trabalhamos, Documentos por área), com o título e o "como usar" em uma frase, botão **Ver em O que mudou** e **×** para fechar. Fechar a faixa guarda `fechadas[id]`; a novidade continua "não lida" até a pessoa clicar em Li. Se há mais de uma novidade na mesma tela, a faixa mostra a mais recente e "(+N nesta tela)".
4. **Conteúdo carregado:** Pacotes 53, 54, 55, 56, 57, 58, 59, 60, 61 e 62 (o 62 entrou porque já está no ar), escritos a partir das fichas, em linguagem simples, sem nome de cliente.
5. **Rotina daqui para a frente:** a cada publicação, o Claude acrescenta uma entrada na lista `P65_NOVIDADES` (id, pacote, data, para quem, telas, título, o que mudou, como usar, por que importa) no mesmo commit da publicação; a faixa e o contador aparecem sozinhos para quem ainda não leu.

## O que grava

Só `prefs[pessoa].novidades` (lidas e fechadas), pelo `save()` normal, quando a pessoa clica em Li, Marcar todas ou ×. Nenhuma seção criada, removida ou renomeada.

## Testes feitos (cópia de estudo, 29/11, 17h12 a 17h15)

- Gabriel: faixa "Novidade" na Hoje (Pacote 62, "+4 nesta tela"); "Ver em O que mudou" abre a página com as 10 novidades, todas "nova"; contador 10 no menu; "Li" numa novidade a marca como lida e baixa o contador; × fecha a faixa.
- Ellen: vê 6 novidades (as de todos), não vê as 4 só do Gabriel; contador 6.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p65-1-faixa-hoje.jpg`, `p65-2-pagina.jpg`, `p65-3-lida.jpg`.

## Travou / fora do escopo

- Na cópia de estudo o "já li" não persiste (nada grava); a prova de gravação no banco é no site, com o primeiro clique em Li do Gabriel (deve aparecer `prefs.Gabriel.novidades.lidas` na rev seguinte).
- A faixa aparece só nas telas que têm `hj-wrap` ou no topo do conteúdo; em janelas (o caso aberto) não há faixa, a novidade do Pacote 54 e 57 aparece na tela Atendimentos e casos.
- Texto das 10 novidades pode ser ajustado pelo Gabriel antes de publicar (é só texto na lista).

## Publicação

Só com "aprovado, publica": cópia nova do banco, `preparar.sh pacote-65-o-que-mudou`, teste dos quatro, `confirmar.sh "Pacote 65" "<mensagem>"`, contagem igual depois (`prefs` pode ganhar entradas quando cada pessoa clicar em Li, como aconteceu com a recepção). Desfazer: `git revert -m 1 <merge>`.
