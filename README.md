# Agente impressor único – Postos Pichilau

Um agente por computador, para **todos os apps** (Resgate Banho, Comanda, Troca de Óleo e os próximos).
Fica oculto em `C:\AgentePichilau`, inicia com o Windows e se atualiza sozinho por este repositório (`versao.json`).

## Como os apps usam
- **Porta local** `http://127.0.0.1:17890` (só o próprio computador; só páginas de `apoio-escada.github.io`):
  - `GET /info` → nome, computador, versão, impressoras do Windows e a padrão
  - `POST /imprimir` `{ html | pdf | png (base64), impressora, formato: "80mm" | "A4", alturaMm, titulo, app, copias }`
  - `POST /teste` `{ impressora }` → imprime uma página de teste
  - `POST /renomear` `{ nome }` → troca o nome do agente (no Comanda o nome antigo vira apelido do novo)
- **Banho** (servidor do posto): `POST /ligar {app:"BANHO", url, token}` (o painel/totem faz sozinho). O agente informa as impressoras ao Banho e imprime o que for mandado para ele, na impressora escolhida. Assim o totem de qualquer computador usa as impressoras de todos.
- **Fila do Comanda** (opcional): com `servidor`, `chave` e `posto` no `config.json` (instalador do Comanda), atende também as impressões enviadas pelo servidor do Comanda.

## Instalar
Pelo app: Banho › engrenagem › *Impressão neste computador* › **Baixar instalador do agente**, ou Comanda › Ajustes › Agente impressor › Baixar instalador.
Precisa de Node.js (o instalador instala pelo winget), Edge e SumatraPDF (baixado pelo instalador).

## config.json
`nome`, `porta` (17890), `origens` (opcional), `impressora` (padrão opcional), `servidor`/`chave`/`posto` (Comanda, opcional), `semAtualizacao` (true desliga a atualização automática).

Log: `C:\AgentePichilau\agente.log`.
