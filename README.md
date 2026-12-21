# Dotfiles setup

**Requires [`chezmoi`](https://www.chezmoi.io/)**.

Initialize the repository in chezmoi's default source directory and apply it:

```sh
chezmoi init --apply https://github.com/simonguichandut/dotfiles.git
```

Use `chezmoi source-path` to print the source directory when needed. Avoid
hard-coding it because the home directory varies between machines and users.

## Making changes with chezmoi

Edit a managed file with chezmoi:

```sh
chezmoi edit ~/.zshrc.shared
```

Then preview and apply:

```sh
chezmoi diff
chezmoi apply
```

If you edit a managed file directly in $HOME, import it afterward:

```sh
chezmoi add ~/.bash_aliases
```

To commit changes, `chezmoi cd` opens a shell in the source repository. Use
Git as usual.


## Per-machine zsh setup

`.zshrc` is excluded from chezmoi by `.chezmoiignore` so installers can manage
their own activation blocks without polluting the shared file. Add this to
`~/.zshrc` on each machine:

```sh
[ -r "$HOME/.zshrc.shared" ] && source "$HOME/.zshrc.shared"
[ -r "$HOME/.zshrc.local" ] && source "$HOME/.zshrc.local"
```

Include any machine-specific configs in `~/.zshrc.local`.

## External dependencies

`home/.chezmoiexternal.toml` installs pinned, checksum-verified copies of Oh My
Zsh, its custom plugins, TPM and its plugins, and vim-plug. `chezmoi apply`
installs them with the rest of the managed files. Oh My Zsh's automatic updater
is disabled so these directories do not drift from chezmoi's target state.

To update an external, replace its full commit in the URL, download that exact
artifact, update its SHA-256 checksum, and review `chezmoi diff` before
applying it.

## Migrating from the old GNU stow setup

On each machine, assuming the old checkout is `~/dotfiles`:

1. Check for local edits and preserve any changes you want to keep. Do not
   pull the migrated layout into the old Stow checkout yet.

   ```sh
   git -C ~/dotfiles status --short
   git -C ~/dotfiles diff
   ```

2. Install [chezmoi](https://www.chezmoi.io/install/), Git, zsh, tmux, Vim,
   Neovim, and ripgrep using your package manager or tool manager. Chezmoi
   manages their configuration and plugins, but does not install these
   executables. Ripgrep provides Telescope's search-in-files functionality.
   Then clone the current configuration without applying:

   ```sh
   chezmoi init https://github.com/simonguichandut/dotfiles.git
   ```

3. Preview, then apply:

   ```sh
   chezmoi diff
   chezmoi apply
   ```

   Chezmoi replaces managed Stow symlinks with regular files; unstowing first
   is unnecessary. Choose overwrite only for differences you have reviewed.
   See the [migration guide](https://www.chezmoi.io/migrating-from-another-dotfile-manager/).

   This also downloads Oh My Zsh, its custom plugins, TPM and all configured
   tmux plugins, and vim-plug. No manual cloning or TPM install command is
   needed.

4. In `~/.zshrc`, replace the old `source ~/dotfiles/.zshrc` line with:

   ```sh
   [ -r "$HOME/.zshrc.shared" ] && source "$HOME/.zshrc.shared"
   [ -r "$HOME/.zshrc.local" ] && source "$HOME/.zshrc.local"
   ```

   Keep existing machine-specific activation blocks.

5. Install Vim's plugins (fzf and fzf.vim):

   ```sh
   vim -c 'PlugInstall --sync' -c 'qa'
   ```

6. Install Neovim's plugins at the versions recorded in `lazy-lock.json`:

   ```sh
   nvim --headless '+Lazy! restore' +qa
   ```

   The config bootstraps lazy.nvim automatically when it is missing.
   Use `:Lazy` to inspect the installed plugins and `:checkhealth` to check
   dependencies. Use `restore` when migrating; `sync` also updates plugins
   and can change the lockfile. See the [lazy.nvim commands](https://lazy.folke.io/usage).

7. Open a new shell and test Vim/Neovim and tmux. In an existing tmux session,
   reload the config with `tmux source-file ~/.tmux.conf` to load the plugins.
   Keep `~/dotfiles` as a
   backup until everything works and any remaining references to it are
   removed.

Afterward, edit through `chezmoi edit`, or edit live files and import with
`chezmoi add`. Run Git commands in `~/.local/share/chezmoi`.
