This tutorial describes how to create a cli with python.

## Minimal setup
Follow these steps
```
mkdir my_project
smash init
NAME=myproj
VERSION=0.0.1
DESCRIPTION=Smash with python
REPOSITORY=
MAIN=main.py
COMMAND=python3
cat "print('hello, world')" > main.py
smash install
myproj
```
