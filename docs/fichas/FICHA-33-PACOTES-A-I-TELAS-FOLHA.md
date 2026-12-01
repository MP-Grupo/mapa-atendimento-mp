# Ficha 33 · Pacotes A, D, B, C, E, G, H e I · miolo das telas na Folha + tarefa com Editar e + Nota (01/12/2026, construídos e testados; nada publicado)

**Pedida por:** Gabriel, 01/12/2026 à tarde, depois de aprovar a revisão `docs/estudo/REVISAO-TELAS-01-12.md`. Ordem dele: A → D → B → C → E → G → H → I. **F (Painel de gestão) não entra.**

**Situação (01/12, 15h):** "equipe saiu, pode começar" recebido; os oito pacotes foram construídos e testados na cópia de estudo sem banco como Gabriel, Ellen, Alan e Evaldo (nenhum erro de JavaScript, `__bootErr` vazio). **Nada publicado, nada gravado no banco.** Resultado por pacote na seção "Resultado" no fim desta ficha. Antes disso valia: Um único ramo de teste (`pacote-rodada-f-telas`), um commit por pacote, prints de antes e depois de cada um, teste como Gabriel, Ellen, Alan e Evaldo na cópia de estudo sem banco, nenhuma seção criada ou removida, contagem igual antes e depois, **sem publicar**. Pacote que travar: pular, seguir, avisar.

## Os pacotes, na ordem

| # | O quê | Onde no código (só leitura hoje) | Grava? |
|---|---|---|---|
| A | Paleta calma: texto vermelho, chips coloridos e pretos e títulos laranja viram o padrão da Folha; vermelho só para atraso e prazo de verdade (ponto + texto). | CSS das telas Tarefas, Prazos, Casos, Lembretes, Fluxos, Roteiros, Ideias, Painel e dados, Bloco, Central | Não |
| D | Uma faixa só no topo (junta "post-it novo" e "Novidade"); a faixa "Protocolo pendente" do Alan só na Hoje e em Prazos dele. | `render()` (post-it novo), bloco do Pacote 65 (Novidade), bloco da faixa do Alan (Pacote 50/52) | Não |
| B | Agenda e Semana na Folha; título "Calendário" → "Agenda"; legenda de 8 cores reduzida; colunas da Semana que quebram uma palavra por linha. | `viewCalendario`, `P64_CRUMB`, tela Semana (Pacote 31) | Não |
| C | Equipe e Central: pessoas em cinza neutro; atraso da equipe toda só para sócios; cada pessoa continua vendo os próprios atrasos (a Ellen vê os dela). | bloco Equipe (Pacote 44/48), Central de controle (Pacote 49) | Não |
| E | Hoje do Evaldo mostra a esteira de cobranças do Grupo M&P, não a mesa do Alan; "Atendimentos e casos" some do menu de quem não tem acesso à área (`areaPode("casos")`). **Só esconder o item; `areaAcesso` e permissões intactos.** | Hoje "Sua mesa" (Pacote 33/51), `HJ_MENU` / `hjLadoItens` | Não |
| G | Anotar (janelinha) na Folha, sem perder nada do que grava. | modo `?modo=anotar` | Não (continua gravando o que já gravava) |
| H | Ideias do Cumpra-se: (1) aviso de prazo em dois momentos, 3 dias e 1 dia útil antes, na Hoje e em Prazos do responsável; (2) selo "a conferir" em tudo que o agente gerar, até uma pessoa tirar; (3) frase "Nada sai sem a sua revisão" perto dos botões de enviar ao cliente; (4) nas mensagens prontas, "salvar esta correção como modelo". | `prazos[].avisos` (Pacote 75), Minuta do agente (Pacote 51) e Análise (Pacotes 53/54), botões de WhatsApp (Pacotes 63/78/88), `biblioteca.mensagens[].versoes` (Pacote 78) | Sim, só quando a pessoa clica: `conferido` dentro da análise/minuta já existente; versão nova em `biblioteca.mensagens[].versoes` (campo que já existe) |
| I | Editar e + Nota na tarefa, em todo lugar onde ela aparece (Hoje, recepção da Vera, Tarefas lista e quadro, cartão do caso, ficha da pessoa). Editar: texto, data, responsável, cliente ou caso, com Salvar e Cancelar. + Nota: linha com data e autor, sem apagar o original, e a nota aparece no histórico do caso. Ellen edita e põe nota, não exclui. | `tfModal2` (Editar já existe para texto/datas/responsável/pessoa/caso), `hjLinha`, cartão do caso (Pacote 66), ficha da pessoa, recepção da Vera (Pacote 61) | Sim: ver "Campo novo" abaixo |

