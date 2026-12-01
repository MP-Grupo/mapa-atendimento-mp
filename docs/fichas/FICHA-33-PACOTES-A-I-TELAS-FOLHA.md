# Ficha 33 · Pacotes A, D, B, C, E, G, H e I · miolo das telas na Folha + tarefa com Editar e + Nota (01/12/2026, aguardando "equipe saiu, pode começar")

**Pedida por:** Gabriel, 01/12/2026 à tarde, depois de aprovar a revisão `docs/estudo/REVISAO-TELAS-01-12.md`. Ordem dele: A → D → B → C → E → G → H → I. **F (Painel de gestão) não entra.**

**Situação:** só a ficha. Nada começa até o Gabriel escrever "equipe saiu, pode começar". Um único ramo de teste (`pacote-rodada-f-telas`), um commit por pacote, prints de antes e depois de cada um, teste como Gabriel, Ellen, Alan e Evaldo na cópia de estudo sem banco, nenhuma seção criada ou removida, contagem igual antes e depois, **sem publicar**. Pacote que travar: pular, seguir, avisar.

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
