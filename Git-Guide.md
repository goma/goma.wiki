This is a small git guide with three components:

1) Creating a fork of Goma

2) Pushing to your fork

3) Preparing for and issuing a pull request

The goal is to make this an easy to use guide.  Everyone that is actively developing Goma should have a separate/personal fork where they maintain working branches.  It is always a good idea to keep these up-to-date, just in case a machine is hacked and has to get wiped.  On top of that, if you have code that isn't ready for the master but you want someone else to take a look, then they can access your code from your fork.  

With that said, everyone who doesn't have a fork of Goma should at least do part 1, and also part 2 if you have new code you would like to keep. Part 3 is for when you think your changes are ready for the master.

## Creating a fork of Goma

This part will walk you through creating a fork of Goma on github, as well as setting up local changes so you can push/pull from this fork.

1) Login or make an account on github

2) Go to the goma [github](https://github.com/goma.goma.git)

3) Click the fork button on top right

Congrats, you just forked a copy of goma and created a personal repository.  Next, let's setup your local configuration to use this fork so you can push/pull branches.

## Setting up remote branches
This is kind of optional, but makes things easier for accessing stuff on github.  You can skip over this if you like to type urls into the terminal over and over.

1) Open a terminal and cd to where you keep your Goma git repository

2) `git remote -v`
This shows you what remotes you have setup

The next steps assume step 2 returned nothing, meaning you did not set up any remotes prior to now.  

3) `git remote add origin https://github.com/goma/goma.git`
This sets up a remote called origin we can grab stuff from.

4) `git remote add <remote_name> https://github.com/<user_name>/goma.git`
This adds another remote called <remote_name> that points to your personal fork.  <remote_name> is a placeholder for whatever you would like to call it, and be sure to double-check the url which you can find on your fork page on github.

5) If you don't like your remote branch's local name, you can use
`git remote remove <remote_name>`
to remove the remote and then re-add with you newer, fancier name.

## Fetching a remote
There are a few different ways to do this, but this is the easiest/least complicated way I have found. 

1) `git fetch <remote_name> <remote_branch>:<local_branch>`
This will create a local copy of <remote_branch> from <remote_name> in a branch called <local_branch>.

An example using what we set up from above is:

`git fetch origin master:master_origin`
This creates a local copy of goma/master named master_origin.  Be a little careful with this, since it will overwrite any local branch named master_origin.