## Campo novo (o Gabriel pediu para avisar antes)

A tarefa hoje tem: `txt`, `dataComp`, `data` (fatal), `resp`, `pessoa`, `caso`, `area`, `status`, `prio`, `obs` (texto livre único), `quem`, `t`, `done`, `doneBy`, `doneEm`, `origem`, `lote`, `ve`, `triar`, `edits`, `enc`, `p79Avisado` (259 tarefas na cópia de 30/11).

- **Pacote I (+ Nota) precisa de um campo novo dentro da tarefa: `tarefas[].notas`**, lista de `{t, quem, texto}`. Mesmo caminho dos pacotes anteriores (campo dentro de um objeto que já existe; nenhuma seção nova). A alternativa sem campo novo seria colar a nota no `obs` com data e autor, mas aí o histórico do caso não consegue mostrar cada nota como linha própria. **Recomendo `notas`.**
- **Pacote H (selo "a conferir")** usa `conferido: {quem, em}` dentro da análise e da minuta que o agente já grava no caso (objetos que já existem). Sem campo novo em seção nova.
- Editar (Pacote I) não precisa de campo: é a janela `tfModal2` chamada de mais lugares, com Cancelar.

## Conferências só olhando (sem gravar)

- Sala de reunião e Meu financeiro: só abrem com banco. Caminho: versão de teste com `persist()` e `schedulePush()`/`salvar_estado` desligados, em endereço diferente do site, lendo o banco real; avisar o Gabriel que foi assim.
- Todas as telas no tamanho de celular (375 px), como os quatro.

## Rito

1. "equipe saiu, pode começar" → `git checkout -b pacote-rodada-f-telas` a partir do `main`.
2. Para cada pacote: print de antes (cópia de estudo), bloco em `C:\Users\gabri\mapa-estudo\fontes\pacoteXX.js`, `inserir.py`, `checar_js.py`, `atualizar.sh`, teste dos quatro, print de depois, commit "Pacote X · …".
3. Contagem das 51 seções da cópia antes e depois (o ramo não grava; a contagem é da cópia).
4. Relatório de leigo em até 8 linhas: quais ficaram prontos, quais travaram e por quê. Publicação só com "aprovado, publica".

## Resultado (01/12/2026, 15h20)

Ramo `pacote-rodada-f-telas` (sai do `main` `a963bd0`), só `index.html`, um commit por pacote na ordem A → D → B → C → E → G → H → I (+ três ajustes pequenos no I: varredura da página inteira, coluna própria dos botões na lista, linha de baixo em Tarefas › Por cliente e ✕ de excluir fora para o papel equipe). Blocos-fonte em `C:\Users\gabri\mapa-estudo\fontes\pacoteA.js` … `pacoteI.js`. Prints de antes e depois em `C:\Users\gabri\mapa-estudo\prints\rev0112-pA-*` … `rev0112-pI-*` e `rev0112-cel-*` (celular).

