# Ficha 21 · Pacote 63 · Cliente novo do WhatsApp (29/11/2026, publicada às 17h37)

**Pedida por:** Gabriel (Rodada D de 29/11, item 0): "um botão que cria pessoa e caso numa linha só (nome, assunto, dono). É para a Ellen cadastrar no mesmo dia em que o grupo do WhatsApp nasce; caso que fica só no WhatsApp nunca aparece em Parados. Grave pelos caminhos que o Mapa já usa." Pacote separado e pequeno, para publicar sozinho.

**Situação:** construído no ramo `pacote-63-cliente-whatsapp` (sai do `main` `14879cf`, já com o Pacote 62), testado na cópia de estudo sem banco (cópia `2026-11-29-1644.json`, rev 990) como Ellen, Gabriel, Alan e Evaldo, sem erro no console. **Publicado no `main` em 29/11/2026, 17h37** (merge `f4d13b0`), com "Aprovado, publica o 63" do Gabriel. Rito: banco conferido na rev 990 (igual à cópia das 16h44: 51 seções, mesmos números, mesma impressão digital), `preparar.sh`, teste dos quatro no arquivo unido (sem erro; botão na Hoje da Ellen e no + Criar), `confirmar.sh` (Pages serviu em 50 s), site 200 e sem erro no console na tela de entrada, contagem depois idêntica (rev 990, 51 seções, md5 do documento igual). Desfazer: `git revert -m 1 f4d13b0`. Aviso à equipe em `docs/estudo/PARA-O-GABRIEL-30-11.md`.

## O que faz

1. **Um botão, três campos.** "Cliente novo do WhatsApp" abre uma janela com Nome do cliente, Assunto e Dono (Gabriel, Alan, Evaldo ou Ellen; vem marcado quem está logado). Botão "Cadastrar".
2. **Cria a pessoa e o caso de uma vez**, pelos mesmos caminhos das janelas "Adicionar pessoa" e "Novo caso": a pessoa nasce como Cliente, origem "WhatsApp"; o caso nasce na primeira etapa da esteira de Atendimento (**1. Contato**), com o dono escolhido, origem "WhatsApp" e um primeiro andamento: "Cliente novo pelo WhatsApp: grupo criado em DD/MM. Dono: Fulano. Por enquanto a conversa fica só no grupo."
3. **Não duplica pessoa.** Enquanto a Ellen digita o nome, a janela sugere os nomes que já existem; se o nome for igual a uma ficha que existe, o caso entra nela e a janela avisa ("Já existe uma ficha com esse nome…").
4. **Caso só no WhatsApp nunca conta como parado.** O caso nasce com a marca `soWhats` (campo novo dentro do caso, aditivo). Enquanto a marca está ligada: não entra em "Parados no seu nome" (Hoje do Gabriel, Pacote 55 e a lista do visual C), não conta como parado na Hoje da Ellen, na Sala do Alan, na tela Equipe nem no relatório do fim do dia (todos usam o mesmo contador de dias parado, que passa a devolver 0 para esses casos). No cartão da esteira aparece a etiqueta **WhatsApp** no lugar do aviso de atraso.
5. **A marca sai sozinha** quando o caso muda de etapa (arrastar ou "Mover"), ou pelo botão **"Cliente veio para a esteira"**, na faixa no alto do caso ("Só no grupo do WhatsApp desde DD/MM · não conta como parado"). Nos dois casos fica um andamento: "Saiu do só no WhatsApp: …".
6. **Onde o botão aparece:** primeiro item do menu **+ Criar**; ao lado de "+ Novo caso" em **Atendimentos e casos**; atalho "+ Cliente novo do WhatsApp" na Hoje da Ellen (cartão Atendimento) e na Hoje clássica do Gabriel (Atalhos). Quando o "+ Criar" novo do item 1c existir, passa a morar lá.
7. **Travas que já existiam continuam:** nome ou assunto com CPF ou a palavra "senha" não entram ("Parece ter senha ou CPF"). Tudo tem "Desfazer" no aviso de confirmação.

## O que grava

Só pelo `save()` normal: uma pessoa nova em `pessoas` (quando não existe) e um caso novo em `casos` com os campos de sempre mais `canal: "whatsapp"`, `soWhats: true`, `soWhatsEm: "AAAA-MM-DD"` (e `soWhatsFim` quando sai). Linha no `log`. **Nenhuma seção criada, removida ou renomeada.**

## Testes feitos (cópia de estudo, 29/11, 16h55 a 17h00)

- Ellen: atalho na Hoje abre a janela; cadastro "Teste W." / "Teste do Pacote 63 (apagar)" / dona Ellen → aviso "Pessoa e caso criados em Contato", Contato 0 → 1, "parados" continuou 4; em Atendimentos e casos o cartão apareceu em 1. Contato com a etiqueta WhatsApp e sem aviso de atraso; dentro do caso, a faixa e o botão "Cliente veio para a esteira"; ao clicar, a faixa some e entra o andamento "Saiu do só no WhatsApp"; menu + Criar com o item em primeiro.
- Gabriel: Hoje abre com o atalho; "Parados no seu nome" continua (9 casos, nenhum deles do WhatsApp). Alan e Evaldo: abrem sem erro, nada muda para eles além do botão no + Criar e em Atendimentos e casos.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p63-1-janela-ellen.jpg` a `p63-6-menu-criar.jpg`.

## Travou / fora do escopo

- Na cópia de estudo não dá para envelhecer um caso para provar o "não conta como parado" com um caso velho; a regra foi conferida no código (um único contador, `eqParado`, e a lista do Pacote 55). O primeiro caso real do WhatsApp mostra na prática.
- A rotina externa "casos parados" (skill `docs/skills/casos-parados`) lê a cópia dos dados; ganhou uma linha dizendo para pular casos com `soWhats` ligado.
- A janela não pede telefone de propósito (três campos, como pedido); o telefone entra depois pela ficha da pessoa.

## Publicação

Só com "aprovado, publica": cópia nova do banco, `preparar.sh pacote-63-cliente-whatsapp`, teste dos quatro na cópia de estudo, `confirmar.sh "Pacote 63" "<mensagem>"`, contagem depois igual (a publicação em si não grava nada). Desfazer: `git revert -m 1 <merge>`.
