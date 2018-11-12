🚨🚧🏗**under construction**🏗🚧🚨
## Requirements

Unit tests are required to have 100% pass rate before being accepted to a branch. If any tests are not passing, only the owner or an administrator may merge, and they must have a valid reason noted in the code review.

## Debugging Mocha written in TypeScript with Visual Studio Code

I have searched everywhere, and all I can find is the same stuff that doesn't work._

[Ben's example](https://medium.com/@benlesh/debugging-typescript-mocha-tests-with-vscode-89310051531) would work if I was writing in regular JavaScript. As it is, VSCode doesn't open the debugger fast enough and when it opens before the tests and catches all the errors. Looks like a lot are with Mocha itself that are silently handled.