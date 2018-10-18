# Installing Ionic & Environment
Terdapat beberapa perisian sampingan yang perlu di pasang ke dalam komputer.

### Node.js
Getting Node and NPM
Most of the tooling in the CLI is based on Node and is managed through npm. The quickest way to get Node and NPM installed on your machine is through the [NodeJS installer](https://nodejs.org/en/). Be sure to install the LTS version of Node. Close any terminals/command prompts you may have open, run the installer, and launch a new terminal window. To verify you have everything installed correctly, you can run **`npm --versio`n** and **`node --version`**. If this errors, please resolve before moving on.

### Ionic CLI and Cordova

With Node and NPM setup, let’s install the Ionic and Cordova CLI.

```
$ npm install -g ionic cordova
```

Once that’s done, create your first Ionic app:

```
 $ ionic start helloWorld blank
```

To run your app, cd into the directory that was created and then run the ionic serve command to test your app right in the browser!

```
$ cd helloWorld
$ ionic serve
```

### Code Editor
1. Visual Studio Code Download link: https://code.visualstudio.com/
2. Brackets Download link: http://brackets.io/
3. Sublime Text Download Link : https://www.sublimetext.com/3