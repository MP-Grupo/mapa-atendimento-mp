# Hoje nova · base: proposta C (escolha do Gabriel em 29/11/2026)

As 3 propostas estão na cópia de estudo (`C:\Users\gabri\mapa-estudo\site\visuais.js`, montada por `atualizar_visual.sh` sobre main + Pacotes 53 a 59, dados reais só em leitura): `http://localhost:5503/?como=Gabriel&visual=a` (calendário no centro), `&visual=b` (painel de cartões) e `&visual=c` (ousada). Prints em `C:\Users\gabri\mapa-estudo\prints\visual-*.jpg`.

## Decisão

**A proposta C (ousada) é a base:** faixa de abertura com relógio, data, resumo do dia e a primeira decisão; faixa da semana com contagem por dia; cartões em vidro com profundidade, entrada suave e leve movimento; duas colunas principais e uma fileira de apoio. Nada sai da Hoje; só visual e organização; nenhuma seção de dados muda.

## O que entra da A e da B (só o que soma, sem poluir)

- **Da B:** a fileira de **números grandes** (decisões pendentes, análises do agente, prazos da semana, audiências em 14 dias, parados no seu nome, tarefas atrasadas), em versão compacta, logo abaixo da faixa de abertura, e a lista **"O que precisa de você hoje"** no lugar de abrir várias conversas: decisões, tarefas vencidas, parados e audiências, cada uma com a etiqueta do motivo.
- **Da A:** o **calendário do mês** como painel que abre e fecha (fechado por padrão), ao lado da lista "neste dia" da faixa da semana; os chips por tipo (agenda, prazo, audiência, sua tarefa) e a legenda. O calendário fixo no centro, como na A, não entra: na C o centro é das decisões.
- **Não entram:** a coluna de três faixas da A (polui no notebook), a masonry em três colunas da B (os cartões ficam desalinhados) e o cabeçalho duplicado.

## Três correções para a tela nova (registradas em 29/11)

1. **"item/items" em português:** sempre "item" e "itens" (corrigido na faixa da semana da cópia de estudo; conferir em qualquer contagem nova).
2. **A data "desde DD/MM" não pode quebrar de linha:** a data fica num pedaço inquebrável (`white-space: nowrap`) nas linhas das decisões e dos parados.
3. **Título de caso só com inicial ou primeiro nome, nunca sobrenome:** a tela nova passa o título por um redutor de nomes antes de mostrar (primeiro nome ou iniciais, como `p40Partes` faz nos cards do Protocolo), sem mudar o dado gravado.

## Próximo passo (só com ficha e "aprovado")

Pacote próprio "Hoje visual C" em ramo de teste: aplicar na Hoje do Gabriel primeiro, com as três correções; depois, tela por tela (Atendimentos e casos, Tarefas, Cobranças), sempre em teste e com prints, e "Aplicar para todos" só por decisão dele.

## Feito em 29/11 (16h), em teste

Ramo `pacote-60-hoje-visual-c` (commit `3b10324`): a Hoje do Gabriel no visual C com o que entra da A e da B e as três correções. Nada publicado. Cópia de estudo em `http://localhost:5504/?como=Gabriel`; print em `C:/Users/gabri/mapa-estudo/prints/p60-hoje-visual-c.jpg`. Medido: a camada visual custa 2 a 5 ms por montagem; 60 quadros por segundo com e sem movimento. Botões "Visual clássico" e "Menos movimento" desligam só no aparelho.
