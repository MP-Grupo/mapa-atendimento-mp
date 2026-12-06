# Ficha 41 · Mesa da Ellen: o setor de atendimento no Mapa (06/12/2026)

**Origem:** Ficha 37 do cofre (`0 - CEREBRO/04 - PROJETOS/FICHA-37-MESA-DA-ELLEN.md`). No repositório o número 37 já era do Pacote O (Tarefas), por isso aqui ela é a **Ficha 41**.
**Pedida por:** Gabriel, 06/12/2026 ("gostei, siga"; "execute a Ficha 37 … Ela reaproveita os ramos 87 a 93"). Régua: "As duas" (vale agora para as cobranças do Grupo na Mesa; honorários do Financeiro ficam para ficha própria, porque mexe em permissões).
**Situação:** em teste no ramo `pacote-37-mesa-ellen` (do `main` + ramos 87, 88, 90, 91 e 93 + bloco novo "Pacote Mesa"). **Nada publicado. Nada gravado no banco.**

## O que muda

| Parte | O quê |
|---|---|
| Mesa da Ellen | No alto do Hoje da Ellen (aba Durante o dia): faixa das **8 estações** com a contagem (Entrada, Triagem, Documentos, Proposta, Fechamento, Passagem, Cobrança, Pós-venda). Cobrança fica vermelha com atraso; Passagem com confirmação vencida; Pós-venda quando há URGENTE. |
| Hoje faço | Uma lista só, nesta ordem: **URGENTE → relatório de sexta → cobrança → documentos → novos do 9955 → encerramentos**. Cada item tem **Copiar** com o modelo pronto e o botão de "feito" (Enviei, Marcar enviado, Cobrei hoje). Grupos com mais de 4 itens ficam numa linha que abre. |
| Passagem ao jurídico (87) | Painel com os **9 itens**: contrato, procuração, entrada no Asaas, documentos básicos, documentos do tipo de caso, resumo em 5 linhas, prazo "a conferir no eproc", outras partes e conflito, pasta no Drive. Contrato, procuração, Asaas e documentos básicos o Mapa confere sozinho quando já estão marcados. O botão **Passar ao jurídico** só libera com 9 de 9; antes disso, "Faltam n: pedir liberação ao Gabriel". Depois: quem recebe confirma em 1 dia útil e a Ellen cria o grupo pelo M&P Atendimento. |
| Relatório de sexta (88) | Toda sexta, a partir de **11/12/2026**, entram os casos ativos do jurídico sem relatório desde a última sexta, com "Copiar sem novidade" e "Copiar andou" (mensagem curta, sem informação sensível). Caso marcado **URGENTE** (caixinha nova no caso) entra no mesmo dia em que o processo andar. Na Hoje do Gabriel, Alan e Evaldo: os URGENTES dos casos deles e a sexta numa linha que abre ("a Ellen envia"). |
| Encerramento (90) | Depois dos 5 itens da lista de encerramento, a pergunta **"O resultado foi bom para o cliente?"**. Sim: tarefa de encerramento **com** avaliação no Google e indicação. Não: tarefa de encerramento sem avaliação. Nos dois: tarefa do contato de **6 meses** ("como você está?"). A tarefa automática antiga ("Pedir indicação, avaliação ou feedback") deixou de nascer sozinha. |
| Régua de cobrança (91) | Nomes da régua nas cobranças do Grupo: D0 primeiro contato (atendimento), D+3 e D+7 Ellen, D+15 Ellen liga (sem acordo, passa ao Gabriel), D+30 Gabriel decide (acordo ou notificação extrajudicial). |
| Central (93) | Aba Ellen na Central, como no ramo 93. |

## Campos novos (dentro de objetos que já existem; nenhuma seção nova; nada apagado)

- `casos[].urgente` (sim/não).
- `casos[].passagem.itens`: os itens da passagem marcados à mão.
- `casos[].encerramento.bom`: a resposta "resultado bom".
- O relatório de sexta reaproveita `casos[].statusEm` (do Pacote 88); `casos[].sextaEm` não foi preciso.

## Modelos de mensagem

Os textos aprovados em 06/12 (boas-vindas, sexta sem novidade, sexta andou, URGENTE, encerramento, avaliação, 6 meses) estão **dentro do código** como padrão. Gravar em `msgModelos` / Biblioteca só com "aprovado" do Gabriel.

## Resultado do teste (06/12, cópia de estudo sem banco, data da sexta adiantada só na cópia)

- Ellen: faixa com as 8 contagens; URGENTE, Sexta (57), Cobrança D+3, 3 Documentos, 1 Novo do 9955 e Encerramentos (5) na ordem certa.
- Enviei no URGENTE tirou o item; Marcar enviado no D+3 fez a cobrança andar para D+7.
- Marcar um caso URGENTE e registrar um andamento: o caso entrou na Mesa como URGENTE.
- Passagem: marcar os 5 que faltavam liberou "Passar ao jurídico (9 de 9)"; passou ao Alan (recado e tarefa) e o caso foi para "Aguardando confirmação".
- Encerramento: 4 itens marcados → pergunta "resultado bom?" → Sim → 2 tarefas (encerramento com avaliação; contato de 6 meses) e os 3 botões de Copiar.
- Gabriel, Ellen, Alan e Evaldo: Hoje, Tarefas, Casos, Pessoas, Cobranças e Prazos abrem sem erro. A Mesa só aparece para a Ellen.
- Celular (375 px): faixa em 4 colunas, sem rolagem para o lado.

Prints: `mapa-estudo/prints/mesa-1-ellen-pc.jpg`, `mesa-2-ellen-celular.jpg`, `mesa-3-gabriel-resumo-sexta.jpg`.

## Para o Gabriel conferir

1. **Primeira sexta (11/12): cerca de 57 clientes** no relatório da Ellen, porque todo caso ativo do jurídico entra. Nas sextas seguintes, só os que ainda não receberam.
2. Asaas D-3, D0 e D+1 e "multa 2% + juros 1% a.m." valem para honorários (Financeiro). As cobranças do Grupo na Mesa usam a régua a partir do primeiro contato do atendimento. Honorários: ficha própria (permissões do Financeiro).
3. A Hoje do Evaldo (Pacote E) tem outra régua "a validar" (aviso no D+30, sobe no dia 45). Precisa decidir qual vale.

## Desfazer

`git revert -m 1 <merge>` no `main`.
