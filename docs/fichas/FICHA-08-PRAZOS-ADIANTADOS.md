# Ficha 08 · Prazos adiantados para o Alan (Protocolo da semana completado)

**Data:** 28/11/2026 · **Pedida por:** Gabriel (Envio B, item 6-H) · **Tipo:** ficha pequena, modo teste, só depois do ok. Nada foi alterado no site.

## 0. Como vai funcionar a partir de segunda

1. No Claude do Gabriel, com o eproc logado no navegador, a skill `prazos-mensais-mp` lê os autos inteiros e deixa, por prazo, uma **minuta de validação** na pasta do caso no Drive.
2. A mesma rodada gera o **arquivo da semana** (formato abaixo). O Gabriel importa em Prazos › Protocolo da semana › Importar semana (já existe).
3. O Alan abre a Sala do Alan na segunda: a semana já está lá, cada prazo com "Abrir minuta", "Abrir pasta do prazo", "Abrir no eproc" e o status "minuta pronta, validar". Ele valida, ajusta, marca Peça pronta e Protocola com o nº do evento. O check-in das 10h, 14h e 16h30 continua cobrando.
4. Nenhum agente protocola.

## 1. Formato exato do arquivo que o Mapa importa

O importador (`protLer`) aceita **CSV** (separador `;` ou `,`), **Markdown** com tabela `| … |` ou **JSON** (lista de objetos). Cabeçalhos com acento, maiúscula ou nome curto valem (tabela `PROT_ALIAS`). Campos:

| Cabeçalho (como o Mapa lê) | Aceita também | Obrigatório | O que o Mapa faz |
|---|---|---|---|
| `id` | p, n, ordem, cod | sim | código P1…Pn (número vira "P"+n) |
| `prioridade` | prio | não | URGENTE, ALTA, MÉDIA, BAIXA (padrão média) |
| `vencimento` | venc, data, prazo_final | sim, `DD/MM/AAAA` ou `AAAA-MM-DD` | data fatal; o Mapa calcula os dias úteis restantes sozinho ("vence em N dias", "VENCIDO há Nd") |
| `processo` | numero, n_processo | sim, 20 dígitos com ou sem pontuação | número do processo; "copiar" já existe |
| `juizo` | vara, orgao | não | juízo |
| `autor_exequente` / `reu_executado` | autor, exequente / reu, executado | não | partes; o Mapa encurta para primeiro nome e iniciais (`protNome`) |
| `classe`, `evento`, `prazo` | | não | descrição do prazo (ex.: "Recurso inominado", "ev. 52 intimação", "15 dias") |
| `intimacoes_vincular` | intimacoes | não | quantas intimações vincular ao protocolar |
| `observacao` | obs, alerta | não | texto livre; "corridos", "penal" ou "criminal" marca dias corridos |
| `responsavel` | resp | não | padrão Alan; **para o Evaldo, escrever Evaldo** |
| `status` | situacao | não | hoje: se contém "protocol", já entra como protocolado |
| `pasta` | pasta_drive, link_pasta, drive, pasta_do_prazo | não | botão "Abrir pasta do prazo" |
| `minuta` | link_minuta, minuta_sugerida, sugestao_peca | não | botão "Abrir minuta" |
| `o_que_fazer` | fazer, providencia, sugestao | não | bloco "O que fazer" no card |
| `data_sugerida` | meta, protocolar_ate, adiantar_para | não | meta para protocolar antes do vencimento |

**Modelo CSV (uma linha por prazo):**

```
id;prioridade;vencimento;processo;juizo;autor_exequente;reu_executado;classe;evento;prazo;intimacoes_vincular;observacao;responsavel;status;pasta;minuta;o_que_fazer;data_sugerida
1;ALTA;02/12/2026;5001234-56.2026.8.24.0032;Vara Única de Itaiópolis;A. B.;C. D. Ltda;Procedimento Comum;ev. 52 intimação;15 dias;2;;Alan;minuta pronta, validar;https://drive.google.com/drive/folders/…;https://docs.google.com/document/d/…;impugnar o cálculo e juntar planilha;01/12/2026
```

