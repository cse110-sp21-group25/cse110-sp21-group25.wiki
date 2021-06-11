# Welcome to our CuJo App 

- Please first take a look at our main Readme [here](https://github.com/cse110-sp21-group25/cse110-sp21-group25), we outlined the overall structure of our project there. If you'd rather watch a video then please go [here](https://drive.google.com/file/d/1nhBVjM6JZ1q3y0IlgX-Gn6JIth2JJExc/view?usp=drivesdk) for a breakdown of the project.

## Setup

- We tried to get the project built in such a way to make it easy for anyone to get started quickly. To this end we created a lot of scripts within our package.json in order to facilitate this. I will detail each once the overall setup steps are complete.

1) Clone the repository.

2) Open up a terminal and run `cd project` in order to navigate to the project directory where our package.json and package-lock.json are. 

3) Run `npm ci`, this will run our setup script that updates the location of githooks as well as installing the node_modules folder required for the project to work. 

4) Optional steps if using VSCode:

    a) ESLint Extension:
      1) First go to Extensions within VSCode and install ESLint by Dirk Baeumer. 
      2) Close and re-open VSCode.
      3) Find the ESLint icon in the bottom right corner of your screen. Click on that and select "allow globally" 
      4) You will now have real time linting errors appear just like normal syntax errors and anytime that you hit ctrl-s (or your equivalent to save a file) it will automatically fix them. 

    b) Prettier Extension:
      1) First go to Extensions within VSCode and install Prettier by Prettier. 
      2) The rest should already be setup via our other commands so you will now be using Prettier to organize everything other then js files which our linter is taking care of.

---

## Package.json Scripts

1) `clean` - This is used to clean up the coverage folder within the testing so that each time tests are run locally it is re-generated completely. 
2) `coverage` - This uses nyc in order to collect the coverage generated from all Jest and Puppeteer tests and outputs the consolidated coverage to the terminal in text format. If you would like to change to html all you need to do is go into this script and change `--reporter=text` to be `--reporter=html`. This will then generate some html files within the `project/testing/coverage/coverage-html` folder that you can open to view the nice coverage website it generates. 
3) `generate-docs` - This uses jsdocs in order to generate our JSDocs. It currently is only ran via a GitHub action when pulling to our Main or Staging branch but if you need to test out your JSDocs for any reason you can run this command. It will output the generated docs to `project/jsdocs`.
4) `hook-setup` - This command updates the location of where git looks for the githooks. We have a custom pre-commit hook that is shared with the entire team and so this allows us to do that. This command is included in the setup portion and so runs whenever `npm ci` is ran.
5) `lint` - This command will run our linter (eslint) against all .js files. Our linter uses the semi-standard style guide. If you want to change that you can do so via the `eslintConfig` section in the `package.json` file.
6) `prepare` - This command is a special one due the prepare keyword, so this is what runs anytime `npm ci` is ran. This is where you should put anything you want to run during setup. Our main thing here is the `hook-setup` script so that the githooks are setup for the user.
7) `prettier` - This command will run prettier, fixing any errors in regards to the styling of files other then .js
8) `start-server` - This command will spin up a local server to host our site. This is needed in order to properly run E2E testing since you want to test it against your current code. Our Puppeteer will actually call this command in order to setup the server in it's startup phase before testing starts. You can see more of that setup in `project/jest-puppeteer.config.js`.
9) `test` - This command runs all of our tests. It runs the tests using Jest with coverage and then upon the completion of the testing will run our `coverage` script to generate the full coverage report.


