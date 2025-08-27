# Overview

Git and GitHub are two tools that are integral to our version control ("VC") system. VC is an absolute necessity for many reasons, but in a summary, it allows for fast-paced, experimental development to take place, with the assurance that faulty code can be rolled back to stable code. The version control system we -- and almost everyone else -- uses is called git. Git keeps track of files and their changes in history over time. Git, however, is a local program, you need a way to share your changes to the rest of the team. That is where GitHub comes in. GitHub is a cloud repository (Somewhat akin to Google Drive for code) so that we push (upload) and pull (download) our changes and those of teammates for a cohesive development environment. To reiterate, git tracks version history and can allow us to rollback changes etc. GitHub host this version history in a central place for synchronization, as well as doing some other cool features (CI, pull requests, etc.). This guide will give you a quick rundown for installing and working with git and Github, we have another [guide](https://github.com/Georgia-Tech-Off-Road/GTOR-DAQ/wiki/Development-Guide) that explains our conventions for version control. To be very clear, you are not expected to learn all of this by yourself, these guides help provide a foundation and common knowledge to carry through for future DAQ teams, you should always ask senior teammates for help.

## Downloading Git
Download the version of git appropriate for your operating system: [https://git-scm.com/](https://git-scm.com/)

Once you have downloaded git, open PowerShell/Command Prompt /Git Bash and enter the following:
```
git --version
```
You have installed git properly if you see something like this (exact version doesn't matter):
```
git version 2.49.0.windows.1
```

## Git Basics

## Adding SSH Keys to Your Account

SSH keys are an RSA generated public-private key set that allows for secure connection and identity verification with any server, such as GitHub. If you are only planning on using GitHub Desktop, you may skip this step and the rest of the guide. If you ever plan on using git on the command line, you will need to do this. Please follow [this guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) for generating an ssh key, adding it to ssh-agent, and then associating the public key with your GitHub account:

### Cloning the repository to your machine:

In your terminal (aka. Powershell / Git Bash / Command Prompt (Please avoid this last one)) type in this:

```
git clone --recurse-submodules git@github.com:Georgia-Tech-Off-Road/GTOR-DAQ.git
```
This will clone (download all the files) for this git repo. The ``--recurse-submodules`` is important to download all of the content in our [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).
