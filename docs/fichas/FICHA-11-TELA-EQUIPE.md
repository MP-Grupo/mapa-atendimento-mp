# Ficha 11 · Tela Equipe: o escritório virtual com as pessoas e os 10 agentes (para a rodada seguinte)

**Data:** 28/11/2026 (noite) · **Pedida por:** Gabriel (rodada longa, item 5) · **Tipo:** ficha de construção, pronta para o "aprovado"; nada implementado. É a ficha 6 da `ORDEM-DAS-FICHAS.md`. Base: `docs/agentes/README.md` (10 agentes por função), `docs/pops/AGENTES-DO-ESCRITORIO.md`, `docs/pops/PESSOAS-E-FUNCOES.md` e o desenho `docs/desenhos/pessoas-funcoes.html`.

## 1. O que a tela mostra

Uma tela **Equipe** no menu (grupo Equipe), para todos verem quem faz o quê e quem está esperando o quê.

| Parte | O quê |
|---|---|
| Cartões das pessoas | um cartão por pessoa (Gabriel, Alan, Evaldo, Ellen), cada um na **cor da pessoa**: função em uma linha, tarefas abertas e atrasadas, casos em que é responsável, prazos da semana, recados sem resposta. Botões: "+ Recado", "Ver tarefas", "Abrir a Hoje dela" (só para o master, pelo Ver como). |
| Agentes em roxo | embaixo das pessoas, os **10 agentes por função** (Vera, Análise, Auditor, Negócios, Atendimento, Contratos e Financeiro, Prazos, Produção, Cobrança, Manual), em roxo para ficar claro que não são gente. Cada cartão: o que faz em uma frase, quem aprova, status (pronto nas skills, pela metade, não existe), pendentes (resultados esperando alguém) e o botão **Chamar**. |
| Botão Chamar | fase 1: monta o pedido pronto (nome do agente, caso ou cliente escolhido, o que se quer) e **copia para a área de transferência, abrindo o Claude** do Gabriel; a pessoa cola e manda. Nada roda pelo Mapa ainda. Fase 2 (ficha 9 da ordem, Edge Function): o mesmo botão chama o agente de verdade. |
| Pendentes | lista do que está esperando alguém: decisões D# do fechamento (Pacote 36), documentos a cobrar (Pacote 37), prazos sem baixa, resultados de agente a validar (quando existirem). |

Permissão: cada pessoa vê os agentes que pode chamar (tabela "Quem vê e chama o quê" do `README.md` dos agentes); o Gabriel vê os 10, liga e desliga cada um e vê o histórico por agente (quando a ficha "registro por agente" entrar).

## 2. O que muda nos dados (tudo aditivo)

- **Seção nova `S.agentes`** (a única), com um item por agente: `id`, `nome` (editável), `funcao`, `aprova`, `onde` (`mapa` ou `claude`), `skill`, `status`, `gatilho`, `ligado`. Nasce com os 10 do `README.md` na primeira abertura pelo master; editável em Sistema › Ajustes › Agentes. Contagem passa de 51 para 52 seções, explicado na ficha.
- **Tabela única de cores `corPessoa`** no `index.html` e no `sala.html`, para a mesma pessoa ter a mesma cor no Mapa inteiro e na agenda da sala (hoje cada tela escolhe a sua).
- Nada removido ou renomeado. Tarefas, casos, prazos e recados continuam onde estão; a tela só lê.

## 3. Dependências e o que já está pronto

- S2 (responsável jurídico por caso) **já publicada** no Pacote 35: os cartões sabem de quem é cada caso.
- Pacote 36 (decisões D#) e Pacote 37 (documentos a cobrar) alimentam o bloco Pendentes.
- Para o botão Chamar funcionar de verdade (fase 2): ficha "registro por agente" (campos `agente`, `objeto`, `pedido_por` no `mapa_aplicar`) e o piloto via API (Edge Function com teto, chave em Secrets).

## 4. Como saber que ficou certo

- [ ] A tela abre para os quatro papéis e cada um vê só os agentes que pode chamar.
- [ ] Cores iguais no Mapa e no `sala.html`.
- [ ] "Chamar" copia um pedido completo e abre o Claude; nada é gravado.
- [ ] `S.agentes` com 10 itens; as outras 51 seções iguais antes e depois.
- [ ] Prefs de cada pessoa continuam funcionando.

## 5. Tamanho e rito

Grande (tela nova + seção nova + tabela de cores em dois arquivos). Ramo de teste, cópia de estudo, prints por papel (Gabriel, Alan, Ellen, Evaldo), cópia e contagem, "aprovado, publica", aviso de 1 linha. Desfazer: reverter o commit de merge.
