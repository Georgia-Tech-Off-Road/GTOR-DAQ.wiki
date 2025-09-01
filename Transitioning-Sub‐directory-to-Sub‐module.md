# Transitioning a Sub-directory to a Sub-module

To transition a sub directory to a sub-module, I used ``git filter-repo``. ``git filter-repo`` is a 3rd party tool for managing and rewriting the history of a git repository. Despite being a 3rd party tool, it is actually recommended for use on the official Git website! The overview of my process for transitioning a sub-directory to a sub-module is as follows

1. Clone the repository of the target sub-directory fresh from its remote
1. Run ``git filter-branch --subdirectory-filter <subdirectory name>``. This will take a single subfolder and place it in the root directory of a new repo. If you need more fine grained control (ex. pulling files from multiple directories), read the [documentation](https://www.mankier.com/1/git-filter-repo#) for git repo-filter. In particular look at ``--path`` and ``--path-rename`` options.
1. Create an new repository in GitHub, and add that remote url to your modified local repository.
1. Push to the remote
1. You now have a new GitHub repository with filtered history from a larger repository. You can now add it just as you would any sub-module. Here is a good [article](https://github.blog/open-source/git/working-with-submodules/) for this.
