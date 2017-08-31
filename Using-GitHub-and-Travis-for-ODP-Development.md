# Resources
1. Main ODP Repo: https://github.com/linaro/odp
2. [Maxim's Intro Presentation from BUD17](https://docs.google.com/presentation/d/1tYvw4R0sAAZZJrgUHV_2TtNzKbrUNEWahyVSL6jD3iE/edit#slide=id.g1cbe415cb7_0_0)

# GitHub Setup (only need to do this once)
1. Create Github account (if needed)
2. You can use your personal GitHub account for ODP work
3. If you already have a GitHub account you use for non-Linaro activity, you may wish to create a separate GitHub account just for your Linaro work. The choice is yours.
4. Login to your GitHub account.
5. Go to the ODP Git Repo: https://github.com/linaro/odp
6. Use the Fork Button to create a fork in your GitHub account

# Travis Setup (only need to do this once)
1. Login to travis (https://travis-ci.org) using your GitHub userid/password. Or gmail login if you use gmail to login to github.
2. From your profile page (https://travis-ci.org/profile/<your github name> flip the switch activating Travis for your ODP fork.

At this point, whenever you push to your fork, Travis will run regressions on it and give you a report of any problems with your patches.

# Creating a working clone
1. From your Linux development system create a clone of your fork of ODP
git clone https://github.com/<yourgithubname>/odp myodp.git
cd mygit.git
2. Create a remote to track the main ODP repo:
git remote add upstream https://github.com/linaro/odp.git
You can add other remotes as needed if you want to work with forks owned by other team members. The name of the remote is of your choosing.

After you do this: 'git remote -v' shows:

`origin: https://github.com/<yourgithubname>odp.git (fetch)`

`origin: https://github.com/<yourgithubname>odp.git (push)`

`upstream: https://github.com/linaro/odp.git (fetch)`

`upstream: https://github.com/linaro/odp.git (push)`

# Updating your fork
git pull upstream master
git rebase

# Creating a new branch for development and Pushing commits to your fork
It's recommended to have separate branch for each developed feature. Then create pull request for that branch. Like branch master_bug_123 --> Linaro/odp.git/master, other work can be in separate pull request and in separate branch like master_feature_a --> Linaro/odp.git/master

# Creating a Pull Request
There is no any difference between ODP and any other project hosted on github. To create it you need to open your ODP clone web page and click button Create pull request. For more detail refer to github official documentation: [https://help.github.com/articles/about-pull-requests/](https://help.github.com/articles/about-pull-requests/)
