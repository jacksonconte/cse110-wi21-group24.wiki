# Setup

1. If necessary, get the latest version of these files from the master branch:
   `.eslintrc.json`, `.htmlhintrc`, `.prettierignore`, `.prettierrc.json`, `.stylelintrc.json`, `package-lock.json`, and `package.json`.
1. Run `npm i` to install the necessary modules.
1. Install the [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) VSCode extension.

# Prettier

We will use [Prettier](https://prettier.io/) to format our code.

**Two ways to format:**

1. CLI
   - Run `npx prettier --write .` from the project root directory to format all files in our codebase.
   - Run `npx prettier --write <path>` to format a file or directory.
1. VSCode
   - `CMD/CTRL + Shift + P` -> Format Document
   - There are other options you could use [here](https://github.com/prettier/prettier-vscode#usage).

# HTML

HTMLHint will enforce additional rules. Our team's rules can be found in the `.htmlhintrc` file in
the root directory. To learn more about these rules, check out the list of
[HTMLHint rules](https://htmlhint.com/docs/user-guide/list-rules).

**Using HTMLHint in VSCode:**

- Install and enable the [HTMLHint](https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint)
  extension in VSCode.

# CSS

Check out the list of [stylelint rules](https://stylelint.io/user-guide/rules/list).

**Using stylelint in VSCode**

- Install and enable the [stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)
  extension in VSCode.

# JavaScript

**Rules:** https://standardjs.com/rules.html

**Exceptions:**

- "curly"
  - Always use curly braces for blocks.
- "semi"
  - Always terminate a statement with a semicolon.

**Using ESLint in VSCode:**

- Install and enable the [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
  extension in VSCode.

# Unit Testing

Use unit testing with Jest to make sure that each JavaScript function is working as intended. 
For each unit test file, make sure you do the following:

1. Make sure that the name of your testing file ends in `.test.js`, otherwise, the tests in this file will not be run.
2. Import the function as a `const`. For instance, if there is a function called `addNum` in the file `randomTest.js` in the `source` folder, and the `.test.js` file that the test is being written in is in the \_\_tests\_\_ folder, then it would be imported using `const randomTest = require("../source/randomTest");` and the function would be called using `randomTest.addNum()`.
3. Use a `describe` function to group tests together. The tests can be grouped in whatever way we want but ideally, we should make each `describe` function to group tests by function we are running the tests on for consistency. The inputs for this function are a string description and an arrow function containing all of the tests.
4. Use a `test` function to write a specific test for a function. The input for a `test` function is a short string description on what the test is doing and an arrow function containing the execution of the test using `expect` and `toBe` functions. If you have issues with this, check out Lab8 or the link provided below.
5. Make sure that in the file that the function you are testing comes from, add a `module.exports = functionName` (where functionName is the name of the function you will test) at the end of the file. With the example above, `randomTest.js` should have `module.exports = addNum` at the end of the file.

Some more info on how to write tests with Jest [here](https://jestjs.io/docs/en/getting-started).

![An example of written tests](media/imgs/testing.png)

**Using Jest in Our Project**

In order to run your tests, run `npm test`. The `package.json` file should already include this script but if does not, remember to pull from master as the `package.json` file there has the script included.

**NOTE**: Make sure that your testing files are all in the \_\_tests\_\_ folder and that only the filenames for the testing files end in `.test.js`, otherwise, the testing will not run properly.

![An example of running `npm test`](media/imgs/testingscript.png)

# Documentation

For our documentation, we will be using `jsdoc2md` which is a program that has been set to run on all of the files in the source folder, scan function and class comment headers, and compile them into a markdown file to be pushed to our [repository](https://github.com/jacksonconte/cse110-wi21-group24/blob/master/docs/Documentation.md) and to [this wiki](https://github.com/jacksonconte/cse110-wi21-group24/wiki/Documentation).

However, this will require us to write the JavaScript headers for each of the functions and the classes. Here are some general guidelines to follow on commenting:

1. Make sure to comment above every function and class and include a short description using the `@description` tag (doesn’t need to be super long)
2. If you are making a comment block above a class make sure to include the `@class` tag at the top of the block with the class’s name. The same applies with a function except you use the `@method` tag.
3. If you are making a comment block above a function, make sure that the comment block has the correct number of `@param` tags for the number of parameters and a `@return` tag if the function returns a value
4. After each `@param` or `@return` make sure that the type of the parameter/return value follows inside curly braces. After the curly braces, either include the name of each parameter or the value that the function is supposed to return
5. For each constructor specifically, make sure to include the `@constructor` tag instead of the @method tag and do not include a name after it

Here is an example if this is difficult to follow
![Example of comment headers for JavaScript functions and classes](media/imgs/commenting.png)

## Good luck coding everyone! :smiley: