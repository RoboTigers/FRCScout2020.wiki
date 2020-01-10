# Contributing to Github

If you'd like to make changes to the source code and have your changes available on the RoboTigers Heroku site then please follow these steps.

## Overview

**Fork & Pull Workflow**

We are using a simple [Fork & Pull Workflow](https://guides.github.com/activities/forking/). The way this works is that there are a number of repositories: The RoboTigers repository on Github, your Fork repository on Github, and a local repository on your laptop/PC. When your code is ready to be contributed back to RoboTigers you first commit your changes to your local repo and then push those changes to your Fork and finally you submit a Pull Request for the changes in your Fork to be merged into the RoboTigers repo.

**Git Remotes**

How do we manage all these repositories? Well our local git commands will work on our local git repository (git diff, git commit, etc) but how do we reach our Fork repo and the RoboTigers repo on Github? The answer is using "remotes" in git. The standard name for remotes you will need in a Fork & Pull workflow are "origin" and "upstream".

origin

When you did your clone of your fork, git automatically created for you a _remote_ to your Fork in Github; it is called **origin**. If you use the `git remote -v` command you show see something like this:

`/Users/sharon/RoboTigers/FRCScout2020$ git remote -v`\
`origin	https://github.com/sharonkass/FRCScout2020.git (fetch)`\
`origin	https://github.com/sharonkass/FRCScout2020.git (push)`\

Make sure this origin fork points to YOUR github fork (not RoboTigers repo or any other developer's repo).

upstream

You will need to create a remote which points to the RoboTigers Github repo. You should create this remote:

`git remote add upstream https://github.com/RoboTigers/FRCScout2020.git`

Now when you list your remotes you will see upstream as well:

`/Users/sharon/RoboTigers/FRCScout2020$ git remote -v`\
`origin	https://github.com/sharonkass/FRCScout2020.git (fetch)`\
`origin	https://github.com/sharonkass/FRCScout2020.git (push)`\
`upstream	https://github.com/RoboTigers/FRCScout2020.git (fetch)`\
`upstream	https://github.com/RoboTigers/FRCScout2020.git (push)`

Branches

We will not be using branches. It adds confusion for our simple project. Your fork is a branch and it's default name is "master". So your local git repo is using the default branch named "master" and your Fork on Github has a default branch named "master" and ditto for the RoboTigers repo. You do not need to do anything but it is important to know since we will refer to "master" when we do our git pushes.

**Other Developers**

Other developers will have their own Forks and their own local repositories. So it is important to always make sure you have the latest RoboTigers repo updates in your local so that there are no conflicts when it is time to merge your changes into the RoboTigers repo.

**Heroku**

The RoboTigers Github repository has a hook into Heroku. This means that every merge into RoboTigers will automatically kick off a new release into Heroku. For more information on Heroku see the Heroku wiki.

## Step 1: Make sure your code will not have conflicts with RoboTigers repo (pull upstream master)

It is possible that other developers have had their code changes merged into RoboTigers since you started making your changes on your local. If your changes are merged into RoboTigers without including the other developers' changes you will overwrite them and they will be lost. So you should be sure to pull all RobotTiger changes into your local before you pull. (You can and probably should commit your changes to your local first but for the purpose of these instructions we are keeping it simple and leaving out that step for the beginner audience)

From the terminal window:

`cd FRCScout2020`

`git pull upstream master`

This will pull any changes from RoboTigers github (upstream) into your local git repo. You must make sure to resolve any conflicts.

## Step 2: Stage your change and Make sure your code diffs are what you expect

You can see what git thinks about the current state of your local repo:

`cd FRCScout 2020`

`git status`

You will notice your changes are not staged. You can add them using:

`git add .`  <-- The dot indicates your current directory and is recursive

Sometimes we make code changes that we want to remove later (such as quick/local debugging stuff) and we forget to remove. We want to make sure that the code changes we submit are what we expect. Please use the Source Control feature of your IDE/Editor (or using `git diff` command line) to _eyeball all your changes_. Now is the time to clean up anything.

## Step 2: Make sure your code works properly in your local

Please follow the steps in the [Running the app locally](https://github.com/RoboTigers/FRCScout2020/wiki/Running-The-App-Locally) wiki to make sure your changes work in your local. 

It is fine to commit your changes locally and even push them to your Fork on Github (origin) to store them. But NEVER NEVER submit a Pull Request to have your Fork changes merged into the RoboTigers repo until you are sure they work properly.

## Step 3: Commit your changes to your local git repo

You can save your changes (commit them) in your local git repo. Please use a proper message which is descriptive.

`git commit -m"Add button to save Pit data"`

Now your changes are safely stored in your local git. But your changes are only local, only on your laptop/PC. You must get them up to Github. If your laptop is lost then so are your changes.

## Step 4: Push your changes to your Github fork (push origin master)

## Step 5: Submit a Github Pull Request

## Step 6: Assign a reviewer

## Step 7: Respond to review and reach out to admin for merge

## Step 8: Confirm your changes on RoboTigers Heroku

