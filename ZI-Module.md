# ZI Module

## Motivation

The module is a binary Zsh module (think about `zmodload` Zsh command, it's that topic) which transparently and
automatically **compiles sourced scripts**. Many plugin managers do not offer a compilation of plugins, the module is
a solution to this. Even if a plugin manager does compile the plugin's main script (like ZI does), the script can
source smaller helper scripts or dependency libraries (for example, the prompt `geometry-zsh/geometry` does that)
and there are very few solutions to that, which are demanding (e.g. specifying all helper files in plugin load
command and investigating updates to the plugin – in ZI case: by using `compile` ice-mod).

![image](https://raw.githubusercontent.com/z-shell/zinit/images/mod-auto-compile.png)

## Installation

### Without ZI

To install just the binary ZI module **standalone** (ZI is not needed, the module can be used with any
other plugin manager), execute:

```zsh
bash <(curl -fsSL https://raw.githubusercontent.com/z-shell/zpmod/HEAD/build.sh)
```

This script will display what to add to `~/.zshrc` (2 lines) and show usage instructions.

### With ZI

ZI users can build the module by issuing the following command instead of running the above `build.sh` script
(the script is for e.g. `zgen` users or users of any other plugin manager):

```zsh
zi module build
```

This command will compile the module and display instructions on what to add to `~/.zshrc`.

## Measuring Time of `source's`

Besides the compilation feature, the module also measures **duration** of each script sourcing. Issue `zpmod source-study` after loading the module at top of `~/.zshrc` to see a list of all sourced files with the time the
sourcing took in milliseconds on the left. This feature allows profiling the shell startup. Also, no script can
pass through that check and you will obtain a complete list of all loaded scripts, like if Zshell itself was
investigating this. The list can be surprising.

## Debugging

To enable debug messages from the module set:

```zsh
typeset -g ZI_MOD_DEBUG=1
```