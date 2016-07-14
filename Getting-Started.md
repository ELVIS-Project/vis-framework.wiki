# Getting Started

1. [Learning to use command lines](#1-learning-to-use-command-lines)
2. [Installing Python](#2-installing-python)
3. [Installing the VIS Framework](#3-installing-the-vis-framework)
4. [Verifying Your Installation](#4-verifying-your-installation)

## 1. Learning to use command lines

Command lines are instructions that you give to your computer in the form of text. Different operating systems have different programs for this purpose. On Mac OS X, this program is called Terminal. On Windows, you can use PowerShell or cmd.exe.

Whatever program you choose, this will serve as the interface between you and the VIS framework. After installing VIS, you will be able to give VIS-specific commands, but there are some generic commands that you should learn first (these are the same for all operating systems):

* `pwd` _print working directory_ shows you which folder you are currently working from; files that are generated as results of an analysis (e.g., spreadsheets, image files) will be saved to the working directory
* `cd` _change directory_ allows you to move between folders; type `cd` followed by the name of the folder where you want to go (the folder name you specify must be one level up or down from the folder you are currently in), or type `cd ..` to move one level up from your current folder
* `ls` _list directory_ shows a list of the contents of the folder you are currently in
* `mkdir` _make directory_ allows you to create a new folder within your current folder; type `mkdir` followed by the name of the new folder you want to create 
* `exit` _exit_ will exit the command-line interface

[haut de la page](#getting-started)

## 2. Installing Python

Python is a programming language needed to run VIS. You can install it through your command-line interface. As you become familiar with VIS, you may find that you also pick up some Python. Any previous knowledge of Python will be helpful, but not essential to conducting your own analyses using VIS.

### Mac OS X

If you have a Mac computer, you do not need to download Python. Simply open your command-line interface (Terminal), type `python` and press Return. If nothing happens, you may have to specify the exact location (i.e., file path) of Python on your machine, e.g.,

### Windows

If you are using Windows, you need to download Python first. Go to [https://www.python.org/downloads/](https://www.python.org/downloads/) and download Python 2.7.11. Do not download Python 3.5.1.

After downloading Python, open your command-line interface (PowerShell), type `python` and press Enter. If nothing happens, you may have to specify the exact location (i.e., file path) of Python on your machine, e.g., `C:\Python27\python.exe`

[haut de la page](#getting-started)

## 3. Installing the VIS Framework

The VIS Framework is a _package_ for Python. Packages are software bundles that are written and run using Python. The VIS Framework is now available on the Python Package Index (PyPI) at [python.org/pypi/vis-framework/](https://pypi.python.org/pypi/vis-framework/). Once you have installed Python and become familiar with command lines, the easiest way to install the VIS Framework is with the command `pip install`.

With this command, you don't need to download anything from PyPI: Python can do it all automatically. Open your command line interface, type `pip install vis-framework`, and press Enter. If your computer tells you that `pip` is not recognized, you will have to specify the exact location (i.e., file path) of `pip` on your machine. If you have installed Python 2.7.11, then `pip` is located in `C:\Python27\Scripts`. Type `C:\Python27\Scripts\pip install vis-framework` and press Enter.

_If you're feeling adventurous, you can navigate instead to the_ `Scripts` _folder using the_ `cd` _command, and then use_ `pip install vis-framework` _from there. This is more work than typing in the entire file path all at once, but also good practice._

This installation can take several minutes, but it will save lots of set-up time by installing all of the necessary libraries (including _music21_ and _pandas_) at once. If your installation is successful, your command line interface will look something like this:

`C:\Python27\Scripts\pip install vis-framework
Collecting vis-framework
  Downloading vis-framework-2.4.1.tar.bz2 (364kB)
    100% |################################| 368kB 716kB/s
Collecting music21==2.1.2 (from vis-framework)
  Downloading music21-2.1.2.tar.gz (56.7MB)
    100% |################################| 56.7MB 9.4kB/s
Collecting pandas<0.17,>=0.14.1 (from vis-framework)
  Downloading pandas-0.16.2-cp27-none-win32.whl (3.6MB)
    100% |################################| 3.6MB 138kB/s
Collecting python-dateutil (from pandas<0.17,>=0.14.1->vis-framework)
  Downloading python_dateutil-2.5.3-py2.py3-none-any.whl (201kB)
    100% |################################| 204kB 781kB/s
Collecting numpy>=1.7.0 (from pandas<0.17,>=0.14.1->vis-framework)
  Downloading numpy-1.11.1-cp27-none-win32.whl (6.5MB)
    100% |################################| 6.5MB 59kB/s
Collecting pytz>=2011k (from pandas<0.17,>=0.14.1->vis-framework)
  Downloading pytz-2016.6-py2.py3-none-any.whl (481kB)
    100% |################################| 481kB 648kB/s
Collecting six>=1.5 (from python-dateutil->pandas<0.17,>=0.14.1->vis-framework)
  Downloading six-1.10.0-py2.py3-none-any.whl
Installing collected packages: music21, six, python-dateutil, numpy, pytz, panda
s, vis-framework
  Found existing installation: music21 3.0.3
    Uninstalling music21-3.0.3:
      Successfully uninstalled music21-3.0.3
  Running setup.py install for music21 ... done
  Running setup.py install for vis-framework ... done
Successfully installed music21-2.1.2 numpy-1.11.1 pandas-0.16.2 python-dateutil-
2.5.3 pytz-2016.6 six-1.10.0 vis-framework-2.4.1`

[haut de la page](#getting-started)

## 4. Verifying Your Installation



[haut de la page](#getting-started)