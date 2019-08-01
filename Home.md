Welcome to the hello-world wiki!

# GitHub

## How to connect to multiple instances of GitHub on one computer
```
$ mkdir ~.ssh # if it does not already exist
# create a key for each git account
$ ssh-keygen -t rsa -C "email@email.com" -f "file_name"
```
Add key to GitHub
Settings --> SSH and GPG keys --> New SSH key --> Add key

```
x = email
y = name of ssh key file to be generated
$ ssh-keygen -t "x" -f "y"
```

```
# Variables
email@email.com

# Commands
git config --global user.email "email@email.com"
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