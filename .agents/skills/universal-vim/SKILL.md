---
name: universal-vim
description: >-
    ATIVE ao manter, auditar ou validar o repositório Editor/Vim: editar vimrc,
    gerenciar plugins Vim-Plug (autoload/plug.vim), ajustar cursor PTY/TTY ou
    testar inicialização silenciosa em modo headless e servidores remotos.
---

# Universal Vim — Runbook Operacional

Este guia orienta a manutenção, auditoria e validação da configuração do editor clássico `Vim` moderno.

## Diretrizes e Baseline

1. **Portabilidade UNIX e servidores:** compatível com estações, containers e servidores headless em Linux, FreeBSD, OpenBSD, NetBSD, illumos, macOS e Windows.
2. **Fail-safe startup:** detecção dinâmica de `runtimepath` e Vim-Plug embutido (`autoload/plug.vim`); boot silencioso mesmo offline ou sem plugins instalados.
3. **Estado e clone soberano:** `vimrc` concentra opções, mapeamentos e lista de plugins; clone em `${HOME}/.vim` (com `${HOME}/.vimrc` apontando para `${HOME}/.vim/vimrc`) ou `%USERPROFILE%\vimfiles` no Windows.
4. **Cursor adaptativo (PTY vs. Linux TTY):**
    - **PTY gráfico:** sequências DECSCUSR (`t_SI = \e[5 q`, `t_SR = \e[3 q`, `t_EI = \e[1 q`, `t_te = \e[0 q`) com `PTYCursor` em `ModeChanged` para visual (`\e[1 q`) e linha de comando (`\e[5 q`).
    - **Linux TTY (`$TERM == 'linux'`):** 5 formatos via CSI `\e[?<N>c`: inserção `\e[?2c`, comando `\e[?3c`, substituição/operator `\e[?4c`, visual `\e[?5c` (`s:ApplyRawTTYHighlights()`, `highlight Visual cterm=NONE ctermfg=15 ctermbg=4`, paleta `0..15`) e normal `\e[?6c`.
    - **Sanitização de redraw:** força `t_ve=\e[?25h`, `t_vi=\e[?25l` e `t_VS=\e[?25h` (removendo o reset `\e[?0c` do terminfo `linux`).
    - **Escape e restauração:** `set ttimeout` e `set ttimeoutlen=50`; em `VimLeave`/`VimSuspend`, emite `\e%G\e[?16;238;0c`.

## 1. Validação Headless e Diagnóstico

```sh
make test
./vim.sh test
vim -u vimrc -es -c "quit"
./vim.sh doctor
```

O comando deve retornar código `0` sem warnings nem aguardar input. Dentro do editor, use `:version`.

## 2. Vim-Plug e Sincronização

- **Plugins:** `:PlugInstall`, `:PlugUpdate`, `:PlugClean`, `:PlugStatus`.

```sh
make uped
make install
git clone "https://github.com/GabrielFrigo4/vim.git" "${HOME}/.vim"
ln -sf "${HOME}/.vim/vimrc" "${HOME}/.vimrc"
```

## Links de Referência

- [Vim Official Website](https://www.vim.org/) | [Documentation](https://vimhelp.org/) | [Vim-Plug](https://github.com/junegunn/vim-plug) | [Vimscript](https://vimhelp.org/usr_41.txt.html)
