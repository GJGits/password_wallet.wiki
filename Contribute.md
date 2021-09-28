
## Run app with docker

In this project [docker](https://www.docker.com/) is used to set up the environments needed by each module. The docker version used is `Docker version 20.10.7, build f0df350`. For each module will be provided a custom image, at the moment the only avaiable public image is the one for the view submodule. The following are the links to the modules images, on each link you can find the documentation on how to use the relative image.
 
 - view: [view docker image](https://hub.docker.com/repository/docker/gjcode/gjcode-passwallet-view).

 - core: **not avaible yet**.

 ### VSCODE studio users

 In the project there is a `.devcontainer` folder, this folder contains the setup for all the project, so it is possible to use it for both view and core modules. If you are familiar with [dev container](https://code.visualstudio.com/docs/remote/containers) this is, at the moment, the more practical way to work. On the first launch it is necessary to issue an `npm install` for both core and view submodules.

## Build app

To build and transform the whole app into a native application the [electron-packager](https://github.com/electron/electron-packager) library has been used. Inside the project it is possible to find a file named `package-app`, this file is a shell script for linux that build the view and the core at once creating by default a folder named `password_wallet-<system name>`. In order to launch the application go into this folder and issue the command: `./password_wallet`.