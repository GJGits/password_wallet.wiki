The app is based on the [Electron framework](https://www.electronjs.org/). The [Node](https://nodejs.org/it/) version used during development is `v16.3.0`, npm version: `v7.15.1`.

- view: this folder contains the view submodule of this application. This module is based on [Angular](https://angular.io/), the source code is then built and the resulting code is used as the renderer process and view into the Electron app. In the development process the usual commands of Angular are avaible, anyway to build the app use the command `ng build --configuration production --base-href ''` inside the `view` folder.

- core: this folder instead contains the main process code.

To build and transform the whole app into a native application the [electron-packager](https://github.com/electron/electron-packager) library has been used. Inside the project it is possible to find a file named `package-app`, this file is a shell script for linux that build the view and the core at once creating by default a folder named `password_wallet-<system name>`. In order to launch the application go into this folder and issue the command: `./password_wallet`.