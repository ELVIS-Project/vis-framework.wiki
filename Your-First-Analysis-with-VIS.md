
1. [Writing a Python script](#1-writing-a-python-script)
2. [What to import](#2-what-to-import)
3. [VIS components](#3-vis-components)
4. [Inputs and outputs](#4-inputs-and-outputs)
5. [Counting intervals](#5-counting-intervals)
6. [Managing results](#6-managing-results)

## 1. Writing a Python script

Using VIS is all about building a custom analysis machine. This is done by selecting any number of [jobs](glossary) that can gather, organize, process, or display musical data from a piece or corpus of pieces, and combining them to create a single [workflow](glossary). Writing a Python script allows you to save and edit your workflow bit by bit. This way, you can even come back to an old workflow and modify it to work with other pieces or corpora if need be.

Writing a Python script can be done in any text editor, but certain ones are specifically designed for writing code. [Sublime Text](https://www.sublimetext.com/3) is a good choice for beginners or veterans. Whenever you write a Python script, there are a few important things to remember:

* Make sure to give your script the file extension `.py` the first time you save it; if you don't, Python will not recognize it
* Give your script a descriptive name and save it in a familiar and well-organized location; this will help avoid confusion with other Python scripts
* Always type `# -*- coding: utf-8 -*-` in the first line of any Python script; this will tell Python what kind of encoding to use

[Top](#start-of-content)

## 2. What to import

Now you've created a script and you're ready to start coding. The first step is to [import](glossary) the tools that you will use in your analysis.

When importing an entire [library](glossary), simply type `import` followed by the name of the library, e.g.,

`import music21`  
`import pandas`  
`import csv`  
etc.  

When importing a specific tool, such as an [analyzer](glossary) from VIS, you must specify its location with the keyword `from`, e.g.,

`from vis.analyzers.indexers import noterest`

If you know you will be using multiple analyzers from the same place, you can import them all at once in a single line of code, e.g.,

`from vis.analyzers.idexers import noterest, offset, interval`

It is important that all of your import statements appear together at the beginning of your script. This will make it immediately clear to you (and other programmers, should your code become public) which libraries are necessary when running your script.

[Top](#start-of-content)

## 3. VIS components

* [Analyzers](#analyzers)
* [Models](#models)
* [Scripts](#scripts)

### Analyzers

Analyzers, like the ones you saw in the import statements above, make up the bulk of VIS Framework. There are two different kinds of analyzers in VIS: [indexers](glossary) and [experimenters](glossary).

To get a feel for the number and variety of analyzers that are available to you, explore the different file folders in the VIS Framework. These can be found in `Python27\Lib\site-packages\vis`.

Most workflows will begin with one or more indexers to extract and organize data from [symbolic music files](glossary) such as MusicXML, MEI, or Midi. The [noterest indexer](glossary), for example, is a good way to begin. It indexes all of the notes and rests in a piece and stores them in a [dataframe](glossary).

Once you have obtained some data, you can use experimenters to interpret them in various ways. The [frequency experimenter](glossary) can track the frequency of certain user-defined events in a piece. Other experimenters can be used to generate visualizations of your data, such as the [dendogram](glossary) and [barchart](glossary) experimenters.

### Models



### Scripts

Scripts are the most specific components of the VIS Framework. Rather than combining them together to create a workflow, scripts can be used on their own. Like the scripts that you will write, many of the scripts included in the VIS Framework were written to address a specific research question. 

[Top](#start-of-content)

## 4. Inputs and outputs

Every job in the VIS Framework, whether an indexer, an experimenter, or a model, has an input and an output. To build your own analysis machine, it is important to know which jobs require which inputs to run properly.

The noterest indexer, for example, takes a symbolic music file as its input, while its output is a dataframe. The vertical interval indexer, however, takes a dataframe as its input and then outputs another dataframe. The table below describes the input and output of every different job. Refer to it frequently so you know which jobs can be connected in sequence.

[Top](#start-of-content)