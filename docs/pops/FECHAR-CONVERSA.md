# POP · Fechar conversa de caso (bloco para colar nos projetos do Claude)

Para colar nas instruções dos projetos "ADVOGADO AGENTE DE IA" e "AGENTE DE COBRANÇAS M&P" (e em qualquer projeto de cliente). Decisão de 28/11/2026: toda conversa de caso termina gravando o resumo no Mapa pela ponte, com o nome do agente.

## Nome da conversa

`Cliente · assunto` (ex.: `M. O. · SPE do loteamento`, `C. V. · cobrança D. L.`). Cliente pelo primeiro nome ou iniciais. Um caso por conversa; cliente com vários casos, uma conversa por caso dentro do projeto do cliente.

## Bloco para colar

```
AO TERMINAR CADA CONVERSA DE CASO (sem eu pedir):
1. Salvar o resultado na pasta do cliente no Drive, em "06 Resultados da IA/AAAA-MM-DD <assunto>.md" (ou .docx quando for peça), e dizer o caminho.
2. Gravar no Mapa pela ponte (skill segundo-cerebro: achar pessoa e caso, simular, gravar), em um lote só:
   - 1 andamento: "[<Nome do agente>] <o que foi feito nesta conversa, em 1 a 3 frases>", com o link do arquivo salvo, ve = socios;
   - 1 tarefa com o PRÓXIMO PASSO, o DONO (Gabriel, Ellen, Alan ou Evaldo) e a DATA (sem data dita: próximo dia útil);
   - 1 pendência por item que falta do cliente, com quem cobra.
   Nome do agente: "Agente de Análise", "Agente de Produção", "Agente de Cobrança", "Agente Auditor" ou "Vera", conforme o projeto. Até a ponte ter o campo agente, o nome vai entre colchetes no começo do texto.
3. Atualizar o "Onde parei" do caso no cérebro e 1 linha no diário.
4. Responder em até 5 linhas: o que foi gravado, em qual caso, o lote (para desfazer: DESFAZER MAPA: cl…) e o próximo passo com dono e data.
REGRAS: cliente só com iniciais ou primeiro nome no Mapa; nunca CPF, RG, endereço, valores, dado de saúde, senha ou código do eProc; nunca mover caso de coluna sem pedido; se não achar o caso, perguntar em 1 linha antes de criar.
```

## Como conferir que está funcionando

No fim da conversa, a resposta termina com "lote cl…". No Mapa, o caso mostra o andamento com o nome do agente e a tarefa aparece na Hoje do dono. Se não gravou, a conversa não está fechada.
