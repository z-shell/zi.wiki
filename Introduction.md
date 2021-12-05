<<<<<<< HEAD:Introduction.md
In the document below you’ll find out how to:

- use Oh My Zsh and Prezto,

- manage completions,

- use the Turbo mode,

- use the ice-mods like `as"program"`,

and much more.

## Basic Plugin Loading

```zsh
zi load z-shell/H-S-MW
zi light zsh-users/zsh-syntax-highlighting
```

Above commands show two ways of basic plugin loading. <code>load </code> causes reporting to
be enabled – you can track what plugin does, view the information with `zi report {plugin-spec}` and then also unload the plugin with `zi unload {plugin-spec}`. `light` is a significantly faster loading without tracking and
reporting, by using which user resigns of the ability to view the plugin report
and to unload it.

!!!note
**In Turbo mode the slowdown caused by tracking is negligible.**

## Oh My Zsh, Prezto

To load Oh My Zsh and Prezto plugins, use `snippet` feature. Snippets are single
files downloaded by `curl`, `wget`, etc. (an automatic detection of the download
tool is being performed) directly from URL. For example:

```zsh
zi snippet 'https://github.com/robbyrussell/oh-my-zsh/raw/master/plugins/git/git.plugin.zsh'
zi snippet 'https://github.com/sorin-ionescu/prezto/blob/master/modules/helper/init.zsh'
```

Also, for Oh My Zsh and Prezto, you can use `OMZ::` and `PZT::` shorthands:

```zsh
zi snippet OMZ::plugins/git/git.plugin.zsh
zi snippet PZT::modules/helper/init.zsh
```

Moreover, snippets support Subversion protocol, supported also by Github. This
allows to load snippets that are multi-file (for example, a Prezto module can
consist of two or more files, e.g. `init.zsh` and `alias.zsh`). Default files
that will be sourced are: `*.plugin.zsh`, `init.zsh`, `*.zsh-theme`:

```zsh
# URL points to directory
zi ice svn
zi snippet PZT::modules/docker
```

## Snippets and Performance

Using `curl`, `wget`, etc. along with Subversion allows to almost completely
avoid code dedicated to Oh My Zsh and Prezto, and also to other frameworks. This
gives profits in performance of `ZI`, it is really fast and also compact
(causing low memory footprint and short loading time).

## Some Ice-Modifiers

