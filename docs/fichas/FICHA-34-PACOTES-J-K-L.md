# Ficha 34 · Pacotes J, K e L · a Hoje que ajuda a cumprir o dia, "Já foi protocolado" e três consertos (01/12/2026)

**Pedida por:** Gabriel, 01/12/2026 à tarde, depois de conferir a Rodada F. Ordem: J → K → L.
Mesmo ramo de teste da Rodada F (`pacote-rodada-f-telas`), um commit por pacote, prints de antes e depois,
teste como Gabriel, Ellen, Alan e Evaldo, nenhuma seção criada ou removida, contagem igual, **sem publicar**.

**Situação (01/12, 17h50):** os três pacotes estão **prontos e testados**, nada publicado.
Página de conferência A a L no ar em `http://localhost:5505/conferencia/` (e também em `http://localhost:5507/conferencia/`).

## Os pacotes

| # | O quê | Onde | Grava? |
|---|---|---|---|
| J | Hoje › Durante o dia do Gabriel: os quadros "O que precisa de você hoje" e "Decisões de hoje" viram **uma fila só** (prazo fatal → decisão → tarefa vencida → caso parado). Clicar abre um **painel ao lado**: o que é, desde quando, pasta, cartão do caso, eproc, a análise ou a minuta e as opções da decisão, com Decidir, Delegar, Nova data, Feito, Editar e + Nota. Resolvido um, o próximo abre sozinho, com "N de M resolvidos hoje". Sim/Não só em pergunta de sim ou não; "validar a minuta" ou "dar o parecer" abrem a minuta/análise. Decisão com data vencida mostra "venceu, ainda vale?" com Encerrar ou Nova data, **sem apagar nada**. A Agenda do dia só mostra o que tem horário e não repete prazo. Os quadros antigos continuam inteiros em "Ver as listas completas". | bloco novo no fim do `index.html`, por cima do Pacote 60 (visual da Hoje), 36/53 (decisões), 55 (parados), 61 (recepção) | Sim, pelos caminhos que já existem: decisão no fechamento (`fechamento_itens`), tarefa (`tarefas[]`), prazo (`prazos[]`), andamento do caso (`casos[].registros`) |
| K | Prazos › Protocolo da semana: botão **"Já foi protocolado"** só para sócios, com data (hoje por padrão), evento ou nº do protocolo e observação (os dois últimos opcionais). O cartão fica verde com "Protocolado · confirmado por Fulano em DD/MM", sai da faixa vermelha e do "Cobrar Alan no WhatsApp" e conta no "X de 16". Caixinha em cada cartão e "Marcar selecionados como protocolados". "Desfazer confirmação" no cartão verde. A Ellen não vê o botão; o Alan continua com o Protocolar dele. | `protCard`, `protView`, `protDetHTML` (Pacotes 21/24) | Sim, o mesmo registro do "Protocolei": `prazos[].done`, `doneBy`, `prot.protEm`, `prot.protEv`, mais o histórico do caso e o log |
| L | 1. Semana para quem não é master: continua só para leitura, com um aviso de que o plano é do Gabriel; **sem plano, o item some do menu dessa pessoa** (volta sozinho quando o plano existir). 2. Tela de entrada (login, primeiro acesso, esqueci a senha) na **Folha clara**; fechada a tela, a aparência de sempre volta. 3. Celular: a barra de cima quebra em duas linhas e as abas rolam de lado (não ficam cortadas), a janela do caso cabe na tela e os textos longos da Hoje param de passar da borda. | `p28SemanaLeitura`, `viewSemana`, `#nav-semana`, `authBox`/`authClose`, CSS de celular | Não |

## Campos novos (nenhuma seção nova)

