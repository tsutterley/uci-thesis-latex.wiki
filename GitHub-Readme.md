http://git-scm.com/book/en/  
https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf  
https://help.github.com/articles/good-resources-for-learning-git-and-github/    

#### Some Configurations  
```bash
git config --global core.editor vim
git config --global merge.tool vimdiff
git config --global alias.lola "log --all --graph --decorate --oneline --format='%C(auto)%h%d %s%Creset %C(bold blue)<%aE on %ad>%Creset %C(white)[%ar]%Creset' --date=short"
git config --global alias.stat "diff --staged --stat"
```

On Mac opendiff is installed with the Xcode development platform  
```bash
git config --global merge.tool opendiff
```

Listing configurations  
```bash
git config --list
```