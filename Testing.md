# 4. Testing

Jest is a JavaScript test runner, that is, a JavaScript library for creating, running, and structuring tests. Jest is distributed as an NPM package.
a simple block of code could paralyze beginners of testing.

## Adding Jest to our project

  ## 1) Installing packages
      For our initial setup, we installed three libraries:
      jest, babel-jest, and react-test-renderer
      Be sure to install these as devDependencies using either npm I --save-dev or yarn add -dev.

  ## 2) Just a few more lines before we can get testing

      // Add this to your package.json

      "scripts": {
        "test": "jest"
      },
      "jest": {
        "preset": "react-native"
      }

      // Add this to your .babelrc

      { 
        "presets": ["react-native"]
      }

  Note: If you are upgrading your react-native application and previously used the jest-react-native preset, remove the dependency from your package.json file and change the preset to react-native instead.

  ## 3) Run yarn test to run tests with Jest.
    yarn test