O que o Gabriel pediu e **já é coberto** sem campo novo: cliente (iniciais) pelas partes; tipo de prazo por classe, evento e prazo; dias úteis restantes calculados pelo Mapa; responsável; link da minuta; link da pasta. Uma seção `## Radar da próxima semana` no .md vira o Radar.

**O que falta no formato (entra nesta ficha, aditivo):**

| Campo novo | Para quê |
|---|---|
| `tipo` (prazo, audiencia, acao, aguardar) | hoje tudo entra como "prazo"; audiência marcada no mesmo arquivo |
| `eproc` (link) | botão "Abrir no eproc" quando a skill já trouxer o link; sem ele, o Mapa monta pelo número |
| `status` = "minuta pronta, validar" | passa a marcar `prot.minutaPronta = true` e mostrar o selo; hoje o valor é ignorado se não contiver "protocol" |
| `caso` (id do caso no Mapa) | liga o prazo ao caso (S2); enquanto não vier, o Mapa tenta casar pelo número do processo dos casos |

## 2. O que já existe e o que falta no Mapa (não recriar)

| Já existe | Onde |
|---|---|
| Importar semana (CSV, MD, JSON), um prazo por semana do próprio vencimento | `protImportarModal`, `protImportar` |
| Quadro Seg a Sex com P1…Pn, prioridade, "VENCIDO há Nd", "VENCE HOJE" | `protView`, `protCard` |
| Card completo com 4 passos: Abrir pasta do prazo + **Abrir minuta** · Peça pronta (nome do arquivo) · Vincular intimações · Protocolar (nº do evento) | `protDetHTML` |
| "Copiar nº" do processo | card e detalhe |
| Check-in do protocolo às 10h, 14h, 16h30 e de hora em hora depois das 17h, "Protocolei / não vou hoje" com motivo | `pc*`, `pcModal` |
| Meta para protocolar antes do vencimento, "adiantado(s)" e "Semana limpa" | barra da semana |
| Sala do Alan: quadro da semana, próximo item, "Abrir e protocolar", Radar | Pacote 33 |
| Editar sugestão (pasta, minuta, o que fazer, meta) à mão | `protSugModal` |

| Falta (só completar) | Onde entra | Como |
|---|---|---|
| Botão **Abrir no eproc** | card da semana e detalhe, ao lado de "Copiar nº"; Sala do Alan na linha do prazo | link montado pelo número, ou `prot.eproc` se vier no arquivo |
| Selo **"minuta pronta, validar"** | card, detalhe e Sala do Alan; some quando marcar Peça pronta | `prot.minutaPronta` (vem do `status` do arquivo ou da presença de `minuta`) |
| Botão **Abrir minuta** no card pequeno e na Sala do Alan | hoje só no detalhe | mesmo link `prot.minuta` |
| Responsável visível quando for Evaldo | card | já grava `resp`; só mostrar |
| Filtro "meus prazos" para Evaldo | `protView` já filtra por `resp` para quem não é master/sócio; conferir com o papel grupo (S3) |

**Link do eproc TJSC:** o eproc redireciona quem não está logado para o SSO do TJSC levando o parâmetro `num_processo_bi`. O formato a testar com o login do Alan, nesta ordem:

1. `https://eproc1g.tjsc.jus.br/eproc/externo_controlador.php?acao=SSO/login&num_processo_bi=<20 dígitos sem pontuação>` (1º grau; `eproc2g` para o 2º grau). É o que o próprio eproc usa ao redirecionar.
2. `https://eproc1g.tjsc.jus.br/eproc/controlador.php?acao=processo_selecionar&num_processo=<20 dígitos>` (padrão do eproc quando já logado).
3. Se nenhum abrir direto, o botão abre `https://eproc1g.tjsc.jus.br/eproc/` e copia o número (como hoje).

Não consegui confirmar de fora: o site barra acesso automatizado e a consulta pública tem desafio anti-robô. O teste tem de ser no navegador do Alan ou do Gabriel logado. Grau (1g ou 2g) vem do número do processo (dígitos "8.24" são TJSC; o grau precisa vir no arquivo ou pela classe recursal).

## 3. Regra

