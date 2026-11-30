# Ficha 29 · Pacote 71 · Esqueleto único nas 16 telas restantes (30/11/2026, publicada às 17h40)

**Pedida por:** Gabriel (30/11, manhã): "algumas páginas da Ellen não entraram no novo formato, tanto visual como de organização e padronização; vamos fazer a revisão em todas as páginas". Revisão em `docs/estudo/REVISAO-TELAS-30-11.md`.

**Situação:** ramo `pacote-71-telas-restantes` (sai do `main` `f18360d`, já com os Pacotes 63 a 70), só `index.html`. Testado na cópia de estudo sem banco como Ellen (Folha e Vidro), Gabriel, Alan e Evaldo, sem erro no console e `__bootErr` vazio. **Publicada no `main` em 30/11/2026, 17h40** (merge `f89b52b`), com o "Aprovado, publica o 71" do Gabriel. Rito: cópia nova do banco pela impressão digital (`Dropbox/backup/Mapa/2026-11-30-1735.json`, rev 1042, md5 do documento igual ao do banco), `preparar.sh`, teste dos quatro no arquivo unido (sem erro, `__bootErr` vazio), `confirmar.sh`, site servindo o bloco; contagem depois: 51 seções, casos 65, pessoas 308, prazos 89, cobranças 81, tarefas 234 (+2 da equipe trabalhando), log 1000 (o Mapa apara em 1000 ao gravar). Nada caiu. Desfazer: `git revert -m 1 f89b52b`.

## O que faz

1. **Mesmo esqueleto do Pacote 64** (caminho › título › busca, Filtrar e Ordenar › visão › botão principal à direita) em 16 telas que tinham ficado com cabeçalho próprio: Meu dia (como era), Semana, Documentos, Roteiros, Fluxos, ficha da pessoa, Painel e dados, Importar dados, Aparência, as 5 "Em breve", WhatsApp 9955, Painel de gestão, Central de controle e Meu financeiro. Caminhos novos: "Dia a dia › Meu dia (como era)", "Dia a dia › Semana", "Casos e prazos › Documentos", "Manuais e método › Roteiros", "Manuais e método › Fluxos", "Pessoas › Pessoa", "Só sócios › Painel de gestão / Central de controle / Meu financeiro", "Ajustes › Painel e dados / Importar dados / Aparência", "Em breve › nome".
2. **Barra no padrão:** os chips de fluxo (Roteiros, Fluxos), as abas (Painel e dados, Central de controle, ficha da pessoa) e os filtros soltos (Documentos: pessoa e tipo viram "Filtrar") entram na barra; a visão Lista / Mapa / Desenho dos Fluxos fica à direita da barra, como nas outras telas.
3. **Título igual ao nome do menu** em três telas: "Post-its" → "Recados (post-its)", "Clientes" → "Roteiros", "Gestão" → "Painel e dados". Só o título da tela; nenhum nome de dado ou função muda. **A aba Dados e arquivo continua lá.**
4. **Meu dia e Painel de gestão:** a saudação ("Boa tarde, Gabriel") vira o título; o botão principal (Novo atendimento / Novo cliente) vai para a ponta direita; os post-its colados na página e o aviso "pedidos em aberto" ficam **abaixo** do cabeçalho, não acima. No Meu dia da Ellen (que esconde o resto da tela antiga), o cabeçalho novo é liberado pela mesma regra que liberava o antigo.
5. **Ficha da pessoa:** avatar menor ao lado do nome, etiquetas (papel, física/jurídica) na mesma linha, botões + Tarefa / + Compromisso / + Caso / + Post-it / Editar à direita, abas na barra. O caminho é "Pessoas › Pessoa" (sem repetir o nome).
6. **Menu da Ellen sem tela vazia:** "WhatsApp 9955" e "Aparência" saem da lateral dela (abriam só "Esta tela é só do Gabriel"). Alan, Evaldo e Gabriel continuam vendo os mesmos itens de antes.
7. **Técnica:** igual à do 64. A tela continua montando o HTML de sempre; antes do arrumador do 64 rodar, este bloco deixa o cabeçalho no formato que ele espera (cria o `.phead` onde não existia, tira o caminho antigo, chama de `.tb` a barra de chips, abas ou filtros). Nenhuma função de tela foi reescrita.

## O que grava

Nada. Nenhuma seção criada, removida ou renomeada; nenhuma permissão mexida; `areaAcesso` intacto (o menu da Ellen muda só na lista de botões, não na permissão).

## Testes feitos (cópia de estudo, 30/11, manhã)

- Ellen, Folha: Meu dia, Semana, Documentos, Roteiros, Fluxos (Lista e Mapa), Recados, Painel e dados › Biblioteca, ficha da pessoa (Visão geral e Casos): cabeçalho no padrão em todas; menu sem WhatsApp 9955 e Aparência.
- Ellen, Vidro (como a equipe está hoje): Meu dia, Fluxos, Documentos: mesmo cabeçalho, sobre a barra antiga.
- Gabriel, Folha: Meu dia (post-its abaixo do cabeçalho), Painel de gestão (aviso de pedidos abaixo), Central de controle, Aparência (Descartar / Voltar ao padrão / Aplicar para todos à direita), WhatsApp 9955, Importar dados, Em breve › Prazos DJEN, Semana (Planejar esta semana à direita), Meu financeiro (na cópia sem banco mostra "sem_config", esperado).
- Alan e Evaldo: entram sem erro; Meu dia e Painel de gestão no padrão.
- Prints: `C:\Users\gabri\mapa-estudo\prints\p71-1-ellen-meu-dia.jpg` … `p71-17-alan-meu-dia.jpg` (17 prints).

## Travou / fora do escopo

- O **agrupamento do menu** (34 telas → 10) continua esperando aprovação item por item; o 71 não muda grupo nem nome de item do menu.
- **Nome completo de cliente** no título da ficha da pessoa, em Pessoas e em Tarefas › Por cliente: regra é inicial ou primeiro nome; ficha própria (P), já anotada.
- A **gaveta dos Fluxos** e os painéis Pedidos / Chat / Sala não são telas; ficaram como estavam.
- **Aparência › Folha › Aplicar para todos** continua sendo um clique do Gabriel: sem ele a equipe vê este cabeçalho sobre a barra antiga (Vidro).

## Publicação

Só com "aprovado, publica": cópia nova do banco (a rev mudou para 1024 hoje cedo; pedir ao Gabriel a cópia pelo Painel e dados › Dados › Baixar cópia, ou gerar pela impressão digital), `preparar.sh pacote-71-telas-restantes`, teste dos quatro, `confirmar.sh "Pacote 71" "<mensagem>"`, contagem igual depois. Desfazer: `git revert -m 1 <merge>`.
