# Mac edition - install Homebrew
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Install Node and NPM
brew install node

Verify the installation with `node -v` and `npm -v` to see version information for Node `v8.9.2` and for NPM `5.5.1`.

To update Node and NPM installation later on use `brew update` and `brew update node`.

# Create a React -project
Create project folder with `mkdir Project`, change directory with `cd Project` and initialize the directory with `npm init`.