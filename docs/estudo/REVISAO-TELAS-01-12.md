# Revisão das telas · 01/12/2026, tarde (só leitura)

Pedido do Gabriel: ver todas as telas de todos os usuários e apontar quais ainda estão no padrão antigo; nada muda no Mapa à tarde porque a equipe está usando. Ao final, o que aproveitar do site do Cumpra-se.

**Como foi feito:** cópia de estudo sem banco (`C:\Users\gabri\mapa-estudo\site`, `index.html` do `main` publicado até o Pacote 80, dados da cópia `Dropbox/backup/Mapa/2026-11-30-1942.json`), entrando como Gabriel, Ellen, Alan e Evaldo. Nenhum erro de JavaScript em nenhum dos quatro (`__bootErr` vazio). Prints de 68 telas em `C:\Users\gabri\mapa-estudo\prints\rev0112-*.jpg` (`g` = Gabriel, `e` = Ellen, `a` = Alan, `v` = Evaldo). Banco lido só para conferir a aparência: rev 1078, 51 seções, nada gravado.

## Resposta curta

1. **Todo mundo já vê a Folha clara.** O banco ainda guarda `aparencia.ling = vidro` (ninguém clicou em Aplicar para todos), mas o Pacote 73 passa por cima e abre a Folha para todos; ninguém escolheu o Vidro pessoal. O item "Aplicar para todos" deixou de ser urgente.
2. **O cabeçalho está igual em todas as telas** (Pacotes 64 e 71). O que ficou no padrão antigo é o **miolo** de 14 telas: cores fortes (texto vermelho, chips coloridos, chips pretos, títulos de coluna laranja), cartões e abas do desenho antigo, e duas faixas que aparecem em cima de quase tudo ("1 post-it novo" e "Novidade").
3. **Três coisas de pessoa, não de visual:** a Hoje do Evaldo é a mesa do Alan (Jurídico), não a dele; "Atendimentos e casos" no menu do Evaldo abre uma tela vazia; e a faixa rosa "Protocolo pendente" do Alan cobre todas as telas dele.
4. **Um erro de layout:** na Semana, as colunas da "Agenda da semana" quebram palavra por palavra (vi em 800 e em 1440 px).

## Tela por tela (como o Gabriel vê; as outras pessoas veem o mesmo miolo)

Legenda: ✔ Folha completa · ◐ cabeçalho novo, miolo antigo · ✘ antigo · — não conferido na cópia sem banco.

| Grupo | Tela | Padrão | O que ainda é antigo | Print |
|---|---|---|---|---|
| Dia a dia | Hoje (Visual C) | ✔ | Nada. Faixa "Novidade" em cima. | g01 |
| | Agenda | ◐ | Título "Calendário" (menu diz Agenda); legenda com 8 cores; selects soltos; pontos vermelhos nos dias. | g02 / e09 |
| | Semana | ◐ | Colunas da agenda quebram uma palavra por linha (erro de layout). Cartão "Antes de começar" ok. | g03 |
| | Anotar (janelinha) | ✘ | Janela amarela de post-it, fora da Folha (na cópia sem banco fica em "Carregando…"). | g38 |
| | Tarefas | ◐ | Títulos de coluna laranja/marrom, datas e "Vencida há N dias" em vermelho, nº de ordem azul, chip "Atrasadas" vermelho; 2ª linha de botões quebra. | g04 / e04 |
| | WhatsApp 9955 | ✔ | Só o aviso tracejado amarelo. | g05 |
| | Meu dia (como era) | ✘ | Post-its azul/amarelo, borda vermelha "novo para você", textos vermelhos. É o legado, de propósito. | g18 / e10 / v05 |
| Casos e prazos | Atendimentos e casos / Jurídico | ◐ | Abas (Atendimento · Jurídico · MP Grupo) em caixa cinza antiga; chips coloridos nos cartões (Urgente vermelho, data verde, "sem contrato" laranja). | g06 / e05 / a04 |
| | Prazos | ◐ | Duas barras de botões; "Protocolo · confirmação de hoje" em texto vermelho; cartões com borda vermelha e "vencido há 1 dia" vermelho; abas Protocolo/Prazos antigas. | g07 / e06 / a03 |
| | Cobranças | ✔ | "17" em vermelho. Nomes de empresa completos são dado, não visual. | g08 / e08 / v02 |
| | Pessoas | ✔ | Nome completo é dado (ficha própria já anotada). | g09 |
| | Documentos | ✔ | | g10 |
| | Processos administrativos | ✔ | | g11 |
| Equipe | Equipe (escritório virtual) | ◐ | Cartão de cada pessoa com cor própria (verde, roxo, laranja, vermelho) e "N atrasadas" em vermelho, visível para todos (a Ellen vê os atrasos do Gabriel e do Alan). | g12 / e07 |
| | Recados | ✔ | | g13 |
| | Lembretes | ◐ | Cartões antigos; lembrete atrasado em frase inteira vermelha. | g14 |
| | Pedidos · Chat (painéis) | ✔ | | g34 / g35 |
| | Bloco rápido | ✔ | "Excluir" em vermelho. | g15 |
| | Sala de reunião | — | Sem banco abre vazia (esperado). Conferir no site. | g36 |
| Só sócios | Central de controle | ◐ | Tabela com números vermelhos por pessoa (vencidos, atrasadas) e bolinha colorida por pessoa. | g16 |
| | Gestão (Painel de gestão) | ◐ | Miolo todo antigo: Protocolo em vermelho, Caixa rápida antiga, repete o Meu dia. É o painel principal de Alan e Evaldo. | g17 / a05 / v04 |
| | Meu financeiro | — | Sem banco mostra "sem_config" (esperado). | g19 |
| | Perfis da equipe (janela) | ✔ | | g37 |
| Manuais e método | Como trabalhamos | ✔ | | g20 |
| | Autonomia da Ellen | ✔ | Bordas verde/laranja/vermelha nas 3 colunas (aceitável, é semântico). | g21 |
| | Fluxos | ◐ | Chip preto do fluxo ativo; badges verde/azul nos passos; "Mais ▾". | g22 |
| | Roteiros | ◐ | Chip preto; colunas cinza antigas. | g23 |
| | Ideias | ◐ | Chip preto "Todas"; botão "Adicionar" roxo-cinza; colunas cinza; chip azul. | g24 |
| | Biblioteca · Manual (POP) · Trilha | ◐ | São abas do Painel e dados; formulários antigos, caixa amarela no Manual. Legível. | g31 / g32 / g33 |
| | O que mudou | ✔ | | g25 |
| Ajustes | Aparência | ◐ | Tela de escolha, miniaturas; aceitável. | g26 |
| | Documentos por área | ✔ | | g27 |
| | Painel e dados | ◐ | Chip preto "Contato"; números verde/vermelho. **Aba Dados e arquivo continua lá.** | g28 |
| | Importar dados | ✔ | | g29 |
| | Em breve (5) | ✔ | | g30 |
| Janelas | Caso · Tarefa · Prazo · + Criar · Ficha da pessoa | ✔ | Pacote 68 pegou todas. | g40 / g45 / g46 / g39 / g47 |
| Tema escuro | Hoje · Tarefas · Prazos · Meu dia | ✔ | Grafite, sem preto puro; os mesmos vermelhos do claro. | g41 a g44 |

