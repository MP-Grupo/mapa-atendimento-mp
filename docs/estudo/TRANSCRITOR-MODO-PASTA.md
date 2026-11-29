# Transcritor M&P · modo pasta (item F do Envio B, feito em 28/11/2026)

**Onde está:** fora do repositório, de propósito (é programa do computador do Gabriel, não do Mapa): `C:\Users\gabri\transcritor-whatsapp-modo-pasta\`. A versão em uso (`C:\Users\gabri\transcritor-whatsapp\`) **não foi alterada**: o modo pasta só importa as funções dela (modelo, cache, limpeza de texto) e usa o mesmo `.venv`.

## Arquivos (5)

| Arquivo | O que é |
|---|---|
| `transcrever-pasta.py` | o programa: percorre a pasta e as subpastas, descompacta .zip do WhatsApp, transcreve cada áudio e grava um `.txt` com o mesmo nome ao lado; monta `CONVERSA_TRANSCRITA.txt` na raiz (índice por data); no fim pergunta se registra no Mapa (função `transcritor_registrar`, mesmo token do original) |
| `transcrever-pasta.bat` | atalho que roda o programa com o Python do `.venv` original |
| `instalar-menu-pasta.ps1` | põe "Transcrever esta pasta (Transcritor M&P)" no clique direito das pastas (só no usuário atual, sem administrador) |
| `remover-menu-pasta.ps1` | tira o item do clique direito |
| `LEIA-ME.txt` | como testar em 3 passos e o que fazer se der errado |

## Regras do modo pasta

- Áudios de até 10 segundos são pulados (igual ao automático); `--curtos` inclui.
- Não transcreve de novo o que já tem `.txt` mais novo que o áudio.
- Funciona na pasta do Drive sincronizada no PC e no Dropbox. O áudio não sai do computador.
- O registro no Mapa é opcional e único por rodada: aparece como Pedido para o Gabriel, autor "Transcritor (Gabriel)", só com o nome da pasta e a quantidade.

## Como o Gabriel testa (uma vez)

1. Clique direito em `instalar-menu-pasta.ps1` › Executar com o PowerShell. Se reclamar de permissão:
   `powershell -ExecutionPolicy Bypass -File "C:\Users\gabri\transcritor-whatsapp-modo-pasta\instalar-menu-pasta.ps1"`
2. No Explorador, clique direito numa pasta de cliente › **Transcrever esta pasta (Transcritor M&P)**.
3. Conferir: `.txt` ao lado de cada áudio, `CONVERSA_TRANSCRITA.txt` na raiz, subpasta "… - extraido AAAA-MM-DD" se havia .zip.

Estado: código escrito e compilado; **ainda não rodado com áudio real** (depende do teste do Gabriel). Se der certo, entra na skill `rode-a-pasta` como passo 0 (transcrever antes de ler).
