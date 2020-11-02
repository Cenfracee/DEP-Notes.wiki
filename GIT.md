### Configuration commands
List configuration
```
git config --[system][global][local] --list
```
Add configuration
```
git config --[system][global][local] --add<config.name> <config.value>
```
Remove configuration
```
git config --[system][global][local] --unset<config.name>
```

example:
```
git config --global --add  user.name "Sathimantha Malalasekera"
git config --global --add  user.email "sathimantha@gmail.com"
git config --global --add core.editor gedit
git config --global --list
```



### Common commands
Initialize new git
```
git init
```
Status
```
git status
```
Should show if there are untracked files or if worktree is clean.
### Adding and commiting
Add all
```
git add .
```
Commit with message
```
git commit -m "Commit message"
```
commit
```
git commit
```
Add and commit at once. ***This does not commit [untracked]() files**
```
git commit -am "Commit message"
```



### Comparing
Compare current with indexing stage
```
git diff [[--]file name]
```

