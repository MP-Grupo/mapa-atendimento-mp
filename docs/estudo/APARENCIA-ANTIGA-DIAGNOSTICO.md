# Por que o app instalado ainda mostra a aparência antiga (item 6-I)

Diagnóstico de 28/11/2026, só leitura.

## Três causas, em ordem

1. **A aparência da equipe gravada no banco ainda é "Vidro"** (`S.aparencia.ling = "vidro"`, fundo das araucárias, tema escuro). O Pacote 34.1 só força o visual Folha na barra lateral, no topo e na tela de entrada; o miolo das telas fora da Hoje continua seguindo o que está gravado. Enquanto a Folha não for aplicada para todos, o Mapa abre no Vidro.
2. **Cache de estilo no aparelho:** o Mapa guarda em `localStorage` (`mp-ap-css`) o último estilo aplicado e usa esse estilo na abertura, antes de carregar os dados. Por isso a tela de entrada vem com o estilo de ontem até a Folha ser aplicada e o app ser aberto de novo (a 34.1 só liga a entrada em Folha quando `mp-ap-ling` já é "folha").
3. **Versão guardada pelo app instalado:** o service worker não guarda cache (`sw.js` é vazio de propósito), mas o Windows e o Chrome mantêm a janela do app aberta em segundo plano e a cor da faixa do app vem do momento da instalação. Fechar pela janela não basta em alguns casos; é preciso encerrar o app de verdade ou reinstalar.

## Passo exato para você (uma vez)

1. No app, entre em **Aparência**, escolha **Folha** e clique **Aplicar para todos**. Isso grava `S.aparencia` com a Folha (dado, não código) e todo mundo passa a receber a Folha.
2. Feche o app pelo X e abra de novo. Se ainda vier antigo: no app, ⋮ (canto superior direito) › **Desinstalar Painel M&P**; depois abra `mp-grupo.github.io/mapa-atendimento-mp` no Chrome, entre, e use **Instalar o app** no menu com o seu nome. A faixa de cima vem clara.
3. Confira: tela de entrada clara com o quadrado petróleo, barra lateral à esquerda, botão com o seu nome à direita.

## Passo para a equipe (depois do seu passo 1)

Fechar o app por completo e abrir de novo, ou Ctrl+F5 no navegador. Se a faixa continuar verde no app instalado, desinstalar e instalar de novo (mesmo caminho acima).

## Se quiser que o código force a atualização (ficha pequena, só com o ok)

- Ao detectar que a versão publicada mudou (um número de versão no `index.html`), mostrar a faixa "Versão nova disponível. Clique para atualizar" que recarrega a página. Hoje não há esse aviso: quem deixa o app aberto fica na versão antiga até fechar.
- Limpar `mp-ap-css` do aparelho quando a aparência da equipe muda no banco (hoje só é regravado quando a tela aplica de novo).
- Nenhuma seção de dados muda. Entra na mesma ficha da tela Equipe ou numa ficha própria "aviso de versão nova".