Nada é protocolado por agente ou pela skill. O Alan valida, ajusta e protocola. A skill só prepara.

## 4. Entrada dos prazos sem depender do Gabriel (desenho)

**DJEN (comunica.pje.jus.br):** é público e pesquisa por OAB com UF (ex.: SC053800). Existe um endereço de API usado por ferramentas de terceiros (`comunicaapi.pje.jus.br/api/v1/comunicacao`, com parâmetros de OAB, UF e datas). **Não consegui confirmar daqui**: a chamada automatizada voltou 403 (proibido) e a página não mostra documentação. Precisa de um teste no navegador do Gabriel e, se funcionar, de uma Edge Function com limite (1 consulta por OAB por dia, cedo). Se a API não aceitar, o caminho é o painel do DJEN aberto pela pessoa uma vez por dia e o texto colado em "Colar publicações" (já existe).

Desenho do Agente de Prazos, quando a consulta existir:

1. Todo dia útil às 6h30, consulta o DJEN para as OABs do Gabriel, do Alan e do Evaldo (SC, e outras UFs onde houver processo), janela de 2 dias.
2. Para cada comunicação nova: acha o caso pelo número do processo; sem caso, cria uma tarefa "intimação de processo sem caso no Mapa" para o Gabriel.
3. Cria o prazo **"a conferir"** ligado ao caso, com tipo, data calculada em dias úteis (lista de feriados do TJSC e nacionais), responsável = responsável jurídico do caso, `texto` com a intimação resumida e `eproc` com o link.
4. Põe na Protocolo da semana da data e avisa o responsável na Hoje dele.
5. Guarda o id da comunicação para não repetir.

**Reserva: planilha mensal do eproc.** O Gabriel exporta a lista de processos (CSV) uma vez por mês; o importador atual já lê CSV com cabeçalho `processo` e os demais campos pela tabela de aliases. Basta mapear as colunas da exportação do eproc (número, classe, último evento, data) para `processo`, `classe`, `evento`, `vencimento`. Prazos que já existem são atualizados, não duplicados (casa por processo + data).

## 5. Menos ajustes para o Alan (aprender com cada minuta)

- **Registrar antes × depois:** ao marcar "Peça pronta", o Mapa pede, numa caixa curta, "o que você mudou na minuta?" com 4 opções (nada, forma e texto, tese ou pedido, fatos ou documentos) e um campo livre de motivo. Fica em `prot.ajuste = {tipo, motivo, em, quem}`. Aditivo, sem campo fora do prazo.
- **Comparar os arquivos:** a minuta (`prot.minuta`) e a peça final (`prot.pecaUrl`) já têm link; a skill de prazos, toda sexta, lê os dois de cada prazo da semana e escreve `06 Resultados da IA/AAAA-MM-DD Aprendizado das minutas.md` com as diferenças recorrentes.
- **Fechar o ciclo:** o resumo das diferenças vira "📌 AJUSTE DE PADRÃO" na skill `prazos-mensais-mp` e nos modelos de peça do `kit-pecas`, a cada semana, com o ok do Gabriel.
- **Auditoria antes do Alan:** a skill de prazos roda a auditoria (a mesma da `rode-a-pasta`: contradições, pendências, afirmações sem fonte, prazo "a conferir") antes de salvar a minuta; o relatório fica ao lado da minuta e o selo no Mapa só vira "minuta pronta, validar" se a auditoria passou. Sem passar, o status é "minuta com pendências" e o Alan vê o motivo no "O que fazer".

## 6. O que muda no código (só com o ok, em modo teste)

- `PROT_ALIAS`: aliases `tipo`, `eproc`, `caso`.
- `protImportar`: grava `prot.eproc`, `prot.minutaPronta` (status "minuta pronta" ou minuta presente), `tipo` do prazo, `caso` quando vier.
- `protCard`, `protDetHTML`, Sala do Alan (`hjaProtLinha`): botão "Abrir no eproc", botão "Abrir minuta", selo "minuta pronta, validar".
- Função `protEprocUrl(processo, grau)` com o formato confirmado no teste.
- Nenhuma seção nova; só campos dentro de `prazos[].prot` (aditivo). Contagem igual antes e depois.

