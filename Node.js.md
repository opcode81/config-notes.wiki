# Version Manager: fnm

Installation:
* Windows: `winget install Schniz.fnm`
* Posix: `curl -fsSL https://fnm.vercel.app/install | bash`

Configure for Git-Bash:

    eval "$(fnm env --use-on-cd --shell bash)"
    source ~/.bashrc

Installing the latest node version

    fnm install --lts
    fnm use --lts
    node -v
