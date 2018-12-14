# Testing Boring Apps
The goal of testing infrastructures should be that its simple, easy and hopefully fast. There's lots of thoughtspeak on where to focus your tests but Boring doesn't force any particular paradigm on you. By default the tester is just a test suite runner. It has some core functions but feel free to bring your own if you choose.

## Test Folder Setup
Your `test` folder is setup for you by default when you create a `new` project. The default structure of it looks like:

| File / Folder | Purpose |
| ------------- | ------- |
| controllers/ | http based tests for your controller actions |
| fixtures/ | scaffolding of fake test data |
| helpers/ | tests of shared code used throughout your app |
| models/ | testing the shape and behavior of data |

## Test Environment
Your test suite will always be run with NODE_ENV=test and draws its configurations from your `/config` folder just like any other environment you may have.

## Your first test
If you followed along in [Getting Started](https://github.com/sodacitylabs/boring-framework/wiki/Getting-Started) then you'll recall creating your BlogPost Model with:
```
$ ./bin/boring.sh generate controller BlogPosts new
```
That also created some additional files for you:
```
db/migrations/20181112093821_create_blog_posts.js
app/models/BlogPost.js
test/models/BlogPostTest.js
```
Your test file defaults to this:
```
const db = require("../../db");
const Boring = require("@sodacitylabs/boring-framework");
const ActiveTest = Boring.Test.ActiveTest;

module.exports = class BlogPostTest extends ActiveTest {
  constructor() {
    super();
  }

  // async "returns true"() {
  //   return this.assert(true).equals(true);
  // }

  // async "returns false"() {
  //   return this.assert(true).equals(false);
  // }
};
```

### Creating tests
The Boring Test Runner loads all of your test classes and then assumes that all of your functions - declared as strings - are the test cases you would like to run. You dont have to declare them as strings, it's just as easy to turn the functions above into `returnsTrue` or `returnsFalse` and the Test Runner will process them just the same. However, as your names become longer, sentence form becomes much nicer to read and reason about.
