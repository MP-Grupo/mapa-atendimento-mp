# Ficha 18 · Renomear a coluna "5. Fechamento" (pequena, sem executar)

**Pedida por:** Gabriel (29/11/2026, item 8b). **Situação:** só desenho; nada foi alterado. Faixa amarela (grava no documento: `funil[].nome`), um "aprovado".

## Por quê

Desde o Pacote 43 o "Fechou / Não fechou" do Gabriel acontece dentro da coluna "4. Retorno". A coluna "5. Fechamento" passou a ser a etapa em que a Ellen prepara contrato, procuração e boleto e o caso é passado ao jurídico (Pacote 41, pacote de 9 itens). O nome "Fechamento" confunde: o fechamento já aconteceu.

## Opções de nome (o Gabriel escolhe)

1. **5. Contrato e passagem** (sugerida: diz o que acontece ali).
2. 5. Contratação.
3. 5. Preparar e passar ao jurídico.

## Como se faz (quando aprovado)

1. Na tela: Atendimentos e casos › Colunas › editar o nome da linha 5 (o Mapa guarda pelo `id` da coluna, então os casos não se movem). Ou pelo `mapa_ajustar` em `funil`, mudando só `nome` da coluna `n8ll3si`.
2. Conferir os textos que citam "Fechamento" pelo nome e não pelo `id`: o botão da etapa 5 no caso (Pacote 41 usa `esK("FECH")`, pelo código da coluna, não pelo nome: não quebra), a mensagem "Passagem ao jurídico" (Pacote 50), a tela Como trabalhamos (Pacote 45, etapa 5 "Retorno e fechamento": texto fixo, ajustar junto) e o `docs/ESTEIRA-COMPLETA.md`.
3. Contagem igual antes e depois (`funil` = 14).

## Desfazer

Trocar o nome de volta pela mesma tela ou pelo `mapa_ajustar`; nenhum caso muda de coluna.
