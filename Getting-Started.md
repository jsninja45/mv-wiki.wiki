First we need to take care of dependencies on your development machine. You should clone the mobile repo into your local environment. In our examples we will assume you're working on a Mac and installing at your user root, `/Users/{your name}/`.

## Download Source
Open a new window in your terminal and enter the following command to clone the repo:
`git clone https://github.com/motivosity-inc/mv-mobile`

You should now have a folder called mv-mobile inside your user directory.

## Install Dependencies
Follow the instructions in the following article to get Node and npm up and running in your environment. The correct versions should be equal or greater than 12.8 for Node and 6.10.3 for npm. [Installing Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

Install Yarn by running `brew install yarn`, or choose another method from [this article](https://yarnpkg.com/lang/en/docs/install/#mac-stable)

## Compile and run
Navigate to your mv-mobile directory, and execute `run yarn`. You should now be able to run the application.