**Em cima de quase todas as telas:** a faixa branca "1 post-it novo para você · Ver" (antiga) e a faixa verde-clara "Novidade" (Pacote 65). Juntas comem 1/4 da tela antes do título.

## Por pessoa

| Pessoa | Hoje | Menu | O que chamou atenção |
|---|---|---|---|
| Gabriel (master) | Visual C ✔ | 49 itens, 6 grupos | Tudo acima. |
| Ellen (equipe) | Blocos do dia ✔ (Começar · Durante · Encerrar) | Sem "Só sócios", sem WhatsApp 9955 e Aparência; tem "Meu dia (como era)", Cobranças e "Guia da rotina" | Vê os atrasos de todos em Equipe (tom delicado). Tarefas, Casos, Prazos iguais aos do Gabriel. |
| Alan (sócio) | "Sua mesa" ✔ (protocolo da semana + esteira do Jurídico) | Igual ao Gabriel menos Central de controle, Perfis, Importar e Em breve | **Faixa rosa "Protocolo pendente" (P1 a P10) aparece acima de todas as telas**, não só da Hoje. Painel de gestão antigo é o painel dele. |
| Evaldo (sócio) | **"Sua mesa" igual à do Alan**: esteira do Jurídico, "Roteiro desta etapa … Alan" | Igual ao do Alan, sem o item Jurídico | **"Atendimentos e casos" abre vazia** (só o botão Ordenar): ele não tem acesso à área `casos` (`areaAcesso` padrão), o item Jurídico some mas este fica. A mesa dele deveria ser cobranças e negócios do Grupo. |

Permissões conferidas no banco (só leitura): `areaAcesso` só tem marcações para o Alan (tudo `true`); Ellen e Evaldo seguem o padrão do código. `cobAcesso` só tem Alan. Nada a mudar hoje.

## O que faz uma tela parecer "antiga" (para o próximo pacote saber o que procurar)

1. Texto em vermelho (datas vencidas, "Sem confirmação", nomes de prazos, "N atrasadas"). Na Folha aprovada o vermelho é só um ponto pequeno.
2. Chips coloridos (Urgente vermelho, data verde, "sem contrato" laranja, nº azul) e chips pretos para o filtro ativo (Fluxos, Roteiros, Ideias, Painel e dados).
3. Títulos de coluna coloridos (Tarefas: PENDENTE laranja, EM ANDAMENTO marrom).
4. Cores por pessoa (Equipe, Central): o padrão é inicial cinza neutra.
5. Abas e barras do desenho antigo (caixa cinza em Casos; Protocolo/Prazos; 2ª linha de botões em Tarefas e Prazos).
6. Faixas em cima da tela (post-it novo, Novidade, Protocolo pendente do Alan).

## Proposta de pacotes (nada feito; cada um com ficha, ramo e "aprovado, publica")