**Teste:** cópia de estudo com um CSV de exemplo de 5 linhas; entrar como Alan e como Gabriel. **Publicação:** domingo à noite, com "aprovado, publica". Desfazer: reverter o commit.

## 7. Execução em modo teste (28/11/2026, ramo `pacote-35-prazos`, nada publicado)

Gabriel decidiu em 28/11: Ficha 08 e S2 juntas, no mesmo pacote de domingo. Construído como **Pacote 35 · PRAZOS ADIANTADOS + CASO NO PRAZO**, bloco novo no fim do `index.html` (depois do Pacote 34) mais 3 linhas na ficha do caso (`csModal`). Testado na cópia de estudo, sem banco, com o CSV `semana-teste.csv` (5 prazos fictícios) como Alan e como Gabriel.

**O que entrou (tudo aditivo):**

| Onde | Campo ou botão novo | Como aparece |
|---|---|---|
| Ficha do caso › Editar dados | `processo` (nº), `respJur` (Alan ou Evaldo), `conjunto` (caixa "Em conjunto com o Grupo") | 3 campos novos ao lado de Área; o cartão da esteira ganha as etiquetas "Alan" e "em conjunto" |
| Ficha do caso (rodapé) | seção **Prazos deste caso** | lista os prazos abertos ligados pelo id ou pelo nº do processo, com "abrir" |
| Janela do prazo (Prazos e publicações) | select **Caso no Mapa** (`casoId`) | sugere o caso pelo nº do processo; salva junto com o Salvar da janela |
| Importar semana | aliases `tipo`, `eproc`, `caso`, `grau` | `tipo` audiencia/prazo/acao/aguardar; `status` com "minuta" liga o selo; `caso` por id ou casado pelo processo |
| Card da semana | **abrir no eproc**, selo **minuta pronta, validar**, responsável (quando não é o Alan), linha **Caso: … · abrir** | o selo é link para a minuta e some ao marcar Peça pronta |
| Card completo | **Abrir no eproc** ao lado de Copiar nº, selo no cabeçalho, caso ligado, linha "Minuta: tese ou pedido · motivo · quem · data" | |
| Sala do Alan (Começar o dia › Protocolo de hoje) | selo e link "eproc" na linha do prazo | só nos pendentes do dia |
| Marcar Peça pronta (quando há minuta) | janela "o que você mudou na minuta?" com 4 opções e motivo | grava `prot.ajuste = {tipo, motivo, em, quem}` e o log |

**Link do eproc:** montado só para processos do TJSC (dígitos 8.24), no formato `externo_controlador.php?acao=SSO/login&num_processo_bi=<20 dígitos>`, 1º grau por padrão (`grau` 2 no arquivo muda para `eproc2g`). Se o arquivo trouxer `eproc` com link, usa o link. **Ainda não confirmado com login**: o Alan testa na segunda; se não abrir, o formato muda numa linha (`protEprocUrl`).

**O que não mudou:** nenhuma seção nova no documento; o campo antigo `caso` do prazo (texto) continua igual (o novo é `casoId`); `protLer`, `protValido` e o fluxo de Protocolar são os mesmos. A janela do Mapa (modal) passou a ficar acima do card completo do protocolo (antes ficava escondida pela metade).

## 8. Publicado (28/11/2026, 23h)

Antecipado para sexta à noite com "aprovado, publica" do Gabriel. Cópia das 22:57 em `Dropbox/backup/Mapa/mapa-atendimento-copia-2026-11-29T01h57.json`; contagem das 51 seções igual entre cópia, banco antes (rev 958) e banco depois. Merge `bb04cdd` no `main` (código `bc29d2a`). Desfazer: `git revert -m 1 bb04cdd`. Pendente: o Alan testa o link do eproc na segunda, 01/12.

**Antes de publicar (feito em 28/11):** cópia em `Dropbox/backup/Mapa/`, contagem das 51 seções antes e depois, "aprovado, publica". Aviso para a equipe: "Mapa atualizado: feche e abra o app (ou Ctrl+F5). Novidades em Prazos: botão Abrir no eproc, selo de minuta pronta e caso ligado ao prazo."
