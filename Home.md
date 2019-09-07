Welcome to the hello-world wiki!

# GitHub

## How to connect to multiple instances of GitHub on one computer

### 1. Check SSH configuration

*Note: variables are marked with "****" and should be replaced
**IMPORTANT**: Make sure you use the email provided in your git "settings" in the "Keep my email addresses private" section

```
$ mkdir ~/.ssh # if it does not already exist

# create a key for each git account
$ ssh-keygen -t rsa -C "****@gmail.com" -f "****_rsa"
```
### 2. Add key(s) to corresponding GitHub account
Settings --> SSH and GPG keys --> New SSH key --> Add key

```
# check ssh key list
$ ssh-add -l 

# clears all ssh keys from ssh-agent
$ ssh-add -D

# add ssh key to agent (only ONE at a time)
$ ssh-add ~/.ssh/****_rsa

```

### 3. Test success/failure
```
# clone repository
$ git clone git@github.com:********************

# check config user.name
$ git config user.name

# check config user.email
$git config user.email

# create test file and push
$ touch test.txt
$ git add .
$ git commit -m "test"
$ git push
```

### 4. Troubleshooting
```
# If you get the following error, please use the commands to reset the email

! [remote rejected] master -> master (push declined due to email privacy restrictions)
error: failed to push some refs to

$ git config --global user.email "****@gmail.com"
uncommit and try again
```

### Useful links
[Managing Multiple GitHub Accounts](https://www.freecodecamp.org/news/manage-multiple-github-accounts-the-ssh-way-2dadc30ccaca/)

[Aliases](http://kurtdowswell.com/software-development/git-bash-aliases/)

[Documenting](https://guides.github.com/features/wikis/)

[Markdown](https://guides.github.com/features/mastering-markdown/)

[Pro Git Book](https://git-scm.com/book/en/v2)


# Postgresql
```
# find all connections to db
SELECT * FROM pg_stat_activity;

# How to drop database when there are active connections

# 1. connect to other db
psql mydb

# 2. Make sure no one can connect to the db

/* Method 1: update system catalog */
UPDATE pg_database SET datallowconn = 'false' WHERE datname = 'otherdb';

/* Method 2: use ALTER DATABASE. Superusers still can connect!
ALTER DATABASE otherdb CONNECTION LIMIT 0; */

# 3. Force disconnection of all active clients
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'otherdb';

# 4. Drop database
DROP DATABASE otherdb;
```
[source link](https://dba.stackexchange.com/questions/11893/force-drop-db-while-others-may-be-connected)