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

# Cypress Testing
Prerequisite: Make sure you have the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) VSCode extension installed on your local machine.

Use end-to-end testing with Cypress to ensure that each UI feature is working as intended. If you are new to Cypress, be sure to read this [crash course](https://docs.cypress.io/guides/getting-started/writing-your-first-test.html#Write-your-first-test) on the official website, and refer to the lists of [actions](https://example.cypress.io/commands/actions) and [assertions](https://docs.cypress.io/guides/references/assertions.html#Chai) while designing your tests.

1. Go to cypress/integration and open the file that is relevant to the features you want to test, or create a new JS file if none of them are relevant.
2. Create a `describe` function with a string parameter that describes the group of tests you will be creating and an arrow function that encompasses the tests themselves.
3. Write a `beforeEach` function that includes `cy.visit('http://127.0.0.1:5500/source');`. Depending on what you are testing, you may also need to click certain buttons to get to a different part of the timer page (it's all on the same HTML file) and/or configure localStorage appropriately. Remember that each test you write will be run on a "clean slate", completely independent of the previous tests.
4. When you are ready to run your tests, type `./node_modules/.bin/cypress open` into the command line to open Cypress in a GUI. Once you have tested all of your changes, commit and push. If you haven't had the chance to test your changes but are on the `dev` branch, add [UNTESTED] to your commit message and create a corresponding GitHub issue. 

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

# How to Run Our Pipeline

Our pipeline can be ran locally and through GitHub Actions.

**Local:** Run `npm run pipeline`. This executes the shell script `pipeline.sh`. This script only runs the linting portion of our pipeline. To locally run the testing portion, follow the instructions [above](#cypress-testing).

**GitHub Actions:** Every push/pull request will trigger our pipeline which is defined in the `.github/workflows` directory.

## Good luck coding everyone! :smiley: