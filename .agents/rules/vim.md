---
description: Regras de engenharia, portabilidade Vimscript, paridade raw TTY e validação headless para o Vim.
globs: "**/*"
always_on: true
---

# Vim — Regras de Engenharia

Diretrizes de desenvolvimento para a configuração clássica do Vim (`${HOME}/.vim`).

## Invariantes de Vimscript

1. **Portabilidade:** a configuração deve funcionar em versões modernas do Vim em Linux, FreeBSD, OpenBSD, NetBSD, illumos, macOS e Windows.
2. **Defensividade de plugins:** comandos e atalhos ligados a plugins (`NERDTreeToggle`, `Files`, `Rg`) devem degradar silenciosamente quando o plugin estiver ausente.
3. **Paridade raw TTY (16 cores):** preserve `t_ve`, `t_vi` e `t_VS` sanitizados (sem `\e[?0c`) e paleta restrita de 16 cores no Linux VT.
4. **Comentários em 3 camadas:** topo com 64 `-` (`" ----...`), seções com 32 `=` (`" ====...`) e subseções com 32 `-` (`" ----...`). Não inclua comentários de ruído inline.
5. **Atalhos padrão:** não sobrescreva atalhos essenciais do Vim sem justificativa ergonômica explícita.
6. **Validação:** antes de concluir, execute `make test`, `./vim.sh test` (ou `vim -u vimrc -es -c "quit"`) e `git diff --check`.
