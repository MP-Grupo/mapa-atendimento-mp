# Ficha 17 · Corrigir os 13 prazos com nome completo gravado (pequena, sem executar)

**Pedida por:** Gabriel (29/11/2026, item 8b). **Situação:** só desenho; nada foi alterado. Faixa amarela (grava dados pelas funções `mapa_*`), um "aprovado" por lote, com cópia automática antes.

## O problema

A regra do escritório é só iniciais ou primeiro nome nos dados de cliente. Em 13 prazos antigos o campo `partes` (e, em alguns, `caso`, texto livre) ficou com o nome completo das partes. Os Pacotes 38 e 40 já escondem isso na tela (cards do Protocolo e linhas de Prazos mostram só iniciais), mas o dado gravado continua inteiro.

## O que a correção faz

1. Lista, só leitura, os prazos com nome completo em `partes` (critério: duas ou mais palavras com inicial maiúscula de cada lado do "×"), com o id e o texto atual, para o Gabriel conferir e aprovar a lista.
2. Simulação: para cada um, mostra "antes → depois" com o texto reduzido a iniciais (a mesma regra de `p40Partes`, que já roda na tela), sem gravar.
3. Com "aprovado": grava pelo `mapa_ajustar` num lote só (`lote: "prazos-iniciais-<data>"`), guardando o valor anterior no próprio lote para desfazer; contagem de `prazos` igual antes e depois (88 hoje).

## O que não muda

- Nenhum prazo é apagado, movido ou tem data alterada; só o texto de `partes` (e `caso` quando for texto livre com nome).
- O número do processo e o `casoId` ficam como estão; a ligação com o caso continua.
- Não mexe em `pessoas` nem em `casos`.

## Desfazer

O lote guarda `antes` por prazo; um `mapa_ajustar` inverso devolve os 13 textos.
