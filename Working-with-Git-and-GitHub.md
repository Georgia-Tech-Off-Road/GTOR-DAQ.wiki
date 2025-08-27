# Overview

Git and GitHub are two tools that are integral to our version control ("VC") system. VC is an absolute necessity for many reasons, but in a summary, it allows for fast-paced, experimental development to take place, with the assurance that faulty code can be rolled back to stable code. The version control system we -- and almost everyone else -- uses is called git. Git keeps track of files and their changes in history over time. Git, however, is a local program, you need a way to share your changes to the rest of the team. That is where GitHub comes in. GitHub is a cloud repository (Somewhat akin to Google Drive for code) so that we push (upload) and pull (download) our changes and those of teammates for a cohesive development environment. 

To reiterate, git tracks version history and can allow us to rollback changes etc. GitHub host this version history in a central place for synchronization, as well as doing some other cool features (CI, pull requests, etc.). This guide will give you a quick rundown for installing and working with git and Github, we have another [guide](https://github.com/Georgia-Tech-Off-Road/GTOR-DAQ/wiki/Development-Guide) that explains our conventions for version control. To be very clear, you are not expected to learn all of this by yourself, these guides help provide a foundation and common knowledge to carry through for future DAQ teams, you should always ask senior teammates for help.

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

## Setting up Git

### Configure your global identity
Run these commands in your choice of terminal, adjusting for your name and email of course! Any commits you create with git will have this information immutably baked into it.  
```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

### Adding SSH Keys to Your Account

SSH keys are an RSA generated public-private key set that allows for secure connection and identity verification with any server, such as GitHub. If you are only planning on using GitHub Desktop, you may skip this step and the rest of the guide. If you ever plan on using git on the command line, you will need to do this. Please follow [this guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) for generating an ssh key, adding it to ssh-agent, and then associating the public key with your GitHub account:

### Cloning the repository to your machine:

In your terminal (aka. Powershell / Git Bash / Command Prompt (Please avoid this last one)) type in this:

```
$ git clone --recurse-submodules git@github.com:Georgia-Tech-Off-Road/GTOR-DAQ.git
```
This will clone (download all the files) for this git repo. The ``--recurse-submodules`` is important to download all of the content in our [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).


## Basic Git

### Git Add

``$ git add <pathspec> `` adds a file, or changes to a file made, into the staging area.  ``<pathspec>`` refers to a file, text that can pattern math to files ex. ``*.cpp``, or some series there of. The staging area is a series of changes to be added to the next commit. 

#### Examples

##### Add file

```
# Add main.cpp to the staging area
$ git add main.cpp
```

##### Add With Pattern Matching

```
# Add all files ending in .cpp in the src directory
$ git add src/*.cpp
``` 

##### Add Multiple Files
```
# Adds file1.txt and file2.txt to the staging area
$ git add file1.txt file2.txt
```

### Git status
``git status`` shows the status of the staging area among a lot of other useful information. You'll be typing this command a lot.
#### Example
```
# What git status might look like running in our main repo
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .claude/
        .profile
        00 Libraries/ADC/
        00 Libraries/CommboardTransmissionLibrary/.gitignore
        00 Libraries/CommboardTransmissionLibrary/LICENSE.txt
        00 Libraries/CommboardTransmissionLibrary/README.md
        00 Libraries/CommboardTransmissionLibrary/examples/
        00 Libraries/CommboardTransmissionLibrary/library.properties
        00 Libraries/CommboardTransmissionLibrary/src/
        00 Libraries/CommboardTransmissionLibrary/version.txt
        04 Sensors/.$DataStorageSystem.drawio.bkp
        05 DAQ Pack/DaqPackCode/Test/
        07 Data Translation/2019-1-1 0_0_1.txt
        07 Data Translation/2025-5-2 20_15_40.txt
        07 Data Translation/2025-5-3 10_35_20.txt
        07 Data Translation/Configs/defaultConfig copy.txt
        07 Data Translation/CppProperties.json
        07 Data Translation/LocalTestFiles/
        10 Analytics Website/live-data-test/
        8 Libraries/
        DartConfiguration.tcl
        Testing/
        build/
        "ersalariDocumentsArduinolibrariesAdafruit_BNO055C\357\200\272UsersalariDocumentsArduinolibrariesAdafruit_BNO055"
        lib/

nothing added to commit but untracked files present (use "git add" to track)
```

### Git commit 

``git commit`` takes all the changes in the staging area and associates them together with a commit. Each commit has a unique SHA id to identify it. 

```
git commit
# Takes all changes in staging area and creates a commit from them. Opens a text editor to specify title (1st line), and commit message (3rd line onward).
```

### Git Branching

If you read our [development guide](https://github.com/Georgia-Tech-Off-Road/GTOR-DAQ/wiki/Development-Guide) you'll see that we use trunk-based development. This is a strategy that uses branches *all the time*. You do not know what branches are yet, but you will once you complete the levels 1-8 of [https://learngitbranching.js.org/](https://learngitbranching.js.org/). If you are CS major you should complete levels 1-15. Remember that git is fundamentally about organizing and working with file changes. Each this tutorial has you run a basic ``git commit``, imagine that in a real setting you would have actual, very important file changes, that you are lumping into a commit.

### Git Remotes

This is the final section! So far everything you have done with git has been locally, on your own computer. Obviously, to collaborate as a team, there needs to be some way to share our commits and branches with each other. For this we use GitHub. GitHub stores a copy of your repository in the cloud in a way that is easy to read and write to. The workflow for sharing your changes with teammates goes as follows:
1. You *push* your commits to update GitHub's copy of the repository
1. Your teammates *pulls* from GitHub to update their local version of the repo

Managing GitHub is more of a software team problem, so it is beyond the scope of this article. Here we teach only some basic commands to interact with GitHub to collaborate with teammates

``$ git remote`` is your access point to managing remote repos, like GitHub. If you run ``$ git remote --help`` you should see a list of all available commands. The most useful commands is ``$ git remote -v`, which will list details of all remotes (generally only one) and their urls. 

This should be the result you get when your run ``git remote -v`` on the GTOR-DAQ repository:
```
$ git remote -v
origin  git@github.com:Georgia-Tech-Off-Road/GTOR-DAQ.git (fetch)
origin  git@github.com:Georgia-Tech-Off-Road/GTOR-DAQ.git (push)
```

#### Git push

Pushing updates the remote repository (i.e this GitHub repo) with all new commits. Often you will see tutorials reccommend to use this command:
```
git push
```
However, potentially, depending on config settings, this may push all new commits in *all branches* to the remote. This may or may not be safe or what you intend. It can be a good habit to push to the remote like this:
```
git push <remote-name> <branch-name>
```
Because this repo's remote name should always be origin, the command will look as so:
```
git push origin <branch-name>
```


#### Git pull
To update your local version of the repository, run ``git pull``. This will update your local code with the remote's version. If there is a conflict, two edits to the same part of a file or folder, then things can get messy. If this is the case you will know it, git will spit out a nasty error message, please ask a more senior member of the team for help!

## Further Resources

Here is a compilation of further resources on git that may useful, specifically for software team members:

### DAQ Specific
- [Development Guide](https://github.com/Georgia-Tech-Off-Road/GTOR-DAQ/wiki/Development-Guide)
### Global
- [Pro Git 2nd Edition](https://git-scm.com/book/en/v2)




