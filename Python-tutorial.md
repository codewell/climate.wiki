This tutorial describes how to create a cli with python.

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
DESCRIPTION=Smash with python
REPOSITORY=
MAIN=main.py
COMMAND=python3
```
Create a main.py file
```
echo "print('hello, world')" > main.py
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
