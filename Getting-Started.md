1. [Learning to use command lines](#1-learning-to-use-command-lines)
2. [Installing Python](#2-installing-python)
3. [Installing music21](#3-installing-music21) 
4. [Installing the VIS Framework](#4-installing-the-vis-framework)
5. Looking for help

## 1. Learning to use command lines

Command lines are instructions that you give to your computer in the form of text. Different operating systems have different programs for this purpose. On Mac OS X, this program is called Terminal. On Windows, you can use PowerShell or cmd.exe.

Whatever program you choose, this will serve as the interface between you and the VIS framework. After installing VIS, you will be able to give VIS-specific commands, but there are some generic commands that you should learn first (these are the same for all operating systems):

* `pwd` _print working directory_ shows you which folder you are currently working from; files that are generated as results of an analysis (e.g., spreadsheets, image files) will be saved to the working directory
* `cd` _change directory_ allows you to move between folders; type `cd` followed by the name of the folder where you want to go (the folder name you specify must be one level up or down from the folder you are currently in)
* `ls` _list directory_ shows a list of the contents of the folder you are currently in
* `mkdir` _make directory_ allows you to create a new folder within your current folder; type `mkdir` followed by the name of the new folder you want to create 
* `exit` _exit_ will exit the command-line interface

[haut de la page](#start-of-content)

## 2. Installing Python

Python is a programming language needed to run VIS. You can install it through your command-line interface. As you become familiar with VIS, you may find that you also pick up some Python. Any previous knowledge of Python will be helpful, but not essential to conducting your own analyses using VIS.

### Mac OS X

If you have a Mac computer, you do not need to download Python. Simply open your command-line interface (Terminal), type `python` and press Return. If nothing happens, you may have to specify the exact location (i.e., file path) of Python on your machine, e.g.,

### Windows

If you are using Windows, you need to download Python first. Go to [https://www.python.org/downloads/](https://www.python.org/downloads/) and download Python 2.7.11. Do not download Python 3.5.1.

After downloading Python, open your command-line interface (PowerShell), type `python` and press Enter. If nothing happens, you may have to specify the exact location (i.e., file path) of Python on your machine, e.g., `C:\Python27\python.exe`

[haut de la page](#start-of-content)

## 3. Installing music21

`music21` is a collection of specialized tools for music analysis that run in Python. To install `music21`, go to the `music21` [releases](https://github.com/cuthbertLab/music21/releases) page. Windows users should download the easy installer ending with `win32.exe`, Mac users should download the file at the top of the list ending with `tar.gz` and then unpack and run the `installer.command` file. For more information, see Chapter 1 of the `music21` [User's Guide](http://web.mit.edu/music21/doc/usersGuide/usersGuide_01_installing.html#usersguide-01-installing).

[haut de la page](#start-of-content)

## 4. Installing the VIS Framework

The VIS framework is a _package_ for Python. Packages are collections of open-source software that are written and run using Python. The most up-to-date version of the VIS framework can be downloaded from the Python Package Index (PyPI) at [python.org/pypi/vis-framework/](https://pypi.python.org/pypi/vis-framework/).

[haut de la page](#start-of-content)