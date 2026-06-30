Local gitignore file (not versioned):

    .git/info/exclude

Checking out another branch's files without switching HEAD

    git checkout <commit-hash> .

Compact log (just commit id and subject):

    git log --pretty=format:"%H %s"