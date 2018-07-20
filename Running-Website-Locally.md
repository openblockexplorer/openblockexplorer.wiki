For anyone who wants to clone the repo and run the website on your computer, there are a couple of easy ways to do this. For both of these methods, navigate to the directory of the project in terminal/command prompt.

## Using Python

Open your terminal (OS X/Linux)/command prompt (Windows). To check Python is installed, enter the following command:
> python -V

Enter the command to start up the server. For Python version 3.X:

> python -m http.server

For Python version 2.X:

> python -m SimpleHTTPServer

Go to the URL localhost:8000 in your web browser.

For more details, see: [How do you set up a local testing server?](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/set_up_a_local_testing_server)

## Using Live Server

Live Server is nice because it has live reload capability, meaning if you change a file in the project, the website reloads automatically.

Enter the command to install Live Server (you may have to use sudo):

> npm install -g live-server

Enter the command to start up the server:

> live-server

The website will automatically load in your web browser.

For more details, see: [Live Server](https://www.npmjs.com/package/live-server)
