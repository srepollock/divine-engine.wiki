🚨🚧🏗**under construction**🏗🚧🚨
## Requirements

Unit tests are required to have 100%> pass rate before being accepted to the master branch. If any tests are not passing, only the owner or an administrator may merge, and they must have a valid reason noted in the code review (this is *highly discouraged* for all users and administrators).

## Format

The unit tests are broken up into 3 different sections in order of writing precedence: unit, integration and functional.

* Unit tests are written to test individual functions solidity. By testing functions individually, when they throw incorrect values, they can be caught on a function level.

* Integration tests are focused o n system functionality. For example, testing the connection and polling of a database with a single class. Each test case would be a single function accessing the data base with a single query.

* Functional tests will be testing the component functionality of the entire system. By testing the validity of a full functioning system on a user-perspective basis, this can check how the application will perform under standard user workflow.

## Debugging Mocha written in TypeScript with Visual Studio Code

I have searched everywhere, and all I can find is the same stuff that doesn't work._

[Ben's example](https://medium.com/@benlesh/debugging-typescript-mocha-tests-with-vscode-89310051531) would work if I was writing in regular JavaScript. As it is, VSCode doesn't open the debugger fast enough and when it opens before the tests and catches all the errors. Looks like a lot are with Mocha itself that are silently handled.

## Continuous Integration

Continuous integration (CI) will use the `test:all` command to run all test subtypes when merging in a branch from a user. By utilizing CI in the builds, this will help ensure that all code pushed to the master branch will clear tests and hopefully not introduce any new bugs (or at least give some leads to things that break). For this project, Travis CI is the service of choice currently. If there are any changes in the future, it will be noted and updated accordingly.