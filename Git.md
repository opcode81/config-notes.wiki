Local gitignore file (not versioned):

    .git/info/exclude

Checking out another branch's files without switching HEAD

    git checkout <commit-hash> .

Compact log (just commit id and subject):

    git log --pretty=format:"%H %s"

## WSL Setup

Difftool setup with VSCode:
```
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff "$LOCAL" "$REMOTE"'
```

VSCode is auto-installed the first time you enter `code` into the shell.