# Testing Boring Apps
The goal of testing infrastructures should be that its simple, easy and hopefully fast. There's lots of thoughtspeak on where to focus your tests but Boring doesn't force any particular paradigm on you. By default the tester is just a test suite runner. It has some core functions but feel free to bring your own if you choose.

## Test Folder Setup
Your `test` folder is setup for you by default when you create a `new` project. The default structure of it looks like:

| File / Folder | Purpose |
| ------------- | ------- |
| controllers/ | http based tests for your controller actions |
| e2e/ | browser-based tests of user flows |
| fixtures/ | scaffolding of fake test data |
| helpers/ | tests of shared code used throughout your app |
| jobs/ | tests of the asynchronous workers |
| mailers/ | testing your email functionality |
| models/ | testing the shape and behavior of data |

## Test Environment
Your test suite will always be run with NODE_ENV=test and draws its configurations from your `/config` folder just like any other environment you may have.
