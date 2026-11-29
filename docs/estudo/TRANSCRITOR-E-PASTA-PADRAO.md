# Transcritor M&P e pasta padrão do cliente (proposta, 28/11/2026)

Só leitura e proposta. Nada foi alterado no Transcritor nem nas pastas.

## A. Transcritor M&P · onde está e como funciona hoje

**Onde está o código:** `C:\Users\gabri\transcritor-whatsapp\` (fora do repositório do Mapa). Arquivos principais: `caixinha.py`, `vigia.py`, `painel-audios.py`, `transcrever.py`, `transcrever-agora.py`, `escolher-audios.py`, `nuvem.py`, `config.ini`, pasta `modelos\` (modelo local de transcrição), `TRANSCRICOES_AUTOMATICAS\` (log `caixinha.txt`), `vigia.log`, os `.bat` de iniciar, instalar e ligar no início do Windows, e o menu do clique direito. Guia de uso: `Dropbox\5 - PASTA CLIENTES ASSESSORIA\GUIA RAPIDO - TRANSCRITOR DE AUDIO.txt` (15/10/2026).

**No banco:** a função `transcritor_registrar(token, cliente, texto, para, tipo)` recebe o texto transcrito, acha a pessoa pelo nome, grava o texto como andamento no caso mais recente dela (autor "Transcritor (Gabriel)") e cria um Pedido para a Ellen (ou quem for indicado). O token fica na tabela `transcritor_config`. Pode ser chamada com a chave anon, mas exige o token.

**Como funciona hoje (4 modos):**

1. **Caixinha:** quando um áudio é baixado em Transferências, abre uma janelinha com Copiar, Guardar no cliente, Descartar.
2. **Modo automático (`vigia.py`):** todo áudio novo nas pastas de clientes do Dropbox é transcrito (menos os de até 10 segundos), sem repetir, e o texto vai para `<Cliente>\CONVERSA_TRANSCRITA.txt`.
3. **Painel:** cartões com player e filtros para ouvir e copiar.
4. **Histórico completo:** o `.zip` exportado do WhatsApp vai para "WhatsApp 1 - ENTRADA", roda "WhatsApp 2 - TRANSCREVER" e sai a conversa transcrita mais um `INVENTARIO.csv`.

Tudo roda local (o áudio não sai do computador). O que falta para o "rode a pasta": o resultado fica num arquivo único por cliente, não ao lado de cada áudio, e o modo zip trabalha numa pasta de entrada separada, não na pasta do cliente.

## A. Proposta: "modo pasta"

- **Comando:** clique direito na pasta do cliente › "Transcrever esta pasta" (mesmo menu de contexto que já existe), ou `transcrever-pasta.py "<caminho>"`.
- **O que faz:** percorre a pasta e as subpastas (`01 WhatsApp e áudios`, `02 E-mails e anexos`); para cada `.ogg`, `.opus`, `.mp3`, `.m4a` (e `.wav`, `.aac`) cria um `.txt` com o mesmo nome ao lado (`PTT-20261124-WA0012.opus` → `PTT-20261124-WA0012.txt`); pula os que já têm `.txt` mais novo que o áudio; mantém o `CONVERSA_TRANSCRITA.txt` do cliente como índice (data, hora, arquivo, primeiras linhas), para a análise ler tudo numa passada.
- **Zip do WhatsApp:** se achar um `.zip` exportado dentro de `01`, descompacta ali mesmo numa subpasta com a data e transcreve.
- **Ao terminar:** mostra "N áudios transcritos, M já estavam prontos, K falharam" e, se o Gabriel quiser, chama `transcritor_registrar` uma vez com o resumo (não um pedido por áudio).
- **Limites:** mesmo modelo local; áudios de até 10 segundos continuam pulados por padrão (opção para incluir); nada vai para a internet.
- **O que não muda:** caixinha, modo automático e painel continuam iguais.

## B. Pasta padrão do cliente

**Hoje:** a convenção escrita no cofre é `01_Cadastro · 02_Contrato · 03_Documentos_cliente · 04_Processo · 05_Financeiro`; há uma variante de 14 subpastas e vários clientes com só `00_Atendimentos` e arquivos soltos. As raízes do Dropbox são por fase (`1 - PARA ANALISE`, `1.1 - VIABILIDADE`, `2 -  EM ANDAMENTO`, `2.1 - VALIDAR E PROTOCOLAR`, `3 - PROTOCOLADO`, `5 - PASTA CLIENTES ASSESSORIA`, `9 - COBRANÇAS`). Decisão de 28/11 no cofre: caso novo vai no Google Drive e o Dropbox vira arquivo. No Mapa, 50 dos 58 casos têm link de pasta (`casos[].pastaUrl`); nenhuma pessoa tem pasta no cadastro (`pessoas[].pastas`, 0 de 304).

**Proposta (uma pasta por cliente, um caso por subpasta quando houver mais de um):**

```
<Cliente>/
  00 Índice do cliente.md          (gerado: casos, links do Mapa, onde parei)
  01 WhatsApp e áudios/            (zip exportado + áudios + .txt ao lado + CONVERSA_TRANSCRITA.txt)
  02 E-mails e anexos/
  03 Processo eproc/               (exportação do processo, uma subpasta por processo)
  04 Documentos pessoais/          (procuração, documentos, comprovantes)
  05 Peças/                        (minutas e peças protocoladas)
  06 Resultados da IA/             (dossiê, auditoria, relatórios; nunca enviar ao cliente sem revisar)
```

- **Onde fica:** na raiz por fase que o escritório já usa, ou no Drive conforme a decisão de 28/11. A estrutura é a mesma nos dois.
- **Ligação com o Mapa:** o link da pasta do cliente vai em `pessoas[].pastas` (campo já existe) e o link da subpasta do caso em `casos[].pastaUrl` (já preenchido em 50 casos). A Ellen · Atendimento cria a pasta no cadastro e grava os dois links. O botão "Chamar" dos agentes manda esses links no pedido.
- **Nada em Transferências:** o Transcritor passa a apontar a caixinha "Guardar no cliente" para `01` e o zip para `01` também; os anexos de e-mail vão para `02` pela rotina.
- **Migração:** não mover pasta antiga em lote. Ao abrir um caso, a Ellen ajusta aquele cliente e confere o link no Mapa.
