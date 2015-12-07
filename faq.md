# FAQ

## Requirements

- **Zsh**

    zplug is known to work with Zsh 4.3.9 or above.

- **Git**

    Most of the features should work with Git 1.7 or above.

- **Misc**
   - `curl`/`wget` for getting from GitHub Releases

## Migrating from other plugin managers

<table>
<thead>
<tr>
<th>
antigen
</th>
<th>
zplug
</th>
</tr>
<tr>
<td>
<pre>
source ~/.antigen/antigen.zsh
antigen bundle zsh-users/zsh-syntax-highlighting
antigen bundle zsh-users/zsh-completions
antigen apply
</pre>
</td>
<td>
<pre>
source ~/.zplug/zplug
zplug zsh-users/zsh-syntax-highlighting
zplug zsh-users/zsh-completions
zplug load
</pre>
</td>
</tr>
</table>