| # | Ficou pronto? | O que entrou | Travou / a conferir no site |
|---|---|---|---|
| A | ✔ | Só CSS na Folha: vermelho vira ponto + tinta normal (datas vencidas, "Vencida há N dias", "Sem confirmação", lembrete atrasado, vencidos da Central); chips de etiqueta sem cor; chip preto do filtro ativo em petróleo claro; títulos de coluna sem cor; números dos passos dos Fluxos em cinza; botão roxo de ideia em petróleo. | Nada. |
| D | ✔ | Uma faixa só ("● N post-its novos · Ver ┃ Novidade: título · Ver em O que mudou · ×"); "Protocolo pendente" do Alan só em Prazos (na Hoje dele a mesa já tem o botão "Protocolei / não vou hoje"), em cartão neutro. | Nada. |
| B | ✔ | Título "Agenda", caminho "Dia a dia › Agenda"; filtros de tipo em cinza com ponto pequeno; legenda lateral com 4 tons + "Outros"; pontos dos dias cinza; Semana: colunas com largura mínima, hora em cima do texto, 2 ou 1 coluna em tela estreita. | Para Ellen, Alan e Evaldo o item Semana abre "A semana ainda não foi planejada" (tela do master; já era assim). |
| C | ✔ | Equipe e Central: iniciais em cinza neutro, bordas coloridas fora, bolinhas cinza; "N atrasadas" dos outros só para master e sócio; "Esperando alguém" filtrado para quem não é sócio. A Ellen vê "41 tarefas · 7 atrasadas" dela e só os números dos outros. | Nada. |
| E | ✔ | Hoje do Evaldo (aba Durante o dia) com 5 blocos: Contatos de hoje (régua C4 com data de início), Vão subir (30 dias ou mais), Acordos e pagamentos a confirmar (parcelas vencidas/hoje e "conferir pagamento"), Prestação de contas do mês por credor (devedores separados, recebido e honorários), Tarefas e prazos do Evaldo (+ cobranças judiciais). Cabeçalho avisa quantas cobranças estão sem responsável. "régua a validar · hoje no Mapa: D0, D+3, D+7, D+15 e D+30; sobe no dia 45" em cada bloco. Começar e Encerrar o dia continuam os da mesa. "Atendimentos e casos" some do menu de quem não tem `areaPode("casos")` (só o item). | Na cópia os blocos 1, 2 e 3 vieram vazios porque nenhuma cobrança está em C4 · Régua com data de início nem tem acordo com parcelas: **conferir no site com dados reais**. Nenhum bloco ficou "em breve". |
| G | ✔ | Anotar na Folha (claro e escuro), só CSS. | Sem banco a janelinha fica em "Carregando…": a janela inteira (lista, chips, triagem) só se confere no site. |
| H | ✔ | (1) Cartão "Avisos de prazo" na Hoje (Gabriel vê todos; Alan e Evaldo os seus) e em Prazos, com Abrir e "Avisar no WhatsApp" (abre o WhatsApp com o texto, sem número; o envio é da pessoa). (2) Selo "a conferir" + botão Conferi na Análise do agente e na Minuta do agente (com link); grava `conferido:{quem,em}` dentro do registro da análise ou de `casos[].minutaAgente`. (3) "Nada sai sem a sua revisão" sob as mensagens prontas do caso e ao lado dos links de WhatsApp. (4) Na prévia da mensagem pronta: campo para ajustar, Copiar o ajustado, WhatsApp com o ajustado, "Salvar esta correção como modelo" (vira versão em `biblioteca.mensagens[].versoes`). | O selo (2) não foi exercitado na cópia: nenhum caso lá tem análise do agente nem link de minuta. Conferir no site. |
| I | ✔ | Botões Editar e + Nota em todo cartão/linha de tarefa (quadro, lista, ficha da pessoa, Hoje, recepção da Vera, cartão do caso, Agenda, Meu dia); janela da tarefa mostra as notas e tem + Nota; nota grava `tarefas[].notas[{t,quem,texto}]` e, se a tarefa tem caso, uma linha no histórico do caso; Ellen sem Excluir. Testado: nota gravada na cópia, apareceu na janela e no histórico do caso. | Nada. |

**Contagem:** a cópia usada (`2026-11-30-1942.json`, md5 `faef5a5d…`) tem 51 seções e não muda (a cópia de estudo não grava). Banco, só leitura, antes de começar: rev 1078; ao terminar: rev 1082 por uso normal da equipe (casos 69 → 70, tarefas 259 → 265, post-its 26 → 33; 51 seções, nada caiu). Nada do ramo grava sozinho.

**Sala de reunião e Meu financeiro (só olhando):** no banco existem `sala_listar_interno`, `sala_listar`, `sala_reservar`, `sala_cancelar`, `sala_editar`, `fin_salvar`, a tabela `financeiro` (1 linha) e 60 reservas na `sala_reservas`. As duas telas só abrem com login; a cópia sem banco não serve. Foi montada a **versão de teste com banco e gravação desligada** em `C:\Users\gabri\mapa-estudo\site-banco\` (persist, schedulePush e pushNow viram vazios; faixa fixa "VERSÃO DE TESTE · NÃO GRAVA"), servida em `http://localhost:5507` (entrada "estudo-banco" no `.claude/launch.json`). Ela abre na tela de login; **falta o Gabriel entrar com a senha dele** para ver Sala e Financeiro (eu não tenho a senha e não devo tê-la). Observação: a tela de entrada ainda é a escura antiga (fora do escopo).

**Celular (375 px, os quatro):** nenhum erro; telas legíveis. Três coisas a arrumar numa ficha de celular: a barra de cima estoura (abas Começar/Durante/Encerrar cortadas à direita); a janela do caso fica mais larga que a tela (corta a direita); textos longos dos blocos da Hoje da Ellen passam da borda. Prints `rev0112-cel-*`.

**Desfazer:** o ramo não toca o `main`. Para descartar um pacote antes de publicar: `git revert <commit do pacote>` no ramo. Publicação só com "aprovado, publica", pela ordem A → I, com cópia nova do banco e contagem.
