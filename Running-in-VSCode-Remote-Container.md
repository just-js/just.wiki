Support has been added for VSCode Remote Containers, which should allow running/building the source in VSCode on Windows/Linux/Mac with docker.

## Installing and Using VSCode Remote Containers

1. Install and Enable the VSCode [Remote Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
2. Clone the Repo:
```
git clone git@github.com:just-js/just.git
```
3. Open the newly created "just" folder in VSCode
4. You should be prompted like this

![](https://user-images.githubusercontent.com/159073/97648903-de574f80-1a4d-11eb-83db-20b35621739e.png)

5. Select "Reopen In Container"
6. Open A Terminal in the VSCode project
7. Build the runtime
```
make runtime
```
8. You should have a "just" binary in the working directory

## Building the "Builder" runtime

1. Open a Terminal in VSCode
2. Build the runtime-builder binary
```
JUST_HOME=$(pwd) make runtime-builder
```

This will download and extract the latest modules into a directory called "modules" in the working directory. You can then build build all the modules as follows:

```
export JUST_HOME=$(pwd)
cd modules
./build.sh
```

or individually
```
export JUST_HOME=$(pwd)
cd modules/picohttp
make http.so
```