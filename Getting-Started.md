# Getting Started

1. [Learning to use the command line](#1-learning-to-use-command-lines)
2. [Installing Python](#2-installing-python)
3. [Installing the VIS Framework](#3-installing-the-vis-framework)
4. [Verifying your installation](#4-verifying-your-installation)

## 1. Learning to use the command line

The command line is an interface where you can type instructions, or "commands" in the form of text. Different operating systems have different programs for this purpose. On Mac OS X, this program is called Terminal. On Windows, you can use PowerShell or cmd.exe.

Whatever program you choose, this will serve as the interface between you and the VIS framework. After installing VIS, you will be able to give VIS-specific commands, but there are some generic commands that you should learn first (these are the same for all operating systems):

* `pwd` _print working directory_ shows you which folder you are currently working from; files that are generated as results of an analysis (e.g., spreadsheets, image files) will be saved to the working directory
* `cd` _change directory_ allows you to move between folders; type `cd` followed by the name of the folder where you want to go (the folder name you specify must be one level up or down from the folder you are currently in), or type `cd ..` to move one level up from your current folder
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

## 3. Installing the VIS Framework

The VIS Framework is a _package_ for Python. Packages are software bundles that are written and run using Python. The VIS Framework is now available on the Python Package Index (PyPI) at [python.org/pypi/vis-framework/](https://pypi.python.org/pypi/vis-framework/). Once you have installed Python and become familiar with command lines, the easiest way to install the VIS Framework is with the command `pip install`.

With this command, you don't need to download anything from PyPI: Python can do it all automatically. Open your command line interface, type `pip install vis-framework`, and press Enter. If your computer tells you that `pip` is not recognized, you will have to specify the exact location (i.e., file path) of `pip` on your machine. If you have installed Python 2.7.11, then `pip` is located in `C:\Python27\Scripts`. Type `C:\Python27\Scripts\pip install vis-framework` and press Enter.

_If you're feeling adventurous, you can navigate instead to the_ `Scripts` _folder using the_ `cd` _command, and then use_ `pip install vis-framework` _from there. This is more work than typing the entire file path in a single command, but also good practice._

This installation can take several minutes, but it will save lots of set-up time by installing all of the necessary libraries (including _music21_ and _pandas_) at once. If your installation is successful, your command line interface will say something like this:

`Installing collected packages: music21, six, python-dateutil, numpy, pytz, pandas, vis-framework`  
`Running setup.py install for music21 ... done`  
`Running setup.py install for vis-framework ... done`  
`Successfully installed music21-2.1.2 numpy-1.11.1 pandas-0.16.2 python-dateutil-2.5.3 pytz-2016.6 six-1.10.0 vis-framework-2.4.1`  

[haut de la page](#start-of-content)

## 4. Verifying your installation



[haut de la page](#start-of-content)