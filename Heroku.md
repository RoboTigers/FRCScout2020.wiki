# Heroku

[Heroku](https://www.heroku.com/what) is a Cloud platform we are using for our scouting app. 

# RoboTigers Heroko

Scouts will use any browser on any type/size device for our web app at this URL:

[https://robotigers-scout-2020.herokuapp.com/](https://robotigers-scout-2020.herokuapp.com/)

The app is automatically released to this platform upon every merged Pull Request (using a Github hook to Heroku). There really is never any reason to log into Heroku as the `Team RoboTigers` user if you are a developer/contributor (the app admin may log in to scale the app, monitor activity, etc).

# Your personal Heroku

It may be helpful for you to test your code in your own personal Heroku so you can give that link to testers and collaborators. You can sign up for a free account here: 

[https://signup.heroku.com/login](https://signup.heroku.com/login)

Now that you have a login you will need to install the Heroku CLI on your local laptop/PC:

[https://devcenter.heroku.com/articles/heroku-cli](https://devcenter.heroku.com/articles/heroku-cli)

Now you can create your personal heroku scout app from a Terminal Command:

  `cd FRCScout2020`

  `heroku login`  _<-- This will open a browser so just login from the browser and then come back to the terminal_

  `heroku create <your app name>` <-- _I called my "sharon-scout-2020", you can call your app anything you like as long as it is unique_

Once you create your heroku app via the command line you will notice that a new git remote (heroku) was automated created for you. If you list your remotes you will see:

`/Users/sharon/RoboTigers/FRCScout2020$ git remote -v`\
`heroku	https://git.heroku.com/sharon-scout-2020.git (fetch)`\
`heroku	https://git.heroku.com/sharon-scout-2020.git (push)`\
`origin	https://github.com/sharonkass/FRCScout2020.git (fetch)`\
`origin	https://github.com/sharonkass/FRCScout2020.git (push)`\
`upstream	https://github.com/RoboTigers/FRCScout2020.git (fetch)`\
`upstream	https://github.com/RoboTigers/FRCScout2020.git (push)`

Also you will see the URL to your app in the output of your "heroku create" command. If you want to see your code running in your personal heroku you just need to push your local git to your heroku remote:

`cd FRCScout2020`

`git push heroku master`

Then visit your url. You can either open it in a browser (something like: [https://sharon-scout-2020.herokuapp.com/](https://sharon-scout-2020.herokuapp.com/) but of course your app name) or you can just type at the terminal command line:

`heroku open`   _<-- This will open a browser to your heroku url_

If you want to watch the logs from your app running in heroku (in other words, the same output you'd see locally) you can:

`heroku  logs --tail`


You will also need to provision a PostgreSQL database in your heroku. Follow the instructions in the Postgres wiki.
