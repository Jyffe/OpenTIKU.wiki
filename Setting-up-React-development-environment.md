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

Create Webpack configuration file with `nano webpack.config.js` and add the following lines in it:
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
  },
  module : {
    loaders : [
      {
        test : /\.jsx?/,
        include : APP_DIR,
        loader : 'babel-loader'
      }
    ]
  }
};

module.exports = config;

```
## Install and configure Babel
Install Babel with `npm i babel-loader babel-core babel-preset-env babel-preset-react -S`.
Install Babel class properties transform with `npm install --save-dev babel-plugin-transform-class-properties`.

Create Babel configuration file with `nano .babelrc` and add the following lines in it:
```
{
  "presets" : ["env", "react"],
  "plugins" : ["transform-class-properties"]
}
```
## Install React
Install react and react-dom with `npm i react react-dom -S`.

Create source directory with `mkdir -p src/client/app`.

Create a simple index.jsx file for testing environment setup with `nano src/client/app/index.jsx` and add the following lines in it:
```
import React from 'react';
import {render} from 'react-dom';

class App extends React.Component {
  render () {
    return <p> Testing React environment</p>;
  }
}

render(<App/>, document.getElementById('app'));
```

Create index.html file for testing environment setup with `nano src/client/index.html`and add the following lines in it:
```
<html>
  <head>
    <meta charset="utf-8">
    <title>React.js using NPM, Babel and Webpack</title>
  </head>
  <body>
    <div id="app" />
    <script src="public/bundle.js" type="text/javascript"></script>
  </body>
</html>
```

Run the following command to create the bundle.js file `./node_modules/.bin/webpack -d` and open the index.html file in browser to check out that everything works OK.

## Use NPM as tool runner
Modify package.json file with `nano package.json` and add the following lines in it:
```
{
  // ...
  "scripts": {
    "dev": "webpack -d --watch",
    "build" : "webpack -p"
  },
  // ...
}
```
Now you can use `npm run build` to run Webpack in production mode and minimizing the bundle file automatically and `npm run dev` command to run Webpack in watch mode.