# Ficha 24 · Pacote 66 · Cartão do caso com tudo ligado, caminho de volta e Copiar ONDE ESTAMOS (Rodada D, item 3 · 29/11/2026, em teste)

**Pedida por:** Gabriel (Rodada D, item 3): de dentro do caso, chegar em um clique a pessoa, tarefas, prazos, cobranças, pasta, recados, análise do agente e decisões pendentes; da tarefa, do prazo e da cobrança, um clique leva ao caso e à pessoa; só ligações, nenhum dado muda; Financeiro só master; botão "Copiar ONDE ESTAMOS" no cartão do caso e em "Parados no seu nome", copiando `ONDE ESTAMOS [primeiro nome do cliente]` no padrão do DESAFOGA.

**Situação:** ramo `pacote-66-caso-ligado` (sai do `main` `14879cf`), testado na cópia de estudo sem banco como Gabriel, sem erro no console. **Publicada no `main` em 29/11/2026, 19h43** (merge `6304324`), com o "faça a publicação do que você levantou até agora" do Gabriel (que já tinha ido para a estrada; nada mais podia ser aprovado item a item). Rito: banco na rev 990 antes e depois (igual à cópia das 16h44, mesma impressão digital), `preparar.sh`, teste dos quatro no arquivo unido (sem erro), `confirmar.sh` (Pages em 50 s), contagem depois idêntica. Desfazer: `git revert -m 1 6304324`.

## O que faz

1. **Régua de ligações no alto do caso** (logo abaixo do título, em qualquer caso aberto): **Pessoa · primeiro nome** (abre a ficha), **Tarefas (n abertas)** (abre Tarefas › Por cliente, já no quadro desse cliente), **Prazos (n)** (rola até "Prazos deste caso"; sem a seção, abre a tela Prazos), **Cobranças (n)** (só para quem tem acesso a Cobranças: uma cobrança abre direto; várias abrem a tela já filtrada pelo nome), **Pasta** (abre a pasta do cliente em outra aba; se não há, aparece apagado "Sem pasta"), **Recados (n)** (rola até "Recados deste caso"), **Análise do agente** (rola até a análise; apagado quando ainda não há), **Decisões pendentes (n)** (só o Gabriel: vai à Hoje e destaca "Decisões de hoje"). Os números são contagens ao vivo. O que não existe aparece apagado, nunca some.
2. **Como as ligações são achadas** (nenhum dado novo): tarefas pelo campo `caso`; prazos por `casoId`, ou pelo nº do processo igual, ou pelo texto "Caso e ato" igual ao título; cobranças pelo nome do devedor ou do credor igual ao nome da pessoa do caso, ou um nome de duas ou mais palavras contido no outro ("LCF Construtora" dentro de "LCF CONSTRUTORA LTDA"; um primeiro nome sozinho nunca liga, para não apontar a pessoa errada); as cobranças não têm campo de pessoa; recados pelos post-its ligados ao caso ou à pessoa (Pacote 57); decisões pela `caso_id` da tabela de fechamento (Pacote 36).
3. **Caminho de volta:** na janela da **tarefa**, linha "Ligada a: Abrir caso · <título> · Abrir pessoa · <primeiro nome>"; na janela do **prazo** (Prazo / publicação), "Ligado a" quando o prazo tem `casoId`, nº de processo igual ao de um caso ou texto igual ao título; na janela da **cobrança**, "Ligada a: Abrir pessoa" (pessoa com o mesmo nome do devedor ou credor) e "Abrir caso" (até 3 casos ativos dessa pessoa).
4. **Copiar ONDE ESTAMOS:** botão no alto do caso e em **cada linha** de "Parados no seu nome" (ao lado de "copiar só este"). Copia `ONDE ESTAMOS <primeiro nome do cliente>` (primeiro nome da pessoa do caso; se o nome está todo em maiúsculas, vira Maiúscula inicial). Só vai para a área de transferência, como o DESAFOGA; se o navegador bloquear, abre a janelinha "Copie o texto".
5. **Permissões respeitadas:** Cobranças só aparecem para quem passa em `cbPode()`; Decisões só para o master de verdade; Financeiro não entra em lugar nenhum.

## O que grava

Nada. Só leitura, rolagem e navegação. Nenhuma seção criada, removida ou renomeada.

## Testes feitos (cópia de estudo, 29/11, 17h20 a 17h27)

- Gabriel, caso "Trabalhista" (A. H.): régua com Pessoa, Tarefas 1, Prazos 0, Cobranças 0 (apagado), Pasta, Recados 0, Análise (apagado), Decisões 0 (apagado), Copiar ONDE ESTAMOS; o botão copiou "ONDE ESTAMOS Abdelkarim" (janelinha de cópia, porque o navegador de teste bloqueia a área de transferência); "Tarefas" abriu Tarefas › Por cliente no quadro do cliente; a tarefa aberta mostra "Ligada a: Abrir caso · Trabalhista · Abrir pessoa · Abdelkarim".
- Hoje › Durante o dia › Parados no seu nome: 9 linhas, cada uma com "ONDE ESTAMOS" ao lado de "copiar só este".
- Cobrança aberta: a linha "Ligada a: Abrir pessoa · LCF" apareceu só na cobrança cujo devedor tem ficha com o mesmo nome (1 na base de hoje); nas demais não aparece nada, de propósito. Siglas até 4 letras ficam como estão no ONDE ESTAMOS (ajuste de 17h45).
- Prints: `C:\Users\gabri\mapa-estudo\prints\p66-1-caso-ligacoes.jpg`, `p66-2-onde-estamos.jpg`, `p66-3-tarefas-do-cliente.jpg`, `p66-4-tarefa-ligada.jpg`, `p66-5-cobranca-ligada.jpg` (LCF, única com nome igual na base).

## Travou / fora do escopo

- Nenhum prazo da base tem `casoId` hoje e poucos têm nº de processo igual ao do caso: o "Ligado a" do prazo aparece em poucos até a equipe preencher "Caso no Mapa" no prazo (Pacote 35) ou o nº do processo no caso.
- Cobranças ligam por nome igual (ou nome composto contido); "Tomelin" sozinho não acha "Frigorífico Tomelin Ltda", e um primeiro nome ("Felipe") nunca liga, para não apontar a pessoa errada. Se o Gabriel quiser ligação certa, o caminho é um campo "pessoa" na cobrança (mudança de dado, ficha própria).
- A tela Tarefas › Por cliente mostra o nome completo do cliente no cabeçalho, como já fazia antes deste pacote (regra de iniciais ainda não aplicada nessa tela; fica para a faxina de nomes).

## Publicação

Só com "aprovado, publica": cópia nova do banco, `preparar.sh pacote-66-caso-ligado`, teste dos quatro, `confirmar.sh "Pacote 66" "<mensagem>"`, contagem igual depois (o pacote não grava nada). Desfazer: `git revert -m 1 <merge>`.
