# 📜 Universal Vim Configuration

> Configuração clássica, resiliente e de alta portabilidade do editor Vim com Vim-Plug e tema CodeDark.

[![Environment](https://img.shields.io/badge/🏛️_Environment-Hub-blue)](https://github.com/GabrielFrigo4/environment)
[![Vim](https://img.shields.io/badge/Vim-8.2%2B-green?logo=vim&logoColor=white)](https://www.vim.org/)
[![Vimscript](https://img.shields.io/badge/Script-Vimscript-blue?logo=vim&logoColor=white)](vimrc)
[![License](https://img.shields.io/badge/License-MIT-green?logo=open-source-initiative&logoColor=white)](LICENSE)
[![Roadmap](https://img.shields.io/badge/🗺️_Roadmap-TODO.md-teal)](TODO.md)
[![Contributing](https://img.shields.io/badge/🤝_Contributing-CONTRIBUTING.md-orange)](CONTRIBUTING.md)

---

## 🧭 Visão Geral

Este repositório contém a configuração oficial do **Vim** de Gabriel Frigo, integrando a **Suíte de Editores** do [Universal Environment](https://github.com/GabrielFrigo4/environment). Projetado com foco em:

- **Onipresença UNIX:** Funciona em qualquer terminal, servidor headless ou estação de trabalho gráfica.
- **Fail-Safe Startup:** Detecção dinâmica de `runtimepath` e inicialização limpa sem warnings caso plugins externos ainda não estejam instalados.
- **Ecossistema Vim-Plug:** Plugins de navegação rápida (FZF, NERDTree, Surround, Visual-Multi).
- **Tema CodeDark:** Visual escuro estilo VS Code com fallback gracioso para o tema padrão.
- **Tipografia Homologada:** Projetado e calibrado para **`JetBrainsMono Nerd Font`** (versão 3.x+), garantindo ícones estáveis no NERDTree, statusline e navegação de tags.
- **Ergonomia de Cursor Multi-Modo:** Adaptação dinâmica de formato em PTYs gráficos e consoles Windows Terminal/ConPTY (DECSCUSR com ciclo de 1200ms em paridade com NeoVim) e nos 5 modos de hardware em consoles Linux TTY (`\e[?2c` a `\e[?6c`) com auto-cura estática no encerramento (`\e%G\e[?16;238;0c`).

---

## 📁 Catálogo da Estrutura

| Arquivo / Diretório                      | Descrição                                                         |
| :--------------------------------------- | :---------------------------------------------------------------- |
| [`TODO.md`](TODO.md)                     | Roadmap estratégico, matriz de status e backlog de evolução       |
| [`CONTRIBUTING.md`](CONTRIBUTING.md)     | Guia de contribuição, configuração de ganchos Git e quality gates |
| [`vim.sh`](vim.sh)                       | Interface unificada de componente (CLI para test, doctor, help)   |
| [`vimrc`](vimrc)                         | Configuração principal do Vim com opções, plugins e atalhos       |
| [`autoload/plug.vim`](autoload/plug.vim) | Gerenciador de plugins Vim-Plug embutido                          |
| [`AGENTS.md`](AGENTS.md)                 | Briefing arquitetural para agentes de inteligência artificial     |
| [`PRINCIPLES.md`](PRINCIPLES.md)         | Os 22 Princípios de Engenharia UNIX + Clean Code                  |
| [`ENVIRONMENT.md`](ENVIRONMENT.md)       | Manifesto do ecossistema Universal Environment                    |

---

## 🚀 Instalação e Uso Rápido

### Opção A — Modo Versionado (Recomendado para Manutenção)

Clona o repositório diretamente no destino canônico com controle de versão Git ativo, permitindo atualizações automáticas contínuas via `uped` ou `git pull`.

#### 🐧 Unix (Linux, FreeBSD, OpenBSD, NetBSD, macOS)

```sh
git clone "https://github.com/GabrielFrigo4/vim.git" "${HOME}/.vim"
ln -sf "${HOME}/.vim/vimrc" "${HOME}/.vimrc"
```

#### 🪟 Windows (PowerShell Nativo)

```powershell
git clone "https://github.com/GabrielFrigo4/vim.git" "$HOME\vimfiles"
```

#### 🪟 Windows (MSYS2 / Git Bash)

```sh
git clone "https://github.com/GabrielFrigo4/vim.git" "${HOME}/.vim"
ln -sf "${HOME}/.vim/vimrc" "${HOME}/.vimrc"
```

#### 🔗 Windows (Clone Único em `~/vimfiles` com Vim do MSYS2)

O Vim do MSYS2 (`C:\msys64\usr\bin\vim.exe`) é uma build Unix: ele procura a configuração apenas em `~/.vimrc` e `~/.vim/vimrc`, ignorando `~/vimfiles`, que é exclusivo do Vim nativo do Windows. Se o repositório foi clonado em `~/vimfiles` pelo PowerShell e o `vim` resolvido pelo `PATH` for o do MSYS2, ele inicia apenas com o `defaults.vim`, sem tema, plugins ou cursor multi-modo. Uma junction de `~/.vim` para `~/vimfiles` permite que ambas as builds compartilhem o mesmo clone, sem duplicação e sem privilégios de administrador. Esta etapa é manual e precisa ser repetida após uma reinstalação do sistema.

```powershell
New-Item -ItemType Junction -Path "$HOME\.vim" -Target "$HOME\vimfiles"
```

---

### Opção B — Modo Standalone Limpo (Zero-Bloat / Produção)

> [!TIP]
> **Filosofia Zero-Bloat:** Ideal para servidores, contêineres ou computadores de terceiros onde o controle de versão Git e artefatos de desenvolvimento não são necessários. Clona a árvore rasa (`--depth=1`) e remove metadados (`.git*`, `.agents`, `*.md`), deixando apenas a configuração estritamente executável.

#### 🐧 Unix (Linux, FreeBSD, OpenBSD, NetBSD, macOS & MSYS2)

```sh
git clone --depth=1 "https://github.com/GabrielFrigo4/vim.git" "${HOME}/.vim" && \
  ln -sf "${HOME}/.vim/vimrc" "${HOME}/.vimrc" && \
  rm -rf "${HOME}/.vim/.git"* "${HOME}/.vim/.agents" "${HOME}/.vim/"*.md
```

#### 🪟 Windows (PowerShell)

```powershell
git clone --depth=1 "https://github.com/GabrielFrigo4/vim.git" "$HOME\vimfiles"
Remove-Item -Recurse -Force "$HOME\vimfiles\.git*", "$HOME\vimfiles\.agents", "$HOME\vimfiles\*.md" -ErrorAction SilentlyContinue
```

---

### ⚙️ Integração com o Universal Environment

Quando operado a partir do [Universal Environment](https://github.com/GabrielFrigo4/environment):

Atualizar a suíte de editores com o upstream

```sh
make uped
```

Implantar o repositório no destino canônico (~/vimfiles e ~/.vimrc)

```sh
make deploy
```

---

### 🔌 Instalar Plugins e Validação

Abra o Vim e execute:

```vim
:PlugInstall
```

Ou valide em modo headless via CLI:

```sh
vim -u vimrc -es -c "quit"
```

---

## 🚀 Setup do Projeto & Ganchos Git

Para configurar o ambiente de desenvolvimento local, ativar os quality gates automáticos e validar a integridade do repositório:

```sh
make hooks   # Configura .githooks e permissões canônicas
make test    # Valida inicialização em modo silencioso/headless
make ci      # Bateria completa de validação local
```

> 🤝 **Instruções Detalhadas:** Consulte o [CONTRIBUTING.md](CONTRIBUTING.md) para convenções de commits, arquitetura Vimscript, Vim-Plug e quality gates.

---

## 🌐 Plataformas Suportadas (Out-of-the-Box)

- **7 SOs Cidadãos de Primeira Classe:** `Linux`, `FreeBSD`, `Windows`, `macOS`, `OpenBSD`, `NetBSD` e `illumos` — projetado para operar _out-of-the-box_ imediatamente após `git clone`.
