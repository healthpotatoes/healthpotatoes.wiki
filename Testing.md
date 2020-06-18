# Testing Health Potatoes

Our goal is to have as much testing coverage as possible while developing Health Potatoes. This page will serve as a resource for information related to testing setup, running tests, and creating tests for Health Potatoes.

## Testing Setup

Health Potatoes is built on React Native. React Native includes [Jest](https://jestjs.io/) when you initialize a new project. So in order to run Unit and Component tests, there is nothing more you need to do other than have the project initialized on your local machine.

For end to end testing, we have decided to use [Detox](https://github.com/wix/Detox). This will be a separate test suite from Jest. Detox provides end to end testing which mimics a users interactions with an application. You can write tests that push buttons, navigate to specific pages, log in, log out, etc..

Once you have cloned the project, you will need to run:

`npm install`

That command will make sure all dependencies including Jest and Detox are ready to support your version of Health Potatoes.

## Running Tests
### Testing with Jest

Our repository on Github is connected to [Travis CI](https://travis-ci.com/) so that anytime a Pull Request is opened, our Jest test suite will run to ensure there are no breaking changes in the new Branch. Currently only the Jest tests will run with Travis CI, not Detox (working on finding a solution for this).

If you want to run the Jest test suite locally, there are 2 simple steps to follow.
 
First, make sure you are in the client folder. From the projects root directory:

`cd client`

Next, you want to run this command:

`npm run test`

That's all! Now watch Jest run in your terminal and see which tests pass and/or fail.

### Testing with Detox

Running Detox tests is slightly more involved but still boils down to just 3 steps.

First, make sure you are in the client folder. From the projects root directory:

`cd client`

Next, you need to build the project for Detox to be able to interact with the current version of the application:

`detox build --configuration ios.sim.release`

Finally, once the `detox build` command has finished, you can run the tests:

`detox test --configuration ios.sim.release --cleanup`

Currently, we only have Detox testing working for iOS. It is possible to set it up for Android as well but has not been accomplished yet. 

Please note that you will need to build the application for any changes you make, so running these tests may be rather slow. You will always follow this pattern when running the tests:

**In the client folder**
```bash
detox build --configuration ios.sim.release
detox test --configuration ios.sim.release --cleanup
```