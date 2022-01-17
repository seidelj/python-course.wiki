The instructions taken from [github documentation](https://docs.github.com/en/get-started).

# Set up git

## Download and install

### Linux

```
sudo apt install git-all
```

### macOS

```
$ git --version 
```
If you don't have it installed already, it will prompt you to install

### Windows

Go to [https://git-scm.com/download/win](https://git-scm.com/download/win)


## Set your username in Git

macOS and Linux users can run the following command lines from the Terminal app.  Windows users should run the commands using Git Bash.

Set a Git username
```
git config --global user.name 'Joe Seidel'
```

Confirm that you have set the username correctly

```
git config --global user.name
> Joe Seidel
```

## Set your email address on GitHub

If you haven't created a GitHub account, you'll need to do this now.

[Instruction](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-user-account/managing-email-preferences/setting-your-commit-email-address)

If you haven't enabled email address privacy, you can choose which verified email address to author changes with when you edit, delete, or create files or merge a pull request on GitHub. If you enabled email address privacy, then the commit author email address cannot be changed and is <username>@users.noreply.github.com by default.

Otherwise you can add an email through your Github account's settings.

## Setting your commit email address in Git

macOS and Linux users should run the following commands in Terminal.  Windows users should use Git Bash.

1.  Set an email address in Git. You can use your GitHub-provided no-reply email address or any email address.
```
$ git config --global user.email "email@example.com"
```

2. Confirm that you have set the email address correctly in Git:
```
$ git config --global user.email
email@example.com
```

## Authenticating with GitHub from Git

When you connect to a GitHub repository from Git, you'll need to authenticate with GitHub using either HTTPS or SSH.  These instructions will cover HTTPS using GitHub CLI.

1. Install GitHub CLI

```
conda install gh --channel conda-forge
```

2. In the command line, enter `gh auth login`, then follow the prompts.
    * When prompted for your preferred protocol for Git operations, select `HTTPS`.
    * When asked if you would like to authenticate to Git with your GitHub credentials, enter `Y`.

# Using Git

1. Create a new repository through the github.com interface in your web browser.  

2. Add the repository to your local machine.

```
git clone <https link>
```

3.  Move our python files to the directory created from the git clone command.

4.  Index them using git.  

Add the files to be indexed
```
git add . --all
```

Commit the changes
```
git commit -m "added python files"
```

5. Push them to the remote server

```
git push origin main
```

6.  Update our readme.md

7.  Update your local repo

```
git pull origin main
```

[Create a repo](https://docs.github.com/en/get-started/quickstart/create-a-repo)

## Updating your code

Once you've created your own repo, the commands I use most often are related to updating my repo with changes.  The steps are as follows.

1.  You need to index the changes.
```
$ git add . --all
```

2. Commit the changes with a comment 
```
$ git commit -m "some change or update you've made"
```

3. Push the changes to your remote repo.  The command below will take the code that exists on your local machine and put on your github.com repo.
```
$ git push origin main
```

## Branches

Branches allow you make commits to your code without affecting the main branch.  This is a useful feature when collaborating, since your changes may initially affect code that someone else is using.  Or if you are adding a new feature to a library, you may have a development branch that you work on first so people can still use the main branch without interruption or encountering errors.

When you have made changes to your code that you want commit under a new branch, for example `dev`.

```
$ git checkout dev
$ git add . --all
$ git commit -m "$ git commit -m "some change or update you've made for the dev branch"
$ git push remote dev
```

When you are ready to move the changes you've made in the dev branch to the main branch you use the `merge` command.

1. Switch the main branch
```
$ git checkout main
```

2. Merge the changes from the dev branch to the main branch.
```
$ git merge dev
```
