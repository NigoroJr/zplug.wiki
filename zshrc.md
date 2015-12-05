This is an example `.zshrc` for zplug.

```zsh
# Check if zplug is installed
[[ -f ~/.zplug/zplug ]] || return

# Essential
source ~/.zplug/zplug

# Make sure you use double quotes
zplug "zsh-users/zsh-syntax-highlighting"

# "as" tag
#   If as:command is specified, zplug will regard the plugin
#   as UNIX command and add it to the $PATH.
#   If as:plugin is specified, zplug will regard as zsh plugin
#   and source *.zsh or *.plugin.zsh files in relative path of the project directory
#   If as: is omitted, zplug will recognize the item as plugins (as:plugin)
#
# as:command
zplug "junegunn/dotfiles", as:command, of:bin/vimcat
zplug "k4rthik/git-cal",   as:command
zplug "rcmdnk/sentaku",    as:command, of:bin
# as:plugin
zplug "tcnksm/docker-alias", as:plugin, of:zshrc
zplug "rimraf/k",            as:plugin, of:k.sh
zplug "rupa/z",              as:plugin, of:z.sh
zplug "mollifier/zload"    # as:plugin (default)

# "from" tag
#   from tag has the following values (* is default):
#         github*, bitbucket, oh-my-zsh, gh-r, gist
#   If from:gh-r is specified, zplug will grab binaries from GitHub Releases.
#   from:github and from:bitbucket mean each services you want to use.
#   If from:oh-my-zsh is specified, zplug will clone from Oh My Zsh repository.
#   In case of gist, roughly same as description above.
#
# from:gh-r
zplug "peco/peco", as:command, from:gh-r
zplug "monochromegane/hoi", as:command, from:gh-r, of:"darwin_amd64"
# from:oh-my-zsh
zplug "plugins/git",  from:oh-my-zsh, as:plugin
zplug "plugins/brew", from:oh-my-zsh
# from:gist
zplug "b4b4r07/79ee61f7c140c63d2786", from:gist, as:command, of:"*.sh"

# branch/tag (at:) and commit (commit:) support
zplug "shyiko/commacd",     at:develop
zplug "mollifier/anyframe", commit:4c23cb60
zplug "petdance/ack2",      as:command, at:2.14

# Install if jq command is not installed
# and rename JSON.sh to jq
zplug "dominictarr/JSON.sh", if:"! which jq", file:jq
# Install if jq is available
zplug "b4b4r07/emoji-cli",   if:"which jq"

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
```

### Another person's settings

- [mijime/dotfiles](https://github.com/mijime/dotfiles/blob/d10b40d448aa1387e856aaace2fc1ca3cd8fe2af/.zshrc)
- [jedahan/dotfiles](https://github.com/jedahan/dotfiles/blob/5e05999eb01def82da4b7bade27e7568e1c202cb/home/.zshrc)
- [Shougo/shougo-s-github](https://github.com/Shougo/shougo-s-github/blob/64d1ff893c12439bb0bfdd30b7e48519f8b5711b/.zshrc)
- ...