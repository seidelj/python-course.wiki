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

[Create a repo](https://docs.github.com/en/get-started/quickstart/create-a-repo)

