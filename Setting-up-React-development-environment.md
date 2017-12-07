# Mac edition - install Homebrew
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Install Node and NPM
brew install node

Verify the installation with `node -v` and `npm -v` to see version information for Node `v8.9.2` and for NPM `5.5.1`.

To update Node and NPM installation later on use `brew update` and `brew update node`.

# Create a React -project

## Create and initialize project directory
Create project folder with `mkdir Project`, change directory with `cd Project` and initialize the directory with `npm init`.

## Install and configure Webpack
Install Webpack with `npm i webpack -S`.

Create Webpack configuration file with `nano webpack.config.js`and add the following lines in it:
```
var webpack = require('webpack');
var path = require('path');

var BUILD_DIR = path.resolve(__dirname, 'src/client/public');
var APP_DIR = path.resolve(__dirname, 'src/client/app');

var config = {
  entry: APP_DIR + '/index.jsx',
  output: {
    path: BUILD_DIR,
    filename: 'bundle.js'
  }
};

module.exports = config;
```
## Install and configure Babel
Install Babel with `npm i babel-loader babel-core babel-preset-env babel-preset-react -S`

Create Babel configuration file with `nano .babelrc` and add the following lines in it:
```
{
  "presets" : ["es2017", "react"]
}
```



Create a simple index.jsx file for testing environment setup with `nano /src/client/app/index.jsx`