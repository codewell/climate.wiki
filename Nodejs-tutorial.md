This tutorial describes how to create a cli with nodejs.

## Minimal setup
Follow these steps
```
mkdir my_project
cd my_project
```
Create a `.smash`file
```
smash init
NAME=myproj
VERSION=0.0.1
DESCRIPTION=Smash with nodejs
REPOSITORY=
MAIN=main.js
COMMAND=node
```
Create a main.js file
```
echo "console.log('hello, world')" > main.js
```
Install the cli
```
smash install
```
Run your program
```
myproj
hello, world
```
