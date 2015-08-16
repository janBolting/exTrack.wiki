# exTrack #

exTrack is a minimalist, easy to use excercise tracking service. 

### Developer setup ###

- Install node.js
- install nodemon by running " npm install -g nodemon ". Running the server by "nodemon server.js" causes the server to re-started every time the code is changed and saved. 
- for convenience, install the latest netbeans HTML/PHP edition, this provides code highlighting, autocompletion etc.
- install git
- install some git GUI client (i.e. git-cola (multi-OS), TortoiseGit (Windows)) if you're so inclined
- if necessary, install the latest firefox browser and the Firebug add-on, useful for debugging client-side code
- clone from this repository
- launch the server by running "nodemon server.js"
- code away
- that should be it - if you encounter additional steps, thanks for adding them here for a smooth development experience

### Features ###

- allows you to define your own exercises
- exercises are displayd numerically and graphically
- there will be an app that notifies you of the latest achievents of your mates (this adds hugely to your motivation to do a couple of hundred push ups a day)
- login works with google, facebook, and plain and simple = email+password
- allows you to add videos or pictures to each exercise, e.g. to show how a proper push up is done

### Architecture ###

Currently figuring out which of the vast number of available web frameworks provides the least painfull way to do this. By and large it will look like this: 

There will be a **back end** that stores user data (how many exercises have been done when) in json files or a database.

There will be multiple **front ends**: 

- a website
- an Android app

those front ends visualize user data and allow to easily enter new exercises.

The website will use bootstrap for the layout, knockout.js for data binding. The site requests user data as json files from the back end.
