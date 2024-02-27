# How to set it up

## Introduction
We can use Create React App of course, but instead of using so much heavy load of data and stuff which we don't actually need, we can use simple webpack to do it.
Alternatively there is a package called react-scripts that will also help us achieve the same effect, but then again, it is heavy as well.
In this repository, you learn to use the Webpack and configure it.

## Steps
1. Initialize the repo with npm as `npm init` to create package.json. It will ask for credentials for the project so do the needful.
2. Go to the project folder and install the following npm packages:
  - For React:
    - `npm i react react-dom react-router`
  - For babel and babel presets
    - `npm i --save-dev @babel/core @babel/plugin-proposal-class-properties @babel/plugin-syntax-dynamic-import @babel/preset-env @babel/preset-react babel-loader css-loader style-loader`
  - For Webpack
    - `npm i --save-dev webpack webpack-cli webpack-dev-server`
3. Once this has been created go to the package.json file and add the scripts section as is mentioned in the package.json
4. Once package.json setup is complete, add the .babelconfig to the project and add the configurations
5. Setup the webpack.config.js as is mentioned according to needs (change the port and the rules)
6. Once these configuration changes are done you are done to use them for your code.
7. Setup your public/index.html and src/index.js for the inputs
8. Add the codes in index.html, index.js and the rest of your components as you wish
9. To run the solution simply run the `npm run dev` and it will be served on localhost:3000 (default) or whatever port you mention in your webpack config.