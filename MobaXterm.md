
# Add binaries (from old MobaXterm version)

[Download binaries](http://www.power-xs.net/opcode/temp/listing/software/MobaXterm-slash-bin.7z) (from MobaXterm/slash/bin folder of an old version) and extract them to `~/bin/MobaXterm/slash/bin/`.

# .bashrc

```
clear

source ~/dev/python/genpathextaliases/pathextAliases.sh

alias ll="ls -l"
alias cd..="cd .."
alias ..="cd .."
alias dir="ll"
alias dev="cd ~/Dev"
alias web="cd ~/Dev/Web"
alias gti=git

source /C/ProgramData/Miniconda3/etc/profile.d/conda.sh

# make sure rsync uses 
export RSYNC_RSH="C:\Progra~1\PuTTY\plink.exe"

# add old MobaXterm binaries to path
export PATH=$PATH:~/bin/MobaXterm/slash/bin
``` 

# .bash_profile

Add inclusion of `.bashrc`

```
if [ -f ~/.bashrc ]; then . ~/.bashrc; fi
```