The command `zi ice` provides ice-modifiers for single next command (see
the README subsection
[**ice-modifiers**](https://github.com/z-shell/zi#ice-modifiers)). The
logic is that "ice" is something something that’s added (e.g. to a drink or a
coffee) – and in the ZI sense this means that ice is a modifier added to
the next ZI command, and also something that melts (so it doesn’t last
long) – and in the ZI use it means that the modifier lasts for only single
next ZI command. Using one other ice-modifier "**pick**" user can
explicitly **select the file to source**:

```zsh
zi ice svn pick"init.zsh"
zi snippet PZT::modules/git
```

Content of ice-modifier is simply put into `"…"`, `'…'`, or `$'…'`. No
need for `":"` after ice-mod name (although it's allowed, so as the equal sign
`=`, so e.g. `pick="init.zsh"` or `pick=init.zsh` are being correctly
recognized) . This way editors like `vim` and `emacs` and also
`zsh-users/zsh-syntax-highlighting` and `z-shell/fast-syntax-highlighting` will
highlight contents of ice-modifiers.

## as"program"

A plugin might not be a file for sourcing, but a command to be added to `$PATH`.
To obtain this effect, use ice-modifier `as` with value `program` (or an alias
value `command`).

```zsh
zi ice as"program" cp"httpstat.sh -> httpstat" pick"httpstat"
zi light b4b4r07/httpstat
```

Above command will add plugin directory to `$PATH`, copy file `httpstat.sh` into
`httpstat` and add execution rights (`+x`) to the file selected with `pick`,
i.e. to `httpstat`. Other ice-mod exists, `mv`, which works like `cp` but
**moves** a file instead of **copying** it. `mv` is ran before `cp`.

!!!note
**The `cp` and `mv` ices (and also as some other ones, like `atclone`) are
being run when the plugin or snippet is being _installed_. To test them
again first delete the plugin or snippet by `zi delete PZT::modules/osx` (for example).**

## atpull"…"

Copying file is safe for doing later updates – original files of repository are
unmodified and `Git` will report no conflicts. However, `mv` also can be used,
if a proper `atpull` (an ice–modifier ran at **update** of plugin) will be used:

```zsh
zi ice as"program" mv"httpstat.sh -> httpstat" \
  pick"httpstat" atpull'!git reset --hard'
zi light b4b4r07/httpstat
```

If `atpull` starts with exclamation mark, then it will be run before `git pull`,
and before `mv`. Nevertheless, `atpull`, `mv`, `cp` are ran **only if new
commits are to be fetched**. So in summary, when user runs `zi update b4b4r07/httpstat` to update this plugin, and there are new commits, what happens
first is that `git reset --hard` is ran – and it **restores** original
`httpstat.sh`, **then** `git pull` is ran and it downloads new commits (doing
fast-forward), **then** `mv` is ran again so that the command is `httpstat` not
`httpstat.sh`. This way the `mv` ice can be used to induce a permanent changes
into the plugin's contents without blocking the ability to update it with `git`
(or with `subversion` in case of snippets, more on this below at
[**\*\***](#on_svn_revert)).

!!!note
**For exclamation mark to not be expanded by Zsh in interactive session, use
`'…'` not `"…"` to enclose contents of `atpull` ice-mod.**

## Snippets-Commands

Commands can also be added to `$PATH` using **snippets**. For example:

```zsh
zi ice mv"httpstat.sh -> httpstat" \
  pick"httpstat" as"program"
zi snippet \
  https://github.com/b4b4r07/httpstat/blob/master/httpstat.sh
```

<a id="on_svn_revert"></a>
(**\*\***) Snippets also support `atpull` ice-mod, so it’s possible to do e.g.
`atpull'!svn revert'`. There’s also `atinit` ice-mod, executed before each
loading of plugin or snippet.

## Snippets-Completions

By using the `as''` ice-mod with value `completion` you can point the `snippet`
subcommand directly to a completion file, e.g.:

```zsh
zi ice as"completion"
zi snippet https://github.com/docker/cli/blob/master/contrib/completion/zsh/_docker
```

## Completion Management

ZI allows to disable and enable each completion in every plugin. Try
installing a popular plugin that provides completions:

```zsh
zi ice blockf
zi light zsh-users/zsh-completions
```

First command (the `blockf` ice) will block the traditional method of adding
completions. ZI uses own method (based on symlinks instead of adding a
number of directories to `$fpath`). ZI will automatically **install**
completions of a newly downloaded plugin. To uninstall the completions and
install them again, you would use:

```zsh
zi cuninstall zsh-users/zsh-completions # uninstall
zi creinstall zsh-users/zsh-completions # install
```

### Listing Completions

!!!note
**`zi` is an alias that can be used in interactive sessions.**

To see what completions **all** plugins provide, in tabular formatting and with
name of each plugin, use:

```zsh
zi clist
```

This command is specially adapted for plugins like `zsh-users/zsh-completions`,
which provide many completions – listing will have `3` completions per line (so
that a smaller number of terminal pages will be occupied) like this:

```zsh
...
atach, bitcoin-cli, bower zsh-users/zsh-completions
bundle, caffeinate, cap zsh-users/zsh-completions
cask, cf, chattr zsh-users/zsh-completions
...
```

You can show more completions per line by providing an **argument** to `clist`,
e.g. `zi clist 6`, will show:

```zsh
...
bundle, caffeinate, cap, cask, cf, chattr zsh-users/zsh-completions
cheat, choc, cmake, coffee, column, composer zsh-users/zsh-completions
console, dad, debuild, dget, dhcpcd, diana zsh-users/zsh-completions
...
```

### Enabling and Disabling Completions

Completions can be disabled, so that e.g. original Zsh completion will be used.
The commands are very basic, they only need completion **name**:

```zsh
$ zi cdisable cmake
Disabled cmake completion belonging to zsh-users/zsh-completions
$ zi cenable cmake
Enabled cmake completion belonging to zsh-users/zsh-completions
```

That’s all on completions. There’s one more command, `zi csearch`, that
will **search** all plugin directories for available completions, and show if
they are installed:

![#csearch screenshot](img/csearch.png)

This sums up to complete control over completions.

## Subversion for Subdirectories

In general, to use **subdirectories** of Github projects as snippets add
`/trunk/{path-to-dir}` to URL, for example:

```zsh
zi ice svn
zi snippet https://github.com/zsh-users/zsh-completions/trunk/src

# For Oh My Zsh and Prezto, the OMZ:: and PZT:: prefixes work
# without the need to add the `/trunk/` infix (however the path
# should point to a directory, not to a file):
zi ice svn
zi snippet PZT::modules/docker
```

Snippets too have completions installed by default, like plugins.

## Turbo Mode (Zsh \>= 5.3)

The ice-mod `wait` allows the user postponing loading of a plugin to the moment
when the processing of `.zshrc` is finished and the first prompt is being shown.
It is like Windows – during startup, it shows desktop even though it still loads
data in background. This has drawbacks, but is for sure better than blank screen
for 10 minutes. And here, in ZI, there are no drawbacks of this approach – no
lags, freezes, etc. – the command line is fully usable while the plugins are
being loaded, for any number of plugins.

!!!note
**Turbo will speed up Zsh startup by <u>50%–80%</u>. For example, instead of 200 ms, it'll be 40 ms (!)**

Zsh 5.3 or greater is required. To use this Turbo mode add `wait` ice to the
target plugin in one of following ways:

```zsh
PS1="READY > "
zi ice wait'!0'
zi load halfo/lambda-mod-zsh-theme
```

This sets plugin `halfo/lambda-mod-zsh-theme` to be loaded `0` seconds after
`zshrc`. It will fire up after c.a. 1 ms of showing of the basic prompt `READY >`.
You probably won't load the prompt in such a way, however it is a good example
in which Turbo can be directly observed.

The exclamation mark causes ZI to reset the prompt after loading plugin – it
is needed for themes. The same with Prezto prompts, with a longer delay:

```zsh
zi ice svn silent wait'!1' atload'prompt smiley'
zi snippet PZT::modules/prompt
```

Using `zsh-users/zsh-autosuggestions` without any drawbacks:

```zsh
zi ice wait lucid atload'_zsh_autosuggest_start'
zi light zsh-users/zsh-autosuggestions
```

Explanation: Autosuggestions uses `precmd` hook, which is being called right
after processing `zshrc` – `precmd` hooks are being called **right before
displaying each prompt**. Turbo with the empty `wait` ice will postpone the
loading `1` ms after that, so `precmd` will not be called at that first prompt.
This makes autosuggestions inactive at the first prompt. **However** the given
`atload` ice-mod fixes this, it calls the same function that `precmd` would,
right after loading autosuggestions, resulting in exactly the same behavior of
the plugin.

The ice `lucid` causes the under-prompt message saying `Loaded zsh-users/zsh-autosuggestions` that normally appears for every Turbo-loaded
plugin to not show.

### A Quick Glance At The [For-Syntax](https://z-shell-github.io/zi/wiki/For-Syntax/)

This introduction is based on the classic, two-command syntax (`zi ice …; zi load/light/snippet …`) of ZI. However, there's also available a
recently added so-called _for-syntax_. It is a right moment to take a glance at
it, by rewriting the above autosuggestions invocation using it:

```zsh
zi wait lucid atload'_zsh_autosuggest_start' light-mode for \
  zsh-users/zsh-autosuggestions
```

The syntax is a more concise one. The single command will work exactly the same
as the previous classic-syntax invocation. It also allows solving some typical
problems when using ZI, like providing common/default ices for a set of
plugins or [sourcing multiple
files](https://z-shell.github.io/zi/wiki/Sourcing-multiple-files/). For more
information refer to the page dedicated to the new syntax
([here](https://z-shell.github.io/zi/wiki/For-Syntax/)).

### Turbo-Loading Sophisticated Prompts

For some, mostly advanced themes the initialization of the prompt is being done
in a `precmd`-hook, i.e.; in a function that's gets called before each prompt.
The hook is installed by the
[add-zsh-hook](http://z-shell.github.io/zi/wiki/zsh-plugin-standard/#use_of_add-zsh-hook_to_install_hooks)
Zsh function by adding its name to the `$precmd_functions` array.

To make the prompt fully initialized after Turbo loading in the middle of the
prompt (the same situation as with the `zsh-autosuggestions` plugin), the hook
should be called from `atload''` ice.

First, find the name of the hook function by examining the `$precmd_functions`
array. For example, for `robobenklein/zinc` theme, they'll be two functions:
`prompt_zinc_setup` and `prompt_zinc_precmd`:

```zsh
root@sg > ~ > print $precmd_functions < ✔ < 22:21:33
_zsh_autosuggest_start prompt_zinc_setup prompt_zinc_precmd
```

Then, add them to the ice-list in the `atload''` ice:

```zsh
zi ice wait'!' lucid nocd \
  atload'!prompt_zinc_setup; prompt_zinc_precmd'
zi load robobenklein/zinc
```

The exclamation mark in `atload'!…'` is to track the functions allowing the
plugin to be unloaded, as described [here](../atload-and-other-at-ices/). It
might be useful for the multi-prompt setup described next.

## Automatic Load/Unload on Condition

Ices `load` and `unload` allow to define when you want plugins active or
unactive. For example:

```zsh
# Load when in ~/tmp

zi ice load'![[ $PWD = */tmp* ]]' unload'![[ $PWD != */tmp* ]]' \
  atload"!promptinit; prompt sprint3"
zi load psprint/zprompts

# Load when NOT in ~/tmp

zi ice load'![[ $PWD != */tmp* ]]' unload'![[ $PWD = */tmp* ]]'
zi load russjohnson/angry-fly-zsh
```

Two prompts, each active in different directories. This technique can be used to
have plugin-sets, e.g. by defining parameter `$PLUGINS` with possible values
like `cpp`, `web`, `admin` and by setting `load` / `unload` conditions to
activate different plugins on `cpp`, on `web`, etc.

!!!note
**The difference with `wait` is that `load` / `unload` are constantly
active, not only till first activation.**

Note that for unloading of a plugin to work the plugin needs to be loaded with
tracking (so `zi load …`, not `zi light …`). Tracking causes
slight slowdown, however this doesn’t influence Zsh startup time when using
Turbo mode.

**See also Wiki on [multiple prompts](Multiple-prompts/).** It contains a
more real-world examples of a multi-prompt setup, which is being close to what
the author uses in own setup.

# For Syntax

## Introduction

The [Introduction](Introduction/) covers the classic ZI invocation syntax, which is:

```zsh
zi ice …
zi load … # or zi light, zi snippet
```

It is a fundamental ZI syntax. However, a more concise, optimized syntax,
called _for-syntax_, is also available. It is best presented by a real-world
example:

```zsh
zi as"null" wait"3" lucid for \
  sbin Fakerr/git-recall \
  sbin paulirish/git-open \
  sbin paulirish/git-recent \
  sbin davidosomething/git-my \
  make"PREFIX=$ZPFX install" iwata/git-now \
  make"PREFIX=$ZPFX" tj/git-extras
```

Above single command installs 6 plugins (Git extension-packages), with the base
ices `as"null" wait"3" lucid` that are common to all of the plugins and
6 plugin-specific add-on ices.

## A Few Remarks

- The syntax automatically detects if the object is a snippet or a plugin, by
  checking if the object is an URL, i.e.: if it starts with `http*://` or
  `OMZ::`, etc.
- To load a local-file snippet (which will be treaten as a local-directory
  plugin by default) use the `is-snippet` ice,
- To load a plugin in `light` mode use the `light-mode` ice.
- If the plugin name collides with an ice name, precede the plugin name with
  `@`, e.g.: `@sharkdp/fd` (collides with the `sh` ice, ZI will take the
  plugin name as `sh"arkdp/fd"`), see the next section for an example.

## Examples

Load a few useful binary (i.e.: binary packages from the GitHub Releases) utils:

```zsh
zi as"null" wait"2" lucid from"gh-r" for \
  mv"exa* -> exa" sbin ogham/exa \
  mv"fd* -> fd" sbin"fd/fd" @sharkdp/fd \
  sbin"fzf" junegunn/fzf-bin
```

Note: `sbin''` is an ice added by the
[z-a-bin-gem-node](https://github.com/z-shell/z-a-bin-gem-node) annex, it
provides the command to the command line without altering `$PATH`. If the name
of the command is the same as the name of the plugin, the ice contents can be
skipped.

Turbo load some plugins, without any plugin-specific ices:

```zsh
zi wait lucid for \
  hlissner/zsh-autopair \
  urbainvaes/fzf-marks
```

Load two Oh My Zsh files as snippets, in Turbo:

```zsh
zi wait lucid for \
  OMZ::lib/git.zsh \
  atload"unalias grv" OMZ::plugins/git/git.plugin.zsh
```

# ZI Packages

## Introduction

ZI can install from so-called _packages_ – GitHub repositories holding
a `package.json` file with the ZI meta-data in them.

This way you don't have to (but still can) specify ices, which might be handy
when the ice-mod list is long and complex.

## Motivation

The motivation for adding such functionality was:

1. ZI is a flexible plugin manager, however, users often feel overwhelmed by
   its configuration.

2. It has multiple package-manager -like features, such as:

   - it can run `Makefiles`,
   - automatically provide _shims_ (i.e.: forwarder scripts) for the binaries,
   - extend `$PATH` to expose the binaries, and more.

3. In general, ZI has many hooks which allow surprising things, however their
   content often evolves to a gradually better and better one and it's hard to
   keep track of the current version of them.

4. So a solution appeared: why not publish a package at GitHub with the plugin
   configurations (i.e.: ice-mod lists) stored in a file?

## Introductory Example

This way, instead of the following command used to install `fzf`:

```zsh
zi lucid as=program pick="$ZPFX/bin/(fzf|fzf-tmux)" \
  atclone="cp shell/completion.zsh _fzf_completion; \
      cp bin/(fzf|fzf-tmux) $ZPFX/bin" \
  make="PREFIX=$ZPFX install" for \
  junegunn/fzf
```

you only need:

```zsh
zi pack for fzf
```

to get the complete setup of the fuzzy finder, including:

- the completion,
- the additional executable-script `fzf-tmux`.

The installation is real, package-manager -like, because you don't need to
invoke ZI anymore once installed to use `fzf` (that's because `fzf` is just
a binary program and not e.g.: a shell function).

You can also update the package with `zi update fzf` – it'll cause the
project to refresh and rebuild, like with a "normal" package manager such as
`apt-get`. However, it'll actually be more like to `emerge` from Gentoo, because
the installation will be from the source… unless… the user will pick up a binary
installation by profile-argument specified in the `pack''` ice :)

## Pros Of Using ZI Package For Regular Software Installations

Using ZI to install software where one could use a regular package manager
has several advantages:

1. **Pro:** The ZI packages typically use the URLs to the official and
   _latest_ distributions of the software (like e.g.: the
   [ecs-cli](https://github.com/z-shell/ecs-cli) package, which uses the
   URL: `https://amazon-ecs-cli.s3.amazonaws.com/ecs-cli-linux-amd64-latest`
   when installing on Linux).

2. **Pro:** You can influence the installation easily by specifying ZI
   ice-mods, e.g.:

   ```
   zi pack=bgn atclone="cp fzy.1 $ZPFX/man/man1" for fzy
   ```

   to install also the man page for the `fzy` fuzzy finder (this omission in
   the package will be fixed soon).

3. **Pro:** The installation is much more flexible than a normal package
   manager. Example available degrees of freedom:

   - to install from Git or from release-tarball, or from binary-release file,
   - to install via shims or via extending `$PATH`, or by copying to
     `$ZPFX/bin`,
   - to download files and apply patches to the source by using the
     [Patch-Dl](../z-a-patch-dl/) annex features.

4. **Pro:** The installations are located in the user home directory, which
   doesn't require root access. Also, for Gems and Node modules, they are
   installed in their plugin directory, which can have advantages (e.g.:
   isolation allowing e.g: easy removal by `rm -rf …`).

5. **Con:** You're somewhat "on your own", with no support from any package
   maintainer.

Thus, summing up 1. with 4., it might be nice/convenient to, for example, have
the latest ECS CLI binary installed in the home directory, without using root
access and always the latest, and – summing up with 2. and 3. – to, for example,
have always the latest `README` downloaded by an additional ice:
`dl'https://raw.githubusercontent.com/aws/amazon-ecs-cli/master/README.md'` (and
then to have the `README` converted into a man page by the `remark` Markdown
processor or other via an `atclone''` ice, as the tool doesn't have any official
man page).

## The `Z-Shell` Organization

The home for the packages is [Z-Shell](https://github.com/z-shell)
GitHub organization. You can find the available packages [here](https://github.com/search?q=topic%3Azi-package+org%3Az-shell&type=Repositories),
which as of `2021-11-11` include:

- **[any-node](https://github.com/z-shell/any-node)** - Special package – it is designed for easy installing of any Node modules inside the plugin directory.
- **[any-gem](https://github.com/z-shell/any-gem)** – Special package – it is designed for easy installing of any Ruby Gems locally inside the plugin directory.
- **[apr](https://github.com/z-shell/apr)** – Provides [apache/apr](https://github.com/apache/apr) library by compiling and installing it to the `$ZPFX/bin`.
- **[fzf](https://github.com/z-shell/fzf)** - Fuzzy finder via Makefile installation of the [junegunn/fzf](https://github.com/junegunn/fzf) binary under `$ZPFX/bin`.
- **[fzy](https://github.com/z-shell/fzy)** – Fuzzy finder via Makefile-installation of the [jhawthorn/fzy](https://github.com/jhawthorn/fzy) binary under `$ZPFX/bin`.
- **[pyenv](https://github.com/z-shell/pyenv)** – Provides [pyenv/pyenv](https://github.com/pyenv/pyenv)\*\* version manager command by extending `$PATH` to make it point into the bin subdirectory of the plugin.
- **[remark](https://github.com/z-shell/remark)** - Provides the CLI command for [remarkjs/remark](https://github.com/remarkjs/remark) with two plugins:
  - Man,
  - HTML
- **[doctoc](https://github.com/z-shell/doctoc)** – Provides the [thlorenz/doctoc](https://github.com/thlorenz/doctoc) CLI command.
- **[ls_colors](https://github.com/z-shell/ls_colors)** – Provides the [trapd00r/LS_COLORS](https://github.com/trapd00r/LS_COLORS) and setups a zsh-completion system to use the definitions with:
  - GNU 'ls',
  - [ogham/exa](https://github.com/ogham/exa)'
- **[dircolors-material](https://github.com/z-shell/dircolors-material)** – The package provides the [zpm-zsh/dircolors-material](https://github.com/zpm-zsh/dircolors-material) definitions and also setups zsh-completion system to use the definitions with:
  - GNU 'ls',
  - '[ogham/exa](https://github.com/ogham/exa)'
- **[asciidoctor](https://github.com/z-shell/asciidoctor)** – Provides the CLI command for [asciidoctor](https://github.com/asciidoctor/asciidoctor)\*\*.
- **[zsh-system-completions](https://github.com/z-shell/zsh-system-completions)** – A package that brings stock Zsh completions under the control of ZI.
- **[ecs-cli](https://github.com/z-shell/ecs-cli)** – Provides the command for Amazon [ecs-cli](https://github.com/aws/amazon-ecs-cli)\*\* by copying it to `$ZPFX/bin`.
- **[subversion](https://github.com/z-shell/subversion)** – Provides the [apache/subversion](https://github.com/apache/subversion)\*\* revision control system by compiling and installing it to the `$ZPFX/bin`.
- **[github-issues](https://github.com/z-shell/github-issues)** – ZI invocations that'll install z-shell/zsh-github-issues.
- **[github-issues-srv](https://github.com/z-shell/github-issues-srv)** - The package is the puller-thread service for the z-shell/zsh-github-issues plugin. It runs the background service that downloads the new issues from GitHub.
- **[firefox-dev](https://github.com/z-shell/firefox-dev)** - Provides the CLI commands firefox-bin and [firefox](https://www.mozilla.org/en-GB/firefox/developer) by extending the `$PATH/bin`.
- **[zsh](https://github.com/z-shell/zsh)** - Builds and installs the newest [zsh-users/zsh](https://github.com/zsh-users/zsh).

## Adding Your Own Package

1. Contact the author to have the repository at z-shell organization.

2. Populate the `package.json` – I suggest grabbing the one for `fzf` or
   `doctoc` and doing a few substitutions like `doctoc` → `your-project` and
   then simply filling the `default` profile in the `zi-ices` object – it's
   obvious how to do this.

3. The project name in the `package.json` should start with `zsh-`. The prefix
   will be skipped when specifying it with ZI.

4. Commit and push.

That's all!
=======
# Home
>>>>>>> 74f268c (	modified:   Home.md):Home.md
