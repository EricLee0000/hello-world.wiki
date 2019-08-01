Welcome to the hello-world wiki!

# GitHub

## How to connect to multiple instances of GitHub on one computer

### Check SSH configuration

**** should be replaced

```
$ mkdir ~/.ssh # if it does not already exist

# create a key for each git account
$ ssh-keygen -t rsa -C "****@gmail.com" -f "****_rsa"
```
Add key(s) to corresponding GitHub account
Settings --> SSH and GPG keys --> New SSH key --> Add key

```
# check ssh key list
$ ssh-add -l 

# clears all ssh keys from ssh-agent
$ ssh-add -D

# add ssh key to agent (only ONE at a time)
$ ssh-add ~/.ssh/****_rsa

```

### Test success/failure
and make sure that it is right
```
# clone repository
$ git clone git@github.com:********************

# check config user.name
$ git config user.name

# check config user.email
$git config user.email
```
Create test file and push

### Troubleshooting
```
 ! [remote rejected] master -> master (push declined due to email privacy restrictions)
error: failed to push some refs to

git config --global user.email "****@gmail.com"
git rebase -i
git commit --amend --reset-author
git rebase --continue
git push
```

### Useful links
[Managing Multiple GitHub Accounts](https://www.freecodecamp.org/news/manage-multiple-github-accounts-the-ssh-way-2dadc30ccaca/)

[Aliases](http://kurtdowswell.com/software-development/git-bash-aliases/)

[Documenting](https://guides.github.com/features/wikis/)

[Markdown](https://guides.github.com/features/mastering-markdown/)

[Pro Git Book](https://git-scm.com/book/en/v2)