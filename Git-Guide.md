This is a small git guide with seven components:

1) Creating a fork of Goma

2) Setting up remotes

3) Fetching a remote

4) Creating a local working branch

5) Committing changes

6) Pushing to your fork

7) Preparing for and issuing a pull request

The goal is to make this an easy to use guide.  Everyone that is actively developing Goma should have a personal fork where they maintain working branches.  It is always a good idea to keep these up-to-date, just in case a machine is hacked and has to get wiped.  On top of that, if you have code that isn't ready for the master but you want someone else to take a look, then they can access your code from your fork.  

With that said, everyone who doesn't have a fork of Goma should at least do parts 1 and 2. Parts 3-6 are here for reference, but they are pretty minimal and don't provide too much insight into git's inner workings.  Part 7 is the most important, and should be the one that you reference before attempting to make changes to the master.  Hopefully, this takes some of the pain out of the process of making changes to Goma. 

## 1) Creating a fork of Goma

This part will walk you through creating a fork of Goma on github.

Login or make an account on github

Go to the goma [github](https://github.com/goma.goma.git)

Click the fork button on top right, making sure to fork to your user name

Congrats, you just forked a copy of goma and created a personal repository.

## 2) Setting up remote branches

This is kind of optional, but makes it easier to access stuff on github.  You can skip over this if you like to type urls into the terminal over and over.

Open a terminal and cd to where you keep your Goma git repository

If you don't have a Goma git repository set up, cd to the directory where you would like keep Goma.  Use:

`git clone https://github.com/goma/goma.git`

to create a git repository with the current copy of goma.  This will also add the remote origin for you.  In your git repository directory use:

`git remote -v`

This shows you what remotes you have setup.

The next steps assume you did not set up any remotes prior to now.  

`git remote add origin https://github.com/goma/goma.git`

This sets up a remote called origin that points to the goma repository.  This is useful for keeping you local copy of the master up-to-date.  Next, use:

`git remote add remote_name https://github.com/user_name/goma.git`

This adds another remote called remote_name that points to your personal fork.  Be sure to double-check the url which you can find on your fork's github page.

If you don't like your remote branch's local name, you can use

`git remote remove remote_name`

to remove the remote and then re-add with your newer, fancier name.

## 3) Fetching a remote
There are a few different ways to do this, but this is the easiest way: 

`git fetch remote_name remote_branch:local_branch`

This will create a local copy of remote_branch from remote_name in a branch called local_branch.

An example using what we set up from above is:

`git fetch origin master:new_master`

This creates a local copy of goma/master named new_master.  Be a little careful with this, since it will overwrite any local branch named new_master.

## 4) Creating a new local working branch

`git checkout new_master` 

This switches to your local branch new_master from above.

`git branch working_branch`

This creates a copy of new_master with the idea that it is your working branch.  That is, all changes you make will be made on this branch.

`git checkout working_branch`

Now you are on your working_branch.  Feel free to repeat this process as many times as you like, as git branches are cheap.  

Typically, you would have a working branch for each separate project you would like to work on for Goma.  It is also a good idea to keep a local copy of the master for debugging purposes, and if you ever want to run Goma, you can load up the master branch instead of having to maintain a separate Goma directory.

If you want to get rid of a branch, use:

`git branch -d unnecessary_branch`

You may have to use:

`git branch -D unnecessary_branch`

This should be the case if this branch wasn't fully merged into the other branches.  Be careful and make sure you really do not need that branch any more before doing this.

## 5) Committing changes

After you make changes, you need to commit them.  This keeps track of all changes made in a git log/history.  It is a good idea to commit often, and there really is no such thing as too many commits on a working branch.  Doing this allows you to keep track of the incremental changes you make, which may help with debugging if you can narrow down the range of code causing problems.

`git status`

This shows what files have been changed on the current branch.  Before creating a commit, we need to stage the changes.  There are two ways to go about this.  The first is somewhat tedious, but allows you to be more careful about your commit:

`git add file_name`

for each file that was changed and you wish to stage for the commit.  If there are files you changed but do not wish to commit, e.g. Makefiles, use:

`git checkout -- file_name`

this will revert the file back to what it was in the last commit.  After you have staged or unstaged all of the changed files, we are ready to commit.

`git commit`

This will prompt you to enter a commit message logging what changes were made.  

The second way of committing changes is less tedious.  Use:

`git commit -a -m "Your message"`

to commit all changes made.  Be careful and double-check `git status` before you run this.

## 6) Pushing to a remote

This is pretty straightforward, but can get messy if you don't keep a clean git history.  You should only be pushing changes to your personal fork and should never push to the Goma repository directly.  It is a good idea to push to your fork often, likely after each new commit.  This allows you to have a remote backup, as well as use some of github's features for inspecting code.

The next step assumes you have committed everything you wish to push.

`git push remote_name working_branch`

where working_branch is the branch we want to push. This will push your working_branch to an identically named branch in remote_name.  If you already have a copy of the working_branch in remote_name, this will update that branch rather than make a new branch.  

If you changed the git history/log, this may throw errors.  There are a few ways to get around push errors.  The first is to use:

`git pull remote_name remote_branch`

This will fetch the remote version of the branch and merge it with your current branch.  The merge may throw conflicts.  Fix the conflicts and then push again.  

If you purposefully changed the history, you could also create a new branch indicating that and push the new branch.  This is the easiest way to take care of this, and you can always delete unnecessary branches later.

The last and least desirable way around this is to use:

`git push --f remote_name`

This forces the push and overwrites the branch in remote_name.  Be very careful when using this and should be avoided unless you really, really like the branch name you came up with.

## 7) Preparing for and issuing a pull request

Any changes made to Goma must be done through a pull request on github.  This allows for another set of eyes to look at your code.  The following prepares your branch for a pull request with a cleaned-up git history.

The next steps assume you have committed all changes and have at least two local branches, an up-to-date master and your working_branch.  First make a copy of the master:

`git checkout master`

`git branch pull_request_branch`

`git checkout pull_request_branch`

Next we will use the merge command to merge the working_branch into the pull_request_branch.  In addition, we would like for the commits from your working_branch to be "squashed" into a single commit.  There are two ways to do this.  The first is to merge and then rebase.  This gets tedious if you have lots of commits or merge conflicts, and people have had trouble accomplishing this in the past.  The second is to merge using the squash option.  While on pull_request_branch use:

`git merge working_branch --squash`

This will merge working_branch into pull_request_branch, but it won't necessarily create a new commit.  Use:

`git status`

and double-check the staged files as well as any merge conflicts. If there are conflicts, resolve them.  After the git status and possible conflict resolution, use:

`git commit`

which will prompt you to create a commit message.  Now, let's look at the git history:

`git log`

This should show the same as the master's git log with one additional commit.  Next, push pull_request_branch to you fork:

`git push remote_name`

This may be one of those situations where a force push is required if you don't like to get creative with branch names.  Now, you need to issue a pull request on github:

Login to github

Go to your fork's page and switch to pull_request_branch

Click compare, review, and pull request

Look over your code in github

Click new pull request

It isn't absolutely necessary, but it would be nice if you left a comment on the pull request stating how you tested your code, e.g. guts or some other benchmark problem.  After that, someone will get back to you with comments, or your code will be merged if everything looks good.
