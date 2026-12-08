# Ficha 43 · Painel "resolver" legível e recado no Encaminhar

- **Pedido (Gabriel, 08/12/2026):** (1) ao clicar em "resolver" na Sua fila de hoje, o painel ao lado aparecia apagado; (2) no Começar o dia, o Encaminhar devia ter um campo para dizer o que a pessoa deve fazer.
- **Causa do (1):** o painel é colocado no fim da página, fora da área `.hj` onde ficam as cores do tema; sem elas, usava fundo branco e o texto claro do tema escuro.
- **Feito:**
  1. `<aside class="pJ-lado hj-tok …">`: o painel passa a ter as cores do tema (escuro e claro).
  2. Campo `#cxFwR` "O que a pessoa deve fazer (recado, opcional)" na linha do Encaminhar (`cxLinha`).
  3. `cxFwEnviar`: se houver recado, grava `{t: enc.em, quem, texto: "Recado para <pessoa>: …"}` em `tarefas[].notas` e acrescenta o recado no log.
  4. `cxRecado(t)`: acha a nota com o mesmo horário de `enc.em` e mostra "Recado de <quem>: …" na Caixa rápida e nas listas da Hoje (`hjLinha`, classe `hj-rec`).
- **Dados:** nenhum campo ou seção nova; usa `tarefas[].notas` (aprovado na Rodada F).
- **Limite:** na lista de decisões do fechamento (botão Delegar) o recado é gravado, mas não aparece embaixo da linha.
- **Teste:** cópia de estudo, backup de 06/12, sem banco; temas escuro e claro; prints em `C:\Users\gabri\mapa-estudo\prints\ficha43-*.jpg`.
- **Publicação:** 08/12/2026, 09h20, merge `03d87ed`; cópia antes `2026-12-08-0915.json` (rev 1422, md5 igual ao banco); contagem igual antes e depois.
- **Desfazer:** `git revert -m 1 03d87ed` no `main`.
