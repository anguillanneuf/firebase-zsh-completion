# Firebase CLI Zsh Autocomplete

A custom Zsh completion script for the Firebase CLI.

This script parses all available Firebase CLI commands (including some hidden administrative ones like `login:ci`, `login:add`, `target:apply`, etc.) and enables native tab-completion for Zsh.

## Installation

### Manual Installation

1. Copy the `_firebase` file into a directory where you keep your custom Zsh completion functions (e.g., `~/.zfunc`).
   ```bash
   mkdir -p ~/.zfunc
   cp _firebase ~/.zfunc/
   ```

2. Open your `~/.zshrc` file and add the custom directory to your `$fpath` **before** initializing `compinit`:
   ```zsh
   # Firebase CLI completion
   fpath=(~/.zfunc $fpath)
   autoload -Uz compinit
   compinit
   ```

3. Clear your completion cache and reload your shell:
   ```bash
   rm -f ~/.zcompdump
   compinit
   source ~/.zshrc
   ```

### Using Oh My Zsh

If you are using Oh My Zsh, you can also place the `_firebase` script in your custom plugins folder:
```bash
mkdir -p ~/.oh-my-zsh/custom/plugins/firebase
cp _firebase ~/.oh-my-zsh/custom/plugins/firebase/
```
Then, add `firebase` to your plugins list in `~/.zshrc`.

## Why this script?

Currently, the Firebase CLI does not provide native, out-of-the-box autocomplete support for Zsh. This custom script brings full tab-completion support to your Zsh environment by parsing the available commands, including administrative ones (like `login:ci`, `target:apply`, etc.) that are hidden from the default `firebase --help` output.