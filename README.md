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