| # | Pacote | Tamanho | Telas |
|---|---|---|---|
| A | **Paleta calma no miolo**: vermelho vira ponto + texto normal; chips coloridos viram cinza; chip preto vira petróleo claro; títulos de coluna sem cor. Só CSS. | P | Tarefas, Prazos, Casos, Lembretes, Fluxos, Roteiros, Ideias, Painel e dados, Bloco |
| B | **Agenda e Semana**: título "Agenda"; legenda cinza; selects dentro de Filtrar; corrigir a quebra das colunas da Semana. | P | Agenda, Semana |
| C | **Pessoas em cinza, atrasos sem vermelho**; em Equipe e Central os atrasos dos outros só para sócios (regra do tom delicado). | P | Equipe, Central de controle |
| D | **Faixas**: uma só faixa discreta no topo (post-it novo + novidade), que some depois do "li"; a do Alan ("Protocolo pendente") só na Hoje e em Prazos, em cartão neutro. | P | todas |
| E | **Evaldo**: Hoje própria (cobranças do Grupo, negócios, protocolo que ele conduz); item "Atendimentos e casos" some do menu de quem não tem acesso (ou a tela explica e oferece Jurídico/Cobranças). | M | Hoje, menu |
| F | **Painel de gestão**: decidir com o Gabriel se vira Folha ou se Alan e Evaldo passam a abrir a Hoje deles e a Central (não remover sem aprovação; Fluxos e Painel e dados ficam). | M | Painel de gestão |
| G | **Anotar (janelinha)** no visual Folha (papel claro, mesma letra). | P | Anotar |
| — | Meu dia (como era) fica como legado até o Gabriel decidir. | | |

Ordem sugerida: A → D → B → C → E → G → F. Os pacotes A a D não gravam nada; E e F mexem em menu/Hoje por pessoa (ficha própria).

## O site do Cumpra-se (henriquegarcia.org/cumpra-se-lp/b)

O que é: um pacote `/cumpra-se` para o Claude Code que, numa entrevista de 25 perguntas, monta "o escritório" dentro do Claude (pastas por cliente, regras, modelos). Depois cada pedido é uma frase: proposta, contrato, resumo do caso, peça no modelo do escritório, prazos, atualização do cliente. Preço 12x R$ 29,70 (mais a assinatura do Claude); garantia de 7 dias; implementação sob medida por R$ 20 mil. Não mostra integração com eproc/PJe/DJEN: diz que "lê as intimações toda manhã" sem dizer de onde. A prova social é de uma cliente da agência do próprio autor.

**O que vale trazer para o Mapa (quase tudo já está desenhado; é questão de forma):**

1. **"Pronto antes das 8h"**: um resumo único de manhã, com contadores (prazos na agenda, peça rascunhada, clientes a atualizar, proposta pronta) e a pergunta "posso mandar?". Já temos Começar o dia e a Recepção da Vera; o que falta é a versão WhatsApp às 8h com um "pode" de resposta (fase 3, Vera no 5629).
2. **Aviso de prazo em dois momentos: 3 dias e 1 dia útil antes.** A lateral conta "até 3 dias"; falta o aviso D-1 útil ao responsável no WhatsApp (fase 3, agente de prazos).
3. **"Nada sai sem a sua revisão"** como frase visível na tela, perto de cada botão de envio ao cliente. Já é a regra da Autonomia da Ellen; vira texto fixo no Pacote 88 (status ao cliente).
4. **Marca "a conferir"** em tudo que o agente gera (análise, minuta, julgado) e que só a pessoa tira. Hoje o Mapa tem "rascunho, a fechar com o Alan" no roteiro; estender ao bloco Minuta do agente e às Decisões D#.
5. **"Cada correção vira regra salva"**: quando o Gabriel corrige uma mensagem pronta, oferecer "salvar como versão padrão" (o Pacote 78 já guarda 3 versões; falta o botão no momento da correção).
6. **Atualização do cliente na voz do escritório, aprovada antes de enviar**: é o Pacote 88 (em teste). Nada novo, só confirma o caminho.
7. **Pastas padrão por cliente**: já temos (lista de 7 nomes do Pacote 37). Nada a fazer.
8. **Entrevista de configuração (25 perguntas, 25 minutos)**: não serve ao Mapa, mas é um ótimo formato para o **OpMaster** vender o método para outro escritório (questionário que gera o Mapa daquele escritório). Anotar para o produto, fora deste repositório.

**O que não trazer:** depender do Claude Code aberto no PC de cada pessoa (o Mapa roda no navegador e no celular); "time de advogados" que escreve a peça inteira (a regra da casa é MinutaAI + revisão do Alan); promessa de ler intimação sem fonte (nosso caminho é DJEN/eproc, fase 3).

## Pendências desta revisão

- Sala de reunião e Meu financeiro só abrem com banco: conferir no site, como Gabriel, quando a equipe sair.
- Nenhuma tela foi testada no celular (versão para celular continua sem ficha).
- Nada foi alterado em código, banco ou configuração. Este documento e os prints são a única saída.
