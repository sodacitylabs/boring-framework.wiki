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

## Running Tests
To run the Test Runner, simply use the provided CLI command:
```
$ ./bin/boring.sh test
```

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
The Boring Test Runner loads all of your test classes and then assumes that all of your functions - declared as strings - are the test cases you would like to run. You dont have to declare them as strings, it's acceptable to turn the functions above into `returnsTrue` or `returnsFalse` and the Test Runner will process them just the same. However, as your names become longer, sentence form becomes much nicer to read and reason about.

### Assertions
Let's revisit the tests above. You'll notice that while simple, they check for value equality by _asserting_ that some value is equal to or not equal to another value. Tests will often contain several assertions. If any should fail, the test will fail and your error will get printed to the console. Available assertions are:

| Assertion | Purpose |
| ------------- | ------- |
| equals | a === comparison of 2 values |
| deepEquals | a recursive comparison of 2 objects |
| notEqualTo | a !== comparison of 2 values |
| notDeepEqualTo | a recursive comparison of 2 objects |
| truthy | ensures the value returns a truthy value |

### A failed test
When assertions fail, you'll see a Node.js AssertionError. If you uncomment those 2 tests and run the test suite, you should see something like:
```
ArticleTest
  returns true :: PASSED
  returns false :: FAILED
{ AssertionError [ERR_ASSERTION]: true === false
    at Object.equals (/boring-framework/src/core/test/index.js:9:23)
    at ArticleTest.returns false (/blog/test/models/ArticleTest.js:15:30)
    at runActiveTests (/boring-framework/src/core/cli/test.js:15:39)
    at <anonymous>
    at process._tickCallback (internal/process/next_tick.js:188:7)
    at Function.Module.runMain (module.js:695:11)
    at startup (bootstrap_node.js:188:16)
    at bootstrap_node.js:609:3
  generatedMessage: true,
  name: 'AssertionError [ERR_ASSERTION]',
  code: 'ERR_ASSERTION',
  actual: true,
  expected: false,
  operator: '===' }
```
You can also update any assertion to include a custom message like so:
```
return this.assert(true).equals(true, "true should equal true");
```
and the test failures will then log AssertionErrors with your custom message like this:
```
{ AssertionError [ERR_ASSERTION]: true should equal true
```
