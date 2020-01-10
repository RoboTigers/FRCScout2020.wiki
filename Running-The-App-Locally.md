# How to run the web app

This wiki will explain the steps to run the web app.

## Step 1: Get the code on your local

You can get the code from github by either downloading a zip or by creating a fork and cloning your fork into a local git repo.

### Download a zip

If you do not plan to contribute to this project and just want a quick run then from [https://github.com/RoboTigers/FRCScout2020](https://github.com/RoboTigers/FRCScout2020) you can click on 'Clone or Download' -> 'Download Zip' and then unzip into some directory.

### Clone your own fork

If you plan to contribute to this repository then you should create your own fork on github and then clone it on your local. Here are the steps:

First sign in to https://github.com/ from any browser; if you do not already have a github account for yourself please create one (it's free; do NOT use any shared team account). Then go to the RoboTigers repo: https://github.com/RoboTigers/FRCScout2020. Click the Fork button (near the top right) and select your github name when it asks where to fork. O

kay so now you have your own fork living on Github. So on Github we have the original RoboTigers repository for this app and also on Github you have your own fork of that repository. Great! Next you need a local clone of your fork so you can do your development from your local laptop/PC/whatever.

Next you will create a local git repository (a clone of your fork) on your local laptop/PC. Here is the git command to use:

`git clone <url of your fork>`

You can get the proper url of your fork by going to your fork in any browser and clicking on the dropdown button for "Clone of Download". That will show you the proper url to use. For example my fork is [https://github.com/sharonkass/FRCScout2020.git](https://github.com/sharonkass/FRCScout2020.git). Your fork will look the same except it will have your git name (not sharonkass).

Okay you now have the code locally on your laptop/PC and are ready to run the app locally.

## Step 2: Run the Express Node.js server

Using a terminal window, go into the app directory:

`cd FRCScout2020`

You can either use npm or nodemon to start the server.

### npm

`npm start`

This will start the Express Node.js server. If you change the code you will have to control-c to stop the server and re-run the npm start command. That's fine. But if you use nodemon then you won't have to stop and restart after every code change.

### nodemon

`nodemon`

This will start the Express Node.js server. If you change the code you will see that nodemon automatically picks up your code change. That is, you do not have to stop and restart after each code change. 

You can keep this terminal window open and running while you (in another window) write your code.

## Step 3: Run the client

Either using another terminal window or using Visual Studio Code go into the client directory:

`cd FRCScout2020/client`

and start the client using npm:

`npm start`

This will compile the code and open a browser to your local app:

[http://localhost:3000/](http://localhost:3000/)


Congratulations, the app is now running locally on your laptop/PC !!