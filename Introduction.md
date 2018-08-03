Welcome to the angular6Tutorials wiki!
Angular 6 Tutorial is documentations for how to use Angular 6 and Angular Materials step by step

Installation of Angular CLI

Step 1. Set up the Development Environment
You need to set up your development environment before you can do anything.

Install [Node.js](https://nodejs.org/en/download/) and [npm](https://nodejs.org/en/download/) if they are not already on your machine.
Verify that you are running at least Node.js version 8.x or greater and npm version 5.x or greater by running
`node -v` and `npm -v` in a terminal/console window. Older versions produce errors, but newer versions are fine.
Then install the Angular CLI globally.
`npm install -g @angular/cli`
Step 2. Create a new project 
Open a terminal window.

Generate a new project and default app by running the following command:

`ng new angular6Tutorials`

The Angular CLI installs the necessary npm packages, creates the project files, and populates the project with a simple default app. This can take some time.

Step 3: Run the application
Go to the project directory and launch the server.

`cd angular6Tutorials`

run the application by the command:

`ng serve --open`

To start the server and open it in the browser 

> Note the default port is 4200 to run in the different port use --port port_number:

`ng serve --open --port 4100`


Congratulations your first application is working now

Now let us see the application components and structure in the [next page](https://github.com/aalfaifi/angular6Tutorials/wiki/Application-components-and-structure)