# Ficha 04 (reescrita) · Esteira de entrada: pasta padrão, documentos e recados no caso

**Data:** 28/11/2026 · **Pedida por:** Gabriel (Envio B, item 6-B) · **Tipo:** ficha de construção, modo teste, só depois do ok. Nada implementado. Substitui a Ficha 04 anterior (visual Folha e Hoje, já publicada como Pacote 31) no que toca à esteira de entrada; o número foi mantido a pedido.

## 1. O que existe e é reaproveitado

| Já existe | Onde | Situação |
|---|---|---|
| Link da subpasta do caso | `casos[].pastaUrl` | 50 de 58 preenchidos (carga de 24/11) |
| Link da pasta do cliente | `pessoas[].pastas` [{id, url, tipo, nome}] | campo pronto, 0 de 304 preenchidos |
| Esteira de Atendimento com roteiro por etapa | Hoje da Ellen (Pacote 32), colunas do funil | em uso |
| Lista de documentos por área | Trilha (`S.trilha`), POPs de atendimento | só texto |
| Checklist no caso | `casos[].chk` e `docsLista` | existe, pouco usado |
| Mensagens prontas | Biblioteca (`S.biblioteca.mensagens`), `msgCopy` | em uso |
| Recados | post-its (`S.postits`) com destinatário; andamentos do caso (`registros`) | post-its não ficam no caso |
| Tarefas ligadas ao caso | `tarefas[].caso` | em uso |

## 2. O que a ficha acrescenta (tudo aditivo)

1. **Pasta padrão no Google Drive** (caso novo; Dropbox vira arquivo): `<Cliente>/00 Índice · 01 WhatsApp e áudios · 02 E-mails e anexos · 03 Processo eproc · 04 Documentos pessoais · 05 Peças · 06 Resultados da IA`. Botão "Criar pasta padrão" na ficha da pessoa e no caso: por enquanto só copia os nomes das pastas e abre o Drive (criar pasta pelo Mapa exige integração; fica para o Agente de Atendimento). A Ellen cola o link.
2. **Links nos dois lugares:** pasta do cliente em `pessoas[].pastas`; subpasta do caso em `casos[].pastaUrl`. O caso herda a pasta do cliente quando não tem a própria. Botão "Abrir pasta" no cartão do caso e na linha da esteira.
3. **Checklist de documentos por área:** lista padrão por área (Família, Trabalhista, Previdenciário, Cível, Empresarial, Cobrança, Criminal), guardada em `S.docsPadrao` (seção nova, editável pelo master em Ajustes). Ao criar o caso, o checklist entra em `casos[].docsLista` com `{nome, ok, pedidoEm, recebidoEm}`.
4. **Cobrança de documentos em D+3, D+5 e D+10:** a partir de `pedidoEm`, a Hoje da Ellen mostra "documentos a cobrar hoje" com a mensagem pronta (da Biblioteca, com nome do cliente e lista do que falta) e o botão "Copiar". Marcar "cobrei" grava `cobradoEm[]`. Depois de D+10 sem resposta, tarefa para o Gabriel decidir.
5. **Recados no caso:** o post-it ganha o campo opcional `caso`; a tela do caso mostra os recados dele; "Novo recado" de dentro do caso já vem ligado. Nada sai dos post-its de hoje.
6. **Status do processo ao cliente:** botão "Texto de status" no caso monta o texto (etapa, último andamento visível para o cliente, próximo passo) para a Ellen copiar. Nunca envia.

## 3. O que NÃO pode mudar

Nenhuma seção removida ou renomeada; `S.docsPadrao` é a única seção nova e nasce vazia até o master preencher. Post-its, pastas e checklist continuam no formato atual, só com campos a mais. Permissões iguais.

## 4. Quem é afetado

Ellen (Hoje dela ganha o bloco de documentos a cobrar e os botões de pasta), Gabriel (tarefas de D+10), Alan e Evaldo (botão "Abrir pasta" no caso). Aviso de 1 linha depois de publicar.

## 5. Como saber que ficou certo

- [ ] Pessoa e caso com link de pasta; "Abrir pasta" abre o Drive.
- [ ] Caso novo em Família recebe o checklist da área; marcar recebido some da cobrança.
- [ ] Documento pedido há 3 dias aparece na Hoje da Ellen com a mensagem pronta; "cobrei" registra a data.
- [ ] Recado criado dentro do caso aparece no caso e na tela de Recados.
- [ ] Contagem igual à base (seção nova vazia explicada).

## 6. Dependências

Ficha S2 antes (responsável jurídico por caso) para o "Texto de status" saber quem assina. Migração das pastas antigas: nunca em lote; a Ellen ajusta ao abrir cada caso.