- **Pacote K:** três campos dentro de `prazos[].prot`, objeto que já existe — `confPor` (quem confirmou), `confEm` (quando) e `confObs` (a observação, só quando preenchida). Prazos antigos sem esses campos continuam iguais.
- **Pacote J:** nenhum campo novo. Usa `tarefas[].notas` (aprovado na Rodada F) e grava decisão, tarefa, prazo e andamento pelos caminhos de sempre.
- **"Encerrar" uma decisão vencida** grava `status = "decidido"` na tabela `fechamento_itens`, com a observação "venceu e não vale mais: encerrada por Gabriel". Usa um status que o banco já aceita; nada é apagado.
- **Pacote L:** nenhum campo novo, nada gravado.

## Teste

Cópia de estudo sem banco (`http://localhost:5505/?como=Gabriel|Ellen|Alan|Evaldo`), com o backup de 30/11 19:42.
Sem erro de JavaScript em nenhum dos quatro, antes e depois do merge de ensaio.

- **J:** fila com 12 itens para o Gabriel (prazo fatal, 7 decisões, tarefas vencidas, casos parados). Painel abre, "Feito" marca a tarefa, o contador vai a 1 e o próximo abre sozinho. "Venceu, ainda vale?" conferido com a decisão D6 (fatal 30/11) e a D11 (de 26/11). Agenda do dia passou de 14 linhas (com prazos repetidos) para 3 (só com horário).
- **K:** "0 de 16 protocolados" → confirmar um vira "1 de 16" com "Protocolado · confirmado por Gabriel em 01/12 · evento 64"; desfazer volta a 0; lote de 3 vira "3 de 16" e os "vence hoje ou atrasado" caem de 10 para 7. A Ellen não vê nenhum botão nem caixinha; o Alan vê os 16 "Protocolar" dele mais os 16 "Já foi protocolado".
- **L:** a 375 px a página deixou de ter rolagem para o lado (era 814 px de largura); a janela do caso passou de 650 px para 359 px; o item Semana some do menu da Ellen, do Alan e do Evaldo (não há plano desta semana) e continua para o Gabriel; a tela de entrada abre clara.

## Contagem

`docs/estudo/CONTAGEM-01-12-RODADA-G.md` (leitura do banco **só leitura**, rev 1102):
51 seções no banco e 51 na cópia de 30/11, **nenhuma criada nem removida**, nenhum número caiu.
10 seções mudaram por uso normal da equipe no dia (casos 69→70, tarefas 259→265, pessoas 310→313, post-its 26→38,
documentos 1→6, lembretes 3→4, prazos iguais com aviso novo, log, prefs, atualizadoEm).

## Publicar (só com "aprovado, publica")

1. Gabriel clica em **Painel e dados › Dados › Baixar cópia (.json)** e salva em `C:\Users\gabri\Dropbox\backup\Mapa\` como `2026-12-01-HHmm.json`.
2. Eu confiro a cópia contra o banco: `python -I C:\Users\gabri\mapa-estudo\conferir_copia.py <arquivo>` (compara o md5 de cada seção e o do documento inteiro).
3. `bash C:\Users\gabri\mapa-estudo\preparar.sh pacote-rodada-f-telas` (merge sem commit; **já ensaiado hoje, sem conflito**, 21.375 linhas).
4. Teste dos quatro na cópia de estudo com a versão unida (já feito no ensaio).
5. `bash C:\Users\gabri\mapa-estudo\confirmar.sh "Pacote L" "<mensagem>"` (commit, push e espera o GitHub Pages servir).
6. Contagem de novo e aviso de 1 linha para a equipe (Ctrl+F5 ou fechar e reabrir o app).

## Desfazer em 1 passo

O `main` antes da publicação está em **`fa780e6`**. Depois do merge, para voltar tudo ao que era:

```
cd /c/Users/gabri/GitHub/mapa-atendimento-mp && git revert -m 1 HEAD --no-edit && git push origin main
```

Isso cria um commit novo que desfaz o merge inteiro (A a L) e volta o site ao estado de agora em 1 a 2 minutos.
Os dados da equipe não são tocados: restaurar dados é outra coisa e só com "aprovado" próprio.
