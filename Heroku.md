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

  `cd FRCScout`

  `heroku login`  _<-- This will open a browser so just login from the browser and then come back to the terminal_

  `heroku create <your app name>` <-- _I called my "sharon-scout-2020", you can call your app anything you like as long as it is unique_
