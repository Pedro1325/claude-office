# Continuar em casa

Cópia de https://github.com/W17ant/Claude-Office (licença MIT) com ajustes locais.

## Mudanças feitas

- `src/main.tsx` e `src/styles/office.css`: a tela ocupa a janela inteira.
- `scripts/install-tool-hooks.mjs`: no Windows usa `/` no caminho e `python`.

## Instalar em outro computador (Windows)

1. Ter Node 22+, Git Bash e Python 3.
2. Se `python3 --version` falhar no Git Bash, criar no PATH um script `python3` com `exec python "$@"`.
3. No Git Bash: `npm install`, depois `bash hooks/install-hooks.sh`.
   - Se `echo $HOME` não for a sua pasta de usuário, definir antes
     `CLAUDE_CONFIG_DIR` e `AGENT_OFFICE_HOME`.
4. `npm run build`, `npm run server`, e em outro terminal `npm run open`.
5. Opcional: `node scripts/install-tool-hooks.mjs --tool antigravity` (ou `opencode`).

## Falta fazer

- Um personagem para requisitos, designer, backend, frontend e qa (principal: Tech Lead; chefe: eu).
- Regras de "perguntas aos agentes" no `CLAUDE.md` do projeto de trabalho, sem apagar nada.
  Pergunta não autoriza alterar código.
- Teste com dois subagentes e uma pergunta para o qa.
- Investigar: 218 testes falhando (causa não verificada) e acentos quebrados no chat.
- Testar o OpenCode.
