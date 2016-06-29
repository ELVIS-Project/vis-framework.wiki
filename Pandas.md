<a name="pandas"></a>
* [Introduction](#introduction)
* [What is _pandas_?](#what-is-pandas)
* [How does VIS use _pandas_?](#how-does-vis-use-pandas)
* [Terminology](#terminology)
* [_Pandas_ Basics](#pandas-basics)
* [One Step Beyond](#one-step-beyond)
* [Advanced _pandas_](#advanced-pandas)

## Introduction
_pandas_ onto itself is a very powerful Python data wrangling library. The majority of what's written here is how to use _pandas_ as part of the vis-framework. However, it would only enhance your foo to read more about _pandas_ at the following sites:

1. [Pandas Data Analysis Site](http://pandas.pydata.org)
2. [Chris Albon's Site](http://chrisalbon.com), especially his Python/Data Wrangling sections
3. [Useful Pandas Snippets](https://gist.github.com/bsweger/e5817488d161f37dcbd2), by [Becky Sweger](http://www.swegler.com/becky/blog/2014/08/06/useful-pandas-snippets/)

[haut de la page](#start-of-content)

## What is _pandas_?

_Pandas_ is a python package designed for easily structuring, displaying and manipulating data. The main parts you need to know are Series and DataFrames. Series are tables that only contain a single column, while DataFrames contain many Series (or columns). The distinction might not seem that big, but when we get into it more, you'll see that they often function differently.

[haut de la page](#start-of-content)

## How does VIS use _pandas_?
We use _pandas_ in VIS to create the output of the indexers. It not only provides a nice way of visualizing said output, but also makes the internal work of the indexers much easier. Another benefit is that we can directly output _pandas_ DataFrames to csv files, which can be viewed in Excel.

_Pandas_ also has a lot of its own features that can be useful for making your analyses more powerful without having to do a lot of your own scripting. If you want to read more about _pandas_ on your own, [this](http://pandas.pydata.org/pandas-docs/stable/index.html#) is a good place to do that. However, we will also walk you through some of the most applicable features in this documentation and demonstrate how using _pandas_ directly is easier and faster than many of the other work-arounds.

[haut de la page](#start-of-content)

## Terminology

* **DataFrame** If you've ever used VIS before, you have probably seen a DataFrame at some point in the process, whether that was printing something in your terminal, or looking at the csv files downloaded from the client. Either way, the indexer output will hopefully not look to foreign to you. This is what the noterest indexer DataFrame looks like:
```
Indexer noterest.NoteRestIndexer                 
Parts                          0     1     2    3
0                             F4    F3  Rest   F3
8                             F4    F3   NaN   D3
10                            E4    G3   NaN   C3
12                            C4    A3  Rest   F3
15                           NaN   NaN   NaN   E3
16                          Rest    G3   NaN   C3
20                            G4   NaN   NaN  NaN
24                            A4    F3    F3   C4
27                           NaN   NaN   NaN   B3
28                           NaN  Rest   NaN   A3
29                           NaN   NaN   NaN   G3
30                           NaN   NaN   NaN   A3
32                            A4    C4   NaN  NaN
33                           NaN   NaN   NaN   G3
34                           NaN   NaN   NaN   F3
35                           NaN   NaN   NaN   E3
36                            A4    D4    F3   D3
40                            G4    B3    G3   E3
```

* **Series** In the above example, each part of the piece itself is a Series of data. Individually, the first part as a Series would look like this:
```
0        F4
8        F4
10       E4
12       C4
15      NaN
16     Rest
20       G4
24       A4
27      NaN
28      NaN
29      NaN
30      NaN
32       A4
33      NaN
34      NaN
35      NaN
36       A4
40       G4
```

* **NaN** NaN stands for "Not a Number", or "Not a Note" if you will. In either case, it means there is no value for that offset. Instead of leaving cells in the DataFrame blank, _pandas_ fills in data-less spots with this. In the case of VIS, NaN indicates that neither a note nor a rest is being attacked, which means that a note or rest is being held.

* **Index** The index is the location of the data, in VIS also known as the offset. This is the column of numbers on the far left of the table. Here it is as a list:
```
[0.0, 8.0, 10.0, 12.0, 15.0, 16.0, 20.0, 24.0, 27.0, 28.0, 29.0, 30.0, 32.0, 33.0, 34.0, 35.0, 36.0, 40.0]
```
* **MultiIndex** Normally, a DataFrame has an index and column labels. VIS uses something on top of that, called MultiIndexing, with which you can add labels to the column labels. For example, a single-indexed DataFrame would look something like this:
```
Parts                          0     1     2    3
0                             F4    F3  Rest   F3
8                             F4    F3   NaN   D3
```
And the MultiIndexed DataFrame looks like this:
```
Indexer noterest.NoteRestIndexer                 
Parts                          0     1     2    3
0                             F4    F3  Rest   F3
8                             F4    F3   NaN   D3
```
There is an extra layer of abstraction here, but also additional information that is important for us to see what data we're actually looking at.

These are just some of the basic terms that you will come across later on. As long as you understand the basics now, more will become clear as you learn to use them.

[haut de la page](#start-of-content)

## _Pandas_ Basics

Since we're looking at music, you might prefer to rotate your pandas DataFrames from their original orientation in order for it to look more like a musical score:
```python
dataframe.T
```
gives this output:
```
                                 0    8    10    12   15    16   20  24   27  
Indexer                  Parts                                                  
noterest.NoteRestIndexer 0        F4   F4   E4    C4  NaN  Rest   G4  A4  NaN   
                         1        F3   F3   G3    A3  NaN    G3  NaN  F3  NaN   
                         2      Rest  NaN  NaN  Rest  NaN   NaN  NaN  F3  NaN   
                         3        F3   D3   C3    F3   E3    C3  NaN  C4   B3   
```

If you want to look at only a subset of the full DataFrame, there are a number of ways to approach this. First, there are the head and tail functions. They show the first or last few events, respectively, of the DataFrame. To use this, call the function and pass it the number of events you want to see from the beginning or end:
```python
dataframe.head(3)
```
gives:
```
Indexer noterest.NoteRestIndexer              
Parts                          0   1     2   3
0                             F4  F3  Rest  F3
8                             F4  F3   NaN  D3
10                            E4  G3   NaN  C3
```
or,
```python
dataframe.tail(6)
```
gives:
```
Indexer noterest.NoteRestIndexer               
Parts                          0    1    2    3
672                           G4  NaN  NaN  NaN
673                          NaN   F4  NaN   D3
674                           F4   D4  NaN  B-2
676                          NaN   C4  NaN   C3
678                           E4  NaN  NaN  NaN
680                           F4  NaN   F3  NaN
```

You can also use the _pandas_ location function to slice a range of the dataframe:
```python
dataframe.loc[8:24]
```
gives us:
```
Indexer noterest.NoteRestIndexer                
Parts                          0    1     2    3
8                             F4   F3   NaN   D3
10                            E4   G3   NaN   C3
12                            C4   A3  Rest   F3
15                           NaN  NaN   NaN   E3
16                          Rest   G3   NaN   C3
20                            G4  NaN   NaN  NaN
24                            A4   F3    F3   C4
```

To get the list of offsets present in the piece, simply get the index of the DataFrame and (optionally) convert it to a list:
```python
dataframe.index.tolist
```

_Pandas_ has a built in function called describe. It gives a variety of statistics about the information in the DataFrame. For this example:
```python
dataframe.describe()
```
gives us:
```
Indexer noterest.NoteRestIndexer              
Parts                          0    1   2    3
count                        186  208  84  170
unique                        13   16  11   13
top                           A4   C4  D4   F3
freq                          41   30  13   31
```

[haut de la page](#start-of-content)

## One Step Beyond

### Accessing parts
One of the most basic things that you might find yourself wanting to do is separate out the parts of the piece you are looking at. There are a few ways of doing this. The most straightforward way is to index by the part name. First, however you will have to index into the first layer of the MultiIndex. This means adding the name of the indexer to your index:
```python
dataframe['noterest.NoteRestIndexer']
```
Once you are inside that index of the DataFrame, you can add on the part's name:
```python
dataframe['noterest.NoteRestIndexer']['2']
```
or
```python
dataframe[('noterest.NoteRestIndexer', '2')]
```

You might also want to look at all the parts, but one at a time, in which case you can use a for loop:
```python
for part in dataframe:
    dataframe[part]
```

### Accessing locations
Similarly, you might also want to look at what is happening at a particular offset. For this, you would use the location function in pandas:
```python
dataframe.loc[8]
```
and if you want to see that offset in a particular part:
```python
dataframe[('noterest.NoteRestIndexer', '2')].loc[8]
```

### Dealing with NaN's
Although NaN's are generally quite a useful part of VIS output, they can lead to problems every now and then. There will come a time when you want to have a DataFrame or Series that doesn't contain any NaN's. For example, you might want to check what note is occurring at a given offset, but don't want NaN to be returned. You could, of course, look at the last valid piece of data in the DataFrame, but why code that yourself when pandas can do it for you!
The two main things you need to know to manipulate NaN's is ```dropna()``` and ```fillna()```.
```dropna()```, as the name suggests, is a function that drops the NaN's from your dataframe. You will probably want to be careful when using this one, because, by default, it removes _all_ rows that contain a NaN. That means, even if there are notes in other parts in the row, they will be removed as well. This can have its uses, but it is best to beware of this.
Consequently, I generally use ```dropna()``` on Series. First, I separate out each part from the DataFrame:
```
0        F4
8        F4
10       E4
12       C4
15      NaN
16     Rest
20       G4
24       A4
27      NaN
28      NaN
29      NaN
30      NaN
32       A4
33      NaN
34      NaN
35      NaN
36       A4
40       G4
```
and then call ```dropna()``` on it:
```
0        F4
8        F4
10       E4
12       C4
16     Rest
20       G4
24       A4
32       A4
36       A4
40       G4
```
One of the issues with ```dropna()``` is that you can easily remove way too much of the dataframe than you meant to. ```dropna()``` has a setting called 'how' that has two options: 'all' and 'any'. 'All' only removes rows that contain all NaN's. You should find any rows like this in the standard VIS output, but if you've done other post-processing at this point, this can be a very useful tool. The 'any' option will remove all rows that have at least one NaN in them. Since it does this by default, it can be dangerous to call ```dropna()``` on a DataFrame, which is why I tend to call it on Series. Either way, you might find your own use for this tool in your analyses.

```fillna()``` is another very useful DataFrame manipulation. It simply fills in the NaN's with other values, that you can specify when you call the function. The most useful for our purposes (because music is linear) is forward fill. This means that instead of only showing the note name when it is attacked, we can show it at every offset that it is sounding. For example, take the normal indexer results:
```
Indexer noterest.NoteRestIndexer                 
Parts                          0     1     2    3
0                             F4    F3  Rest   F3
8                             F4    F3   NaN   D3
10                            E4    G3   NaN   C3
12                            C4    A3  Rest   F3
15                           NaN   NaN   NaN   E3
16                          Rest    G3   NaN   C3
20                            G4   NaN   NaN  NaN
24                            A4    F3    F3   C4
27                           NaN   NaN   NaN   B3
28                           NaN  Rest   NaN   A3
29                           NaN   NaN   NaN   G3
30                           NaN   NaN   NaN   A3
32                            A4    C4   NaN  NaN
33                           NaN   NaN   NaN   G3
34                           NaN   NaN   NaN   F3
35                           NaN   NaN   NaN   E3
36                            A4    D4    F3   D3
40                            G4    B3    G3   E3
```
This is what it would look like after calling ```fillna(method='ffill')``` on it:
```
Indexer noterest.NoteRestIndexer                 
Parts                          0     1     2    3
0                             F4    F3  Rest   F3
8                             F4    F3  Rest   D3
10                            E4    G3  Rest   C3
12                            C4    A3  Rest   F3
15                            C4    A3  Rest   E3
16                          Rest    G3  Rest   C3
20                            G4    G3  Rest   C3
24                            A4    F3    F3   C4
27                            A4    F3    F3   B3
28                            A4  Rest    F3   A3
29                            A4  Rest    F3   G3
30                            A4  Rest    F3   A3
32                            A4    C4    F3   A3
33                            A4    C4    F3   G3
34                            A4    C4    F3   F3
35                            A4    C4    F3   E3
36                            A4    D4    F3   D3
40                            G4    B3    G3   E3
```
Notice that though, like ```dropna()``` all the NaN's have been removed, this time there are no offsets missing, and there are a lot more repetitions in the notes being shown.

[haut de la page](#start-of-content)