This is an example `.zshrc` for zplug.

```zsh
if [[ -f ~/.zplug/zplug ]]; then
    # Essential
    source ~/.zplug/zplug

    # Make sure you use double quotes
    zplug "zsh-users/zsh-syntax-highlighting"

    # as command
    zplug "junegunn/dotfiles", as:command, of:bin/vimcat
    zplug "k4rthik/git-cal",   as:command
    zplug "rcmdnk/sentaku",    as:command, of:bin

    # as plugin
    zplug "tcnksm/docker-alias", as:plugin, of:zshrc
    zplug "rimraf/k",            as:plugin, of:k.sh
    zplug "rupa/z",              as:plugin, of:z.sh
    zplug "mollifier/zload"    # as:plugin (default)

    # from github-releases
    zplug "peco/peco", as:command, from:gh-r
    zplug "monochromegane/hoi", as:command, from:gh-r, of:"darwin_amd64"

    # from oh-my-zsh
    zplug "plugins/git",  from:oh-my-zsh, as:plugin
    zplug "plugins/brew", from:oh-my-zsh

    # branch/tag (at:) and commit (commit:) support
    zplug "shyiko/commacd",     at:develop
    zplug "mollifier/anyframe", commit:4c23cb60
    zplug "petdance/ack2",      as:command, at:2.14

    # Install if jq command is not installed
    # and rename JSON.sh to jq
    zplug "dominictarr/JSON.sh", if:"! which jq", file:jq
    # Install if jq is available
    zplug "b4b4r07/emoji-cli",   if:"which jq"

    # Gist can be used
    zplug "b4b4r07/79ee61f7c140c63d2786", \
        from:gist, \
        as:command, \
        of:get_last_pane_path.sh

    # Install plugins if there are plugins that have not been installed
    if ! zplug check --verbose; then
        printf "Install? [y/N]: "
        if read -q; then
            echo; zplug install
        else
            echo
        fi
    fi

    # Then, source plugins and add commands to $PATH
    zplug load --verbose
else
    echo "Install zplug..."
    curl -fLo ~/.zplug/zplug --create-dirs git.io/zplug
    echo "Installed! Restart zsh"
fi
```

### Another person's settings

- [mijime/dotfiles](https://github.com/mijime/dotfiles/blob/d10b40d448aa1387e856aaace2fc1ca3cd8fe2af/.zshrc)
- [jedahan/dotfiles](https://github.com/jedahan/dotfiles/blob/5e05999eb01def82da4b7bade27e7568e1c202cb/home/.zshrc)
- ...