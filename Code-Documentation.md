[![ZI Code Documentation](https://github.com/z-shell/docs/actions/workflows/code-docs.yml/badge.svg?branch=main)](https://github.com/z-shell/docs/actions/workflows/code-docs.yml)

- There are `4` ZI's source files, the main one is `zi.zsh`. 
- The documentation lists all functions, interactions between them, their comments, and features used.

  - `zi.zsh`               - always loaded, in `.zshrc`
  - `side.zsh`     - functions, loaded by `*install` and `*autoload` scripts
  - `install.zsh`  - functions used only when installing a plugin or snippet
  - `autoload.zsh` - functions used only in interactive `ZI` invocations

- Any changes in the code automatically reflected every `Thursday 4:30 UTC` and can be viewed at:
  - [Asciidoc](https://github.com/z-shell/docs/tree/main/docs/code/asciidoc)
  - [PDF](https://github.com/z-shell/docs/tree/main/docs/code/pdf)
