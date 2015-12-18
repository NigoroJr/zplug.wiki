This is an example `.zshrc` for zplug that demonstrates the use of various
tags.

```zsh
# Check if zplug is installed
[[ -d ~/.zplug ]] || {
  curl -fLo ~/.zplug/zplug --create-dirs https://git.io/zplug
  source ~/.zplug/zplug && zplug update --self
}

# Essential
source ~/.zplug/zplug

# Basic usage
#   The format is:
#     zplug "USERNAME/REPONAME"
#
# Make sure to use double quotes to prevent shell expansion
zplug "zsh-users/zsh-syntax-highlighting"

# Using various tags. Default value (shown in parentheses) is used if
# unspecified.

# "as" tag (default: plugin)
#   Values can be:
#       plugin, command
#
#   - plugin
#       zplug will source *.zsh or *.plugin.zsh files in root of the project
#       directory (by default, unless a pattern is specified with the "of"
#       tag).
#   - command
#       zplug will regard the plugin as UNIX command and add it to the $PATH.
#
# as:plugin
zplug "mollifier/zload", as:plugin
# Same as:
zplug "mollifier/zload"
# as:command
zplug "k4rthik/git-cal", as:command

# "of" tag (default: "*.zsh")
#   Use this tag if the file(s) you want to source do not match the default
#   pattern or if there is a directory that you want to add to your PATH.
#
# Source a file that aren't .zsh files
zplug "rupa/z", of:z.sh
# Specify relative directory to add to PATH
zplug "rcmdnk/sentaku",      as:command, of:bin
# Source someone else's zshrc
zplug "tcnksm/docker-alias", of:zshrc
# Use someone else's commands
zplug "Jxck/dotfiles",       as:command, of:"bin/{histuniq,color}"

# "from" tag (default: github)
#   Values can be:
#     github, bitbucket, oh-my-zsh, gh-r, gist
#
#   - github
#       if the repo is hosted on GitHub.
#   - bitbucket
#       if the repo is hosted on Bitbucket.
#   - oh-my-zsh
#       use plugins included in Oh My Zsh
#   - gh-r
#       grab binaries from GitHub Releases.
#   - gist
#       use file on GitHub Gist
#
# from:gh-r
zplug "peco/peco",          as:command, from:gh-r
zplug "monochromegane/hoi", as:command, from:gh-r, of:"darwin_amd64"
# from:oh-my-zsh
# Note: see also the "nice" tag section
zplug "plugins/git",  from:oh-my-zsh, as:plugin
zplug "plugins/brew", from:oh-my-zsh
# from:gist
zplug "b4b4r07/79ee61f7c140c63d2786", from:gist, as:command, of:"*.sh"

# "at" and "commit" tags
#   at: or commit: tags lets you specify the branch/tag or the commit that you
#   want to use.
# branch/tag (at:) and commit (commit:) support
# Note: commacd is only available for bash, but shown for the sake of demo
zplug "shyiko/commacd",     at:develop
zplug "mollifier/anyframe", commit:4c23cb60
zplug "petdance/ack2",      as:command, at:2.14

# "file" tag
#   Use this tag if you have a specific name that you want to install the
#   plugin as.
#
# "if" tag
#   source or add to $PATH only if the conditions are met.
#
# Install if jq command is not installed and rename JSON.sh to jq
zplug "dominictarr/JSON.sh", if:"! which jq", file:jq
# Install if jq is available
zplug "b4b4r07/emoji-cli",   if:"which jq"
# Use lib/clipboard plugin only on Mac
zplug "lib/clipboard", from:oh-my-zsh, if:"[[ $OSTYPE == *darwin* ]]"

# "do" tag
#   Specify the commands to run after installation/update.
#
# Install the n command
zplug "tj/n", do:"PREFIX=$ZPLUG_HOME make install"
# But this is probably a better choice
zplug "tj/n", as:command, of:bin/n
# Make all .sh files executable and add them to PATH
zplug "b4b4r07/hello_bitbucket", \
    as:command, \
    from:bitbucket, \
    do:"chmod 755 *.sh", \
    of:"*.sh"

# "frozen" tag (default: 0)
#   Don't update unless explicitly specified.
zplug "b4b4r07/enhancd", frozen:1, at:v1

# "nice" tag (default: 0)
#   Set the priority of the plugin. Plugins with higher niceness are loaded
#   after plugins with lower niceness. Niceness of 10 or higher results in
#   plugins being loaded after compinit is called.
#
# "ignore" tag
#   Specify file(s) to ignore, relative to the project root. For oh-my-zsh
#   plugins (i.e. when using from:oh-my-zsh), the project root is
#   $ZPLUG_HOME/repos/robbyrussell/oh-my-zsh
#
#   There is no need to specify the ignore tag if the plugin directory you
#   want to load doesn't have any *.zsh files (e.g. only has files that start
#   with an underscore like _foo for completion).
#
# plugins/golang is a completion plugin written in a .zsh file. There is no
# need to source oh-my-zsh.sh in the project root directory, which overrides
# environment variables and adds functions (see issue #56 for details).
zplug "plugins/golang", from:oh-my-zsh, ignore:oh-my-zsh.sh, nice:10
# Source after compinit to enable completion
zplug "knu/z", of:z.sh, nice:10
# There are no .zsh files in plugins/adb so no need to specify nice or ignore
zplug "plugins/adb", from:oh-my-zsh

# Now a recap!
# What does this do?
zplug "junegunn/fzf-bin", \
    from:gh-r, \
	at:0.11.0, \
    as:command, \
    of:"*darwin*amd64*", \
    file:fzf
# It grabs the binary of fzf-bin version 0.11.0 from GitHub Release and uses
# the file that matches "*darwin*amd64" as a command called fzf!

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

### Other people's settings

- [mijime/dotfiles](https://github.com/mijime/dotfiles/blob/d10b40d448aa1387e856aaace2fc1ca3cd8fe2af/.zshrc)
- [jedahan/dotfiles](https://github.com/jedahan/dotfiles/blob/5e05999eb01def82da4b7bade27e7568e1c202cb/home/.zshrc)
- [Shougo/shougo-s-github](https://github.com/Shougo/shougo-s-github/blob/64d1ff893c12439bb0bfdd30b7e48519f8b5711b/.zshrc)
- [vysakh0/dotfiles](https://github.com/vysakh0/dotfiles/blob/7e7df323709a967ce2a3a44a5fedd78b1245f5ae/zsh/zplug.zsh)
- [yutakatay/dotfiles](https://github.com/yutakatay/dotfiles/blob/a9c1dad2b2e72e49445025b3866c08cf3bcffc00/.zshrc.zplug)
- [apod/dotfiles](https://github.com/yutakatay/dotfiles/blob/a9c1dad2b2e72e49445025b3866c08cf3bcffc00/.zshrc.zplug)
- [YOwatari/dotfiles](https://github.com/YOwatari/dotfiles/blob/707602e0b6815ea11c41e2dd5455554997fa6a0a/.cider/symlinks/zsh/.zshrc)
- [miy4/dotfiles](https://github.com/miy4/dotfiles/blob/1227c28d6c4bab288f7aec2f730ae1b61dfaa081/zshrc#L260-L283)
- [tasuten/dotfiles](https://github.com/tasuten/dotfiles/blob/2f1e1ccd5498228b01e53f2ed6ea73f02ec4a78e/.zshrc#L133-L151)
- ...
