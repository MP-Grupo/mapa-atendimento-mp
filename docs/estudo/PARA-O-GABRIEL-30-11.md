# Para o Gabriel ler em 30/11 (escrito em 29/11, às 17h45)

## (a) O que subiu hoje

- **Pacote 63 · Cliente novo do WhatsApp** foi ao ar às 17h37 (merge `f4d13b0`), com o seu "aprovado". A Ellen ganhou um botão para cadastrar o cliente no dia em que o grupo do WhatsApp nasce: nome, assunto e dono; o Mapa cria a pessoa e o caso em "1. Contato". Enquanto a conversa fica só no grupo, o caso não aparece em nenhum "Parados"; quando o caso muda de etapa, ou quando alguém clica "Cliente veio para a esteira" dentro do caso, ele passa a contar como qualquer outro. Onde está: menu **+ Criar** (primeiro item), topo de **Atendimentos e casos**, atalho na **Hoje** da Ellen e na sua.
- Banco antes e depois: revisão 990, 51 seções, mesmos números. Nada mudou nos dados. Desfazer em 1 passo: `git revert -m 1 f4d13b0` no `main`.
- **Aviso de 1 linha para a equipe (mande no grupo):** "Mapa atualizado: feche e abra o app (ou Ctrl+F5). Ellen: novo botão **Cliente novo do WhatsApp** no + Criar e na sua Hoje: nome, assunto e dono, e o Mapa cria a pessoa e o caso; enquanto o cliente está só no grupo, o caso não conta como parado."
- Além do 63, hoje subiram pela sessão da tarde os Pacotes 53 a 62 (já estão no ESTADO).

## (b) Os Pacotes 64 a 67, prontos em teste (nada publicado)

- **64 · Esqueleto de tela e lateral nova.** Tarefas, Atendimentos e casos e Cobranças ficam na mesma ordem (caminho › título › busca, Filtrar e Ordenar › visão › botão principal), e a lateral ganha ícones finos, contadores vermelhos e o recolher só ícones. Muda para todos; nada grava. Print: `p64-1-tarefas-esqueleto-lateral.jpg` (e `p64-6-lateral-recolhida.jpg`).
- **65 · O que mudou.** Página com as novidades (o que mudou, como usar, por que importa), contador de não lidas no menu e uma faixa "Novidade" na tela que mudou, que cada pessoa fecha. Muda para todos; grava só o "já li" de cada um. Print: `p65-1-faixa-hoje.jpg` e `p65-2-pagina.jpg`.
- **66 · Caso com tudo ligado.** No alto do caso, uma régua leva em um clique a pessoa, tarefas, prazos, cobranças, pasta, recados, análise e decisões; da tarefa, do prazo e da cobrança volta-se ao caso e à pessoa; botão "Copiar ONDE ESTAMOS" no caso e em Parados no seu nome. Muda para todos (Cobranças só para quem pode; Decisões só você); nada grava. Print: `p66-1-caso-ligacoes.jpg` e `p66-4-tarefa-ligada.jpg`.
- **67 · Modelos em tudo.** Em Tarefas, uma janela só com Modelo (uma tarefa pronta), Sequência (várias em ordem, com dono e prazo) e Recorrente; as 8 sequências da esteira aparecem como sugestões e só entram quando alguém clica Adicionar. Muda para quem cria tarefas; grava só quando a pessoa usa. Print: `p67-1-modelos-abas.jpg` e `p67-2-sequencias-sugeridas.jpg`.

Os prints estão em `C:\Users\gabri\mapa-estudo\prints\`. A cópia de estudo de cada ramo abre em `http://localhost:5505/?como=Gabriel` depois de `git checkout <ramo>` e `bash C:/Users/gabri/mapa-estudo/atualizar.sh`.

## (c) Decisões que esperam por você

1. **Agrupamento do menu**, item por item: [MENU-AGRUPAMENTO-PROPOSTA.md](MENU-AGRUPAMENTO-PROPOSTA.md). Nada some; só muda de grupo. Até você aprovar, o Pacote 64 mantém os grupos de hoje.
2. **As 8 sequências de tarefas e as 4 perguntas** (donos padrão Alan ou Evaldo; audiência contar para a frente ou para trás; régua de 30 dias validar com o Evaldo; manter ou trocar o modelo antigo): [SEQUENCIAS-PROPOSTA.md](SEQUENCIAS-PROPOSTA.md).
3. **A fila do que trazer do Juridiq**, com "já tem?" e tamanho de cada item: [JURIDIQ-O-QUE-TRAZER.md](JURIDIQ-O-QUE-TRAZER.md). Só para ordenar as próximas rodadas; nada foi construído.
4. Pequena: onde fica o "já li" do O que mudou. Está em `prefs[pessoa].novidades`, dentro do que já existe (sem seção nova). Se preferir uma seção própria, diga.

## (d) Ordem recomendada para publicar 64 a 67, e o risco de cada um

1. **66 · Caso ligado** primeiro. Risco baixo: só leitura e navegação; se algo falhar, falha um botão da régua, o resto do caso continua. Desfazer em 1 passo.
2. **65 · O que mudou** em seguida. Risco baixo: grava só `prefs[pessoa].novidades` quando alguém clica Li; a faixa pode incomodar no começo, mas fecha com um ×. Antes de publicar, eu acrescento as novidades 63 a 67 na lista.
3. **67 · Modelos** depois. Risco baixo a médio: troca a janela dos botões Modelos e Recorrentes; nada entra nos dados sem clique. Publicar só depois de você aprovar o conteúdo das sequências, senão as sugestões aparecem sem valer.
4. **64 · Esqueleto e lateral** por último. Risco médio: é o que mais muda de cara para todo mundo (lateral, barra de cima, três telas); o Ordenar e o Filtrar são novos para a equipe. Vale avisar antes e, se preferir, publicar numa manhã em que você possa ver a reação. Também é o que mais depende da lista do menu aprovada (não precisa esperar por ela, mas fica mais redondo junto).

Todos têm desfazer em 1 passo (`git revert -m 1 <merge>`), nenhum cria, remove ou renomeia seção de dados, e cada um sobe sozinho, com cópia e contagem antes e depois.
