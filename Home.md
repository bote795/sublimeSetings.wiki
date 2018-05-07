Welcome to the sublimeSetings wiki!

bash scripts to add to bash_profile:
* https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash
* https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh
```bash
export GIT_PS1_SHOWDIRTYSTATE=true 
export GIT_PS1_SHOWUNTRACKEDFILES=true 
export GIT_PS1_SHOWCOLORHINTS=true 
export PROMPT_COMMAND='__git_ps1 "\W" "\\\$ "'
```